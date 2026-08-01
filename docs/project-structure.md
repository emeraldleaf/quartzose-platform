# Project Structure

**Two roots, one dependency direction.** An installable library that knows
how to build and search an index, and a service that consumes it. Inside
each, one folder per concern.

This is the layout the platform actually runs, not an idealized one — it was
arrived at by moving a 19-module flat directory into named concerns, one
revertible slice at a time, ordered by measured inbound-reference count.

```
quartzose/
│
├── src/quartzose/                  THE LIBRARY — installable, no HTTP
│   ├── ingestion/                  documents in, indexed chunks out
│   │     extractor · chunkers/ · embedders/ · preprocessor
│   │     deduplicator · entities · ingestion
│   ├── retrieval/                  a question in, ranked evidence out
│   │     service · retrievers/ (hybrid, RRF, rerankers) · strategy_selector
│   ├── evaluation/                 the harness that measures the rest
│   │     evaluator · backend_adapter · analyzer
│   ├── infrastructure/             vector-store factory
│   ├── core/                       logging, tracing wrappers
│   ├── config.py                   library settings
│   └── main.py                     CLI: ingest · search · eval
│
└── app/backend/                    THE SERVICE — the only place HTTP exists
    ├── main.py                     endpoints, lifespan wiring
    ├── dependencies.py             composition root: singleton accessors
    ├── config.py                   deployment settings, every mode flag
    ├── models.py                   request/response contracts
    │
    ├── agent/                      bounded loop + allowlisted READ-ONLY tools
    │     loop · tools · tool_fallback
    ├── routing/                    the dial: intent → mode → retrieval budget
    │     orchestrator · router · decomposer
    ├── pipeline/                   retrieval orchestration + structured facts
    │     rag_pipeline · document_grader · document_facts
    ├── llm/                        the generator seam
    │     provider (Protocol) · providers/ (openai-compat, anthropic,
    │     chained+breaker) · json_decode
    ├── memory/                     conversation state · semantic cache
    ├── security/                   guards · auth · audit_log
    ├── observability/              tracing · metrics · trace_store
    │                               opik_tracer · alerts
    ├── middleware/  prompts/
    └── Dockerfile
```

## The rules this layout encodes

**1. `app/backend` imports `quartzose`; the library never imports the app.**
The library is pip-installed into the image (`pip install --no-deps .`) — no
`PYTHONPATH`, no `sys.path` edits. If you find yourself importing upward,
the abstraction belongs in the library.

**2. Ingestion and retrieval share one schema definition.** The index is
written and queried through the same collection config, so the on-disk
format cannot drift from what query time expects.

**3. Only the composition root wires things together.** `dependencies.py`
holds the singleton accessors; `main.py` builds the app from there and
nowhere else. The concern packages stay unaware of each other, which is what
lets any one of them be swapped or tested alone.

**4. The agent stays small.** The loop is about a page of explicit code and
every tool is read-only. There is no framework between the contract and the
behaviour — what the agent *can* do is what `security/` permits, enforced at
the tool-call boundary.

**5. Evaluation lives in the tree.** The harness versions with the code it
measures. A capability ships when it wins its eval, and the eval is right
there next to it.

## Why the two roots stayed

The tempting simplification is to flatten everything into one package with
top-level concern folders. It reads better on a diagram and it is wrong
here: the library/service split *is* the dependency rule. Collapsing it
turns a boundary the compiler can enforce into a convention someone has to
remember — and this platform's whole argument is that conventions get
forgotten while mechanisms do not.

So the concerns are grouped **within** each root, and the boundary between
them stays a package boundary.

## How it got here, if you are doing the same

Eleven slices, each one commit, test suite green between every one, ordered
by inbound-reference count so the risky moves happened last with a known
pattern. Two things worth stealing:

- **`git mv`, never delete-plus-add.** Per-line blame is what keeps the
  reasoning behind a line findable a year later.
- **A mechanical import rewrite has three forms to catch**, and missing one
  breaks the build in a way that looks unrelated: absolute
  (`services.thing`), from-import (`from services import thing as t`), and
  **relative inside a moved package** (`from ..thing import`) — the last
  silently re-resolves to a path that no longer exists.
