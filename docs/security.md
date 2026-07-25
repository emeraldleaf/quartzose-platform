# Security & Governance

An AI platform that reads your contracts and filings is an attack surface:
the documents themselves are untrusted input, the model can be steered, and
an agent with tools can be steered *into doing things*. Quartzose treats
agent security as a first-class subsystem — in-repo, readable, and designed
around one thesis:

> **Agent security isn't guardrails, injection filters, allowlists, or
> sandboxing. Those are components. Security is *reasoning about every
> action against a contract* — and the components exist to make that
> judgment enforceable.**

## The five principles the design follows

**1. Reason about every action — don't just match patterns.**
The agent plans, reflects, and refines; if the security around it is only
input regex and output filters, the stack is inverted — the attacker gets to
be creative and the defense doesn't. Pattern guards catch known shapes; a
reasoning layer can catch a novel attack. Quartzose keeps the deterministic
guards (they're cheap, fast, and catch the commodity attacks) but treats
them as the *floor*, not the defense.

**2. Define the agent's job. Judge every action against it.**
Filters check *shape*; contracts check *intent*. Quartzose's agent has a
written contract: which tools exist, that every tool is **read-only**, what
each tool is for, and the step/token budgets the loop must respect. Without
that contract, no defense — human or automated — can tell "doing the job"
from "being abused." With it, every tool call has something to be judged
against.

**3. Gate the action before it fires. Tracing isn't enough.**
Audit trails explain what happened; a gate decides whether it happens.
Quartzose enforces at the tool-call boundary: the agent's tool dispatch is
the choke point where the allowlist, budgets, and (on the roadmap) the
reasoning judgment are applied — before execution, not in a postmortem.

**4. Harden the security layer itself.**
A reasoning guardrail is itself an LLM — the same injection it catches can
be aimed at it. If the guardrail can be hijacked, the breach hasn't been
prevented, only relocated. The design rule: the judging layer runs
sandboxed, its inputs are spotlighted (clearly delimited untrusted content),
and its outputs are constrained to a verdict schema — never free text that
flows onward.

**5. Grade severity. Set the threshold per agent.**
A read-only corpus agent and an agent that can touch money or production
are not taking the same risks, and a binary block/allow flag can't express
that. Severity is a tier, and each agent profile picks its own enforcement
mode — audit, human-in-the-loop, or block.

## What's enforced today

| Layer | Control |
|---|---|
| Input | Prompt-injection screen on every query, **before** retrieval |
| Retrieval | Passage guard — retrieved chunks that look poisoned are dropped (documents are untrusted input too) |
| Agent | Written tool contract; allowlisted, **read-only** tools; bounded loop with step and token budgets |
| Output | PII scrub on every answer — including **scrub-before-emit on streamed responses**, so redaction can't lose a race with the stream |
| API | Key-based auth, rate limiting, per-request budget caps |
| Providers | Failover chains with circuit breakers — a misbehaving upstream degrades, it doesn't cascade |
| Audit | Hash-by-default audit log: verifiable trail without storing raw content |

The strongest control is structural: **the agent cannot write.** Every tool
reads from the index or the facts store. The blast radius of a fully
successful injection today is a bad answer — embarrassing, not catastrophic.
That is a property to preserve deliberately as capabilities grow, not an
accident to lose quietly.

## On the roadmap: the reasoning guardrail

The gap between today's posture and principle 1 is the runtime defense
harness's judging layer. Its full shape, as designed:

1. **The contract** — scope, boundaries, and enforcement mode per agent
   profile (`security/contract.yaml`), the thing every action is judged against.
2. **Capture** — tool calls intercepted *with the reasoning that produced
   them*, correlated across the session; intent is judged, not just the call.
3. **Scrub** — PII redaction before anything leaves (already enforced today).
4. **Analyze** — the reasoning trace scored against the contract *before*
   the action runs; intent-level detection catches what action-shape
   filtering cannot.
5. **Hardened analyzer** — the judging layer runs sandboxed (no tools, no
   network), inputs spotlighted as untrusted, outputs constrained to a
   verdict schema.
6. **Severity tiers** — verdicts graded low → critical, thresholds set per
   agent profile.
7. **Control mode** — audit, human-in-the-loop, or block, gating the tool
   call pre-execution.
8. **Alerting** — severity-gated pushes into engineering channels, verdict +
   reasoning + action in the payload.

See the [roadmap](roadmap.md) for the gate this must clear. Open-source
SDKs built on exactly these principles are emerging; build-vs-adopt follows
the platform's standing rule — whichever candidate wins the eval.

## Governance defaults

- **Data residency by default**: the self-contained profile keeps documents,
  vectors, and traces on infrastructure you control; hosted models are an
  explicit opt-in per model slot.
- **Citations are mandatory**: answers carry their sources; extracted facts
  carry verbatim quotes verified against the source document.
- **Feedback and traces are retained with intent**: retention windows are
  configured, not accidental.
