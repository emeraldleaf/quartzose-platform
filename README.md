# Quartzose

**A programmatic AI platform for enterprise documents** — retrieval-augmented
generation over contracts, filings, and policies, built the way you'd want to
deploy it inside an organization: API-first, model-agnostic, security-guarded,
and honest about what it knows.

![Quartzose architecture](assets/hero.jpg)

## What it is

Quartzose answers questions over a private document corpus with grounded,
cited answers — and treats the hard questions of applied AI as *engineering
decisions*, not vibes:

- **Who should author the control flow — you or the model?** A three-position
  dial (`classic` / `agentic` / `auto`). Not "agent or not": the fixed
  pipeline already rewrites, classifies, grades its own evidence and
  re-retrieves on a gap. What varies is whether the *sequence* is written by
  an engineer at design time or chosen by the model at run time — and the
  platform routes that decision per question rather than betting the farm on
  one answer.
- **Which models?** Every model slot — generator, embedder, reranker,
  extractor, judge — sits behind a config seam. Run fully local on open
  weights, fully hosted on frontier APIs, or mix per slot. Nothing is
  hard-wired to a vendor.
- **Can you trust the answer?** Input/output guardrails, verbatim-quote
  verification on extracted facts, citations on every answer, and an
  evaluation harness that attributes failures to the pipeline stage that
  caused them.

## Platform at a glance

```mermaid
flowchart TD
    User([Users & internal apps]) -->|REST API / UI| BE["API service<br/>ten-stage query pipeline<br/>mode dial: classic | agentic | auto"]

    BE --> QD[("Vector store<br/>hybrid index:<br/>dense + BM25 sparse")]
    BE --> RD[("Cache & memory<br/>semantic cache,<br/>conversation state")]
    BE --> PG[("System of record<br/>traces, feedback, audit,<br/>structured document facts")]

    BE -->|generation + embeddings| LLM["Any OpenAI-compatible LLM<br/>local open weights ⇄ hosted API"]
    BE -.->|optional| RR["Reranker<br/>local ONNX / GPU service / hosted API"]

    classDef store fill:#eef,stroke:#88a
    classDef model fill:#efe,stroke:#8a8
    class QD,RD,PG store
    class LLM,RR model
```

The whole stack is containerized and self-contained: the default profile runs
on a laptop with zero cloud keys, and the same compose files scale up to a
GPU-backed deployment by changing environment variables.

## Why this design

**Hybrid retrieval, because enterprise language is both.** Dense embeddings
catch meaning; BM25 catches the exact tokens that matter in legal and
financial text — ticker symbols, statute numbers, clause names. Reciprocal
Rank Fusion merges the two without score-normalization gymnastics, and a
pluggable cross-encoder reranker adds precision on top.

**Corrective RAG, because retrieval lies confidently.** Retrieved passages
are graded — do they actually *answer* the question? — before generation.
Coverage gaps trigger targeted re-retrieval instead of a thin answer.

**An agent where it earns its keep, not everywhere.** Agentic retrieval (a
bounded tool loop over allowlisted, read-only tools) is powerful on
comparison and synthesis questions and *counterproductive* on simple lookups
— so an intent router decides per question. The agent is ~200 lines of
explicit, auditable code. No framework.

**Structure where similarity fails.** Some questions are `GROUP BY`s, not
searches — "what's the governing law of *each* contract, and do they agree?"
No ranked retriever answers that at any `top_k`. Quartzose extracts a
structured facts layer at ingest (parties, dates, governing law, liability
caps, survival clauses), each field backed by a **verbatim quote verified
against the source** — so corpus-wide questions become a single structured
read, and every cell in the answer carries its evidence.

## Documentation

| Doc | What's in it |
|---|---|
| [Architecture](docs/architecture.md) | The query pipeline, stage by stage |
| [Project structure](docs/project-structure.md) | The reference repo layout — one folder per concern |
| [Document understanding](docs/document-understanding.md) | Ingestion today + the table/vision-model strategy (Docling, olmOCR, agentic OCR) |
| [Model strategy](docs/model-strategy.md) | Open-weight vs API, slot by slot |
| [AI engineering method](docs/ai-engineering-method.md) | The techniques, the working rules, and the AI-assisted build discipline |
| [Frameworks](docs/frameworks.md) | Original models for deciding what to build, what to keep, and what to remove |
| [Curriculum to practice](docs/curriculum-to-practice.md) | The RAG engineering stack concept by concept — mechanism, decision, measurement |
| [Design provenance](docs/design-provenance.md) | The experiments behind each decision — including the ones that failed |
| [Evaluation](docs/evaluation.md) | How the platform measures itself without fooling you |
| [Security & governance](docs/security.md) | Guardrails, the agent contract, audit |
| [Roadmap](docs/roadmap.md) | What's in flight and how each item gates itself |

Diagrams (PNG + editable Excalidraw source in [assets/](assets/)):
[target architecture](assets/production-architecture.png) ·
[extraction ladder](assets/ingestion-pipeline.png) ·
[engineering method](assets/engineering-method.png) ·
[access-control layers](assets/three-layers-of-access.png)

## Status

Quartzose is an active build. The core platform — hybrid retrieval, the mode
dial, guardrails, evaluation harness, containerized deployment — is running
today, and the **structured facts layer passed its gate and now ships on by
default**: two of five pre-registered comparison cases win with no overlap
across repeated runs, at meaningfully lower latency (56.9s → 47.8s
mean across 91 traces — an initial −46% claim from five medians was
corrected once the per-stage breakdown was pulled).

The remaining [roadmap](docs/roadmap.md) items — table-aware ingestion via
vision-language extraction, the reasoning guardrail, a GPU serving profile —
are designed and sequenced, each behind its own measurable gate:
**a capability ships when it wins its eval, not when its code compiles.**

That rule has teeth in both directions. The facts layer shipped because it
won; a knowledge graph was cancelled when a sixty-line aggregate cleared the
same bar first; and a single-run result from that gate was publicly
retracted once repeat runs showed the judge's variance was the size of the
effect being claimed.
