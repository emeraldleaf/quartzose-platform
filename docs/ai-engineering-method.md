# The AI Engineering Method

Two disciplines, one standard. Quartzose applies the same engineering rigor
to **the AI inside the platform** (retrieval, agents, guardrails) and to
**the AI that builds the platform** (an AI-assisted development environment
with its own constitution, playbooks, and enforcement). A platform that
gates its runtime agent with a contract but lets its development agent
free-style is only half engineered.

---

## Part 1 — How the platform is engineered

### Named techniques, each with a home and a reason

Every technique in the stack is deliberate, implemented in-repo, and
answerable to a measurement. Nothing is here because a framework shipped it.

| Technique | Why it's here |
|---|---|
| Hybrid retrieval (dense + BM25) | Embeddings catch meaning; BM25 catches tickers, statute numbers, clause names |
| Reciprocal Rank Fusion | Merges incomparable score scales without normalization |
| Cross-encoder reranking (pluggable) | Precision on top of recall; the #1 operational knob |
| Corrective RAG grading | Retrieval lies confidently — grade passages before generating |
| Query decomposition on gaps | Targeted re-retrieval beats answering thin |
| Bounded agent loop, read-only tools | Agency where it wins, a contract where it doesn't |
| Intent-routed mode dial | Per-question orchestration instead of an architecture bet |
| Structured facts w/ verbatim-quote verification | Corpus-wide `GROUP BY` questions aren't similarity questions |
| Semantic caching | Meaning-level reuse — and disabled during evals, so it can't fake speed |
| Layered guards (input / passage / output) | Documents and queries are both untrusted input |
| LLM-as-judge with independence rule | Same-family judging is a mirror, not a measurement |

### The five working rules

**1. Evals are gates, not report cards.** Every capability is built behind a
flag with a pre-registered gate: the specific questions it must improve,
judged same-judge against the incumbent. Win → ship. Lose → the flag stays
off and the write-up records why. "The code works" is not a shipping
criterion; "the eval moved" is.

**2. Attribute failure to a stage before fixing anything.** Every eval
report carries a retrieval × answer-quality cross-tab. The failure mode it
prevents is real and expensive: tuning retrieval for weeks when the
quadrants show generation was the problem all along.

**3. The simplest mechanism that clears the gate wins.** A knowledge graph
was once on this platform's roadmap; a sixty-line corpus aggregate cleared
the same gate first, so the graph was cancelled. Fancier mechanisms must
beat the simple incumbent *on the measurement*, not in the abstract.

**4. Measurement infrastructure is honest by construction.** Failure rates
reported before scores; scores refused when completion is low; caches off
during evals; distractor-heavy corpora so retrieval is actually exercised;
judges from a different model family than the generator.

**5. Every claim carries its evidence.** Answers cite sources. Extracted
facts carry verbatim quotes verified against the document — a field that
can't be quoted is NULL, never guessed. The same rule applies to
engineering claims: a number without its measurement conditions is treated
as no number.

---

## Part 2 — How the platform is built (AI-assisted development)

![The five configuration layers](../assets/engineering-method.png)

The platform is developed with an AI coding agent, and that process is
engineered with the same five-layer discipline you'd want around any agent
that can modify a production repo. The layers, from ambient to enforced:

### Layer 1 — The project constitution

A root instruction file every session loads: project layout (what to edit
vs what is frozen), architecture principles, key commands, hardware
context, and the critical rules that have burned time before. New sessions
start with the project's accumulated judgment, not a blank slate.

### Layer 2 — Topic rule files

Focused instruction files per operational area — environment setup,
troubleshooting playbooks, code standards, provider switching, release
workflow. Small, factual, and versioned with the repo.

### Layer 3 — Skills (playbooks, not prompts)

Multi-step operations that must be done *right* every time — restoring the
GPU environment, deploying, re-indexing, syncing a release — are written
as invocable playbooks. One command expands to the full step-by-step
procedure with project-specific knowledge baked in. The result: 6–8-step
operations execute correctly without re-explaining prior steps, every
session, forever.

### Layer 4 — Hooks (enforcement, not convention)

Shell-script guards intercept the agent's file operations **before they
execute**. Frozen artifacts (released snapshots, generated trees) are
blocked at the tool-call level with an explanatory error; primary sources
are allowed. This is the development-time mirror of the runtime defense
harness: don't ask the agent to remember the rule — **gate the action**.
A convention can be forgotten; an exit code cannot.

### Layer 5 — Memory (cross-session persistence)

Durable memory files carry what the repo can't: hardware quirks, past
mistakes and their fixes, project state, where external resources live.
The feedback memory is the interesting one — mistakes that cost hours get
written down once and never repeated, which is precisely the property you
want from an engineering organization, human or otherwise.

### Why the symmetry matters

Note the shape: constitution ≈ contract, hooks ≈ the pre-execution gate,
memory ≈ the audit trail, skills ≈ allowlisted tools. The
[security model](security.md) argues that agent safety is *reasoning about
every action against a contract, enforced at the action boundary* — and the
development environment practices it on itself. The method isn't "use AI to
code faster." It's **run every agent — including the one building the
system — inside an engineered harness with rules it cannot forget and
actions it cannot take.**
