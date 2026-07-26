# Document Understanding

![The extraction ladder](../assets/ingestion-pipeline.png)

Enterprise documents are hostile to naive ingestion: contracts bury the
operative clause in an exhibit, 10-Ks put the answer in a table, and half of
what an org actually holds is a scan of a fax of a signature page. The
ingestion layer is built as a **ladder of extraction strategies** — pick the
cheapest rung that preserves the structure your questions need.

## What ingestion produces

Every document, regardless of extraction rung, lands in the same three
representations:

1. **Hybrid chunks** — table-atomic chunks, each embedded twice (dense
   semantic + BM25 lexical) into one index point.
2. **Entity payloads** — parties, dates, and document types indexed as
   pre-filters, because identity questions need filtering, not similarity.
3. **Structured facts** — one row per document (parties, effective dates,
   governing law, liability caps, survival clauses, …), each field backed by
   a **verbatim quote verified against the source text**. A field that can't
   be quoted is stored as NULL, never guessed. This is what turns
   corpus-wide comparison questions into a single structured read.

## The table problem, stated plainly

Flat-text extraction destroys tables — and with them, every numeric lookup
("revenue in fiscal 2023", "the fee schedule in Exhibit B"). A RAG system
ingesting flattened financials doesn't answer those questions *badly*; it
has literally nothing to retrieve. Table preservation is therefore an
ingestion-time decision, and the most consequential one in the pipeline.

## The extraction ladder

### Rung 1 — Structure-preserving parsing (digital-native documents)

For born-digital PDF/HTML/DOCX, a layout-aware parser recovers structure
without any vision model. **[Docling](https://github.com/docling-project/docling)**
(IBM, open source) is the reference choice: its table-structure model
reconstructs row/column topology and emits markdown tables that survive
chunking. Runs entirely local — no data leaves the building — and it's the
platform's default extractor seam.

*Use when:* documents are digital-native and table recovery is the goal.
*Cost:* CPU-only, pennies. *Residency:* fully local.

### Rung 2 — Vision-language OCR (scans and degraded documents)

When the source is pixels, a vision-language model reads the page like a
person does. **[olmOCR](https://olmocr.allenai.org)** (Allen Institute for
AI) is the standout open-weights option: a VLM-based pipeline purpose-built
for linearizing PDFs — complex layouts, multi-column text, tables — that
runs on a single GPU, so it stays inside your infrastructure. This is the
rung for the "scan of a fax" tier of the corpus.

*Use when:* scanned or degraded input; data residency requirements.
*Cost:* one GPU, batch-friendly. *Residency:* fully local.

### Rung 3 — Hosted / agentic document extraction (highest fidelity)

Managed extraction services now run **agentic loops over the page**: detect
regions, extract, verify against the pixels, retry what failed, and emit
structured output with bounding-box grounding. Representative options:
**Landing AI's Agentic Document Extraction**, **Mistral OCR**, **Reducto**,
**LlamaParse**. These deliver the best results on the hardest documents
(dense tables, forms, mixed layouts) and return coordinates you can carry
into citations — at API cost and with data leaving your perimeter.

*Use when:* accuracy on hard documents beats residency concerns, or volume
is too low to justify GPU plumbing. *Cost:* per-page API pricing.
*Residency:* provider-dependent — a governance decision, not a technical one.

### Choosing a rung

| Situation | Rung |
|---|---|
| Digital-native, tables matter | 1 — Docling |
| Scans, on-prem requirement | 2 — olmOCR on your GPU |
| Hardest documents, hosted OK | 3 — agentic extraction API |
| Mixed corpus | Route per document: try rung 1, escalate on low-confidence output |

The extractor is a **pluggable seam** — rungs are configuration, not
rewrites, and a mixed corpus can route document-by-document.

## Representing tables once you have them

Extraction is half the problem; retrieval has to *find* the table and
generation has to *read* it.

- **Tables are atomic**: a table is never split across chunks.
- **Summary-embed, full-retrieve**: what gets embedded is a short natural-
  language summary of the table ("quarterly revenue by segment, FY21–FY23");
  what gets retrieved into context is the full markdown table. Embeddings
  are bad at grids of numbers; they're good at descriptions of grids.
- **Promote the load-bearing numbers**: figures that recur in questions
  (caps, fees, totals, dates) are promoted into the structured facts layer
  with their verbatim quotes — so the *retrieval* path never has to win for
  the most common numeric questions to be answerable.
