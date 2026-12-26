---
title: Multimodal RAG: documents with tables, charts, images, audio and video
group: Latest — Dec 2026 update
order: 361
---
# Multimodal RAG: documents with tables, charts, images, audio and video

## Definition

Multimodal RAG retrieves evidence across media types — text, tables, charts, images, scanned documents, audio and video — and grounds generated answers in the relevant pieces, with citations appropriate to each modality. Ingestion must parse layout (which caption belongs to which figure, which table cell sits under which header), embed or transcribe non-text content, and preserve pointers back to pages, timestamps and regions so users can verify claims that came from a chart or a video segment, not just a paragraph.

## Intuition

Real enterprise knowledge is not clean paragraphs. The decisive fact sits in a table footnote, a chart's inflection, a diagram label, a recorded call at minute 14, or a scanned signature page. Text-only RAG over such corpora answers from the surrounding prose and misses — or invents — the actual evidence. Multimodal retrieval treats every artefact as potentially decisive evidence, and the product challenge is proving it: a citation to "the chart on page 12" that highlights the right bars is trust; a paragraph citation for a number that came from a chart is theatre.

## Diagram

```text
PDF/tables/charts/images/audio --> parse + embed per modality
        |
        v
multimodal index --> retrieve chunks+figures --> answer with sources
```

## How it works / Formal theory

Ingestion pipelines per modality: layout-aware PDF parsing extracting text blocks, tables (structure preserved as markdown/HTML or cell graphs), figures with captions; OCR for scans; image embeddings or vision-model descriptions for diagrams/photos; speech-to-text with speaker diarisation and timestamps for audio; scene/segment indexing for video. Retrieval may be unified (shared embedding space) or federated (per-modality indexes, fused rankings). Generation receives mixed evidence — text chunks, table structures, image inputs for vision-capable models, transcript segments — and must cite each claim to its source artefact and location.

```
groundedness by modality = supported claims / claims, sliced per modality
ingestion cost per doc = parsing + OCR/ASR + embedding + storage
citation precision = citations pointing at actual evidence / total citations
retrieval recall sliced by modality (table questions, chart questions...)
```

PM decisions: which modalities justify ingestion cost (transcribing 10,000 hours of calls versus indexing their summaries), fidelity choices (table as image to a vision model versus parsed structure), eval design per modality (question sets whose answers live only in charts/tables/timestamps), and citation UX per type — page highlights, table cell highlighting, audio/video timestamp deep-links. Permissions and freshness apply per artefact, complicated when one document contains mixed-sensitivity figures.

## Worked example

Hypothetical: an engineering-standards assistant over 40,000 PDFs dense with tables and diagrams. Text-only RAG: 63% correct overall, but only 38% on table-lookup questions and 44% on diagram questions. Multimodal pipeline: layout parsing with table structure extraction, figure captioning plus image embeddings, page-region citations. Hypothetical result: 81% overall, table questions 78%, diagram questions 71%, ingestion cost $0.11/page one-time, query latency +400ms. Citation click-through rises because highlights land on the exact table rows. The remaining gap is scanned legacy drawings, where OCR quality caps everything — flagged as a corpus-digitisation decision, not a model problem.

## Comparisons & trade-offs

| Approach | Tables/charts | Images/video | Cost | Citation quality |
|---|---|---|---|---|
| Text extraction only | Structure lost | Ignored | Lowest | Paragraph-level |
| OCR + text RAG | Flattened text | Captions only | Low | Page-level |
| Layout-aware + table parsing | Structure preserved | Figure indexing | Medium | Cell/region-level |
| Vision-model over page images | Read visually | Native | High per query | Region if grounded |
| Full multimodal indexes | All modalities | Audio/video segments | Highest ingestion | Timestamp/region deep-links |

## Failure modes & traps

- **Flattened tables:** cells concatenated into word salad; numeric answers become guesswork.
- **Caption detachment:** figure retrieved without its caption or axis labels, misread confidently.
- **Citation mismatch:** number sourced from a chart, citation points at nearby prose.
- **Ingestion-cost blowout:** transcribing/embedding everything before proving users ask those questions.
- **Modality-blind evals:** aggregate score hides catastrophic chart/table performance.

## Interview follow-ups

**Q: How do you prioritise modalities?** A: Analyse where answers actually live in the corpus and what users ask; ingest expensive modalities only where question demand and evidence density justify cost.

**Q: Table as parsed structure or page image to a vision model?** A: Parsed structure for precise lookup/computation and cheap retrieval; vision for layout-heavy or scanned tables; often both, cross-checked.

**Q: How do citations work for video/audio?** A: Timestamped segments with deep-links to the moment, transcript excerpt shown, speaker identified where diarisation allows.

**Q: How do you evaluate multimodal RAG?** A: Question sets sliced by evidence modality, groundedness and citation precision per slice, against text-only baseline.

**Q: Biggest ingestion trap?** A: Losing layout relationships — captions, headers, footnotes — during parsing; retrieval cannot recover structure ingestion destroyed.

## Operating notes

Budget ingestion by modality with usage evidence: track which artefact types actually get retrieved and cited, and stop paying to transcribe or embed collections nobody queries. Sample parsing quality per document class — table structure accuracy, caption attachment, OCR error rate — because ingestion defects masquerade as retrieval failures downstream. Keep original artefacts addressable so citations can highlight regions and timestamps, and test those deep-links in evals. When new modalities are added, require modality-sliced question sets before launch claims are made about coverage.

## Cheat sheet

- Evidence lives in tables, charts, images, audio, video — ingest structure, not just text.
- Layout-aware parsing; preserve captions, headers, timestamps, regions.
- Citations must point at the actual artefact: cell, region, timestamp.
- Slice evals and groundedness by modality; aggregates lie.
- Spend ingestion budget where questions and evidence density justify it.
