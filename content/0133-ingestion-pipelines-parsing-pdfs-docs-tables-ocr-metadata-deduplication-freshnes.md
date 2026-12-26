---
title: Ingestion pipelines for RAG
group: TRACK B — AI Product Management (core to frontier)
order: 133
---
# Ingestion pipelines for RAG
> Parsing, OCR, metadata, deduplication, freshness, deletions: where enterprise RAG actually succeeds.
## Thesis: what this is and why it decides products

Ingestion is the unglamorous majority of RAG quality: parsing PDFs and Office documents without destroying structure, OCR for scans, table extraction, metadata and permission capture, deduplication and version supersession, freshness pipelines, and deletion propagation. Retrieval and generation get the demos; ingestion determines whether the right, current, authorised content exists in the index at all. Enterprise corpora are hostile — scanned contracts, nested tables, tracked changes, duplicate versions across drives — and every ingestion defect becomes a confident wrong answer downstream. Treat ingestion as a data product with quality metrics, SLOs, and owners, not a one-time script.

## Core concepts, in the order you should reason about them

### 1. Parsing fidelity

PDFs encode layout, not structure: headings, columns, footnotes, headers/footers must be reconstructed. Modern parsers and document-AI models recover reading order, sections, and tables with varying fidelity by document class. Measure parse quality on your document types — extraction accuracy, table structure retention — before choosing tools.

### 2. OCR and scanned documents

Scans, faxes, photographed forms need OCR with language coverage, confidence scores, and low-confidence routing to human review or better engines. OCR errors on numbers and names are retrieval poison: the chunk exists but never matches queries. Track OCR confidence distribution by source.

### 3. Tables and structured content

Financial statements, fee schedules, eligibility matrices: table extraction preserving row/column/header relationships, merged cells, footnotes. Represent tables for both retrieval (row chunks with headers) and answering (structured values). Table extraction accuracy is a headline ingestion metric in finance.

### 4. Metadata and permission capture

Source, owner, version, effective dates, region, document type, access-control lists captured at ingestion and attached to every chunk. Metadata quality caps filtering, freshness, citation, and permission-aware retrieval. ACLs must sync as permissions change, not only at first ingest.

### 5. Deduplication and version supersession

Near-duplicate versions across drives and email attachments pollute retrieval with contradictory content. Content hashing, near-duplicate detection, canonical-version selection, and supersession links keep the index authoritative. Answering from a superseded policy is an ingestion failure, not a model failure.

### 6. Freshness pipelines

Change detection, incremental re-indexing, index-lag SLOs per source criticality. Batch nightly may suit manuals; pricing/policy changes need minutes. Freshness is measured end-to-end: source update to searchable, with alerts on lag breaches.

### 7. Deletions and retention

Deleted source documents must disappear from indexes, caches, and derived stores within policy windows — verified by canary documents and deletion audits. Retention schedules and legal holds interact: ingestion must respect both, with evidence.

### 8. Ingestion quality metrics

Parse success rate, extraction accuracy by document class, OCR confidence, metadata completeness, duplicate rate, index lag, deletion propagation time. Dashboards per source; quarantine queues for failed documents instead of silent drops.

## The mathematics that matters

$$
\text{answerable corpus}=\text{parsed}\times\text{current}\times\text{authorised}\times\text{findable}, \qquad \text{index lag}=t_{\text{searchable}}-t_{\text{source update}}
$$

Each factor multiplies: 95% parse success, 90% currency, 98% permission correctness, 92% findability yields ~77% answerable corpus before ranking or generation. Ingestion metrics per factor localise investment better than end-to-end answer accuracy alone.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Ingestion pipelines for RAG diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Connect sources +</tspan><tspan x="98" dy="16">ACLs</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Parse / OCR /</tspan><tspan x="288" dy="16">extract tables</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Metadata + dedupe +</tspan><tspan x="478" dy="16">version</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Chunk + embed +</tspan><tspan x="668" dy="16">index</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Freshness + deletion</tspan><tspan x="858" dy="16">SLOs</tspan></text></svg><figcaption>Ingestion pipelines for RAG — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): ingestion audit before model upgrade

Hypothetical: assistant accuracy stuck at 82% despite model upgrades. Ingestion audit: 11% of policy PDFs are scans with poor OCR (numbers garbled); fee tables extracted as flattened text (row–header links lost); three versions of key policies indexed, superseded ones ranking higher (more keyword-dense); ACL sync weekly, so revoked access persists days; index lag for policy updates averages 26 hours. Fixes: document-AI parsing with table structure, OCR confidence routing, canonical-version supersession, hourly ACL sync, 15-minute freshness pipeline for policy source. Accuracy 82%→92% on the same model and prompts. Ingestion was the product; the model was fine.

## Code sketch

```python
# Ingestion pipeline sketch with quality gates
for doc in source.changed_since(watermark):
    parsed = parser.parse(doc)                 # structure, tables, OCR if scan
    if parsed.confidence < 0.85: quarantine(doc, parsed); continue
    meta = extract_metadata(doc)               # version, dates, ACL, owner
    if is_superseded(doc, meta): mark_superseded(old_version(doc))
    chunks = chunk(parsed, meta)               # breadcrumbs + permissions
    index.upsert(chunks); log_ingestion(doc, meta, parsed.confidence)
for deleted in source.deleted_since(watermark):
    index.delete(deleted.id); verify_absent(deleted.id)   # canary-checked
```

Quality gates, quarantine instead of silent drops, supersession, ACL-bearing chunks, verified deletions: ingestion as operated data product.

## Trade-offs at a glance

| Stage | Quality metric | Failure downstream |
|---|---|---|
| Parsing/OCR | Extraction accuracy, confidence | Unfindable or garbled content |
| Tables | Structure retention accuracy | Wrong fee/eligibility answers |
| Metadata/ACL | Completeness, sync lag | Permission leaks, filter failures |
| Dedupe/version | Duplicate rate, canonical correctness | Superseded-policy answers |
| Freshness/deletion | Index lag, propagation time | Stale answers, compliance breach |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Parse/OCR success and confidence by source | Ingestion quality localisation | End-to-end accuracy only |
| Metadata/ACL completeness and sync lag | Filtering/permission readiness | Assuming source metadata is clean |
| Index lag and deletion propagation | Freshness/compliance SLOs | Nightly batch for critical sources |
| Duplicate/superseded rate in index | Corpus authoritativeness | Contradictory retrieval results |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Parse/OCR success and confidence by source, Metadata/ACL completeness and sync lag, Index lag and deletion propagation watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Silent parse drops.** Failed documents vanish; users told 'no information'. Quarantine queues with owners.
- **Flattened tables.** Row–header meaning destroyed. Structure-preserving extraction, table evals.
- **Version pollution.** Superseded content outranks current. Canonicalisation and supersession filters.
- **ACL captured once.** Revoked access persists in index. Continuous ACL sync, permission audits.
- **Deletion without verification.** Erased documents still answer queries. Canary verification, propagation SLOs.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse silent parse drops in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Fund ingestion as a data product: quality metrics, SLOs, quarantine ownership per source.
- Require parse/table/OCR accuracy evidence on your document classes before tool selection.
- Specify freshness and deletion SLOs by source criticality in the PRD.
- Mandate ACL sync and permission audits; ingestion is a security boundary.
- Audit ingestion before approving model upgrades for quality problems.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Inventory sources, document classes, ACL models, update patterns.
2. Benchmark parsers/OCR/table extraction on representative documents.
3. Build pipeline with quality gates, metadata, dedupe, supersession.
4. Freshness/deletion pipelines with SLOs and canary verification.
5. Dashboards per source; quarantine review cadence.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Parse/OCR success and confidence by source, Metadata/ACL completeness and sync lag, Index lag and deletion propagation by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: Why does ingestion dominate RAG quality?** A: Retrieval cannot surface unparsed, stale, duplicated, or unauthorised content correctly. Answerable corpus multiplies parse, currency, permission, findability factors before generation begins.

**Q2: Table extraction approach?** A: Structure-preserving parsing, row chunks with repeated headers, structured values for answering, table-accuracy evals on finance documents.

**Q3: Freshness and deletion design?** A: Change detection, incremental indexing, lag SLOs by source criticality; deletion propagation verified by canaries across index and caches.

**Q4: Duplicate policy versions in index. Fix?** A: Near-duplicate detection, canonical version selection, supersession links and retrieval filters on effective version.

## Practice problems (with solutions)

**P1.** Parse 95%, current 90%, authorised 98%, findable 92%. Answerable corpus? **Solution:** $0.95\times0.90\times0.98\times0.92\approx77\%$ before ranking/generation.

**P2.** OCR confidence low on scanned contracts with amounts. Routing? **Solution:** Better OCR/document-AI, human review queue for low-confidence financial fields, confidence metadata on chunks.

**P3.** Policy updated, answers stale for a day. SLO design? **Solution:** Source-criticality freshness tiers; policy source minutes-level lag with alerts, not nightly batch.

**P4.** Deleted document still cited. Investigation? **Solution:** Deletion propagation across index/caches/derived stores; canary verification; audit trail.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Connect sources + ACLs → Parse / OCR / extract tables → Metadata + dedupe + version → Chunk + embed + index → Freshness + deletion SLOs — naming the metric watched at each stage (Parse/OCR success and confidence by source, Metadata/ACL completeness and sync lag, Index lag and deletion propagation), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for ingestion pipelines for rag on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for ingestion pipelines for rag from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about ingestion pipelines for rag to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Ingestion quality multiplies into every answer.
- Parse/tables/OCR measured on your document classes.
- Metadata + ACL sync are security infrastructure.
- Dedupe/supersession keep corpus authoritative.
- Freshness and deletion are SLOs with verification.

## Sources

- Anthropic, Contextual Retrieval — https://www.anthropic.com/engineering/contextual-retrieval
- Lewis et al., RAG (2020) — https://arxiv.org/abs/2005.11401
- Unstructured documentation — https://docs.unstructured.io/
- LlamaIndex ingestion documentation — https://docs.llamaindex.ai/
- Microsoft Document Intelligence documentation — https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/
