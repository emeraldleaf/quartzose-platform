# Roadmap

Everything here follows the platform's standing rule: **built behind a
flag, shipped when it wins its eval gate.** Items are listed with their
status and the gate they must clear.

## Structured facts layer — *shipped, gate passed*

Per-document structured extraction (parties, dates, governing law,
liability caps, survival clauses) with verbatim-quote verification, exposed
to the agent as a structured query tool. Corpus-wide comparison questions
become a single table read instead of a fan-out of vector searches.

*Gate — passed.* Five pre-registered corpus-wide comparison questions,
agentic-with-facts vs classic, independent judge (a different model family
from the generator), identical retrieval budget and reranker on both arms.

Two of five cases win with **no overlap between arms across repeated runs**
— both of them questions answerable from a populated column. Pooled judge
mean 3.11 → 3.79; **mean latency 56.9s → 47.8s across 91 traces**, which
softens but does not reverse the earlier "agentic costs 2x latency" result,
because a table read replaced a vector sweep. (An initial −46% figure taken
from five medians was **corrected** — a per-stage breakdown showed the gap
was roughly half that, and that reranking was 22% of the cost while
LLM-based grading was 36%.) The other three cases sit inside judge noise and are recorded
as unresolved rather than dressed up as ties.

Two findings worth more than the verdict. A single-run win/loss record was
**retracted** after repeating an arm against an unchanged system scored the
same case 3, 4, and 5 — at n=5 the judge's variance is the size of the
effect. And the tool was found to emit one context labelled with its own
name rather than the documents it read, so answers built from ten contracts
cited none of them; the blind evidence metric was a symptom of missing
provenance, and was fixed at the source.

## Table-aware ingestion — *designed, sequenced*

Wire the extraction ladder ([document-understanding.md](document-understanding.md))
into the default ingest path: structure-preserving parsing (Docling) for
digital-native documents, vision-language OCR (olmOCR) for scans, hosted
agentic extraction as the escalation rung. Tables become atomic chunks with
summary-embed / full-retrieve representation, and load-bearing figures are
promoted into the facts layer.

*Gate:* a numeric-lookup question set that flat-text ingestion cannot
answer at all — the cleanest kind of gate, since the baseline is zero.

## Reasoning guardrail — *designed*

The runtime defense harness's next layer (see [security.md](security.md)):
a sandboxed judging layer that reads the agent's reasoning and intended
action mid-flight, scores it against the agent contract, grades severity in
tiers rather than block/allow, and gates the tool call **before** it fires
— with audit / human-in-the-loop / block enforcement modes per agent
profile, and severity-gated alerts into engineering channels. Build vs
adopt (open-source SDKs in this space are maturing) is itself decided by
the gate.

*Gate:* an adversarial suite — injection attempts embedded in documents and
queries — measuring catch rate against the deterministic guards alone, at
acceptable added latency, with the judging layer itself surviving the same
injection attempts (principle 4: a hijackable guardrail is a relocated
breach, not a defense).

## Document-level authorization — *designed, and the gap that blocks real corpora*

![Three layers of access control](../assets/three-layers-of-access.png)

Today the platform is **all-or-nothing**: one shared API key, and no identity
in the request path. Every document in the index is visible to anyone who can
call the API.

That is fine for public filings and synthetic contracts. Point it at a real
document estate and it is the classic enterprise-RAG failure: the system
answers questions **using documents the asker cannot open**. Worse than an
ordinary leak, because the document never appears in the response — only its
contents, synthesised into prose. There is nothing for an access review to
catch.

### Scope: this layer authorizes, it does not authenticate

Three concerns, and only one of them belongs here:

| Layer | Question | Owner |
|---|---|---|
| Perimeter | Who may reach the service? | The edge — a BFF with OAuth2/PKCE, or an identity-aware proxy |
| **Data authorization** | **Which documents may *this identity* retrieve?** | **This platform — it cannot be delegated** |
| Action governance | What may the agent do once running? | The [agent contract](security.md) |

The middle row is the one that cannot move outward: **the ACL filter has to be
inside the query.** A gateway that authenticates perfectly still cannot stop a
vector store returning a chunk the caller should not see, because only this
service knows what is indexed and what labels it carries.

So the platform issues no tokens and runs no login flow. It **consumes a
verified identity** and filters on it.

**How identity arrives matters.** Trusted headers from a proxy are the easy
version and mean anything that can reach the port may impersonate anyone. A
**signed assertion the service verifies** (a JWT with group claims) costs
little more and removes the need to trust the network path.

### Labels are captured, never inferred

Access labels come from the source system — the ACL the document already has
in Drive, SharePoint, or object storage — copied onto each chunk at ingest.

**Never inferred from content.** A model guessing sensitivity is a guess, and
this is the one place in the platform where a guess is unacceptable. It is the
same rule as the facts layer's *no quote, no fact*: if it cannot be
established, it is not asserted.

### Enforcement is a pre-filter, never a post-filter

Retrieving top-k and then dropping unauthorized chunks breaks two things: the
caller silently receives less evidence with no signal that anything was
withheld, and existence is often still inferable. The filter belongs in the
query.

The mechanism already exists and is proven here — payload pre-filtering is
what the entity filter used. That was tried and dropped as quality-neutral;
this is not a quality optimization, it is a correctness requirement.

### The hard part: four evidence paths, not one

Every path that can produce evidence needs the same filter, and this
architecture has four:

1. **Vector retrieval** — a payload pre-filter on the query.
2. **`query_documents`** — a SQL read over the facts table. Bypasses the
   vector store entirely; needs the filter in its `WHERE` clause.
3. **`corpus_overview`** — aggregates the *whole* corpus. A direct
   enumeration leak: "which parties appear in more than one document" answers
   a question about documents the caller cannot read.
4. **The semantic cache** — keyed on query embedding, **not on identity**. One
   caller asks, the answer is cached; a second caller with narrower access
   asks something similar and gets a hit built from documents they cannot see.
   This one leaks *across* users and looks like a performance feature.

This is the same structural lesson as a retrieval metric going blind when a
second evidence path appeared: **adding an evidence path silently re-opens
every cross-cutting concern, and nothing reminds you.** Authorization,
provenance and evaluation all have this shape.

*Gate:* a document visible only to group A must be unreachable by a group-B
caller through **all four paths** — including a cache-warm repeat of a
question group A already asked. Anything less is a partial implementation
that reads as a complete one.

## Identity-aware access (the perimeter) — *designed, pattern borrowed*

Authentication today is **a single shared API key** — timing-safe compared,
auto-disabled when unset, and adequate for a small internal team. It cannot
answer the question a regulated deployment gets asked: *who reached this
agent on a given date, and who approved it.* A shared key makes that an
archaeology project rather than a query.

The plan is an **identity-aware proxy in front of the service**, taking the
pattern rather than inventing one: each route (API, UI, any future shell or
admin path) gets its own policy block, evaluated independently, with the
same identity check inside — one policy engine, several doors. Treating
those routes as separate problems is the failure mode worth designing
against: two auth mechanisms means two configs and two places to be wrong.

*Gate:* two behaviours, both demonstrable rather than argued.
**Attribution** — every request in the access log names an identity, so
"who reached it on this date" is one query. **Revocation latency** — revoke
an identity mid-session and the live session ends, measured between
keystrokes rather than in ticket SLAs. If a change takes effect only at the
next login, the mechanism has not been implemented, only configured.

**Scope, stated so it is not oversold:** this is the *door*, not the *room*.
It governs who reaches the agent and never what the agent does once running
— that is the [reasoning guardrail](security.md) above, and the two are
complements. Shipping a perimeter and calling agent security done is the
error the security model opens by naming.

## GPU serving profile — *profile exists, hardening*

A single-GPU deployment posture: vLLM-served open-weight generator,
GPU-hosted reranker, batch vision-OCR for ingestion — making eval iteration
and agentic mode economically free at org scale. The laptop and hosted
postures remain first-class; this adds the middle one.

## Corpus connectors — *exploratory*

Pull-based connectors (object storage, SharePoint/Drive-class sources) with
incremental re-ingestion — extending the same ladder and the same facts
extraction to living document sets rather than one-time corpus loads.
Deliberately last: connectors are commodity plumbing, and the platform's
value is what happens *after* the documents arrive.
