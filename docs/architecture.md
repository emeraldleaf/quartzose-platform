# Architecture

![Quartzose target platform architecture](../assets/production-architecture.png)

Two halves, one shared engine: an offline **ingestion** path that builds the
index, and an online **serve** path that answers questions against it. Both
use the same retrieval library and the same collection schema, so what
ingestion writes is always what retrieval expects.

## The query pipeline

Every question runs a ten-stage pipeline. Each stage is independently
configurable and degrades gracefully — an optional stage that fails falls
back instead of failing the request.

```mermaid
flowchart LR
    Q([query]) --> G1[1. Input guard<br/>injection screen]
    G1 --> M[2. Memory<br/>rewrite follow-ups]
    M --> C[3. Semantic cache<br/>hit → milliseconds]
    C -->|miss| R[4. Intent router]
    R --> RET[5. Hybrid retrieval<br/>dense + BM25 + RRF]
    RET --> RRK[5b. Rerank<br/>cross-encoder]
    RRK --> PS[6. Passage guard]
    PS --> CR[7. Corrective grade<br/>does this answer it?]
    CR -->|gaps| DE[8. Decompose<br/>+ re-retrieve]
    CR -->|ok| TK[9. Adaptive top-k<br/>+ citations]
    DE --> TK
    TK --> GEN[10. Generate<br/>grounded]
    GEN --> OG[Output guard<br/>PII scrub]
    OG --> A([answer + sources])
    C -->|hit| A
```

| Stage | What it does |
|---|---|
| 1. Input guard | Prompt-injection screen before anything touches retrieval |
| 2. Memory | Folds conversation history into a standalone question, so "what about the second one?" retrieves correctly |
| 3. Semantic cache | Returns a cached answer when a past query is close *in meaning* — not string-equal |
| 4. Intent router | Classifies the question (factual / comparison / synthesis / …); picks the answer template **and** feeds the mode decision |
| 5. Hybrid retrieval | Dense embeddings + BM25, fused with Reciprocal Rank Fusion; then cross-encoder reranking |
| 6. Passage guard | Drops retrieved passages that look poisoned — documents are untrusted input |
| 7. Corrective grade | Judges whether the retrieved passages actually answer the question |
| 8. Decompose | On coverage gaps, issues targeted follow-up retrievals instead of answering thin |
| 9. Adaptive top-k | Trims context to the model's budget; attaches citations |
| 10. Generate + scrub | Grounded generation, then PII redaction — including on streamed output |

## The mode dial

The platform's defining feature: **how much agency retrieval gets is a
per-question routing decision**, not an architecture bet.

| Mode | Behaviour | Right for |
|---|---|---|
| `classic` | One hybrid retrieve → generate | Lookups, definitions, single-document questions |
| `agentic` | A bounded tool loop — the model calls allowlisted read-only tools (search, corpus aggregate, structured facts) until it has evidence, then synthesises | Comparisons, corpus-wide synthesis |
| `auto` | The intent router picks per question | The default |

All three modes call the **same** retrieval engine — they differ only in
orchestration. That's a deliberate property: it makes the modes comparable
in evaluation, and it means an improvement to retrieval lifts every mode at
once. Models without native tool calling get a JSON-ReAct fallback, so the
agentic mode is not gated on a specific vendor's function-calling API.

## The ingestion path

```mermaid
flowchart TD
    A["Source documents<br/>(contracts, filings, policies)"] --> X["Extract<br/>structure-preserving parse /<br/>vision-language OCR"]
    X --> B["Chunk<br/>table-atomic"]
    B --> C1["Dense embed"]
    B --> C2["Sparse embed (BM25)"]
    C1 --> D[("Hybrid index<br/>both vectors per chunk")]
    C2 --> D
    B --> E["Entity extraction<br/>→ payload pre-filters"]
    E --> D
    X --> F["Structured facts extraction<br/>parties, dates, governing law…<br/>verbatim-quote verified"]
    F --> G[("Facts store<br/>one row per document")]
```

Each chunk is embedded twice and stored as a single point carrying both a
semantic vector and a lexical one. Alongside the index, a **structured facts
layer** extracts per-document fields once at ingest — so questions that are
really `GROUP BY`s over the corpus ("the governing law of *each* contract")
are answered from a table, not from fifteen vector searches. Details and the
table-extraction strategy: [document-understanding.md](document-understanding.md).

## Deployment shape

Everything ships in containers: API service, vector store, cache, system of
record, UI. The model backends (LLM, embedder, reranker) deliberately live
*outside* the compose network behind environment-variable seams — the same
stack runs against a laptop's local models, a GPU server, or hosted APIs
without touching the application. Profiles cover laptop (fully local, zero
cloud keys), server, and GPU serving.
