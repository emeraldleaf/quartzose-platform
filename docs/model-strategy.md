# Model Strategy — open weights vs hosted APIs, slot by slot

The platform has **five model slots**, each behind a configuration seam.
"Which model is best" has a different answer per slot — so the strategy is
organized by role, not by vendor, and switching any slot is an environment
change, not a rewrite.

| Slot | What it does | Hosted API picks | Open-weight picks (single 48 GB GPU) |
|---|---|---|---|
| **Generator** | Writes the answers; drives the agent loop | Gemini 2.5 Flash, Claude Haiku 4.5 | Qwen3-32B (vLLM) |
| **Facts extractor** | One-time structured extraction at ingest | Gemini 2.5 Pro, Claude Sonnet 4.5 | Qwen3-32B |
| **Judge** | Grades eval answers | Any family ≠ generator | phi4 (runs on a laptop) |
| **Embedder** | Dense vectors, ingest & query | Voyage voyage-3.5 | Arctic-Embed, Qwen3-Embedding |
| **Reranker** | Cross-encoder precision pass | Voyage rerank-2.5 | BGE-reranker-v2-m3, Qwen3-Reranker |

## Per-slot reasoning

**Generator.** The agentic mode lives or dies on tool-call discipline —
picking the right tool, stopping when it has evidence — which is where the
frontier hosted models earn their keep per dollar. On open weights, a
~30B-class model under vLLM with native tool calling is the sweet spot for
a single-GPU deployment; small "laptop" models are for smoke tests, never
for anything you measure.

**Facts extractor — the slot to splurge on.** Extraction runs once per
document, and the entire structured layer inherits its quality. The
platform verifies every extracted field against a verbatim source quote; a
model that paraphrases fails verification and the field lands NULL. Quote
fidelity is precisely what separates frontier models from mid-tier ones,
and the total cost is measured in cents per corpus. Cheap insurance.

**Judge.** The binding constraint is **independence, not capability**:
never grade with the generator's model family. Same-family judging is a
mirror — relative comparisons survive it, absolute scores don't. This is
the slot where "best model" matters least and "different model" matters
most.

**Embedder — the slot to leave alone.** Changing embedders means
re-embedding the entire corpus *and* resetting every evaluation baseline.
Retrieval problems are usually ranking problems; fix those first. If a
rebuild happens anyway, treat the swap as a deliberate A/B with the eval
harness, never a drive-by.

**Reranker — the #1 operational knob.** Cross-encoders are compute-hungry,
and agentic mode multiplies the load: an agent that retrieves 3–5× per
question reranks 3–5× per question. The seam supports a local ONNX model
(laptop), a GPU-hosted service (production), a hosted API (zero
infrastructure), or `none` — and moving between them is one variable.

## The deployment postures

**Fully local / air-gapped.** Open weights in every slot; documents,
vectors, and traces never leave your infrastructure. The floor for
regulated corpora.

**Fully hosted.** Frontier API in every slot; zero GPU operations; best
per-question quality. The right posture for low volume or fast pilots.

**Mixed (the recommended default).** Route by the slot's economics:

- **High-iteration slots → open weights.** The dominant token cost of an AI
  platform under active development is *evaluation iteration* — the golden
  set × modes × every tuning run. A local generator makes iteration free.
- **One-shot, quality-critical slots → frontier API.** Facts extraction
  happens once per document; buy the best.
- **Published-number runs → hosted generator + independent judge.**
- **Embedder → whatever you chose, keep it.**

## What a swap costs

| Change | Cost |
|---|---|
| Generator / extractor / judge | Hot swap — env change, restart |
| Reranker | Hot swap — but eval results are only comparable within one reranker |
| Embedder | Full re-embed + collection rebuild + eval baseline reset |
