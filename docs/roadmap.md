# Roadmap

Everything here follows the platform's standing rule: **built behind a
flag, shipped when it wins its eval gate.** Items are listed with their
status and the gate they must clear.

## Structured facts layer — *built, gate pending*

Per-document structured extraction (parties, dates, governing law,
liability caps, survival clauses) with verbatim-quote verification, exposed
to the agent as a structured query tool. Corpus-wide comparison questions
become a single table read instead of a fan-out of vector searches.

*Gate:* a pre-registered set of corpus-wide comparison questions, agentic
mode with the facts tool vs without, same judge. Wins → ships as default;
loses → flag stays off.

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
