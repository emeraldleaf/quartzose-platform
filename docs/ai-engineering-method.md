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

## Part 2 — The encoding loop: the system behind "AI that codes the way I want"

Agentic coding tools are a gamble. Sometimes the code is great; sometimes
the agent drifts — refactors what you didn't touch, makes architectural
decisions silently, adds abstractions nobody asked for. You don't know which
run you're going to get, and that non-determinism is the central problem.

I nearly adopted a spec-driven harness. The pitch is clean: write a spec,
derive a plan, decompose into tasks. But most of what I care about isn't
per-feature prose — it's fifteen years of accumulated technique and
architectural judgment, and that doesn't transfer through a per-feature spec.
It transfers by being **encoded into the instruction stack the agent loads
every time it touches the codebase.**

> **"A harness runs a method. Someone else's harness runs someone else's
> method. I needed a harness that runs mine."**

![The Encoding Loop](../assets/encoding-loop.jpg)

### The loop

The trigger varies. The response never does.

| Triggers | The response |
|---|---|
| Planning a feature (constraints up front) | |
| A bug that reveals a missing rule | **1. Pick the smallest surface** |
| Executing a new feature | **2. Encode the rule** — the smallest *durable* version |
| Real-world drift | **3. Cross-reference the paraphrases** |
| An audit for a pattern | **4. Promote down the spectrum** — as it earns it |

Step 3 is the one I'd most easily have skipped and shouldn't have. **A rule
paraphrased in five places drifts in five places.** Cross-referencing —
pairing a doc with its diagram, keeping paraphrases greppable, linking the
canon entry to the deep reference — is what keeps one rule from quietly
becoming five slightly different rules.

The loop is a **ratchet**: each turn tightens and **cannot slip back**.
Compliance compounds because a rule encoded once stays encoded, and a rule
promoted once doesn't get demoted by someone forgetting it existed.

"Encode" is deliberate, and it is not "the AI writes docs." It's **pressure**:
surface drift, print the worklist, block merges when required artifacts don't
match.

### Where the pressure lands — six stages

The canon isn't applied once at planning time. It applies at every stage of
the work, and each stage is a **different shape of pressure**:

| Stage | Shape of pressure |
|---|---|
| **Plan** | Constraints stated before code exists |
| **Edit** | Always-loaded canon in the agent's context |
| **Build** | Compiler and analyzer rules |
| **Test** | Unit, architecture, and integration tests |
| **PR** | Review automation on the diff |
| **Runtime** | Guards and gates in the running system |

A rule that only exists at planning time is a suggestion. The same rule
expressed at build and PR time is a constraint.

### The five surfaces, ordered by enforcement strength

![The five configuration layers](../assets/engineering-method.png)

| # | Surface | Character | What it costs |
|---|---|---|---|
| 1 | **Deep reference** — `docs/` + diagrams | Passive, read on demand | Nothing until read |
| 2 | **Always-on canon** — the root instructions file | Passive but always loaded | **Every byte is cognitive overhead — lean it ruthlessly** |
| 3 | **Procedure rituals** — skills, slash commands | Semi-active, user-invoked | Highest signal, slowest cycle |
| 4 | **PR-review automation** — review config, reviewer agent | Active on every diff, non-blocking | Zero cost on unrelated files |
| 5 | **Mechanical gates** — CI, tests, pre-commit hooks | Active and blocking | Expensive once, free forever |

Which collapse into **three tiers by enforcement strength, not by tool**:
**Convention** (1–2) → **PR-time automation** (3–4) → **Mechanical gate** (5).

> **"Pick the smallest surface that holds the rule. Promote it down the
> spectrum only as it earns its keep."**
>
> *"Most rules never make it past Tier 1, and that's fine — **promotion is
> earned, not granted.**"*

That trip down the spectrum is what compounds: a rule encoded once stays
encoded, and eventually the build enforces what used to be a fifteen-minute
PR-review conversation.

### A rule at the bottom of the spectrum

What "promoted to Tier 3" actually looks like — a known performance trap,
caught mechanically, with no exceptions and no override:

```yaml
# .github/workflows/ci.yml — block sync-over-async
- name: No sync-over-async in handlers
  run: |
    if grep -rE "\.Result|\.Wait\(\)|GetAwaiter\(\)\.GetResult" \
       --include="*Handler.cs" .; then
      echo "::error::sync-over-async found"
      exit 1
    fi
```

Fifteen lines that ended a recurring review conversation permanently. That is
the whole economic argument for promotion: **expensive to set up once, free
to enforce forever.**

### The loop's own disciplines

The loop has house rules, and they're split by which tier holds them — which
is the method applied to itself:

| **Mechanical floor** (gated) | **Convention only** (judgment) |
|---|---|
| Greppable paraphrases — a rule's restatements must be findable | Presence in the loop — someone has to actually run it |
| File-rename detection — a moved file must not orphan its rule | Budgeted experiments — deliberate spend on trying things that may not work |
| Doc + diagram pairing — a diagram without its doc is drift | |
| Lean canon — the always-loaded file has a size cap | |

The first four are mechanizable, so they're gated. The last two require
judgment and stay conventions **on purpose** — not everything should be
promoted, and pretending otherwise produces gates nobody can satisfy.

### One canon, two readers

A subtlety that took a while to see: the canon has **more than one reader,
and they want different shapes of the same content.**

| Reader | Wants | Format that fits |
|---|---|---|
| Human reviewing a PR | "What rule did I violate, and why does it exist?" | Prose, with paired *why* docs |
| Agent mid-session | "Is there a rule constraining what I'm about to write?" | Structured frontmatter, queryable index |
| Mechanical gate | "Run this exact check, fail this exact way" | Config + executable script |

Markdown became the default because humans wrote these files for humans
first, then agents started reading them and everyone shrugged. It works, but
it hides three costs: **drift** (a rule paraphrased in five places drifts in
five places, with no schema to keep them aligned), **lookup cost** (the whole
file loads every session — there's no `WHERE tier = 3`), and **relationship
blindness** (prose can say "see also," but nothing can join rules to find
conflicts).

And there's a third axis beyond format and reader: **load timing.** Always-on
versus user-invoked versus path-scoped versus trigger-loaded. The
trigger-loaded pattern — instructions that auto-fire when a keyword appears
or an edited path matches — is the right escape valve when the always-on
canon hits its size cap. A rule about one vulnerability class doesn't belong
in every session's context; it belongs in the sessions touching those files.

---

## Part 3 — The sixth surface: an organizational knowledge layer

![OKL — the org knowledge layer](../assets/okl-sixth-surface.png)

All five surfaces share a limitation: **they are repo-local.** A lesson
learned painfully in one project does not protect the next one. The knowledge
existed — it just wasn't in front of whoever needed it, at the moment they
needed it.

That is what **`okl`** exists to fix, and it is the piece I'd point at first
if someone asked what makes this method more than a tidy folder structure.

> *"A team (or an AI agent) fixes a subtle bug, learns why it happened, and
> writes a rule to prevent it. Weeks later, in a different file — or a
> different repository — the same class of bug comes back, because the person
> or agent doing the new work never saw that rule."*

### The mechanism

**Typed notes with a closed vocabulary** — Defect, Rule, Gate, Decision,
Tombstone, Retraction, Claim, PriorArt, Vocabulary — linked by typed edges
(`CATCHES`, `SUPERSEDES`, `RETRACTS`, `REFUTES`, `VERIFIED_ON`, `RECURS_IN`).
A gate *catches* a defect; a decision *supersedes* an older one. The types
are what make a lookup able to return "here's the bug, and here's the check
that would have caught it."

Each note carries **Symptom → Cause → Fix**, which is what makes a briefing
actionable rather than informational — it leads with `FIX:` and `ARM:` lines
rather than a wall of prose.

**Two actions, and only two:**

```bash
# READ before you work — the load-bearing move
okl check --task "add an endpoint that returns an order for the logged-in user"

# RECORD after you learn
okl record --type Defect --scope org --tags security \
  --title   "Trusting a client-supplied price lets the client set it to anything" \
  --symptom "a request body carries a price/amount/status/isAdmin field" \
  --fix     "drop those fields from the request; compute them server-side"
```

### The design decisions that make it work

**The read is automatic, not optional.** It runs as a PreToolUse hook before
the agent's first edit. *"The value is entirely in the lesson being in front
of you at the start — not in a database you could have searched."*

**It fails closed.** If the shared layer is unreachable, the check **blocks**
rather than returning an empty "nothing found":

> *"A check that reports 'clean' while broken is worse than no check."*
>
> *"'No lessons apply' and 'I couldn't reach the lessons' look identical from
> the outside, and only one of them is safe. **Silence is never reported as
> safety.**"*

That is the same principle as the eval harness refusing to print a score it
can't stand behind — and it is not a coincidence, because it's the same
lesson, recorded once.

**Scope is the human curation step.** `org` propagates to every connected
repo; `repo:<name>` never leaks into another project's check. A person
chooses when recording, and that single decision is what keeps a shared store
from filling with one project's noise. Orthogonally, **subject tags** answer
*what it's about* while scope answers *who may see it* — a repo declares its
interests at init, so a Python eval task isn't briefed on React lessons.
Measured effect of interest filtering: **33 candidate notes → 20 relevant**,
without losing a needed one.

**Staleness demotes, never deletes.** A note records when it was last
verified and for how long that's good; past that it shows as `STALE` rather
than disappearing — *"deleting it would lose the record that it was ever
true."*

**Drift detection makes staleness mechanical.** `okl drift --gate` flags
notes whose governed source files changed after the note was last verified,
and exits non-zero in CI: **a stale rule is a rule nobody has re-checked.**

Two further health signals worth naming, because they're the "not earning its
cost" instinct applied to knowledge itself: `okl coverage` (ratio of encoded
knowledge to code) and `okl metric` — **recurrence-after-arming**, which
counts defect classes that came back in a repo where a catching gate existed
but was never turned on. That is a metric about the *method*, not the code.

### It is measured

The original write-up of this loop ended on an honest gap: *"the improvement
is observable but not yet quantified."* It has since been quantified, with a
held-fixed A/B and a blind judge that was not the generating model:

| Condition | Defect reproduction rate |
|---|---|
| Baseline, covered tasks | 50% |
| **With the layer, covered tasks** | **6%** |
| Baseline, tasks where it had already failed | 75% |
| **With the layer, same tasks** | **8%** |
| React-specific gap after seeding | **0%** |

And the most useful finding is about the misses: **every remaining failure
was a coverage gap** — a lesson that had never been recorded — which means
**the check doubles as a detector for what the canon is missing.** That is
the detector argument from [frameworks.md](frameworks.md) turned on the
method itself: "lightest mechanism that holds" needs something that tells you
when it stops holding, and here the mechanism reports its own blind spots.

### The loop closes on this platform

Quartzose contributes nine **org-scoped** eval-integrity notes to the shared
layer — judge crashes reported as scores, judge-equals-generator mirrors,
missing stage-attribution cross-tabs, unequal budgets between compared
systems, and tools that silently returned nothing.

Those are the lessons in [design-provenance.md](design-provenance.md), the
ones that cost seven evaluation runs to learn. They are no longer a story
about this project. They are typed notes that get read aloud to an agent
before it starts any evaluation work **in any repository connected to the
layer** — including repositories that don't exist yet.

That is the whole argument for the sixth surface: the first five make a
lesson durable within a repo; this one makes it durable across an
organization. **A mistake gets paid for once.**

---

## Part 4 — Continuous improvement: proving the loop works

The loop makes a compounding claim — *every iteration compounds quality and
prevents drift.* For a long time that was **intuition, not data**, and it's
worth being precise about how uncomfortable that is:

> *"If someone asks 'prove your encoding loop actually improves quality more
> than any other discipline would', the honest answer right now is: **'I
> can't, but the code shows the gates are in place and the rules are
> encoded.'** That's not nothing. But it's not measurement either."*

### What "working" would even mean — three separable claims

**Claim 1 — encoded rules eliminate a class of defect.** Measure violations
*caught at each tier* over time. If the loop works, the shape is a
**migration**: Tier 1 (a human flagged it in review) falls toward zero, Tier
2/3 dominate for a while, then Tier 3 stabilizes and Tier 2 drops too —
because nothing reaches review anymore.

**Claim 2 — encoded rules prevent regressions.** The hard one, because *by
definition you cannot observe the regression that didn't happen.* The
closest proxy is how often the gate **fires**: many times during shakedown,
then declining toward zero as the rule is internalized.

**Claim 3 — the method compounds.** Proxy with quarter-over-quarter deltas
in encoded-rule count, the backlog of deferred encodings (should grow, then
shrink as they're pulled forward), and — the most diagnostic one — **mean
time from "finding emerges" → "rule encoded at the smallest surface" →
"rule promoted to a mechanical gate."** If the method is healthy,
time-to-encode shortens and time-to-promote stabilizes.

### The always-green gate — and a real tension

A gate that never fires looks like dead weight. It isn't:

> *"An always-green gate is mistaken for 'we could remove this' by people who
> don't understand that **prevention is invisible**. Same trap as disabling
> fire alarms because there hasn't been a fire."*

This sits in genuine tension with the "not earning its cost" removal
discipline in [frameworks.md](frameworks.md), and the tension is worth
resolving explicitly rather than letting both rules float:

- A **stage** earns removal when its *outcome* contribution is
  indistinguishable from its absence — you can A/B it, and nothing moves.
- A **gate** earns retention precisely when its fire count declines to zero,
  because that decline *is* the evidence it worked.

Same discipline, opposite reading, and the difference is whether the
mechanism is producing value or *preventing* loss. Confusing the two is how
teams delete the thing that was holding.

### Why it's hard to measure honestly

Five problems, all of which apply to anyone making this claim:

1. **No baseline.** Encoding started on day one — there is no
   pre-encoding-loop version of the codebase to compare against.
2. **Confounding variables.** Quality improves for many reasons: the team
   learns, the codebase matures, the models get better.
3. **Selection bias.** You only measure what you instrumented; rules encoded
   before measurement began are invisible.
4. **The "everything's fine" problem.** When gates work, nothing happens, and
   absence-of-incident isn't a metric without a counterfactual.
5. **Cost of measurement.** Instrumentation isn't free — every measured rule
   needs tagging, and per-PR attribution changes how review works.

### The four approaches, cheapest first

| | Approach | Cost | What it buys |
|---|---|---|---|
| A | **Audit log** — date encoded, surface, tier, subsequent promotions | Markdown, no tooling | Correlation and the promotion timeline. The right first move. |
| B | **Ablation test bed** — same task, two canon states (with the rule / with it removed), compare outputs | API calls, batchable | **Causation**, if controlled |
| C | **PR history mining** — retro-tag violations from the archive | Lots of cleanup, lossy | A rough trend |
| D | **Formal eval suite** — benchmark tasks with mechanical acceptance criteria, run against current vs. ablated canon | Expensive | A proper before/after |

### The gap got closed by running approach B

The follow-up post I'd sketched was going to be titled *"I can't prove the
encoding loop works (and that's a problem)."* It didn't need writing, because
the sixth surface made approach B tractable: a **held-fixed A/B** — the same
tasks, the same model, the knowledge layer present or absent, graded by a
**blind judge that was not the generating model** (the judge-independence
rule from the evaluation work, applied to the method itself).

**Defect reproduction: 50% → 6% on covered tasks; 75% → 8% on tasks where
the baseline had already failed.**

And the finding that matters more than the headline: **every remaining
failure was a coverage gap** — a lesson that had never been recorded. Which
converts the measurement from a report card into an instrument. **The check
tells you what the canon is missing.**

That is the whole arc the method is supposed to produce, run on itself:
name the claim, admit you can't prove it, design the measurement, build the
thing that makes the measurement possible, run it, and let the misses
become the next round of work.

> **Compound the method. Pick whatever harness fits.**

The surfaces are named after one toolchain, but nothing here depends on it —
the same five surfaces exist for any agent that loads instructions from a
repo, and the sixth is a store the tooling talks to. **It's a method, not a
harness.** The harness is replaceable; the loop is the asset.

---

## Why the symmetry matters

Note the shape: constitution ≈ contract, hooks ≈ the pre-execution gate,
memory ≈ the audit trail, skills ≈ allowlisted tools. The
[security model](security.md) argues that agent safety is *reasoning about
every action against a contract, enforced at the action boundary* — and the
development environment practices it on itself. The method isn't "use AI to
code faster." It's **run every agent — including the one building the
system — inside an engineered harness with rules it cannot forget and
actions it cannot take.**

The symmetry runs deeper than the analogy, because the two harnesses share
their most important rule. The runtime harness will not let a tool call
proceed when the judging layer is unreachable; the knowledge layer will not
report "no lessons apply" when it cannot reach the lessons; the eval harness
will not print a quality score when too many cases failed. All three are the
same sentence:

> **Silence is not safety. A check that reports "clean" while broken is
> worse than no check at all.**

That rule was learned once, at real cost, and then encoded — in a hook, in a
gate, in a harness, and in a typed note that will be read to the next agent
before it writes its first line.
