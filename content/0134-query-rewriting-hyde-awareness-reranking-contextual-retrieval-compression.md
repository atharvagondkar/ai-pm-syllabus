---
title: Query rewriting, HyDE, reranking, contextual retrieval
group: TRACK B — AI Product Management (core to frontier)
order: 134
---
# Query rewriting, HyDE, reranking, contextual retrieval
> Query-side and ranking-side quality levers between raw search and generation. Split: 0134a–0134c.
## Thesis: what this is and why it decides products

Between the user's raw question and the model's context sits a ranking pipeline that decides answer quality: query rewriting clarifies and expands intent, HyDE retrieves via hypothetical answers, hybrid search recalls candidates, rerankers impose precision, contextual retrieval enriches chunks so they match queries, and compression trims evidence to signal. Each lever trades latency and cost for recall or precision; applied blindly they add failure modes, applied with labelled evaluation they compound. This page maps the pipeline; split pages 0134a–0134c go deep on rewriting/HyDE, reranking, and contextual retrieval/compression.

## Core concepts, in the order you should reason about them

### 1. Query rewriting

LLM or rules transform user queries: resolve pronouns from conversation, expand acronyms, add synonyms, decompose multi-part questions, generate sub-queries. Rewriting fixes underspecified queries; it can also drift intent. Evaluate retrieval recall with and without rewriting, by query type; keep original query in the mix.

### 2. HyDE: hypothetical document embeddings

Generate a hypothetical answer document, embed it, retrieve by similarity to real documents — bridging vocabulary gap between questions and documents. Helps when query/document phrasing diverges; hurts when hypothetical content hallucinates wrong specifics that retrieve confidently wrong passages. Awareness-level technique: test before adopting.

### 3. Candidate generation: recall stage

Hybrid lexical+dense retrieval over-fetches candidates (top-50/100) optimising recall. Everything downstream can only reorder what this stage surfaces. Recall@50 is the ceiling metric; precision work belongs to reranking.

### 4. Reranking: precision stage

Cross-encoder rerankers score query–chunk pairs jointly, far more accurately than embedding similarity, at per-pair compute cost. Rerank top-30 to top-4 for context: precision up, distraction down, tokens down. Reranker model choice and candidate depth tune the latency/quality frontier.

### 5. Contextual retrieval

Prepend chunk-specific context (document title, section, summary of surrounding content) before embedding and BM25 indexing, so orphaned chunks match queries they should answer. Anthropic reports substantial retrieval-failure reductions combining contextual embeddings, contextual BM25, and reranking. Indexing cost rises; query-time quality pays.

### 6. Contextual compression

After retrieval, extract only query-relevant spans from chunks before generation: less distraction, fewer tokens, sharper citations. Compression can drop qualifying context ('except for…') — evaluate answer accuracy and citation fidelity, not just token saving.

### 7. Pipeline latency budgeting

Rewriting (LLM call), retrieval, reranking, compression each add latency. Parallelise where possible, use small models for rewriting/compression, cache rewrites for repeated queries. Budget total pipeline latency per surface; quality levers that break latency budgets get removed by the business.

### 8. Evaluating the pipeline stage-wise

Recall after candidate generation, precision after reranking, answer accuracy after compression: stage metrics localise regressions. End-to-end-only evaluation cannot attribute gains or losses to levers.

## The mathematics that matters

$$
\text{recall@}K \xrightarrow{\text{rerank}} \text{precision@}k \xrightarrow{\text{compress}} \text{signal density}, \qquad \mathrm{Acc}_{\text{answer}}\le \text{recall@}K
$$

The pipeline narrows: high-recall candidate generation, high-precision reranking, high-density compression. Answer accuracy ceilings at candidate recall. Each stage's metric must be measured separately; optimising a later stage cannot recover earlier-stage misses.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Query rewriting, HyDE, reranking, contextual retrieval diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Rewrite / expand</tspan><tspan x="98" dy="16">query</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Hybrid candidate</tspan><tspan x="288" dy="16">recall</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Rerank for precision</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Compress evidence</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Generate with</tspan><tspan x="858" dy="16">citations</tspan></text></svg><figcaption>Query rewriting, HyDE, reranking, contextual retrieval — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): pipeline levers measured stage-wise

Hypothetical: policy assistant, 1,000 labelled queries. Baseline dense top-4: recall@4 81%, answer accuracy 79%. Hybrid top-50 recall: 93%. Rerank to top-4: precision@4 up, answer accuracy 88%. Contextual retrieval re-index: candidate recall@50 93%→96%, accuracy 90%. Query rewriting for conversational follow-ups (30% of traffic): that segment accuracy +7 points. Compression: tokens/query −38%, accuracy neutral. HyDE tested: +0.4pt overall, −2pt on identifier queries — rejected for this corpus. Total: 79%→90% accuracy, latency +220ms p95 within budget. Each lever earned its place by stage metric; one was rejected by evidence. That is pipeline engineering.

## Code sketch

```python
def retrieve(query, history, user):
    q = rewrite(query, history)              # resolve pronouns, expand acronyms
    cands = hybrid_search([query, q], k=50, filters=perm(user))  # recall stage
    ranked = reranker.rerank(q, cands)[:6]  # precision stage
    evidence = compress(q, ranked)           # signal density, keep citations
    log_stage_metrics(query, cands, ranked, evidence)
    return evidence
```

Original plus rewritten query, permission-filtered hybrid recall, rerank, compress, stage logging. HyDE slots in as an alternative candidate generator where evaluation justifies it.

## Trade-offs at a glance

| Lever | Stage | Trade-off |
|---|---|---|
| Query rewriting | Pre-retrieval | Intent drift risk, LLM latency |
| HyDE | Candidate generation | Hallucinated specifics retrieve wrongly |
| Hybrid search | Recall | Index complexity |
| Reranking | Precision | Per-pair compute latency |
| Contextual retrieval | Indexing | Indexing cost for recall gain |
| Compression | Pre-generation | Qualifying context loss |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Recall@K candidate stage | Pipeline ceiling | End-to-end only |
| Precision@k after rerank | Context quality | Recall without precision |
| Answer accuracy + tokens after compression | Compression value | Token saving without fidelity |
| Pipeline latency p95 by stage | Budget adherence | Quality levers breaking UX |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Recall@K candidate stage, Precision@k after rerank, Answer accuracy + tokens after compression watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Reranking a low-recall candidate set.** Precision over misses. Fix candidate recall first.
- **Rewriting drift.** Expanded query answers a different question. Keep original query; eval by query type.
- **HyDE on identifier queries.** Hypothetical specifics retrieve wrong documents. Test per query class; hybrid lexical protects.
- **Compression dropping qualifiers.** Exceptions and conditions lost. Fidelity evals with qualifier cases.
- **Latency-blind pipeline growth.** Levers accumulate past UX budget. Stage latency budgets, small models, caching.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse reranking a low-recall candidate set in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Require stage-wise metrics (recall, precision, answer accuracy, latency) for pipeline changes.
- Fund contextual retrieval re-indexing where orphaned chunks are a measured failure class.
- Test HyDE and rewriting per query class; reject levers that do not earn latency.
- Budget pipeline latency per surface in the PRD.
- Keep permission filtering inside candidate generation, before reranking.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Label query set; measure baseline stage metrics.
2. Hybrid candidate generation; verify recall ceiling.
3. Add reranking; tune candidate depth vs latency.
4. Contextual retrieval and rewriting where diagnostics point.
5. Compression with fidelity evals; stage dashboards in production.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Recall@K candidate stage, Precision@k after rerank, Answer accuracy + tokens after compression by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: Reranking vs embedding similarity?** A: Embeddings compare precomputed vectors cheaply for recall; cross-encoder rerankers jointly score query–chunk pairs for precision at compute cost. Recall stage then precision stage.

**Q2: What is HyDE and when does it hurt?** A: Embed a hypothetical answer to retrieve real documents, bridging vocabulary gaps. Hurts when hallucinated specifics retrieve wrong passages, especially identifier queries.

**Q3: Contextual retrieval?** A: Prepend chunk-specific context before embedding/BM25 indexing so orphaned chunks match relevant queries; indexing cost for measured recall gains.

**Q4: Pipeline latency management?** A: Stage budgets, small models for rewrite/compress, caching, parallelisation; levers must earn their milliseconds.

## Practice problems (with solutions)

**P1.** Recall@50 93%, rerank precision high, accuracy 88%. Ceiling and gap? **Solution:** Ceiling 93%; 5-point gap is generation/compression/context — diagnose downstream stages.

**P2.** Rewriting helps follow-ups +7pt, hurts standalone −1pt. Design? **Solution:** Apply rewriting conditionally (conversational context present), keep original query in candidate mix.

**P3.** Compression saves 38% tokens, accuracy −0.2pt (noise). Ship? **Solution:** Yes if citation fidelity holds and latency improves; monitor qualifier-case segment.

**P4.** Reranker adds 180ms p95, +4pt accuracy, budget 250ms. Decision? **Solution:** Ship within budget; tune candidate depth to protect tail latency.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Rewrite / expand query → Hybrid candidate recall → Rerank for precision → Compress evidence → Generate with citations — naming the metric watched at each stage (Recall@K candidate stage, Precision@k after rerank, Answer accuracy + tokens after compression), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for query rewriting, hyde, reranking, contextual retrieval on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for query rewriting, hyde, reranking, contextual retrieval from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about query rewriting, hyde, reranking, contextual retrieval to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Recall stage, precision stage, density stage — measure each.
- Hybrid candidates → rerank → compress is the enterprise pipeline.
- Contextual retrieval fixes orphaned chunks at indexing time.
- Rewriting/HyDE earn place per query class or get rejected.
- Stage latency budgets protect UX.

## Sources

- Anthropic, Contextual Retrieval — https://www.anthropic.com/engineering/contextual-retrieval
- Gao et al., HyDE (2022) — https://arxiv.org/abs/2212.10496
- Nogueira & Cho, Passage Re-ranking with BERT (2019) — https://arxiv.org/abs/1901.04085
- Karpukhin et al., DPR (2020) — https://arxiv.org/abs/2004.04906
- LangChain retrieval documentation — https://python.langchain.com/docs/concepts/retrieval/
