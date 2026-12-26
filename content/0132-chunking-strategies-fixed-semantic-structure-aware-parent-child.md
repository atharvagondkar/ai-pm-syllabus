---
title: Chunking strategies
group: TRACK B — AI Product Management (core to frontier)
order: 132
---
# Chunking strategies
> Fixed, semantic, structure-aware, parent–child: chunking as retrieval quality engineering.
## Thesis: what this is and why it decides products

Chunking decides the unit of retrieval: too large and chunks dilute relevance and waste context; too small and they lose the context needed to answer. Strategy follows document structure and query shape — fixed-size with overlap as baseline, structure-aware splitting on headings/sections/tables, semantic chunking on topic shifts, parent–child designs that retrieve small and read large. Chunking interacts with embeddings, reranking, and context budgets as one system; it is tuned on labelled queries measuring recall and downstream answer accuracy, not chosen by round numbers. In enterprise corpora with policies, contracts, and tables, structure-aware chunking with metadata is usually where retrieval quality is won.

## Core concepts, in the order you should reason about them

### 1. Fixed-size with overlap

Split every N tokens with M overlap: simple, predictable, structure-blind. Overlap preserves boundary-spanning facts at storage cost. Baseline for homogeneous text; poor for structured documents where clauses, tables, and definitions have natural boundaries.

### 2. Structure-aware chunking

Split on document structure: headings, sections, clauses, list items, table rows with headers repeated. Chunks carry breadcrumb metadata (document, section path, version, effective date) that improves ranking, filtering, and citation. Requires parsing quality — structure extraction errors become retrieval errors.

### 3. Semantic chunking

Split where embedding similarity between adjacent sentences drops — topic boundaries. Adapts chunk size to content; costs embedding computation and threshold tuning; can produce erratic sizes. Useful for unstructured narratives, transcripts, and mixed-topic documents.

### 4. Parent–child (small-to-big) retrieval

Index small child chunks for precise matching; return larger parent context for answering. Decouples retrieval precision from context sufficiency. Variants: sentence-window retrieval, summary-indexed full documents. Storage and assembly complexity are the costs.

### 5. Chunk size and query shape

Factoid queries favour small precise chunks; synthesis queries need larger context. Measure recall and answer accuracy across sizes (256/512/1024 tokens) on labelled queries. Optimal size is corpus- and task-specific; vendor defaults are starting points for experiments.

### 6. Tables, lists, and special structures

Tables chunked naively lose row–header relationships; lists lose item context. Handle as structured units: row chunks with header context, table summaries plus cell-level retrieval, preserved markdown/HTML structure. Finance corpora are table-dense; table handling is a first-order quality feature.

### 7. Metadata enrichment per chunk

Title, section path, author, dates, version, permissions, entity tags attached to chunks enable filtering, ranking boosts, citation, and freshness control. Contextual enrichment — prepending document/section context to chunk text before embedding — measurably improves retrieval of otherwise orphaned chunks.

### 8. Chunking evaluation

Recall@k, answer accuracy, citation correctness across strategies and sizes; failure analysis on boundary-spanning facts and table questions. Re-chunking requires re-embedding: version chunking strategy with the index.

## The mathematics that matters

$$
\text{chunks}\approx\frac{T_{\text{corpus}}}{S-O}, \qquad \text{context cost/query}=k\times S_{\text{returned}}, \qquad \text{optimise } \mathrm{Acc}(S,\text{strategy})-\lambda\,\text{cost}
$$

Chunk size $S$ and overlap $O$ set index size; returned chunk size sets context cost. Parent–child designs break the trade-off by retrieving at small $S$ and returning parent context. Optimise measured answer accuracy minus cost across strategies — the curve, not convention, picks the size.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Chunking strategies diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Parse document</tspan><tspan x="98" dy="16">structure</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Chunk by strategy +</tspan><tspan x="288" dy="16">metadata</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Embed + index</tspan><tspan x="478" dy="16">(versioned)</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Evaluate recall +</tspan><tspan x="668" dy="16">answers</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Tune size/strategy</tspan><tspan x="858" dy="16">by corpus</tspan></text></svg><figcaption>Chunking strategies — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): chunking bake-off on policy corpus

Hypothetical: 40,000 policy documents, 900 labelled queries. Fixed 512/64: recall@10 86%, answer accuracy 84%. Structure-aware clause chunks with breadcrumbs: recall 91%, accuracy 89%. Parent–child (child 256, parent section): recall 92%, accuracy 91%, context tokens/query +35% versus structure-aware. Semantic chunking: recall 88%, accuracy 86%, highest indexing cost. Table questions: naive chunking 61% accuracy; row-chunks with repeated headers 88%. Decision: structure-aware parent–child for policies, special table handling, contextual enrichment with section path. Chunking delivered +7 accuracy points — more than the previous model upgrade — for indexing-pipeline work.

## Code sketch

```python
# Structure-aware parent-child chunking sketch
for section in parse_sections(doc):               # headings, clauses, tables
    parent = Chunk(text=section.text, meta=breadcrumb(doc, section))
    for child_text in split(section.text, size=256, overlap=32):
        child = Chunk(text=context_prefix(doc, section) + child_text,
                      parent_id=parent.id, meta=parent.meta)
        index.add(child)        # retrieve small...
# ...return parent context for answering, cite section breadcrumb.
```

Breadcrumbs, contextual prefixes, parent pointers, table-aware parsing: the metadata is as important as the split points.

## Trade-offs at a glance

| Strategy | Best for | Weakness |
|---|---|---|
| Fixed + overlap | Homogeneous text, baseline | Structure-blind boundaries |
| Structure-aware | Policies, contracts, manuals | Parsing quality dependence |
| Semantic | Narratives, transcripts | Cost, erratic sizes |
| Parent–child | Precision + context sufficiency | Storage/assembly complexity |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Recall@k + answer accuracy by strategy/size | Chunking quality evidence | Choosing size by convention |
| Table/boundary question accuracy | Structural failure detection | Aggregate hiding table failures |
| Context tokens per query | Cost of returned chunks | Recall without context cost |
| Citation correctness | Breadcrumb/metadata quality | Unverifiable answers |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Recall@k + answer accuracy by strategy/size, Table/boundary question accuracy, Context tokens per query watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Round-number chunk size, unmeasured.** 512 by habit, quality left unknown. Sweep sizes/strategies on labelled queries.
- **Tables shredded naively.** Row–header relationships lost. Structured table handling with header context.
- **Orphan chunks without context.** Chunk text meaningless alone ('the limit is 5%'). Contextual prefixes and breadcrumbs.
- **Overlap as cure-all.** Storage bloat, duplicate retrieval. Overlap sized by boundary-failure evidence.
- **Re-chunking without versioning.** Index inconsistency. Chunking strategy versioned with index and embeddings.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse round-number chunk size, unmeasured in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Fund chunking experiments on labelled queries before model upgrades; returns are often larger.
- Require structure-aware parsing and table handling for enterprise document corpora.
- Specify chunk metadata (breadcrumbs, version, permissions, dates) as product requirements.
- Evaluate answer accuracy and citation correctness, not recall alone.
- Version chunking with index; budget re-embedding on strategy change.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Audit document structures and query shapes.
2. Baseline fixed chunking; implement structure-aware + parent–child candidates.
3. Evaluate recall, answer accuracy, table/boundary subsets, context cost.
4. Add contextual enrichment and metadata; re-evaluate.
5. Version winning strategy; monitor retrieval failures by document type.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Recall@k + answer accuracy by strategy/size, Table/boundary question accuracy, Context tokens per query by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: How do you choose chunk size?** A: Empirically: sweep sizes/strategies on labelled queries measuring recall, answer accuracy, and context cost. Document structure and query shape set the candidates; data picks.

**Q2: Parent–child retrieval?** A: Index small chunks for precise matching, return larger parent context for answering — decoupling retrieval precision from context sufficiency.

**Q3: Why do table questions fail in RAG?** A: Naive chunking destroys row–header relationships. Row chunks with repeated headers, structured table representations, table-specific evals.

**Q4: What is contextual enrichment?** A: Prepending document/section context to chunk text before embedding so orphaned chunks retrieve correctly; measurable recall gains.

## Practice problems (with solutions)

**P1.** Corpus 50M tokens, chunk 512 overlap 64. Chunk count? **Solution:** $50M/(512-64)\approx111,600$ chunks before metadata/index overhead.

**P2.** Recall rises with smaller chunks, answer accuracy falls. Diagnosis? **Solution:** Retrieval precision up, context sufficiency down — parent–child design.

**P3.** Boundary-spanning facts missed. Options ranked? **Solution:** Structure-aware boundaries first, then overlap sized by evidence, then parent context.

**P4.** Semantic chunking costs 3x indexing, +1pt recall on narratives only. Decision? **Solution:** Apply selectively to narrative corpora; structure-aware elsewhere.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Parse document structure → Chunk by strategy + metadata → Embed + index (versioned) → Evaluate recall + answers → Tune size/strategy by corpus — naming the metric watched at each stage (Recall@k + answer accuracy by strategy/size, Table/boundary question accuracy, Context tokens per query), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for chunking strategies on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for chunking strategies from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about chunking strategies to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Chunking is retrieval quality engineering, tuned on labelled queries.
- Structure-aware + parent–child wins enterprise corpora.
- Tables need structured handling; orphans need contextual prefixes.
- Metadata (breadcrumbs/version/permissions) is half the value.
- Version chunking with index; re-embedding is the migration cost.

## Sources

- Anthropic, Contextual Retrieval — https://www.anthropic.com/engineering/contextual-retrieval
- Lewis et al., Retrieval-Augmented Generation (2020) — https://arxiv.org/abs/2005.11401
- LangChain text splitters documentation — https://python.langchain.com/docs/concepts/text_splitters/
- LlamaIndex node parser documentation — https://docs.llamaindex.ai/
- Thakur et al., BEIR (2021) — https://arxiv.org/abs/2104.08663
