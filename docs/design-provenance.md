# Design Provenance — How These Decisions Were Earned

Every architectural choice in this platform came out of an experiment that
was actually run, on a real corpus, with results written down before the
conclusion was drawn. This document is the audit trail: four areas of work,
what was built, what the measurements said, and — the part that matters —
**where the measurements contradicted what I expected and I changed the
design.**

The system that produced this evidence was a 202-document, 24,510-chunk
corpus of SEC filings (10-K/10-Q from 40+ companies), commercial contracts
(CUAD), and open-source license texts, running fully local — no data egress.

---

## 1. Foundations — scoping, ingestion, and the first working pipeline

### The scoping discipline

Before a line of retrieval code, the project ran a four-stage gate:
**IDENTIFY → QUALIFY → DEFINE → SCOPE**, with an explicit capability ladder
(L1 FAQ → L2 document QA → L3 task copilot → L4 agentic) and a written
answer to *"is RAG even the right approach?"* against seven criteria —
context-window overflow, semantic value, source attribution, privacy,
multi-format, document length, structured data.

The output was a scope with a hard constraint that drove every later
decision: **stay fully local, no egress, ever.** That single line is why
the reranker had to be open-weight, why the embedder moved off a hosted
API, and why "which models" is a per-slot decision in this platform rather
than a vendor pick.

### The table extraction lesson

The most expensive ingestion lesson was silent, not loud. Docling's
markdown export expands `colspan`/`rowspan` cells by repeating values, so
re-parsing that markdown yielded **6,112 of 6,115 SEC filing tables with
zero usable content** — pipe-garbage rows, no headers. The pipeline
reported success the whole time.

The fix was to stop round-tripping through markdown and read the structured
table objects directly:

```python
# src/refined_rag/services/extractor.py
pipeline_options = PdfPipelineOptions()
pipeline_options.do_ocr = True
pipeline_options.do_table_structure = True   # ← the line that mattered

self.converter = DocumentConverter(
    format_options={
        InputFormat.PDF: PdfFormatOption(pipeline_options=pipeline_options)
    }
)
```

…then iterating `doc.tables` (rows and cells as real strings) instead of
`export_to_markdown()` → `parse_markdown_tables()`.

**Result:** Apple 10-Q went from 0/29 tables with real headers to 28/29.
JPMorgan 10-K from 0/307 to 290/307.

**The counter-intuitive part:** fixing extraction made the corpus *smaller* —
53,409 chunks → 24,510, a 54% reduction — because 30–40% of the old chunks
were markup noise rather than document content. **Corpus cleanliness beat
corpus size.** And it retroactively explained a failure I had already
misdiagnosed: a fine-tuned model's "refusal behavior" was blamed on the
model for weeks. Re-evaluated on the clean corpus, its faithfulness jumped
**54.2% → 92.9%** and all five context-overflow failures vanished. The model
had been correct all along — an instruction-tuned model refusing to answer
from garbage context is doing its job.

> **What carried into Quartzose:** extraction is a pluggable seam with a
> deliberate ladder (see [document-understanding.md](document-understanding.md)),
> because I have measured what happens when the extractor silently degrades.
> The platform's rule that *a field which cannot be quoted is stored NULL,
> never guessed* is the same instinct applied one layer up.

---

## 2. Chunking — the first head-to-head, and the first judge audit

### What was tested

Five strategies were assessed against corpus fit and rejected before
implementation (naive small/large, sentence-based, AST/code-aware,
content-type hybrid). **Two went head-to-head on real data:**

| | Naive Medium (baseline) | Recursive |
|---|---|---|
| Config | 400 words / 50 overlap | 2000 chars / 200 overlap |
| Chunks produced | 2,109 | 1,220 (−42%) |

```python
# The winner — hierarchical separators, so breaks prefer real boundaries
RecursiveCharacterTextSplitter(
    chunk_size=2000,            # ~1,500 tokens
    chunk_overlap=200,          # 10%
    separators=["\n\n", "\n", ". ", " ", ""],   # paragraph → line → sentence → word
    length_function=len,
)
```

The corpus argument for recursive: SEC filings use `ITEM` headers,
contracts use `ARTICLE`/`SECTION` numbering (1.1, 1.1.1), licenses use
numbered articles. Hierarchical separators preserve those structures
because they *prefer* paragraph breaks before falling back to sentences.

### The evaluation

A **two-stage LLM-as-Judge** (Gemini 2.5 Flash): stage 1 scored each
retrieved chunk on three metrics — `cut_mid_answer`, `signal_pct`,
`usefulness`; stage 2 did holistic ranking with a thinking budget. Scoring
was 2 points for first place, 1 for second, across 14 questions.

| Metric | Naive Medium | Recursive |
|---|---|---|
| Questions won | 4 / 14 | **10 / 14** |
| Points | 18 | **24** |
| Chunks cut mid-answer | 39 (2.8/question) | **19 (1.4/question)** — 51% fewer |
| Avg signal % | ~35% | **~42.5%** |

The clearest single case: a GPL copyleft question where naive chunking cut
**every one** of its 10 retrieved chunks mid-answer; recursive cut 1.

### The part I'm proudest of: auditing my own judge

I hand-reviewed 5 of the 14 judge decisions against the actual retrieved
chunks. **Agreement was 3/5 full, 1/5 partial, 1/5 disagreement** — and the
disagreements were systematic, not random:

1. **Tie-breaking bias.** When both strategies retrieved nothing relevant,
   the judge picked naive_medium rather than declaring a tie — possibly
   prompt-ordering bias. *This inflated the baseline's win count by 2–3
   questions.*
2. **Signal miscalibration.** A 2000-char chunk containing an entire GPL
   copyleft section scored 39% signal despite being almost entirely on-topic.

Which reframed the headline result honestly:

> *"The 4 questions naive_medium 'won' were all cases where neither
> strategy had relevant content — making those wins essentially meaningless
> ties. On questions where the corpus contained relevant information,
> recursive won 10 out of 10."*

The operating rule that came out of it: **trust this judge for comparative
ranking; manually verify any signal score below 20%.** A judge is an
instrument, and instruments get calibrated before you quote them.

> **What carried into Quartzose:** the judge-independence rule (never grade
> with the generator's own model family), and the harness's refusal to print
> an absolute score when it cannot stand behind it.

---

## 3. Retrieval — four techniques, and one that lost

Four techniques were evaluated head-to-head against the dense-only
baseline: **BM25 sparse + RRF fusion**, **cross-encoder reranking**,
**metadata narrowing**, and the combination.

### Hybrid + rerank vs dense-only: 11–3–0

79% win rate across 14 questions, zero ties. The failure modes it fixed
were concrete: on "Apple risk factors" the dense-only baseline *returned
Tesla documents*; on "Material Adverse Effect" it returned **zero** relevant
contexts; on confidentiality it got 3/10 relevant contexts where hybrid got
10/10.

An engineering bug worth the whole exercise: Haystack's built-in hybrid
retriever **doesn't set explicit prefetch limits**, so Qdrant quietly
defaulted to ~10–20 candidates per vector type — starving fusion before it
started. The fix was to drop to Qdrant's native API:

```python
# src/refined_rag/services/retrievers/hybrid.py
prefetch_config = [
    # Dense vector search — semantically similar documents.
    models.Prefetch(
        query=query_embedding,
        using=self.dense_vector_name,
        limit=self.dense_prefetch_limit,     # 100, explicit
        filter=category_filter,
    ),
    # Sparse vector search — keyword-exact matches (BM25).
    models.Prefetch(
        query=sparse_vector,
        using=self.sparse_vector_name,
        limit=self.sparse_prefetch_limit,    # 100, explicit
        filter=category_filter,
    ),
]

fusion_query = models.FusionQuery(fusion=models.Fusion.RRF)
```

RRF merges the two ranked lists by *rank position* (`1/(k+rank)`), which
sidesteps the real problem: cosine similarity and BM25 scores live on
incomparable scales, and normalizing them is error-prone.

### Narrowing: scored 5.5/6 on paper, 3–3–8 in practice — rejected

Category metadata pre-filtering passed the selection framework almost
perfectly: heterogeneous corpus ✓, clear domain boundaries ✓, quality
metadata ✓. Then it was tested: **3 wins, 3 losses, 8 ties.** It helped some
contract queries and hurt policy queries by over-constraining a small
segment. Net effect: zero.

> *"A good reranker makes pre-filtering redundant at our corpus size.
> Narrowing would likely help more at scale (100K+ chunks) where the
> reranker can't see all candidates."*

Adding a category classifier would have meant more complexity and a new
failure mode for **zero measured improvement**. It was dropped. A framework
score is a hypothesis, not a result.

---

## 4. Evaluation — triangulation, and being wrong in public

### Three independent methods, deliberately not RAGAS

| Method | Mechanism | Blind spot it covers |
|---|---|---|
| **Semantic metrics** | Deterministic, cross-encoder, hard 0.75 threshold, no LLM calls | Fast, reproducible, zero evaluator variance |
| **DeepEval** | LLM-as-judge (OpenAI): contextual precision/recall, faithfulness, answer relevancy | Third-party implementation, different model family |
| **Custom decomposed judge** | Claim extraction → verification → criteria checking; mechanical scoring from binary decisions | Domain-appropriate, auditable claim-by-claim |

RAGAS was rejected for a specific reason: it generates generic
per-document questions ("What does paragraph 3.2 say?") and **cannot
generate cross-document synthesis questions** — which is precisely the
question class this corpus needed.

The design philosophy:

> *"Run all three and look for convergence. When all three agree on a
> ranking, the finding is robust. When they diverge, the divergence is
> itself a finding."*

**Golden dataset:** 14 questions, bootstrapped (best system generates
candidate answers) then **manually verified claim-by-claim** and curated
across all 10 retrieved contexts per question — proportional to corpus
composition, with explicit MUST-HAVE/REJECT selection rules. A second
80-question set included **40 held-out questions on unseen documents**.

### What the disagreements taught

**Evaluator choice changes conclusions.** Same answers, two judges:

| System | DeepEval (OpenAI) | Custom judge (Gemini) | Δ |
|---|---|---|---|
| full_hybrid | 0.894 | 0.929 | +0.035 |
| hybrid_only | 0.805 | 0.904 | **+0.099** |
| hyperstack_gemma | 0.912 | 0.898 | **−0.014 (direction flips)** |

> *"Rankings are directionally consistent; magnitudes are not. Any
> published score must specify which evaluator was used."*

**The most interesting disagreement — refusal is scored oppositely.** On a
fine-tuned model, DeepEval's faithfulness inverted against the custom
judge. The cause: refusals on bad-retrieval questions contain zero claims,
so claim-entailment scores them 0. *The answer-judge rewards a correct
refusal; DeepEval penalises it.* **Both metrics are correct — they measure
different things.** You only see that if you run more than one.

### Component isolation — and retracting my own Week 3 conclusion

Isolating each component with everything else held constant:

| Metric | Dense-only | +BM25 hybrid | +Reranker |
|---|---|---|---|
| Answer completeness | 0.602 | 0.585 | **0.869** |
| Claim recall | 0.397 | 0.528 | **0.941** |
| NDCG@10 | 0.405 | 0.427 | **0.628** |

> *"Adding BM25 alone produces marginal or no improvement. The Week 3
> result (11–3–0) was primarily driven by the reranker, not by hybrid
> retrieval."*

I had shipped a conclusion crediting hybrid retrieval. Better instrumentation
showed the reranker was doing the work and BM25's standalone contribution
was near-zero on this corpus — it earns its place by widening the candidate
pool the reranker then sorts. The same experiment against a hosted-API
baseline moved the local stack from **14–0 (losing everything)** to
**11–1–2** on the strength of adding one open-weight cross-encoder.

### Four negative results worth more than the positive ones

| Hypothesis | Measured outcome |
|---|---|
| A bigger reranker is better (9B vs 568M) | Context precision **0.693 → 0.214** |
| A bigger LLM is better (Gemma 2 9B on a 48GB GPU) | Completeness **0.452**, refused 5/14 outright — despite 95.7% retrieval recall |
| Metadata score-boosting after reranking helps | Context precision **0.693 → 0.386** |
| Better prompting closes a capability gap | Strong model +0.033; weak models **−0.082 and −0.213** |

Conclusions I'd defend in a design review: *the reranker is the right place
for post-retrieval quality control — layering more scoring on top adds noise
rather than signal*; *prompt engineering cannot substitute for model
capability, it amplifies whatever capability exists*; and *consumer hardware
with well-chosen models beats a 48GB GPU with inappropriate ones.*

### Seven eval runs, seven bugs in the evaluation itself

> *"Seven evaluation runs were required to produce valid results — each
> uncovering a different compounding bug in the eval pipeline."*

The two that shaped how I build harnesses now:

- **A `GOOGLE_API_KEY` silently overrode `OPENAI_BASE_URL`** — a hosted model
  answered every query while the results table was labelled with the local
  model. Every number in that run was wrong and nothing looked broken.
- **DeepEval's client picked up `OPENAI_BASE_URL` from the environment** and
  sent *judge* requests to the local server instead of OpenAI — the judge
  silently became the model under test.

Also: a fine-tune trained at top-k=10 with `max_seq_length=4096` had **74% of
its examples silently truncated.** A model trained on truncated inputs learns
to produce truncated outputs.

**The pattern across all of them: nothing crashed.** Every one produced a
clean-looking table of numbers that were quietly meaningless. That is the
single most important thing I learned in this work, and it is why the
harness in this platform reports failure rates before scores and refuses to
print a quality number it can't stand behind.

### Meta-evaluation: naming my own biases

Three structural biases were written into the evaluation report rather than
left for a reader to find:

1. **Circular golden dataset.** References were bootstrapped from the best
   system, so *"the evaluation rewards the architecture that generated the
   references."* That system's 1.000 precision is *"not evidence of perfect
   retrieval; it's evidence that the system retrieves its own outputs
   consistently."*
2. **Length bias** — longer answers mechanically score higher on completeness.
3. **Single-judge pairwise design** in the retrieval work, which the
   three-method triangulation exists to correct.

---

## What Quartzose does differently

Quartzose is the second system. Everything above is why it is shaped the way
it is — and where it goes further:

| Lesson from the coursework | What Quartzose changes |
|---|---|
| The reranker does the work; it's also the bottleneck (CPU-bound, and agentic retrieval multiplies the load 3–5×) | Reranking is a **five-way seam** — local ONNX, GPU service, hosted API, or off — so the deployment posture is a variable, not a rewrite |
| Judge choice changes conclusions | Judge independence is a **rule in the harness**, not a habit |
| Seven runs produced silently wrong numbers | The report prints the **failure rate before any score**, and refuses to print quality at all when completion is low |
| An aggregate score says *something* is wrong, not *what* | Every report carries a **retrieval × answer-quality cross-tab** that attributes failure to a stage |
| A framework score is a hypothesis (narrowing: 5.5/6 on paper, neutral in practice) | Every capability ships behind a **flag with a pre-registered gate** — win the eval or the flag stays off |
| Some questions aren't similarity questions at all | Structured facts + a corpus aggregate tool, so `GROUP BY`-shaped questions are answered by **code**, not by hoping a ranked retriever cooperates |
| Extraction failures are silent and unrecoverable downstream | Every extracted fact carries a **verbatim quote verified against the source** |

That last one is the clearest example of the lesson compounding. The
extractor proposes a value *and* the sentence it came from; the ingest path
then checks that the sentence actually exists in the document:

```python
# app/backend/services/document_facts.py
if quote_in_text(quote, doc_text):
    facts[name] = value
    evidence[name] = {"quote": quote}
else:
    rejected[name] = quote      # hallucinated extraction — field stays NULL

if rejected:
    evidence["_rejected"] = rejected   # kept for audit, not discarded
```

A paraphrase fails the check and the field is stored NULL rather than
guessed — and the rejected quote is retained so a human can audit *why* a
field is empty. It is the Docling lesson generalised: **a pipeline that
fails silently is worse than one that fails loudly**, so the failure is made
into a record.

And the cross-tab is now generated on every run, with the reason it exists
written into the code:

```python
# src/quartzose/services/evaluator.py
"""Cross-tab retrieval_hit x judge_score to ATTRIBUTE failure to a stage.
...when this cross-tab was finally run it showed the dominant failure was
generation, not retrieval."""

ret_ok_good   = [r for r in judged if r.retrieval_hit and r.judge_score >= GOOD]
ret_ok_bad    = [r for r in judged if r.retrieval_hit and r.judge_score <  GOOD]  # → generation
ret_miss_good = [r for r in judged if not r.retrieval_hit and r.judge_score >= GOOD]  # ⚠ parametric memory
ret_miss_bad  = [r for r in judged if not r.retrieval_hit and r.judge_score <  GOOD]  # → retrieval
```

---

## The through-line

The most useful skill this work produced isn't any single technique — it's
the habit of **not trusting a number until the thing that produced it has
been audited.** Every significant finding here came from a measurement that
contradicted an expectation:

- The corpus got *better* by getting 54% smaller.
- The judge that picked the winner had a documented tie-breaking bias.
- The pre-filtering technique that scored 5.5/6 on its selection framework
  delivered nothing.
- The component I credited with a 79% win rate turned out not to be the one
  doing the work.
- Bigger models lost, twice.
- Seven consecutive evaluation runs produced confident, clean, wrong numbers
  without a single crash.

A platform built by someone who has been burned by all six of those looks
different from one built by someone who hasn't. That is what the flags,
gates, cross-tabs, verbatim quotes, and append-only evidence rules in this
repository are for.
