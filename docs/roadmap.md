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
mean 3.11 → 3.79; **median latency 88.9s → 47.9s**, which inverts the
earlier "agentic costs 2× latency" result, because a table read replaced a
vector sweep. The other three cases sit inside judge noise and are recorded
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

## Identity-aware access — *designed, pattern borrowed*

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
