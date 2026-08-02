# Frameworks

The techniques in [curriculum-to-practice.md](curriculum-to-practice.md) are
the field's; these are mine. Each one came out of running a production RAG
system and finding that the received wisdom either didn't cover the case or
was quietly wrong about it.

They share a method: **separate the invariant from the mechanism, price the
mechanism, and refuse to build it until you can name the metric it will
move.**

---

## 1. Every stage is a hypothesis

The organizing idea. A RAG pipeline diagram is not an architecture — it's a
menu, and every item costs something.

> **"Every stage is a hypothesis: *adding this will measurably improve
> outcomes on a metric I care about*. If you can't state the metric and the
> threshold before you build, you're adding machinery because you saw it in a
> diagram."**

Every stage charges four kinds of rent — **latency, compute, operational,
and evaluation cost** — and:

> *"A stage earns its place when the measurable improvement it delivers
> exceeds these costs for your specific workload. Not for a workload in a
> paper. Yours."*

So each of the twelve stages gets documented in a fixed schema — **what it
does / add when / skip when / trouble indicators / in this system** — with
real thresholds attached, not adjectives.

> *"A production RAG pipeline is not a template to copy. It's a **set of
> levers**, each with a cost and an unlocking condition. The engineering
> discipline is refusing to pull a lever until you can name the metric it
> will improve and the threshold that proves it."*
>
> *"The shape of your pipeline after a year of operation should look like
> **your** workload's fingerprint, not anyone else's diagram."*

### The ordering rule

Stages should be added in the order their symptoms *emerge*, which is not the
order they appear in a diagram:

| Symptom | Stage it unlocks |
|---|---|
| Retrieval quality issues | Hybrid + reranker |
| Multi-turn conversations break | Conversation memory |
| Boilerplate leaking into answers | Corrective grading |
| Query types need different handling | Intent router |
| Users can't verify answers | Citations |
| Multi-aspect answers incomplete | CRAG correction |
| Context overflow, multiple models | Adaptive top-k |
| Cost and latency pressure | Semantic cache |
| Corpus content not fully trusted | Document guard |
| Public launch | Input/output guards |

> *"The wrong order is the one in the diagram, left-to-right, with no
> triggers."*

### The two stages nobody draws

The standard diagram has ten stages. Production needed twelve.

**Document guard** — a post-retrieval poisoning filter, from a red-team
exercise:

> *"A user can't inject a prompt into your system, but a document in your
> corpus can."*

Deliberately **weighted** rather than binary, because *"this separates
'suspicious but useful' from 'actively adversarial.'"*

**ModelProfile** — a per-model configuration object (top-k scaling, candidate
scaling, grading threshold, context budget, prompt format), because retrieval
parameters that are correct for one model are wrong for another:

> *"Switching models without adjusting these numbers is the fastest way to
> file a 'fine-tuned model doesn't work' bug report that's really a config
> bug."*

> *"The course gave me the 10 stages. Production gave me the other two."*

---

## 2. The biggest CRAG win is the LLM you don't call

The single highest-leverage change I made to a pipeline, and it is barely
mentioned in the original paper or in any course material.

Textbook corrective RAG grades each retrieved chunk with an LLM call.
But a cross-encoder reranker has **already scored every one of those chunks**
three stages earlier. Grading with a threshold over a number you already
computed replaces an inference loop with a loop over floats.

| Approach | Latency | Quality |
|---|---|---|
| LLM per-chunk grading (textbook) | ~20 s | High (asserted) |
| **Reranker-score threshold** | **~2 s** | **F1 0.757, recall 0.875** |

> *"Ten times faster for a signal you're already computing three stages
> earlier."*

Validated on 55 document-verdict pairs against a strong oracle, with the
threshold chosen on an explicit asymmetry argument — *missing a relevant
document degrades the answer; a false positive gets diluted by the prompt* —
so recall is weighted over precision deliberately, and the reasoning is
written down rather than tuned into.

The generalisable form: **before adding a model call, check whether the
signal already exists somewhere upstream.** Most pipelines compute relevance
two or three times and only use it once.

---

## 3. Semantic drift in query decomposition

A named failure mode I hit and haven't seen documented elsewhere.

When corrective RAG decomposes a question and re-retrieves, the supplementary
context is fetched for a **decomposed variant** of the original question. The
merged answer covers that variant in depth — but an evaluator scoring the
final answer against the **original** query embedding sees it drift *away*
from the original multi-aspect framing.

> *"CRAG correction may **decrease** that score even while improving factual
> coverage."*

Measured drops as large as −0.43 and −0.63 on semantic answer-relevancy for
questions where coverage clearly improved. The resolution is either an
explicit re-centering pass during generation or accepting the trade
knowingly — but not discovering it later and mistaking it for a regression.

The wider point: **a metric that scores against the original query will
penalise any technique that legitimately reframes it.** Know which question
your evaluator is asking.

---

## 4. "Not earning its cost" — the removal discipline

Everyone asks whether a stage works. Almost nobody asks the second question.

> *"1. **Is it working?** — eval and failure signals.
> 2. **Is it pulling its weight?** — no-value signals.
> A stage can be flawlessly implemented and still deserve removal if
> no-value signals fire for long enough. **That's the discipline.**"*

So every stage gets five rows — **Evaluate · Observe · Failing when · Not
earning its cost when · Catch it with** — and the fourth is the original
contribution, because it's the one with concrete removal triggers:

| Stage | Not earning its cost when |
|---|---|
| Intent router | 90%+ of traffic routes to a single category — the router is vestigial |
| Reranker | It flips under 5% of top-1 choices, or reranking 90 chunks gives the same top-5 as 20 |
| Corrective grading | ≥95% CORRECT verdicts on a clean corpus — no routing is actually happening |
| Multi-model serving | Two models produce within-noise differences on your traffic — the routing logic *and* the second model are both unearned cost |

> *"You add a stage when evidence says it will improve a metric you care
> about. You keep a stage when evidence continues to show it is. You remove a
> stage when the 'not earning its cost' signals fire for long enough that the
> cost is visible but the value isn't.
> **Most teams do the first step. Fewer do the second. Almost nobody does the
> third.**"*

---

## 5. The ten quality decay modes

Failures that live *between* stages, degrade trust over weeks, and share one
property: **none of them throw an exception.**

1. **Embedding version decay** — the model changed; the index didn't
2. **Production-query coverage gap** — your golden set stopped resembling real traffic
3. **Ghost-chunk lingering** — deleted source documents, surviving vectors
4. **Recall collapse at scale** — ANN parameters tuned at 10K, running at 10M
5. **Tokenizer disagreement at ingest** — chunk sizes computed against the wrong tokenizer
6. **The stylistic-similarity trap** — retrieval matching tone instead of content
7. **The offline–online ranking gap** — the ranking you evaluated isn't the one you serve
8. **The P99 blindspot** — the mean is fine, the tail is unusable
9. **Pre-filter starvation** — filters so tight the candidate pool collapses
10. **The semantic-attractor trap** — see below

> *"They don't throw exceptions. Your SRE alerts won't fire. They quietly
> degrade trust over weeks."*
>
> *"You need quality metrics with their own thresholds and their own oncall,
> **separate from system-health metrics.**"*

### The semantic-attractor trap

The one I found first-hand, and the one I'd put on a slide.

Certain query *phrasings* have embeddings that match **meta-content** —
tables of contents, cover pages, disclaimers, structural navigation — rather
than answer content.

> *"'What are Apple's risk factors **in their SEC filings**?' retrieves a
> top-6 of TOC entries and URL boilerplate. Drop the four-word framing phrase
> and the same question retrieves the actual risk-factor section. The model
> isn't misbehaving — it's honestly reporting what was handed to it. **The bug
> lives entirely in retrieval and no amount of prompt engineering fixes
> it.**"*

Two mitigations, neither of which I found in the literature: **structural-role
filtering at ingest** (highest leverage — *"if the attractor isn't a
candidate, it can't be retrieved"*), and a **framing-phrase variant
regression eval** that tests the same question under several phrasings and
alerts when retrieval diverges. A build-it-yourself test, because nobody
ships one.

---

## 6. The escalation ladder

Generalized past RAG, this is the platform-architecture version of the same
argument.

> **"Start with what the managed platform already does, prove sufficiency with
> measurement, and escalate to custom only on evidence — the narrowest
> component a proven gap demands. Most teams over-build because they decide
> the architecture before they measure the problem."**

Four rungs — managed platform → governed low-code → owned custom build →
third-party vendor — each with an explicit statement of *what you own, what
the platform owns, and when to climb past it.*

> *"Higher is not better; higher is more control, more cost, and more to
> operate and prove."*

**The climbing rules:** climb the narrowest thing that closes the gap (a
component or a document type, not the platform); climb on evidence, not
anticipation; re-use the same harness across rungs so results stay
comparable; and watch the data path, because some rungs move data out of your
tenant — *"count that as a cost, not a footnote."*

And the reason not to climb that I most often have to say out loud:

> *"'**Pro feels more serious.**' Control is not quality. The managed rung
> often beats a hand-built one everywhere except the single axis a gap
> names."*

Two supporting ideas:

**The golden-dataset principle** — verified data an organization already
holds is four things at once: a baseline, a gold set, few-shot/training data,
and a gap map. *"A project that starts from a verified dataset is not
greenfield."*

**The reflexive check** — *"Before approving any build, ask: what would have
to be true, and measured, for this to be the smallest sufficient option? If
you cannot answer with a number from a benchmark, you are deciding on
opinion. Go measure first."*

With the guard against being misread as cost-cutting: *"'Spend less' is not
the goal; 'return more' is."* And: *"A gap is a diagnosis, not a verdict."*

---

## 7. Proving sufficiency

The engine that makes the ladder run.

> **"Do not argue about architectures. Set a bar, measure every candidate path
> the same way, and let the evidence pick the one with the highest return."**

Four axes, all required — quality, user experience, latency, cost:

> *"A path that is accurate but slow, or fast but expensive, or correct but
> distrusted, is not sufficient."*

And the line that does the most work in the whole body of it:

> **"Thresholds set after seeing results are not thresholds; they are
> rationalizations."**

Five named anti-patterns: single-number evaluation · threshold-after-the-fact
· **escalating on a vibe** · demo-once-ship-forever · no stratification.

This is the direct ancestor of Quartzose's rule that **a capability ships
when it wins a pre-registered eval gate, not when it compiles.**

---

## 8. The lightest mechanism that holds

Stated for software architecture, but it is the same move as "every stage is
a hypothesis," and it contains the idea I think is the most useful thing here.

**Separate the rule from the mechanism.** Clean Architecture is a *dependency
rule* (dependencies point inward) plus a *four-project structure* (one
mechanism for enforcing it). They get shipped together and argued about
together, but:

> *"The rule constrains only the **direction** of dependencies; the structure
> dictates **where code lives**. Once you separate them: **I want the rule. I
> rarely need the structure.**"*

Which produces an enforcement spectrum — convention and review (lightest) →
**architecture tests** (*"the underused middle rung"*) → project split
(heaviest) — and one selection rule: **pick the lightest mechanism that
holds; promote only when it stops holding.**

### The detector

The part that makes the whole method safe, and the idea I'd most want to be
known for:

> *"'Lightest that holds' only works if you can tell when it **stops**, so the
> strategy quietly depends on having a **detector**. A rung is too light the
> moment the boundary gets violated *despite* it."*

> *"The asymmetry is what makes starting light safe. A too-**heavy**
> mechanism costs you continuously; a too-**light** one costs you **once**,
> when the first violation surfaces and you escalate. **But only if it
> surfaces.**"*

> **"'A disciplined team' is how this gets hand-waved, and it names the
> problem: discipline isn't a mechanism. A detector is."**

That sentence is the reason Quartzose has PreToolUse hooks blocking edits to
measured results rather than a convention asking nicely, and why the eval
harness reports its own failure rate rather than trusting anyone to check.

Related moves from the same piece: **escalate the boundary, not the
codebase**; a **per-slice complexity gradient** (*"complexity earned, not
uniform"*); **prefer duplication over the wrong abstraction**; and the
observation that AI coding agents are a new payer of the ceremony bill —
*"an agent's context window is working memory with a meter on it."*

---

## 9. The encoding loop — "AI that codes the way I want"

How a method gets into a system rather than staying in someone's head.

> **"A harness runs a method. Someone else's harness runs someone else's
> method. I needed a harness that runs mine."**

**Five encoding surfaces, ordered by enforcement strength:** deep reference
docs (passive) → always-loaded canon → invocable procedure rituals →
PR-review automation (fires on every diff, doesn't block) → mechanical gates
(blocking). Mapped onto three tiers: **convention → PR-time automation →
mechanical gate.**

Each surface is priced separately — *"the canon is always-loaded, so every
byte is cognitive overhead (lean it ruthlessly); mechanical gates are
build-failure strength — expensive to set up once, free to enforce
forever."*

> *"Pick the smallest surface that holds the rule. Promote it down the
> spectrum only as it earns its keep."*
>
> *"Most rules never make it past Tier 1, and that's fine — **promotion is
> earned, not granted.**"*

And on what encoding actually means, which is not "AI writes docs":

> *"It's **pressure**: surface drift, print the worklist, block merges when
> required artifacts don't match."*

This framework is what the
[AI engineering method](ai-engineering-method.md) diagram implements
directly — constitution, rules, skills, hooks, memory are those five
surfaces, and the hooks are the tier-3 promotion of rules that earned it.

### The sixth surface

All five surfaces are **repo-local**, which is a ceiling rather than a
design: a lesson learned painfully in one project does nothing for the next
one. The sixth surface is an **organizational knowledge layer** — typed
notes (Defect, Rule, Gate, Decision, Tombstone, Retraction) carrying
Symptom → Cause → Fix, linked by typed edges, scoped `org` or `repo:<name>`,
and read **automatically before a task starts** rather than looked up if
someone remembers.

Three design choices carry the weight:

- **The read is a hook, not a lookup.** *"The value is entirely in the lesson
  being in front of you at the start — not in a database you could have
  searched."*
- **It fails closed.** *"'No lessons apply' and 'I couldn't reach the
  lessons' look identical from the outside, and only one of them is safe."*
- **Scope is the human curation step** — the single decision that keeps a
  shared store from filling with one project's noise.

And it closes the honest gap the original loop ended on (*"the improvement is
observable but not yet quantified"*). Held-fixed A/B with a blind judge:
defect reproduction **50% → 6%** on covered tasks, **75% → 8%** on tasks
where the baseline had already failed. The finding I'd lead with is about the
misses — **every remaining failure was a coverage gap**, so the check doubles
as a detector for what the canon is missing. Which is §8's argument applied
to itself: the mechanism reports its own blind spots.

---

## 10. Naming the costs precisely

A small discipline that improves every architecture argument: **"ceremony" is
a nickname for a family of distinct, citable costs. Name the specific one you
mean.**

| Term | What it actually names | Source |
|---|---|---|
| Change amplification | Edit fan-out per behaviour change | Ousterhout, 2018 |
| Cost of carry | Ongoing time spent maintaining unused generality | Fowler, YAGNI, 2015 |
| Speculative generality | Abstraction with no real second caller | Fowler & Beck, 1999 |
| Accidental complexity | Complexity from the solution, not the problem | Brooks, 1986 |
| Extraneous cognitive load | Working-memory tax from incidental structure | Sweller; Noda et al., ACM Queue 2023 |
| Shallow module | Interface nearly as complex as its implementation | Ousterhout |
| Shotgun surgery | One change, many scattered edits | Fowler |

> *"**Rotate precisely, don't synonymize.** Change amplification is about edit
> fan-out; cost of carry is about time; cognitive load is about working
> memory. Pick the one the sentence is actually about."*

> *"The speculative-generality telltale is the sharpest tool here: 'the only
> users of the abstraction are test cases' converts an opinion about wrapper
> layers into received doctrine."*

Including the discipline of scoping my own evidence — a complexity/delivery
study gets cited as *"complexity costs delivery time,"* never stretched into
a claim about a specific architecture, and the weakest evidence category is
labelled as first-person observation rather than dressed up as "research
shows."

---

## 11. "Agentic vs. pipeline" is the wrong axis — control-flow authorship is

The question everyone asks is *"should this be an agent?"* It is unanswerable
as posed, because almost every non-trivial pipeline already is one.

A conventional RAG pipeline rewrites the query with an LLM, classifies it
with an LLM (changing the retrieval budget), grades whether the retrieved
evidence answers the question, and on a gap decomposes and **issues new
retrievals**. Perceive → act → judge → act again. Its corrective
re-retrieval *is* a tool call; the decision was simply made by a grader at a
fixed position instead of by a generator choosing from a menu.

So the useful axis is not *whether* a model is in the loop. It is **who
authors the control flow**:

| | Control flow | Cost profile |
|---|---|---|
| **Fixed pipeline** | Engineer-authored. Model fills in decisions at predetermined points. | Predictable; cheap when the sequence is known |
| **Agent loop** | Model-authored. It picks the next action, or stops. | Variable; buys adaptivity, pays latency |

And the selection rule falls out of §6's ladder:

> **Hardcode the sequence you already know. Let the model choose the sequence
> you cannot enumerate.**

Concretely — if you can write down the right order of operations for a
question class, writing it down is cheaper, faster and lower-variance than
making a model rediscover it on every request. If the right order genuinely
depends on the question in ways you cannot enumerate in advance (this one
needs a structured lookup, that one an aggregate, another a filtered search),
then authorship has to move to the model.

Two things this reframing buys:

- **It kills the false binary in benchmarks.** Comparisons that pit "agentic"
  against a naive single-shot baseline are measuring the baseline's weakness,
  not agency's value. Against a *strong* fixed pipeline — hybrid retrieval,
  reranking, corrective grading, decomposition — the agent has to earn its
  cost against something that already adapts.
- **It predicts where agency pays.** Not "hard questions" but *questions
  whose answer requires a capability ranked retrieval structurally lacks.*
  An agent whose only verb is "search again" is a retry loop with extra
  latency.

The shipped position is a dial with a router: **engineer-authored by
default, model-authored when the question type says the fixed sequence will
not serve.** Same move as the escalation ladder, applied to control flow
rather than to platform tiers.

---

## The method underneath all of it

One approach, applied to RAG pipelines, platform architecture, service
structure, and agent instruction stacks:

1. **Separate the invariant from the mechanism.** Keep the rule; price the
   structure separately.
2. **Start at the lightest rung** that could plausibly hold.
3. **Name the trigger before you build** — a metric and a threshold, written
   down first, because thresholds set afterward are rationalizations.
4. **Escalate the narrowest thing** that closes a proven gap, on evidence,
   one rung at a time.
5. **Build the detector**, or "lightest that holds" has no stopping
   condition. Discipline isn't a mechanism.
6. **Run it backwards** — watch for "not earning its cost" and remove.
   Almost nobody does this one.

Quartzose is what this method builds when it's applied from the start rather
than discovered along the way.
