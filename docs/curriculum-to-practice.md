# Curriculum to Practice

Four modules of RAG engineering, and what each one turned into on a real
corpus: 202 documents, 24,510 chunks, SEC filings and commercial contracts
and license texts, running fully local.

Each concept below is stated the way I'd state it in a design review — the
mechanism first, then the specific decision it forced, then the measurement.
Where a concept cost me something to learn, I've said so; those are the ones
I actually know.

---

# Module 1 — LLM Fundamentals & RAG Foundations

## How LLMs work under the hood

### Pre-training

Next-token prediction over a very large corpus. What comes out is a model
with broad world knowledge and no instruction-following behaviour — it
completes text, it doesn't answer questions. Everything a RAG system relies
on behaviourally (following a system prompt, citing sources, declining to
answer) comes from what happens *after* this stage.

### Tokenization

Text is split into subword units by a learned BPE-style vocabulary, so token
count is not character count and not word count. English runs roughly **4
characters per token**, but that ratio degrades badly on exactly the content
this corpus is full of: legal citation strings, ticker symbols, table cell
values, numbers with separators.

**Where this became a real decision.** Chunk size is configured in characters
but *spent* in tokens, and three separate limits are denominated in tokens:
the embedder's input ceiling, the generator's context window, and the
fine-tuning sequence length.

```python
RecursiveCharacterTextSplitter(
    chunk_size=2000,      # ~1,500 tokens — checked against the embedder ceiling
    chunk_overlap=200,
    separators=["\n\n", "\n", ". ", " ", ""],
)
```

2000 characters against Voyage's 32,000-token input limit left enormous
headroom, which is why the index recorded **zero truncation warnings across
24,510 chunks**. That was verified rather than assumed, because the failure
mode is silent: an over-length chunk is truncated at embed time and the
vector describes only the surviving prefix. Nothing errors.

**Where it cost me.** A fine-tuning run used `max_seq_length=4096` while
retrieving top-k=10. Ten chunks of ~1,500 tokens plus a prompt does not fit
in 4,096, so **74% of training examples were silently truncated** — and a
model trained on truncated inputs learns to produce truncated outputs. The
lesson is not "count your tokens," it's that **every token limit in the
stack fails quietly**, so each one needs an explicit check rather than a
reasonable-sounding default.

### Attention

Self-attention computes pairwise interactions across the sequence, so cost
scales **quadratically with sequence length** — that's the reason context
windows are bounded at all, and the reason a longer context is not a free
substitute for better retrieval. At inference the KV cache grows linearly
with sequence length, so long contexts cost memory continuously, not just at
prefill.

**Where this became a real decision.** Context windows are architectural
limits, not configuration. Gemma 2's **8,192-token ceiling is fixed** — no
flag raises it. Retrieving top-k=5 on this corpus overflowed it, and two
consecutive evaluation runs produced garbage before the cause was found. The
fix was to force top-k=3 for that model.

This is also the honest argument for RAG over long-context stuffing: the
corpus is ~26 MB. There is no context window that holds it, and even at the
margin, quadratic attention makes "retrieve fewer, better chunks" cheaper
than "retrieve more and let the model sort it out." **Adaptive top-k exists
because context is a budget, not a free parameter.**

### Post-training

Supervised fine-tuning plus preference optimization is what converts a text
completer into something that follows instructions, respects a system
prompt, and **declines to answer when the context doesn't support one**.

**Where this became the most valuable diagnostic of the project.** A
fine-tuned model started refusing to answer, and I spent weeks treating that
as a model regression. It was not. An instruction-tuned model refusing to
answer from garbage context is **post-training working exactly as designed** —
the refusal was the correct behaviour, and the corpus was the defect. Once
the corpus was cleaned, the same model checkpoint scored **54.2% → 92.9% on
faithfulness** and five context-overflow failures disappeared.

The generalisable form: when a model's behaviour changes, separate what
pre-training knows, what post-training rewards, and what retrieval supplied.
The refusal was post-training doing its job on a retrieval failure. Blaming
the weights cost me weeks.

## The RAG paradigm — when to use it, and scoping the project

### Framework applied: RAG Project Scoping

A four-stage gate — **IDENTIFY → QUALIFY → DEFINE → SCOPE** — run before any
retrieval code, with a capability ladder to prevent scope drift:

| Level | Capability | Decision |
|---|---|---|
| L1 | Basic FAQ | Skipped — below the need |
| **L2** | **Document QA across a corpus** | **Phase 1 — built** |
| L2+ | Classification, metadata extraction, citations | Built |
| L3 | Task copilot | Deferred |
| L4 | Agentic | Deferred (this is where Quartzose picks up) |

**QUALIFY — is RAG even right here?** Seven criteria, each answered
explicitly rather than assumed:

| Criterion | Finding |
|---|---|
| Context window overflow | 165 docs / ~26 MB — no window holds it |
| Semantic value | Yes — questions are conceptual, not keyword lookups |
| Source attribution required | Yes — legal/financial answers are worthless uncited |
| Privacy | **Hard constraint: no egress, ever** |
| Multi-format | HTML, PDF, DOCX, PNG, Markdown |
| Long documents | 10-Ks run 200–800 pages |
| Structured data | Financial tables must survive ingestion |

The alternative I explicitly ruled out was fine-tuning as a *knowledge*
mechanism: fine-tuning teaches behaviour and format, not facts, and it
cannot cite. (I did fine-tune later — for answer *style* and refusal
behaviour, not to inject corpus knowledge. That distinction is the whole
point of the QUALIFY stage.)

The no-egress constraint from this stage is the single most load-bearing
decision in the project. It is why the reranker had to be open-weight, why
the embedder later moved off a hosted API, and why "which model" is a
per-slot deployment question in Quartzose rather than a vendor commitment.

## Data ingestion — handling real document formats

Format-agnostic ingestion means routing each format to the extractor that
handles it best, then *proving* the routing works:

| Format | Extractor | Word-set recall |
|---|---|---|
| `.md` / `.txt` | Direct read | ~95% |
| `.docx` | Docling (layout-aware) | 98–99.8% |
| `.png` (image-only) | Tesseract OCR | ~96% |
| `_scanned.pdf` | Docling + OCR | 95.8–98.1% |
| `.html` (SEC) | Docling with table structure | — |

Recall is measured, not asserted: the corpus deliberately contains the same
document in multiple formats, the Markdown version is the oracle, and 43
tests measure what fraction of ground-truth vocabulary each extraction path
recovers.

Two ingestion mechanisms that turned out to matter as much as extraction:

**Deduplication before embedding.** SHA-256 exact-hash dedup, plus canonical
basename grouping that strips conversion suffixes (`_scanned`, `_converted`,
`_ocr`) and keeps the highest-quality variant per document. Without it the
multi-format corpus would have indexed the same contract four times and
retrieval would return four copies of one answer.

**Table structure preservation.** Covered in
[design-provenance.md](design-provenance.md) — the short version is that
6,112 of 6,115 SEC tables were silently emptied by a markdown round-trip,
and fixing it *shrank* the corpus 54% while improving it.

## First end-to-end pipeline: index → retrieve → generate → test

The Phase 1 stack — Haystack orchestration, Qdrant vectors, local embeddings
and generation with hosted fallbacks, OpenTelemetry tracing, and a custom
eval service from day one.

The part worth emphasising: **`test` was in the first pipeline, not added
later.** Phase 1 shipped with numeric targets — relevant document in top-5,
latency under 10s on CPU (achieved ~5s), OCR recall ≥80% (achieved 95–98%),
a citation in every answer, and zero egress. A pipeline without a measurement
harness is a demo, and every subsequent module was an argument with that
harness.

---

# Module 2 — Chunking & Embeddings

## Why chunking is the most important decision

Because it is the only decision that **destroys information irreversibly**.
A bad reranker returns worse results from the same index; a bad chunker
means the answer never existed as a retrievable unit. If a clause is split
across two chunks, no downstream component can reassemble it — retrieval,
reranking, and generation all operate on chunks as atoms.

The concrete failure it produces is the metric I built the evaluation
around: **cut mid-answer**, where a chunk boundary lands inside the span
that answers the question.

## Strategies compared

Seven strategies were on the table. Five were assessed against corpus fit and
rejected before implementation — naive-small and naive-large (same structural
blindness as the baseline, different sizes), sentence-based (too fine for
2,000-character legal sections), AST/code-aware (no code in the corpus), and
content-type hybrid (deferred as premature). **Two were built and run
head-to-head on real data**, which is the comparison I'll defend:

| | Naive Medium (baseline) | Recursive |
|---|---|---|
| Config | 400 words / 50 overlap | 2000 chars / 200 overlap |
| Chunks | 2,109 | 1,220 (−42%) |
| Questions won | 4 / 14 | **10 / 14** |
| Cut mid-answer | 39 (2.8/question) | **19 (1.4/question)** |
| Avg signal % | ~35% | **~42.5%** |

### Framework applied: Chunking Decision

The corpus argument, which is what actually drove the choice: SEC filings use
`ITEM` headers, contracts use `ARTICLE`/`SECTION` numbering (1.1, 1.1.1),
licenses use numbered articles. Hierarchical separators exploit exactly that
structure — `\n\n` before `\n` before `. ` before ` ` means a break prefers a
paragraph boundary and only falls back to mid-sentence when it must.

The clearest single result: a GPL copyleft question where naive chunking cut
**every one** of its 10 retrieved chunks mid-answer, and recursive cut one.

Semantic chunking was configured and specified but dropped for time — it
belongs in this corpus (risk-factor lists are distinct topics separated only
by blank lines, which structural rules can't see) and it's the one thing I'd
add first given another week.

## Embeddings deep dive — how text becomes vectors

The pipeline inside an embedding model: **tokenize → transformer encoder →
pool → normalize**. Pooling (mean or CLS) collapses per-token hidden states
into one fixed-length vector; L2 normalization puts every vector on the unit
hypersphere, which is what makes cosine similarity equal to a dot product and
makes distances comparable across documents of different lengths.

Three properties that drive real decisions:

- **Dimensionality is a contract, not a preference.** A collection built at
  1024d cannot accept 1536d vectors. Changing embedder means re-embedding
  everything and resetting every baseline you've measured.
- **Retrieval embeddings ≠ similarity embeddings.** Models trained for
  retrieval encode query–document *asymmetry*; a general similarity model
  scores paraphrases highly but is weaker at "does this passage answer this
  question."
- **Embeddings are lossy in a specific way** — strong on meaning, weak on
  exact tokens. That weakness is the entire justification for the sparse half
  of hybrid retrieval in Module 3.

### FastEmbed vs Voyage

| | FastEmbed (BGE-large, 1024d) | Voyage (voyage-4-lite, 1024d) |
|---|---|---|
| Runs | Locally, ONNX runtime | Hosted API |
| Cost | Zero | Per-token |
| Egress | None | Corpus content leaves |
| Setup | No key | API key + rate limits |

Both at 1024d, deliberately — same dimensionality means the two are
swappable without a re-index, which is what made an honest comparison
cheap. Voyage was chosen for the coursework comparison; the local-first
constraint later drove a move to Arctic Embed v2 (also 1024d, via Ollama,
Metal on M1 and CUDA on the GPU box), with the quality regression measured
as within noise on pairwise evaluation.

**The bug worth remembering:** early collections were created with Voyage
(1024d) content and OpenAI (1536d) dimensions. The result was **silent
failure** — no exception, just a collection that quietly didn't work. Vector
dimension mismatches don't announce themselves.

## LLM-as-Judge with side-by-side comparison

A **two-stage judge** (Gemini 2.5 Flash), because a single holistic "which is
better?" prompt produces a preference with no auditable basis:

- **Stage 1 — per-chunk, mechanical.** Three metrics per retrieved chunk:
  `cut_mid_answer` (boolean, objective), `signal_pct` (share of the chunk
  relevant to the question), `usefulness`.
- **Stage 2 — holistic ranking**, with a thinking budget, informed by stage 1.
- **Scoring:** 2 points for first place, 1 for second, across 14 questions.

Splitting it this way means a verdict can be traced to per-chunk evidence,
and a disputed ranking can be re-checked against the chunks it came from.

**Then I audited the judge**, which is the part I'd want a reviewer to look
at. Five of fourteen decisions were manually re-reviewed against the actual
retrieved chunks: **3/5 full agreement, 1/5 partial, 1/5 disagreement.** Two
systematic biases, not random noise:

1. **Tie-breaking bias** — when neither strategy retrieved anything relevant,
   the judge picked the baseline instead of declaring a tie, plausibly from
   prompt ordering. This *inflated the baseline's win count by 2–3 questions.*
2. **Signal miscalibration** — a 2,000-character chunk containing an entire
   GPL copyleft section scored 39% signal despite being almost entirely
   on-topic.

Which corrected the headline honestly: the four questions the baseline "won"
were all cases where neither strategy had relevant content. **On questions
where the corpus actually contained the answer, recursive won 10 out of 10.**

The operating rule: **trust this judge for comparative ranking; manually
verify any signal score below 20%.** A judge is an instrument, and you
calibrate an instrument before quoting it.

---

# Module 3 — Advanced Retrieval

## Vector DB internals — HNSW and approximate nearest neighbour

Exact nearest-neighbour search is O(n): compare the query against every
vector. At 24,510 chunks that's tolerable; at millions it isn't, and the
index has to be built for the scale you're heading to.

**HNSW** — Hierarchical Navigable Small World — is a multi-layer proximity
graph. Upper layers are sparse and act like an express lane for long jumps
across the space; lower layers are dense and refine locally. Search is greedy:
enter at the top, hop to the nearest neighbour repeatedly, descend a layer
when no neighbour improves, repeat. That turns linear scan into roughly
logarithmic traversal.

The trade is **approximate**: the greedy walk can settle in a local optimum
and miss a true nearest neighbour. You are buying latency with recall, and
the knobs price that trade:

```python
hnsw_config={
    # m: edges per node. Higher = better recall, more memory,
    #    slower build. 16 is the solid general default.
    "m": 16,

    # ef_construct: candidate list size during index build.
    #    Higher = better-quality graph, slower to construct.
    "ef_construct": 100,
}
```

`m` and `ef_construct` are build-time (changing them means rebuilding the
index); `ef` is the query-time equivalent and can be raised per-search to buy
recall with latency. Defaults were kept here deliberately — at ~24K chunks
the ANN recall ceiling was never the binding constraint, and **tuning a knob
that isn't your bottleneck is how you spend a week for nothing.** The measured
bottleneck was ranking quality, so that's where the effort went.

## Hybrid retrieval — dense + sparse with RRF

**BM25**, the sparse half, is a bag-of-words ranking function with three
components worth knowing: term frequency with **saturation** (the tenth
occurrence of a term adds far less than the second), **inverse document
frequency** (rare terms weigh more), and **document-length normalization**
(long documents don't win by accumulating matches). It has no notion of
meaning — which is exactly why it complements embeddings.

The division of labour, on this corpus specifically: dense retrieval finds
"what happens when the agreement ends" for a section titled *Survival*. BM25
finds `"Material Adverse Effect"`, `GPL-3.0`, and company names — exact
strings where embeddings blur near-synonyms together.

**Reciprocal Rank Fusion** merges the two ranked lists:

```
score(d) = Σ  1 / (k + rank_i(d))        k ≈ 60
```

The reason it's rank-based rather than score-based is the important part:
cosine similarity lives in [-1, 1] while BM25 is unbounded and
corpus-dependent. The two scales have no principled conversion, and
normalizing them requires tuning weights that don't transfer between
corpora. RRF discards magnitude and keeps only ordinal position, so it needs
no tuning at all. A document ranked #1 by either signal gets a strong score;
a document ranked well by *both* wins.

```python
# Explicit prefetch limits on BOTH vector types, then RRF fusion
prefetch_config = [
    models.Prefetch(query=query_embedding, using=self.dense_vector_name,
                    limit=self.dense_prefetch_limit),    # 100
    models.Prefetch(query=sparse_vector,   using=self.sparse_vector_name,
                    limit=self.sparse_prefetch_limit),   # 100
]
fusion_query = models.FusionQuery(fusion=models.Fusion.RRF)
```

Those explicit limits exist because the framework's built-in hybrid retriever
**didn't set them**, so the vector database defaulted to ~10–20 candidates per
vector type — fusion was being starved before it ran. Dropping to the
database's native API fixed it. Prefetch depth is the parameter that decides
what fusion and reranking are even allowed to see.

## Reranking — when and why cross-encoders beat bi-encoders

This is the single most important architectural distinction in retrieval.

**Bi-encoder** (what the index uses): query and document are encoded
*independently*, `enc(q) · enc(d)`. Document vectors are precomputed once, so
query time is one embedding plus an ANN lookup. Fast and scalable — and the
model never sees the query and document together, so it cannot reason about
how they relate.

**Cross-encoder** (the reranker): query and document are concatenated and
encoded **jointly**, `enc(q ⊕ d)`, so every token of the query attends to
every token of the document. It can represent "this passage mentions the
term but in the wrong sense." Nothing can be precomputed — the cost is a full
forward pass **per (query, document) pair**.

That cost is why the architecture is necessarily two-stage: a bi-encoder can
search 24,510 chunks in milliseconds and a cross-encoder cannot. So retrieval
casts a wide cheap net (100 + 100 → fuse to 50) and the expensive accurate
model sorts only the survivors. **Recall is the bi-encoder's job; precision
is the cross-encoder's.**

The measurements said this is where the quality lives:

| Metric | Dense only | + BM25 hybrid | + Reranker |
|---|---|---|---|
| Answer completeness | 0.602 | 0.585 | **0.869** |
| Claim recall | 0.397 | 0.528 | **0.941** |
| NDCG@10 | 0.405 | 0.427 | **0.628** |

And in the local-vs-hosted comparison, the local stack lost **14–0** with no
reranker and moved to **11–1–2** on the strength of adding one open-weight
cross-encoder. *"Reranking quality — not embedding or LLM quality — is the
dominant factor."*

Two negative results that sharpened this:

- **A 9B reranker was dramatically worse than a 568M one** (context precision
  0.693 → 0.214). Bigger is not better; the smaller model was trained for
  this task.
- **Metadata score-boosting applied after reranking degraded everything**
  (0.693 → 0.386). The cross-encoder's signal already dominates; layering
  heuristics on top adds noise. **The reranker is the right place for
  post-retrieval quality control, and the only place.**

## Search space narrowing — metadata filtering and LLM routing

Two techniques, opposite outcomes.

**Metadata filtering: tested and rejected.** Category pre-filtering scored
**5.5/6** on the narrowing assessment — heterogeneous corpus ✓, clear domain
boundaries ✓, quality metadata ✓ — and then measured **3 wins, 3 losses, 8
ties**. It helped niche contract queries and hurt policy queries by
over-constraining a ~500-chunk segment. Net zero.

> *"A good reranker makes pre-filtering redundant at our corpus size.
> Narrowing would likely help more at scale (100K+ chunks) where the reranker
> can't see all candidates."*

A category classifier would have added complexity and a new failure mode for
**zero measured gain**, so it was dropped. **A framework score is a
hypothesis; the experiment is the result.**

**LLM routing: kept.** Classifying query *intent* proved more useful than
filtering the search space, because it sets how much context the question
actually needs:

| Intent | Base top-k | Why |
|---|---|---|
| FACTUAL | 3 | Single-fact lookup — narrow is more precise |
| EXTRACTION | 5 | One document, one clause |
| COMPARISON | 8 | Needs several entities side by side |
| SYNTHESIS | 8–10 | Cross-section, cross-document |

This is the attention lesson from Module 1 cashed out: context is a budget,
so spend it per question rather than picking one global `k` that is too wide
for lookups and too narrow for synthesis.

### Framework applied: Retrieval Strategy Selection

Adopted hybrid + RRF and cross-encoder reranking; adopted intent routing;
rejected metadata narrowing and score boosting — each on measured evidence,
and two of the four rejections overruled a framework that had scored the
technique highly.

---

# Module 4 — Mastering Evaluation

## Why measuring RAG is harder than building it

There is no single ground truth. "Correct" spans faithfulness (is it
supported by context?), completeness (did it cover everything?), and
retrieval quality (was the evidence there at all?) — and a system can score
well on one while failing another. Worse, the measurement apparatus is itself
software that fails silently: **seven evaluation runs were required before
one produced valid numbers, and not one of them crashed.** Each produced a
clean, confident, wrong table.

Two that changed how I build harnesses:

- A `GOOGLE_API_KEY` environment variable silently overrode the model
  endpoint — **a hosted model answered every question while the results table
  was labelled with the local model.**
- The evaluation library's client picked up `OPENAI_BASE_URL` from the
  environment and sent **judge** requests to the local server — the judge
  silently became the model under test.

## Three measurement approaches, and what each is for

**Synthetic test generation** — the fast path to a test set, and the reason I
didn't use it as-is. Generic generators produce per-document questions
("what does paragraph 3.2 say?") and structurally **cannot produce
cross-document synthesis questions**, which are the class this corpus needed
most. Generation was used to draft candidates; every one was then verified by
hand.

**Deterministic semantic metrics** — cross-encoder similarity against
reference contexts with a hard 0.75 threshold. No LLM calls, so zero
evaluator variance and perfectly reproducible. Its weakness is the threshold
itself: a hard cutoff treats 0.74 and 0.76 as opposites, which **amplifies
differences that LLM judges see as minor.** Good for fast iteration, bad for
absolute claims.

**LLM-as-Judge** — better calibrated on nuance, and non-deterministic and
model-dependent. Used two ways: a third-party implementation on one model
family, and a custom **decomposed judge** that extracts claims, verifies each
against context, then scores mechanically from binary decisions. Decomposition
matters because it converts an opinion into an auditable count.

## Building a golden dataset from scratch

No ground truth existed, so it was **bootstrapped, then verified**: the best
system generated candidate answers; every claim was checked by hand against
context and edited for comprehensiveness; contexts were curated across all
ten retrieved per question.

**14 questions** — 4 SEC filings, 6 contracts, 4 licenses, proportional to
corpus composition — spanning factual extraction, cross-document synthesis,
definition, and comparison, each with a reference answer and 10 reference
contexts. Selection rules were written down: *must* be answerable from the
corpus, unambiguous, non-trivial to retrieve, and decomposable into claims;
*reject* unanswerable, subjective, too broad, too narrow. A second 80-question
set added **40 held-out questions on unseen documents.**

And the bias was named rather than hidden: bootstrapping from the best system
means **the evaluation rewards the architecture that generated the
references.** That system's 1.000 precision is not evidence of perfect
retrieval — it's evidence that it retrieves its own outputs consistently.

## Cross-validating three independent methods

> *"Run all three and look for convergence. When all three agree on a ranking,
> the finding is robust. When they diverge, the divergence is itself a
> finding."*

**Where they converged**, the finding is trustworthy: the system ranking, the
fact that faithfulness is uniformly high, and that completeness is the real
differentiator.

**Where they diverged**, the divergence taught more than agreement would have:

*Evaluator choice changes conclusions.* Same answers, two judges — deltas of
+0.099 on one system, and a **direction flip** on another. Rankings held;
magnitudes didn't. **Any published score must name its evaluator.**

*Refusal is scored oppositely.* On the fine-tuned model, faithfulness
inverted between the two judges. A refusal contains zero claims, so
claim-entailment scores it 0 — while the answer judge rewards a correct
refusal. **Both metrics are right; they measure different things.** You only
ever see that by running more than one.

*The reranker, not BM25, was doing the work.* Component isolation showed
BM25's standalone contribution was near-zero, which **retracted my own earlier
conclusion** crediting hybrid retrieval with a 79% win rate. BM25 earns its
place by widening the pool the reranker sorts — a real but different role
than the one I'd published.

### Framework applied: RAG Evaluation Strategy

Triangulate independent methods; converge before believing; treat divergence
as a finding; name the evaluator on every number; write down your own biases.

---

# Module 5 — Fine-Tuning, Distillation, and Knowing When to Stop

## LoRA and QLoRA mechanics

Full fine-tuning of a 9B model updates every weight and needs ~36 GB of VRAM
for gradients and optimizer state. **LoRA** exploits the observation that the
*update* to a weight matrix is low-rank: freeze `W`, learn two small matrices
`A (r×d)` and `B (d×r)`, and apply

```
W_new = W_frozen + (α / r) · B · A
```

At rank 16 across all seven projections (`q, k, v, o, gate, up, down`) in 42
transformer layers, that's **~40M trainable parameters out of 9B** — about
0.4%. **QLoRA** adds 4-bit NF4 quantization of the frozen base, so the base
occupies ~5 GB instead of ~18 GB while the adapters train in bf16.

```python
lora_rank      = 16     # rank 32 risks overfitting on 1,000 examples
lora_alpha     = 32     # α = 2×rank, the standard scaling convention
lora_dropout   = 0.05
target_modules = ["q_proj","k_proj","v_proj","o_proj",
                  "gate_proj","up_proj","down_proj"]   # all 7, not just q/v
load_in_4bit   = True   # NF4
learning_rate  = 2e-4   # warmup 10%, cosine decay
optim          = "adamw_8bit"
```

Measured VRAM on a 48 GB A6000: base 5 GB + adapters 1 GB + activations and
gradients 15 GB + optimizer 2 GB + overhead 2 GB = **~25 GB used, ~23 GB
free**. That headroom is the entire practical point of QLoRA — it's what
makes a 9B fine-tune fit on one card.

**Serving consequence.** A merged bf16 model is 18.5 GB; the unmerged
adapter is **~900 MB**, about 5% of the merged size, applied at runtime via
vLLM's `--enable-lora`. v1 was merged and quantized to GGUF; v2 stayed
unmerged, which is what let it share a GPU that had 14 GB free.

## Response distillation — and naming it correctly

The pipeline is usually called distillation. It is more precisely
**response distillation**, and the distinction matters:

| | True distillation (Hinton et al., 2015) | **Response distillation** (what ran here) |
|---|---|---|
| Student learns from | Teacher's temperature-scaled **logit distribution** over the full vocabulary | Teacher's **hard text output**, treated as ground truth |
| Loss | KL divergence | Standard cross-entropy on generated tokens |
| Signal | How *confident* the teacher was, including near-misses | Only the teacher's final choice |

True distillation needs access to the teacher's logits, which a hosted API
doesn't expose — so response distillation is what's actually available.
Alpaca, WizardLM and RAFT all do the same thing and all call it
distillation; being precise about which one you ran is the difference
between understanding the technique and repeating a word.

**The pipeline:** sample chunks from the vector store → teacher (Gemini 2.5
Flash) generates 1,200 questions → each runs through the *real* retrieval
stack → teacher writes a grounded answer → store `(question, contexts,
answer)` in Alpaca format. Quality filters drop error strings, answers under
50 characters, and examples with no context, leaving **1,000 examples**.

Grounded in the literature rather than guessed: **LIMA** (Zhou et al., 2023)
found 1,000 curated diverse examples matched the alignment quality of 52,000
FLAN examples — which is why the target was 1,000 good examples rather than
50,000 mediocre ones.

## The v1 failure — and the sentence that explains it

v1 trained on retrieval at top-k=10 with `max_seq_length=4096`. Ten chunks
of ~1,500 tokens do not fit in 4,096.

> **"The previous run trained at top-k=10 with `max_seq_length=4096` — 74% of
> examples were silently truncated. A model trained on truncated inputs
> learns to produce truncated outputs."**

Or in plain terms: answers got cut mid-sentence during training, so the model
never saw a complete long answer and learned to produce incomplete ones.

**The measured damage:** held-out completeness **34.7% for the fine-tune vs
51.2% for the base model.** Fine-tuning actively *hurt* generalization.

Then the corpus moved underneath it. Re-evaluating the same v1 checkpoint
after the extraction fix:

| Corpus | Faithfulness | Completeness | Context errors |
|---|---|---|---|
| Old (noisy tables) | 54.2% | 44.4% | 5/14 overflow |
| Clean | **92.9%** | **61.4%** | 0 |

> *"v1 wasn't broken. It had just been trained against a corpus that no longer
> existed."*

This is the training-side statement of the lock-in problem: shipping a
fine-tune creates an implicit contract between the weights and a specific
version of your corpus, chunking strategy, prompt template, and retrieval
behaviour. **One pipeline change retired the entire training run without
anyone touching the weights.**

## v2 — matched configuration, and an honest result

v2 fixed the mismatch: **top-k=5 at training to match inference**, 1,000
examples on the clean corpus, no GGUF quantization step. Training loss
**1.7127 → 0.4534 (74% reduction, 220 steps, ~19 minutes on the A6000).**

Evaluated on 80 questions — 15 extractive, 25 analytical, **40 held-out on
unseen documents**:

| Model | Extractive F | Extractive C | Analytical F | Analytical C | Held-out F | Held-out C |
|---|---|---|---|---|---|---|
| Base Gemma 2 9B-it | 56.3% | 38.9% | 79.0% | 38.4% | 73.2% | 35.7% |
| **rag-v2 (fine-tuned)** | **86.6%** | 50.2% | 84.8% | **29.2%** | 82.2% | 36.3% |
| **Gemma 4 26B MoE** | 84.5% | **61.4%** | **91.3%** | **44.8%** | **85.8%** | **44.2%** |

Fine-tuning worked *on the thing it was trained for*: **+30.3 points of
extractive faithfulness.** It also cost **−9.2 points of analytical
completeness**, and the mechanism is worth stating precisely rather than
excusing:

> *"The base model's willingness to answer works against it when strict
> grounding matters: it fills in from pretraining knowledge, which the judge
> scores as unfaithful. The fine-tuned model defaults to 'not in context' on
> the same questions and scores higher on faithfulness **because it
> refused**."*

The conservatism is real, and for legal and financial documents it is often
**correct** — a contract assistant that says "the context doesn't confirm
this clause" beats one that synthesizes something plausible. But it is a
trade, not a free win, and it lands hardest on synthesis questions, which is
the dominant query type here.

## The Gemma 4 test — the result that retired the fine-tune

An off-the-shelf **Gemma 4 26B MoE** (Apache 2.0, IQ4_NL GGUF at 13.7 GB,
262k native context) was benchmarked against both. It won completeness
everywhere: +11.2 extractive, +15.6 analytical, +7.9 held-out over the
fine-tune.

The structural reason is not model quality, it's **context**: Gemma 2 is
hard-capped at 8,192 tokens architecturally, so `rag-v2` is permanently
ceiling-bound regardless of how good retrieval gets. Gemma 4 runs top-k=10
at 64k in production.

> **"A 26B MoE with a 32K context window did for free what I'd trained a 9B
> model to do with 4K."**

And because it's a mixture-of-experts — 26B total, ~4B active — it serves
like a 9B model. **The fine-tune's serving-size advantage evaporated too.**

There's also a second-order finding: Gemma 4's CRAG routing is better
calibrated (57% AMBIGUOUS vs the fine-tune's 73%), because *"the fine-tune's
conservatism leaks into the grading task — the same refusal behaviour that
makes it a faithful generator makes it classify partially-covered context as
insufficient."* A behavioural fine-tune changes behaviour everywhere, not
only where you wanted it.

## The verdict — when fine-tuning is and isn't the tool

> **"The fine-tuning was solving a problem that corpus cleanup already
> solved."**

The original goal was reducing refusals. Refusals were caused by garbage
chunks; cleaning the corpus recovered faithfulness to 92.9% with no training
at all. Worse, *"the training on refusal-inducing queries is now a
liability"* — the student learned to refuse in situations where the clean
corpus has the answer.

The generalisable rules, which I'd defend in any design review:

> **"A production RAG corpus that keeps adding filings and contracts every
> quarter would need continuous re-distillation — which defeats the economics
> of fine-tuning. Distillation works best on a *stable, frozen corpus*. A
> living corpus belongs to a generalist model."**

> **"RAG is fundamentally about passing retrieved context to a generalist
> reader. A fine-tuned reader that memorizes the training corpus fights
> against that principle — retrieval handles corpus growth, so the LLM must
> be able to read *whatever* is retrieved."**

> **"More corpus = better retrieval = longer context = more truncation. The
> fine-tuned model degrades as the rest of the system improves around it."**

> **"Keeping a fine-tuned model in production past its expiration date is
> worse than never fine-tuning at all."**

**It wasn't retired — it was demoted.** Production defaults to Gemma 4 for
synthesis; `rag-v2` stays selectable for strict-citation extractive work,
where it still wins faithfulness. Two models, one system, both doing real
work — and a written re-distillation trigger with a threshold, so the
decision to retrain is a measurement rather than a mood.

**The honest cost/benefit:** ~7 hours end to end, of which 19 minutes was
GPU training and ~6 hours was teacher data generation. QLoRA is cheap enough
that *"the decision is mostly about **commitment**, not **cost**"* — the bill
comes later, in the corpus-version contract you just signed.

---

# Module 6 — Production Deployment

## The stack

Six containers and three native GPU processes:

```
Containers:  backend :8080 · React :8502 · Streamlit :8501
             Qdrant :6333 · Redis :6379 · Postgres :5432
Native (GPU): llama-server :8000 · BGE reranker :8001 · Ollama :11434
```

The laptop became a **thin client** — browser to the VM over SSH tunnels,
nothing required locally.

## Container decisions that were argued, not defaulted

- **Multi-stage build**: builder installs into `/opt/venv`, the final
  `python:3.11-slim` copies only the venv. *"Eliminates 1.5 GB of build
  tooling from the runtime image."*
- **Non-root `appuser`** in both application images.
- **`depends_on: condition: service_healthy`** — the backend only starts
  after Qdrant, Redis and Postgres pass healthchecks, which *"eliminates
  race-condition startup failures."*
- **Ollama deliberately *not* containerized.** Docker on Apple Silicon has no
  GPU passthrough, so a containerized Ollama runs CPU-only — **~10× slower
  embeddings.** It runs natively and is bridged in via
  `host.docker.internal`. Containerizing everything is a default, not a law.

## CI/CD

Push to `production` → GitHub Actions builds and pushes four images to GHCR
(**~5 minutes**) → pull and restart on the VM. Two things worth carrying
forward:

- **`GITHUB_TOKEN` cannot create *new* packages in an org** — only write to
  existing ones. A PAT is required for the first publish.
- GitHub-hosted runners are native `linux/amd64`, so no cross-compilation is
  needed for an amd64 GPU host even when developing on an ARM Mac.

## GPU serving — and why llama.cpp beat vLLM here

An A6000 is 48 GB at **$0.50/hour**. Gemma 4 26B at fp16 needs **~52 GB** —
it does not fit. IQ4_NL GGUF quantization brings it to **13.7 GB** with
negligible quality loss on RAG tasks. Separately, vLLM 0.18 had no
`Gemma4ForCausalLM` at all (confirmed against `ModelRegistry`), so the choice
was made for me.

Measured VRAM budget: model 13.7 GB + 8 KV-cache slots ≈ 5.1 GB + reranker
0.6 GB + embedder 1.5 GB = **~21 GB, leaving ~25 GB headroom.**

Concurrency was stated honestly rather than hopefully: `--parallel 8`
supports **~8–10 comfortable concurrent users**, beyond which the answer is
horizontal scaling. *"On A6000 48GB hardware, [fp16 26B] is architecturally
impossible today."*

## Air-gap migration

Moving the whole stack onto the VM: snapshot and upload the vector
collection through Qdrant's snapshot API, rsync source documents, move the
embedder from Metal to CUDA, re-point every service. **Estimated ~75–90
minutes**, and the payoff is *"zero Mac dependency — the VM runs
independently, the Mac can be off."*

The line I'd want on a slide about operational risk:

> *"The fine-tuned model only exists on the VM. If the VM is deleted, the
> model is gone forever."*

Which is why the adapter was pushed to a private model repository. Nineteen
minutes of GPU time is cheap; the *provenance* of a trained artifact is not.

---

# Module 7 — Observability, Augmentation, and Security

## Tracing without coupling

Traces cover query classification, query rewriting, and generation. Two
design decisions worth defending:

**Framework-agnostic decorators over the native connector.** The
off-the-shelf integration required a connected pipeline object; a
split-service architecture calls the generator directly and has no such
object. *"Framework-agnostic `@track` decorators are the correct integration
path."*

**The null-object pattern**, so instrumentation never leaks into logic:

```python
# tracing enabled  → track = the real decorator
# tracing disabled → track = a transparent no-op with an identical interface
# Every call site is identical either way — no `if TRACING_ENABLED:` in service code.
```

Initialization failure is caught and degrades to the no-op: *"bad
credentials shouldn't crash the backend."*

**Trace deep-links in the UI.** Each answer carries a link to its own trace,
captured from inside the tracing context into a **ContextVar** — async-safe
per request, where a module global would race under concurrency.

## Metrics, and what "cheap" means

Prometheus counters and histograms across requests, cache events, provider
calls, guard blocks, and **per-stage latency**, with a `/metrics` endpoint
for scrapers and a JSON endpoint for the in-house dashboard. OpenTelemetry
tracing sits behind the same null-object treatment, defaulting to a
`NoOpTracer`, with an explicit `shutdown_tracing()` because *"the
BatchSpanProcessor buffers up to 512 spans by default"* — telemetry you
never flush is telemetry you never had.

The design claim behind putting counters in hot paths:

> *"**Zero-cost when unscraped** — `Counter.inc()` and `Histogram.observe()`
> are sub-microsecond operations."*

**The trace store** records ten per-stage timers per query — input guard,
rewrite, cache lookup, classification, retrieval, CRAG grading, decomposition,
re-retrieval, generation, output guard — plus total, CRAG decision, cache hit,
and the trace URL. That schema is what makes "which stage got slower?"
answerable from SQL instead of from a hunch.

It also replaced SQLite, for a reason worth naming: SQLite writes were
serialized behind a `threading.Lock()`, which *"works for a single user but
serializes all writes under multi-user load and risks database file
corruption if the backend crashes mid-write."* Postgres with a
`ThreadedConnectionPool` (2–10), with synchronous driver calls pushed through
an executor so they don't block the event loop.

## The semantic cache

Redis with an HNSW index (`M=40`, `ef_construction=200`, cosine), a
**0.06 distance threshold — i.e. 94% similarity — deliberately conservative**
because *"prefer a miss over a wrong cache hit"*, and a 24-hour TTL.

Measured: **247 ms on a hit vs 7.5 s on a miss** — roughly 30×. A hit
bypasses every downstream augmentation, which is exactly why the evaluation
harness disables it.

The operational gotcha, which is the kind of thing you only learn by getting
it wrong:

> *"Deleting hash keys alone is **not enough** — the HNSW index retains vector
> data internally."*

The escape hatch is versioning the index name so a stale index is orphaned
rather than surgically repaired.

## Security guards

Three regex layers, all sub-millisecond, all always-on, none of them calling
an LLM:

| Guard | Position | Rules |
|---|---|---|
| Input guard | Pre-retrieval — before rewriting and before the cache | **13** named patterns: instruction override, system-prompt extraction, role hijack, delimiter and template injection, context dump, encoding bypass, jailbreak variants |
| Document guard | Post-retrieval | **13 weighted** patterns, threshold 3 |
| Output validator | Post-generation, before anything is cached | **7** PII patterns |

The document guard is the interesting one, and it exists because of a
threat most pipelines ignore: **a user can't inject a prompt into your
system, but a document in your corpus can.** It uses **weighted** scoring
rather than a binary gate — weight 3 for direct instruction injection,
2 for behavioural steering, 1 for misinformation markers — so one severe hit
drops a document while two weak signals don't. *That separates "suspicious
but useful" from "actively adversarial."*

Placement is deliberate: the input guard runs **before** retrieval, so an
injected prompt never reaches the vector search; the output validator runs
**before** the cache write, so PII is never persisted.

**Measured: zero false positives on the golden dataset** — no legitimate
legal query trips an injection pattern. And **40 of 94 backend tests target
security**, because *"the API returns 400 but you can't tell which pattern
triggered"* from an integration test, and *"a wrong regex here leaks PII
silently."*

## Corrective RAG — and the optimization I'd lead with

Textbook CRAG grades each retrieved chunk with an LLM call. That measured
**~65 seconds on comparison queries — 55% of total latency** — because the
GPU was fully occupied by the generator, so grading fell back to CPU at ~4
seconds per document.

The fix was to notice that a relevance signal **already existed**: the
cross-encoder reranker had scored every one of those documents three stages
earlier. Replacing the LLM grader with a threshold over that score turned
Phase 1 into a loop over floats.

**~65s → ~2s.** Total query latency went from ~70s to ~15s.

And it was **validated rather than assumed** — 55 document-verdict pairs
against a strong-model oracle, sweeping the threshold:

| Threshold | Precision | Recall | F1 |
|---|---|---|---|
| 0.1 | 0.517 | 0.938 | 0.667 |
| **0.2** | **0.667** | **0.875** | **0.757** |
| 0.3 | 0.692 | 0.562 | 0.621 |
| 0.5 | 0.750 | 0.562 | 0.643 |

Mean reranker score was **0.537 for relevant vs 0.115 for irrelevant — a
4.7× separation**, which is what makes a threshold viable at all. 0.2 was
chosen deliberately on an **asymmetry argument**: *a missed relevant document
causes a pipeline failure; a false positive just adds a mildly irrelevant
document to the context window.* So recall is weighted over precision, on
purpose, with the reasoning written down.

**The first validation attempt failed and that mattered.** The initial oracle
was a small local model that called **87% of all documents relevant —
including for "the melting point of titanium"** against a legal corpus, where
the reranker correctly scored everything near 0.001. The experiment was
inconclusive because *the instrument was broken*, not because the hypothesis
was wrong. Re-running with a capable oracle produced the table above. Same
discipline as auditing the chunking judge, one layer down.

## The entity-blindness incident

"What are Apple's main risk factors?" returned *"I don't have enough
information"* — while the Apple 10-K sat in the index with **386 chunks, 44
of them mentioning risk.**

Root cause: **SEC filings say "the Company", not "Apple", throughout the
body.** So BM25 had no lexical anchor, dense retrieval matched risk-factor
*sections* from every other filing, grouped search kept the wrong two chunks
per document, and the cross-encoder never saw a candidate worth promoting.
A compound failure across four stages, each individually reasonable.

The fix was correspondingly layered — wider grouped search, source-file
prefixing at rerank time so the entity is visible to the cross-encoder,
entity-aware candidate selection, and post-rerank promotion. Apple's ranking
went 7–8 → 5,9 → 1–2 → the whole top 10. The lesson:

> *"No single fix is sufficient — it requires entity awareness at both the
> candidate selection and result ordering stages."*

## What deployment costs, measured

| Stage | Laptop (CPU) | GPU host |
|---|---|---|
| Classification | 28 s | 0.84 s |
| Retrieval + rerank | 8 s | ~2.6 s |
| Generation | 120 s | 4.8 s |
| **Total (cache miss)** | **~150 s** | **7.5 s** |
| **Total (cache hit)** | ~2 s | **247 ms** |

A 20× end-to-end improvement from moving the generator and reranker to the
GPU, while embeddings stayed on the laptop's Metal backend because they were
already fast enough and moving them would only add a network hop. **Move what
is slow; leave what isn't.**

---

# Where each lesson lives in Quartzose

Quartzose is the second system — built by someone who has already been burned
by all of the above.

| Module | Lesson | What Quartzose does with it |
|---|---|---|
| 1 | Every token limit fails silently | Adaptive top-k trims to the model's budget explicitly; the ingest path refuses to guess |
| 1 | Extraction failures are silent and unrecoverable downstream | A deliberate [extraction ladder](document-understanding.md); every extracted fact carries a **verbatim quote verified against the source**, NULL when it can't be quoted |
| 1 | Scope with a gate, not a vibe | Every capability ships behind a flag with a **pre-registered eval gate** |
| 2 | Chunking destroys information irreversibly | Table-atomic chunking — a table is never split; summary-embed / full-retrieve so embeddings describe what retrieval delivers |
| 2 | A judge is an instrument; calibrate it | **Judge independence is a rule in the harness**, not a habit — never grade with the generator's own family |
| 2 | Dimension mismatches fail silently | The embedder is the one slot flagged as *never swap casually* — full re-index, baseline reset |
| 3 | Recall is the bi-encoder's job, precision the cross-encoder's | Hybrid + RRF into a **five-way pluggable reranker seam** (local ONNX / GPU service / hosted / off) — the deployment posture is a variable |
| 3 | Reranking is where quality lives, and where cost lives | The reranker is the documented #1 operational knob; agentic mode multiplies its load 3–5×, which is why the mode dial exists |
| 3 | A framework score is a hypothesis | Nothing ships on a framework score; it ships on a gate |
| 4 | Seven runs produced clean, wrong numbers | The harness prints the **failure rate before any score** and refuses to print quality when completion is low |
| 4 | An aggregate says *something* is wrong, not *what* | A **retrieval × answer-quality cross-tab** on every run, attributing failure to a stage |
| 4 | Bootstrapped ground truth is circular | Answer-bearing documents hidden among **realistic distractors**, so retrieval has to actually work |
| 5 | A fine-tune signs a contract with one version of your corpus | Every model slot is an **env var**; the platform commits to seams, not weights |
| 5 | A living corpus belongs to a generalist reader | Corpus knowledge lives in the index and the facts table — never in the weights |
| 6 | Containerize what benefits; not everything does | Model backends live **outside** the compose network on purpose, so hardware reality can differ per deployment |
| 6 | A trained artifact that exists in one place doesn't exist | Evidence and artifacts are **append-only and backed up**; the dev agent is blocked from editing measured runs |
| 7 | Instrumentation must not leak into logic | Tracing and metrics behind **null-object seams** — call sites never branch on whether observability is on |
| 7 | The best optimization is the call you don't make | Corrective grading uses the **reranker score already computed**, not a fresh LLM call |
| 7 | Documents are untrusted input | A **passage guard** between retrieval and generation, with weighted scoring rather than a binary gate |

The through-line across all seven modules is the same: **the measurement is
part of the system, and it fails silently too.** Almost everything I know
that's worth knowing came from a run that looked fine and wasn't — a corpus
that got better by shrinking, a judge with a documented tie-breaking bias, a
fine-tune trained against a corpus that no longer existed, an oracle that
called titanium's melting point relevant to a contract, and seven consecutive
evaluation runs that produced clean, confident, wrong numbers without a
single crash.
