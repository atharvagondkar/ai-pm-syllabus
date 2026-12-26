---
title: Contextual retrieval and compression deep dive
group: TRACK B — AI Product Management (core to frontier)
order: 134.3
---
# Contextual retrieval and compression deep dive
> Split page from 0134: chunk contextualisation at indexing, evidence compression at query time.
## Thesis: what this is and why it decides products

Contextual retrieval enriches chunks with document/section context before indexing so orphaned chunks match relevant queries; contextual compression extracts query-relevant spans after retrieval so generation sees signal-dense evidence. Anthropic reported large retrieval-failure reductions combining contextual embeddings, contextual BM25, and reranking. Both techniques trade indexing/query compute for quality and must be evaluated for fidelity — compression especially can drop qualifiers.

## Core concepts, in the order you should reason about them

### 1. Orphaned chunk problem

Chunks like 'the limit is 5%' lack entity/topic context; embeddings and BM25 cannot match queries naming the product. Contextualisation prepends generated or structural context situating the chunk.

### 2. Context generation

LLM-generated chunk context from whole document (Anthropic approach) or structural breadcrumbs (title/section path). LLM context richer, indexing cost higher; prompt caching makes document-level generation economical.

### 3. Contextual embeddings + BM25

Enriched text embedded and lexically indexed; both retrievers benefit. Combined with reranking, compounding gains reported. Re-indexing migration budgeted.

### 4. Query-time compression

Extract relevant spans/sentences from retrieved chunks, or summarise with query focus. Token/distraction reduction versus qualifier-loss risk; citations preserved to source spans.

### 5. Fidelity evaluation

Retrieval recall gains, answer accuracy, citation support, qualifier-case accuracy. Compression judged on downstream fidelity, not token saving alone.

### 6. Cost engineering

Indexing-time LLM calls per chunk amortised over queries; compression small models at query time. Volume and corpus churn decide payback.

## The mathematics that matters

$$
\text{chunk}'=\text{context}(\text{doc},\text{chunk})+\text{chunk}, \qquad \text{payback}=\frac{\Delta\mathrm{Acc}\times N_q\times C_{\text{error}}}{C_{\text{reindex}}}
$$

Contextualisation is an indexing investment repaid per query. High query volume and stable corpora favour it; rapid churn raises re-indexing cost.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Contextual retrieval and compression deep dive diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Generate chunk</tspan><tspan x="98" dy="16">context</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Re-index embeddings</tspan><tspan x="288" dy="16">+ BM25</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Retrieve + rerank</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Compress evidence</tspan><tspan x="668" dy="16">spans</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Verify citation</tspan><tspan x="858" dy="16">fidelity</tspan></text></svg><figcaption>Contextual retrieval and compression deep dive — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): contextual retrieval re-index

Hypothetical: orphan-chunk failures 18% of retrieval misses. LLM contextualisation of 2.1M chunks with prompt caching, re-index embeddings+BM25, reranking retained. Recall@10 88%→94%, answer accuracy 86%→91%, indexing cost recovered in error reduction within a quarter at query volume. Compression top-6 chunks to relevant spans: tokens −42%, accuracy neutral, qualifier subset monitored.

## Code sketch

```python
for chunk in chunks:
    ctx = llm_contextualise(document, chunk)   # cached document prompt
    enriched = ctx + "\n" + chunk.text
    embed_index.add(enriched, meta=chunk.meta) # citation still to chunk
    bm25_index.add(enriched, meta=chunk.meta)
# Query time: retrieve enriched, rerank, compress spans, cite originals.
```

Enrich for retrieval, cite originals, compress with fidelity checks.

## Trade-offs at a glance

| Technique | Stage | Trade-off |
|---|---|---|
| LLM contextualisation | Indexing | Cost for recall gain |
| Structural breadcrumbs | Indexing | Cheaper, less rich |
| Span compression | Query time | Qualifier-loss risk |
| Summary compression | Query time | Fidelity risk higher |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Recall@k before/after contextualisation | Indexing investment evidence | Assuming published gains transfer |
| Answer accuracy + citation fidelity | Downstream value | Retrieval-only metrics |
| Qualifier-case accuracy under compression | Compression safety | Token saving alone |
| Re-index cost vs query volume payback | Economics | Quality-only adoption |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Recall@k before/after contextualisation, Answer accuracy + citation fidelity, Qualifier-case accuracy under compression watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Contextualising without eval.** Indexing spend, unknown gain. Labelled recall comparison.
- **Compression dropping exceptions.** Confident incomplete answers. Qualifier evals.
- **Citation to enriched text.** Provenance confusion. Cite original chunks.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse contextualising without eval in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Fund contextual re-indexing where orphan failures measured.
- Require compression fidelity evals including qualifiers.
- Budget re-indexing in corpus/model change plans.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Diagnose orphan-chunk failure share.
2. Pilot contextualisation on corpus subset; recall comparison.
3. Re-index with caching economics; rerank retained.
4. Compression with fidelity gates.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Recall@k before/after contextualisation, Answer accuracy + citation fidelity, Qualifier-case accuracy under compression by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: Contextual retrieval mechanism?** A: Prepend chunk-situating context before embedding/BM25 indexing; orphaned chunks become findable.

**Q2: Compression risks?** A: Qualifier/exception loss; fidelity evals and citation preservation.

**Q3: Payback calculation?** A: Accuracy gain × volume × error cost versus re-indexing cost.

## Practice problems (with solutions)

**P1.** Recall 88→94% after contextualisation, re-index cost high, volume low. Decision? **Solution:** Payback may fail; pilot subset, structural breadcrumbs cheaper.

**P2.** Compression tokens −42%, qualifier accuracy −5pt. Ship? **Solution:** No without qualifier-preserving redesign.

**P3.** Enriched chunk retrieved, citation target? **Solution:** Original chunk with provenance; context is retrieval aid.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Generate chunk context → Re-index embeddings + BM25 → Retrieve + rerank → Compress evidence spans → Verify citation fidelity — naming the metric watched at each stage (Recall@k before/after contextualisation, Answer accuracy + citation fidelity, Qualifier-case accuracy under compression), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for contextual retrieval and compression deep dive on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for contextual retrieval and compression deep dive from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about contextual retrieval and compression deep dive to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Contextualise chunks for retrieval; cite originals.
- Compression judged on fidelity, not tokens.
- Indexing investment repaid per query; measure payback.

## Sources

- Anthropic, Contextual Retrieval — https://www.anthropic.com/engineering/contextual-retrieval
- Lewis et al., RAG (2020) — https://arxiv.org/abs/2005.11401
- LangChain retrieval documentation — https://python.langchain.com/docs/concepts/retrieval/
