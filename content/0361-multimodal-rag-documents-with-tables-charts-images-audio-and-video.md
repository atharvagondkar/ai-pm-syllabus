---
title: Multimodal RAG: documents with tables, charts, images, audio and video
group: Latest — Dec 2026 update
order: 361
---

# Multimodal RAG: documents with tables, charts, images, audio and video

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Multimodal RAG retrieves evidence across media types — text, tables, charts, images, scanned documents, audio and video — and grounds generated answers in the relevant pieces, with citations appropriate to each modality. Ingestion must parse layout (which caption belongs to which figure, which table cell sits under which header), embed or transcribe non-text content, and preserve pointers back to pages, timestamps and regions so users can verify claims that came from a chart or a video segment, not just a paragraph.

## 2. Intuition
Real enterprise knowledge is not clean paragraphs. The decisive fact sits in a table footnote, a chart's inflection, a diagram label, a recorded call at minute 14, or a scanned signature page. Text-only RAG over such corpora answers from the surrounding prose and misses — or invents — the actual evidence. Multimodal retrieval treats every artefact as potentially decisive evidence, and the product challenge is proving it: a citation to "the chart on page 12" that highlights the right bars is trust; a paragraph citation for a number that came from a chart is theatre.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Layout & structure extraction | Tables, captions, headers, footnotes and reading order are recovered as structure, not flattened text. | See failure table in section 9 |
| Cross-modal retrieval | Text, image, audio-segment and video-segment evidence compete in one ranked set, or in federated indexes fused afterwards. | See failure table in section 9 |
| Modality-native citation | A claim points to a cell, region, page or timestamp the user can inspect, not merely to a nearby paragraph. | See failure table in section 9 |

### 3.1 Layout & structure extraction
Tables, captions, headers, footnotes and reading order are recovered as structure, not flattened text. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Cross-modal retrieval
Text, image, audio-segment and video-segment evidence compete in one ranked set, or in federated indexes fused afterwards. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Modality-native citation
A claim points to a cell, region, page or timestamp the user can inspect, not merely to a nearby paragraph. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Multimodal RAG: documents with tables, charts, images, audio and video diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Layout &amp; structure</tspan><tspan x="95" dy="15">extraction</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Cross-modal</tspan><tspan x="290" dy="15">retrieval</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Modality-native</tspan><tspan x="485" dy="15">citation</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Ingestion pipelines per modality: layout-aware PDF parsing extracting text blocks, tables (structure preserved as markdown/HTML or cell graphs), figures with captions; OCR for scans; image embeddings or vision-model descriptions for diagrams/photos; speech-to-text with speaker diarisation and timestamps for audio; scene/segment indexing for video. Retrieval may be unified (shared embedding space) or federated (per-modality indexes, fused rankings). Generation receives mixed evidence — text chunks, table structures, image inputs for vision-capable models, transcript segments — and must cite each claim to its source artefact and location.

```
groundedness by modality = supported claims / claims, sliced per modality
ingestion cost per doc = parsing + OCR/ASR + embedding + storage
citation precision = citations pointing at actual evidence / total citations
retrieval recall sliced by modality (table questions, chart questions…)
```

PM decisions: which modalities justify ingestion cost (transcribing 10,000 hours of calls versus indexing their summaries), fidelity choices (table as image to a vision model versus parsed structure), eval design per modality (question sets whose answers live only in charts/tables/timestamps), and citation UX per type — page highlights, table cell highlighting, audio/video timestamp deep-links. Permissions and freshness apply per artefact, complicated when one document contains mixed-sensitivity figures.

## 6. Deep mechanism: what experts actually manage
Ingestion is a compiler: each artefact is parsed into addressable evidence units with provenance (document, page, bounding box or time range, ACL, version). Tables keep row/column headers attached to every cell chunk; figures keep caption, axis labels and surrounding references; audio keeps diarised speaker turns; video keeps scene boundaries plus transcript. Retrieval then has two failure surfaces that must be measured separately: representation failure (the evidence unit never encoded the decisive fact) and ranking failure (it was encoded but not surfaced). Late-interaction or vision embeddings help diagrams, while parsed structure wins exact numeric lookup, so production systems usually index both representations of the same page and deduplicate by provenance at fusion time.

Retrieval quality is a systems property: corpus, parsing, indexing, ranking, synthesis and citation each cap the ceiling, and the binding constraint is rarely the generator. Expert practice measures each stage separately, slices by question type and evidence location, and prices ingestion and query-time compute against accuracy gained. The recurring PM error is buying a more capable model to compensate for evidence that never reached the context window.

## 7. Formal model (KaTeX)
$$
G_m=\frac{\text{supported claims from modality }m}{\text{all claims from modality }m},\quad C=\sum_m N_m c_m
$$

Groundedness must be sliced by modality m; total ingestion cost C sums units N_m times unit parse/embed cost c_m. An aggregate groundedness score can hide a broken chart slice.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: an engineering-standards assistant over 40,000 PDFs dense with tables and diagrams. Text-only RAG: 63% correct overall, but only 38% on table-lookup questions and 44% on diagram questions. Multimodal pipeline: layout parsing with table structure extraction, figure captioning plus image embeddings, page-region citations. Hypothetical result: 81% overall, table questions 78%, diagram questions 71%, ingestion cost USD 0.11/page one-time, query latency +400ms. Citation click-through rises because highlights land on the exact table rows. The remaining gap is scanned legacy drawings, where OCR quality caps everything — flagged as a corpus-digitisation decision, not a model problem.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical: 12,000 manuals, mean 38 pages = 456,000 pages. Layout parsing at USD 0.04/page = USD 18,240; vision embedding only the 18% of pages containing figures (82,080 pages at USD 0.06) = USD 4,925; table extraction on 31% of pages at USD 0.03 = USD 4,241. Total one-off USD 27,406, versus USD 54,720 to vision-embed every page at USD 0.12. If table questions are 22% of 900,000 queries/year and accuracy rises 38% to 78%, that is 79,200 additional correct answers for roughly USD 0.35 of ingestion per additional correct answer in year one — before query-time cost. Sensitivity: if figure pages are actually 45%, selective embedding saves far less and a uniform pipeline may win on operational simplicity.

## 9. Comparisons, trade-offs and failure modes
| Approach | Tables/charts | Images/video | Cost | Citation quality |
|---|---|---|---|---|
| Text extraction only | Structure lost | Ignored | Lowest | Paragraph-level |
| OCR + text RAG | Flattened text | Captions only | Low | Page-level |
| Layout-aware + table parsing | Structure preserved | Figure indexing | Medium | Cell/region-level |
| Vision-model over page images | Read visually | Native | High per query | Region if grounded |
| Full multimodal indexes | All modalities | Audio/video segments | Highest ingestion | Timestamp/region deep-links |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Flattened tables | **Flattened tables:** cells concatenated into word salad; numeric answers become guesswork. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Caption detachment | **Caption detachment:** figure retrieved without its caption or axis labels, misread confidently. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Citation mismatch | **Citation mismatch:** number sourced from a chart, citation points at nearby prose. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Ingestion-cost blowout | **Ingestion-cost blowout:** transcribing/embedding everything before proving users ask those questions. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Modality-blind evals | **Modality-blind evals:** aggregate score hides catastrophic chart/table performance. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Flattened tables:** cells concatenated into word salad; numeric answers become guesswork.
- **Caption detachment:** figure retrieved without its caption or axis labels, misread confidently.
- **Citation mismatch:** number sourced from a chart, citation points at nearby prose.
- **Ingestion-cost blowout:** transcribing/embedding everything before proving users ask those questions.
- **Modality-blind evals:** aggregate score hides catastrophic chart/table performance.

## 10. Decision table

| Situation | Expert move | Trap avoided |
|---|---|---|
| Evidence location unknown | Instrument question/evidence taxonomy first | Building the wrong modality pipeline |
| Recall@k low, groundedness high | Fix ingestion/ranking before model upgrade | Paying model prices for retrieval failures |
| Recall high, correctness low | Synthesis, context ordering, citation discipline | More retrieval volume worsening distraction |
| Accuracy up, cost/query up faster | Route by difficulty; cache stable prefixes | Unit economics invert at scale |

## 11. Code / artefact

```python
# Stage-wise measurement: never debug RAG from end-to-end score alone
def evaluate_rag(cases, retriever, generator, k=8):
    rows = []
    for case in cases:
        docs = retriever.search(case.question, k=k, acl=case.acl)
        recall = len(set(case.gold_doc_ids) & {d.id for d in docs}) / len(case.gold_doc_ids)
        answer = generator.answer(case.question, docs)
        rows.append({
            "slice": case.slice,                 # e.g. table / chart / multi-hop
            "recall_at_k": recall,
            "grounded": check_claims(answer, docs),      # per-claim support
            "citation_precision": check_citations(answer, docs),
            "correct": judge(case, answer),
            "cost_usd": answer.cost_usd,
            "latency_s": answer.latency_s,
        })
    return summarise_by_slice(rows)  # report worst slice, not only the mean
```

Treat this as a specification sketch: adapt names to your stack, but keep the invariants — slice-level reporting, version attribution, explicit gates and cost accounting are not optional extras.

## 12. PM decisions and metrics

| Metric | Why it matters | Review cadence |
|---|---|---|
| table-question accuracy | Directly tied to layout & structure extraction and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| chart-question accuracy | Directly tied to cross-modal retrieval and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| citation precision by modality | Directly tied to modality-native citation and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| ingestion USD/page | Directly tied to layout & structure extraction and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| parse failure rate by doc class | Directly tied to cross-modal retrieval and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Operating notes
Budget ingestion by modality with usage evidence: track which artefact types actually get retrieved and cited, and stop paying to transcribe or embed collections nobody queries. Sample parsing quality per document class — table structure accuracy, caption attachment, OCR error rate — because ingestion defects masquerade as retrieval failures downstream. Keep original artefacts addressable so citations can highlight regions and timestamps, and test those deep-links in evals. When new modalities are added, require modality-sliced question sets before launch claims are made about coverage.

## 14. Interview questions with model answers and follow-ups
**Q: How do you prioritise modalities?** A: Analyse where answers actually live in the corpus and what users ask; ingest expensive modalities only where question demand and evidence density justify cost.

**Q: Table as parsed structure or page image to a vision model?** A: Parsed structure for precise lookup/computation and cheap retrieval; vision for layout-heavy or scanned tables; often both, cross-checked.

**Q: How do citations work for video/audio?** A: Timestamped segments with deep-links to the moment, transcript excerpt shown, speaker identified where diarisation allows.

**Q: How do you evaluate multimodal RAG?** A: Question sets sliced by evidence modality, groundedness and citation precision per slice, against text-only baseline.

**Q: Biggest ingestion trap?** A: Losing layout relationships — captions, headers, footnotes — during parsing; retrieval cannot recover structure ingestion destroyed.

**Q: How do you attribute a wrong answer to retrieval versus generation?** A: Check whether gold evidence was in context: absent means ingestion/ranking; present but unused or misread means synthesis/context design. Report the split weekly; it decides where the next engineering month goes.

**Q: What is your stopping rule for added retrieval complexity?** A: Pre-commit accuracy-per-dollar and latency budgets per slice. When a technique's slice gain costs more than the value of a correct answer in that segment, stop and route around it.

**Q: How do permissions change your architecture?** A: Authorisation inside retrieval (pre-filter), never prompt instructions. Test with canary documents per tenant and measure quality parity for restricted users.

Follow-up discipline: expect the interviewer to change one variable — volume x10, stakes regulated, latency halved, budget cut — and re-run your arithmetic live. Practise stating assumptions first, then numbers, then the decision and its reversal trigger.

## 15. Practice problems with solutions
**Problem 1.** Recall@8 is 0.82 and synthesis accuracy given evidence is 0.93. Estimate end-to-end ceiling.

**Solution.** About 0.82 x 0.93 = 0.76, before citation/UX losses. Raising synthesis to 0.97 gains about 3 points; raising recall to 0.92 gains about 9 points. Fund retrieval first.

**Problem 2.** A technique lifts overall accuracy 2 points but table-question accuracy falls 6 points. Ship?

**Solution.** Not without slice analysis: if table questions are high-value or growing, the aggregate hides a regression in the segment that matters. Gate on worst-slice floors.

**Problem 3.** Ingestion cost doubles to add a modality used by 3% of queries. Justify or reject?

**Solution.** Compute cost per additional correct answer in that slice and compare with answer value and alternatives (on-demand parsing, summaries). Small slice plus high cost usually means selective ingestion.

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for multimodal rag and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 16. Cheat sheet
- Evidence lives in tables, charts, images, audio, video — ingest structure, not just text.
- Layout-aware parsing; preserve captions, headers, timestamps, regions.
- Citations must point at the actual artefact: cell, region, timestamp.
- Slice evals and groundedness by modality; aggregates lie.
- Spend ingestion budget where questions and evidence density justify it.
- Split the bundle: Layout & structure extraction; Cross-modal retrieval; Modality-native citation — own and measure each separately.
- Gate on slices and lower confidence bounds, not aggregates and point estimates.
- Quote cost per successful outcome at a latency/quality SLO, never raw attempt cost.

## 17. Mastery check
- Explain each sub-concept in section 3 without notes, with one failure example each.
- Reproduce the section 8.2 arithmetic with different inputs and state the sensitivity.
- Name the metric that would first reveal each failure in section 9, and its owner.
- State the expand/iterate/stop rule you would pre-commit for a pilot of this capability.

## Sources
- Lewis et al., Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks, NeurIPS 2020 (arXiv:2005.11401).
- Asai et al., Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection, ICLR 2024 (arXiv:2310.11511).
- Yan et al., Corrective Retrieval Augmented Generation, 2024 (arXiv:2401.15884).
- Sarthi et al., RAPTOR: Recursive Abstractive Processing for Tree-Organized Retrieval, ICLR 2024 (arXiv:2401.18059).
- Jeong et al., Adaptive-RAG: Learning to Adapt Retrieval-Augmented LLMs through Question Complexity, 2024 (arXiv:2403.14403).
- Hypothetical examples in this page are illustrative arithmetic, not reported customer results.
