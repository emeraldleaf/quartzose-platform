# Evaluation — how the platform measures itself without fooling you

Most RAG demos skip evaluation; most of the rest do it in a way that
flatters the system. Quartzose's harness is designed around the failure
modes of *measurement itself* — because a confident number from a broken
measurement is worse than no number.

## What a run looks like

A **golden set** of versioned eval cases — real questions with expected
source documents — is scored **through the running API**, not against the
retrieval library in isolation. That means every score includes the guards,
the corrective-RAG grading, the routing, and the mode dial: the system as
deployed, not the system as diagrammed. Each mode (`classic`, `agentic`,
`auto`) runs the same cases, so modes are compared like-for-like.

Per case, the harness scores:

- **Retrieval hit** — did the expected source appear in what was retrieved?
- **Category accuracy** — right *kind* of document?
- **Answer quality** — LLM-as-judge scoring, with the independence rule below.

## The four rules that keep the numbers honest

**1. Attribute failure to a stage, not an aggregate.** Every report includes
a retrieval × answer-quality cross-tab:

| | Answer good | Answer bad |
|---|---|---|
| **Retrieval hit** | Working | → *generation* is failing |
| **Retrieval miss** | ⚠ Answered without evidence — parametric memory, audit it | → *retrieval* is failing |

An aggregate score tells you *that* something is wrong; the cross-tab tells
you *which stage* to fix. Teams routinely tune retrieval for weeks when the
quadrants would have shown generation was the problem all along.

**2. Report failures first, loudly.** A run where the backend dies on most
cases can still print a beautiful average from the survivors. The harness
refuses: when the completion rate is low, it reports the failure rate and
declines to print a quality score at all.

**3. Judge independence.** Answers are never graded by the generator's own
model family. Same-family judging is a mirror — it inflates absolutes and
flatters the house style. Relative comparisons (mode A vs mode B under one
judge) are the primary currency; absolute scores are only quoted with an
independent judge.

**4. No self-dealing infrastructure.** The semantic cache is disabled during
evaluation — a warm cache would score repeat questions as instant and
perfect regardless of what the pipeline actually does. The corpus includes
**realistic distractors**: answer-bearing documents are hidden among
thousands of topically-similar chunks, so retrieval precision is actually
exercised instead of measured against a toy index where everything is on
the first page.

## Three ways a run lies that the four rules don't catch

Each of these came from a real gate run, and each produced a published
number that had to be corrected.

### A single run per arm implies a precision the judge doesn't have

An A/B that reports a clean per-case record — *"2 wins, 0 losses, 3 ties"* —
from one run per arm is over-claiming. Repeating an arm against an
**unchanged system** moved individual cases by up to 2 points on a 1–5
scale, flipping the record to 3W–1L–1T. The mean direction held; the record
did not.

**The rule:** run each arm two or three times. Call a case *won* only when
the arms' score **ranges do not overlap**. Everything else is *unresolved* —
not a tie, which implies you measured equality. At small n, judge variance
is routinely the size of the effect being claimed.

### A metric goes blind the moment you add a second evidence path

An arm scored **0/5 on retrieval hit** while its answers were grounded and
better, and the harness headline read *"DOMINANT FAILURE: RETRIEVAL."* The
metric counted retrieved *chunks*; those answers came from a structured
table. The cross-tab then read the result as *answered without evidence*,
which is the precise opposite of what happened.

The underlying defect wasn't the metric — the tool was emitting one context
labelled with **its own name** rather than the documents it read, so answers
built from ten contracts cited none of them. **Fix provenance at the source
and the metric follows.**

**The rule:** when a system gains a way to answer that isn't retrieval, every
evidence-based metric silently changes meaning. Re-derive what each one
counts, and never interpret a retrieval metric for an arm that can answer
without retrieving.

### A latency headline hides which stage is actually slow

A *"−46% latency"* claim drawn from five medians drew the obvious objection:
*isn't that just your slow CPU reranker?* The answer came from per-stage
timings already in the trace store rather than from re-running on new
hardware — and it corrected the claim in **both** directions. The gap was
roughly half what was reported, and the suspected culprit was not the
driver: reranking was 22% of the cost while LLM-based grading was 36%.

**The rule:** report the stage breakdown, not the total. "Is stage X the
cause?" is answerable from a column; it should never require new hardware.

## Evals as gates, not report cards

The platform's standing rule: **a capability ships when it wins its eval,
not when its code compiles.** New capabilities (an extraction rung, the
structured facts layer, a reasoning guardrail, even a model swap) are
developed behind a flag with a pre-registered gate — the specific cases
they must improve, judged same-judge against the incumbent. Win the gate,
ship; lose it, the flag stays off and the write-up records why. This is
what keeps the architecture honest: features have to *pay rent in measured
wins*, and the alternative that a simpler design already cleared is the
bar the fancier one has to beat.
