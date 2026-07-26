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

The through-line across all four modules is the same: **the measurement is
part of the system, and it fails silently too.** Almost everything I know
that's worth knowing came from a run that looked fine and wasn't.
