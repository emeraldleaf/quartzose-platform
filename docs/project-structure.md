# Project Structure

The reference layout for the platform: **one folder per concern**, one
dependency direction, and every concern in the production-agent taxonomy
with exactly one home. If you're evaluating the design, this page is the
map; if you're extending it, this page tells you where new code belongs.

```
quartzose/
├── app/                        # service shell — the only place HTTP exists
│   ├── main.py                 # API entry, lifespan wiring (composition root)
│   ├── config.py               # env-driven settings; every mode flag lives here
│   ├── models.py               # request/response contracts (Pydantic)
│   └── Dockerfile
│
├── agent/                      # agent core — small, explicit, framework-free
│   ├── loop.py                 # bounded tool loop: plan → act → observe, with
│   │                           #   step + token budgets enforced in code
│   ├── tools/                  # allowlisted, READ-ONLY tools
│   │   ├── retrieve.py         #   hybrid search over the index
│   │   ├── corpus_overview.py  #   whole-corpus aggregate (GROUP-BY questions)
│   │   └── query_documents.py  #   structured facts lookup (SQL, not similarity)
│   └── prompts/                # versioned, per-intent templates — hot-swappable
│
├── retrieval/                  # the retrieval engine (library, no HTTP)
│   ├── hybrid.py               # dense + BM25, fused with RRF
│   ├── rerankers/              # pluggable: local ONNX / GPU service / hosted API
│   ├── grader.py               # corrective RAG: do these passages answer it?
│   └── decomposer.py           # gap-triggered targeted re-retrieval
│
├── ingestion/                  # documents → index (offline path)
│   ├── extractors/             # pluggable: structure-preserving parse,
│   │                           #   vision-language OCR (see document-understanding.md)
│   ├── chunkers.py             # table-atomic chunking
│   ├── embedders/              # dense + sparse, same models as query time
│   └── facts.py                # structured facts extraction w/ verbatim-quote
│                               #   verification (see roadmap gate)
│
├── memory/
│   ├── conversation.py         # session state + follow-up rewrite
│   └── semantic_cache.py       # meaning-level answer cache (disabled in evals)
│
├── routing/
│   ├── intent.py               # FACTUAL / COMPARISON / SYNTHESIS / …
│   └── modes.py                # the dial: classic | agentic | auto
│
├── security/                   # runtime defense harness — in-repo, readable
│   ├── contract.yaml           # the agent's job, tools, budgets, enforcement mode
│   ├── input_guard.py          # prompt-injection screen (pre-retrieval)
│   ├── passage_guard.py        # poisoned-document filter (post-retrieval)
│   ├── output_guard.py         # PII scrub, incl. scrub-before-emit on streams
│   ├── audit.py                # hash-by-default audit log
│   └── judge/                  # (roadmap) reasoning guardrail: reads the agent's
│                               #   reasoning + intended action, scores against
│                               #   contract.yaml, severity-tiered, gates pre-execution
│
├── evaluation/
│   ├── golden_set.jsonl        # versioned eval cases with expected sources
│   ├── runner.py               # full-pipeline scoring through the running API
│   ├── judges/                 # LLM judges — never the generator's family
│   └── reports/                # per-run reports w/ stage attribution
│
├── observability/
│   ├── tracing.py              # per-stage traces (OTel)
│   ├── metrics.py              # latency, cost, cache hit rate (Prometheus)
│   └── feedback.py             # user feedback capture, retention-aware
│
├── data/
│   ├── raw/ → processed/       # corpus lifecycle
│   └── index_config.py         # collection schema — shared by ingest & retrieval
│
├── tests/                      # agent, tools, security, routing, retrieval — CI-ready
├── deploy/
│   ├── docker-compose.yml      # laptop profile: fully local, zero cloud keys
│   ├── docker-compose.prod.yml # server profile: prebuilt images, health checks
│   └── docker-compose.gpu.yml  # GPU profile: vLLM generator, GPU reranker
└── docs/
```

## The rules that keep it sane

1. **One dependency direction.** `app` wires everything; the engine layers
   (`retrieval`, `ingestion`, `memory`) never import upward. The retrieval
   engine is an installable library — the service consumes it as a package,
   no path hacks.
2. **Ingest and retrieval share one schema module.** The index is written
   and queried through the same collection definition, so the on-disk format
   can never drift from what query time expects.
3. **The agent stays small.** The loop is a page of explicit code, tools are
   single-purpose and read-only, and there is no agent framework to audit
   around — what the agent *can* do is what `security/contract.yaml` says,
   enforced at the tool-call boundary.
4. **Security is a folder, not a vendor.** Every guard is readable in-repo.
   When a reasoning-guardrail SDK earns its place (see
   [security.md](security.md)), it wraps at exactly one seam: the tool
   dispatch in `agent/loop.py`, configured by the same contract file.
5. **Evaluation is a first-class citizen.** The golden set, judges, and
   reports live in the tree and version with the code they measure — a
   capability ships when it wins its eval, and the eval is right there.
