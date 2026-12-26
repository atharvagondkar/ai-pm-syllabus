---
title: Retrieval metrics deep dive: recall, precision, ranking
group: TRACK B — AI Product Management (core to frontier)
order: 144.1
---
# Retrieval metrics deep dive: recall, precision, ranking
> Split page from 0144: recall@k, precision@k, MRR, nDCG, labelled query sets.
## Thesis: what this is and why it decides products

Retrieval metrics quantify whether needed evidence surfaces and ranks where generation can use it. Recall@k ceilings accuracy, precision@k measures context signal density, MRR/nDCG reward top-rank quality. Labelled query sets with graded relevance, segment slices, and interval reporting make metrics decision-grade. This split page covers metric definitions, set construction, and gate design.

## Core concepts, in the order you should reason about them

### 1. Recall@k

Share of relevant items in top-k. Report candidate K and context k separately; recall@50 diagnoses generation, recall@4 context sufficiency.

### 2. Precision@k

Relevant share of top-k; signal density entering context. Precision gains reduce distraction and tokens.

### 3. MRR and nDCG

MRR: reciprocal rank of first relevant. nDCG: graded relevance discounted by position. Ranking quality beyond set membership.

### 4. Labelled query set construction

Real traffic sampling, edge/adversarial cases, graded relevance judgements, segment tags, inter-rater agreement, refresh cadence, private holdout.

### 5. Segment slicing

Language, intent, source, difficulty, permission segment. Aggregate recall hiding segment failure is the standard trap.

### 6. Gate design

Per-segment non-regression bounds, intervals, minimum detectable differences, CI integration for corpus/index changes.

### 7. Metric gaming and drift

Overfitting to labelled set, corpus drift, query distribution shift. Holdout rotation, production sampling, failure appends.

## The mathematics that matters

$$
\text{recall@k}=\frac{|\text{rel}\cap\text{top-}k|}{|\text{rel}|},\ \text{precision@k}=\frac{|\text{rel}\cap\text{top-}k|}{k},\ \mathrm{nDCG@k}=\frac{\sum_i \text{rel}_i/\log_2(i+1)}{\mathrm{IDCG@k}}
$$

Set membership, density, and graded ranking quality in three formulas. Report together by segment with intervals; each points to different fixes.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Retrieval metrics deep dive: recall, precision, ranking diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Build labelled query</tspan><tspan x="98" dy="16">set</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Measure</tspan><tspan x="288" dy="16">recall/precision/ranking</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Slice by segment</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Gate index/corpus</tspan><tspan x="668" dy="16">changes</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Refresh + holdout</tspan><tspan x="858" dy="16">rotation</tspan></text></svg><figcaption>Retrieval metrics deep dive: recall, precision, ranking — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): metric suite catching segment regression

Hypothetical: chunking change aggregate recall@10 91%→91.5%, shipped candidate. Segment slice: Hindi recall@10 92%→83%, nDCG down sharply; English gains masked loss. Gate blocked release; Devanagari heading parsing fixed; Hindi recall 93%. Metrics by segment converted invisible regression into blocked release.

## Code sketch

```python
def retrieval_metrics(ranked_ids, relevant: dict, ks=(4,10,50)):
    out = {}
    for k in ks:
        hits = [i for i in ranked_ids[:k] if i in relevant]
        out[f"recall@{k}"] = len(hits) / max(len(relevant),1)
        out[f"precision@{k}"] = len(hits) / k
    return out  # log per segment with intervals; gate non-regression
```

Stage metrics per segment as CI gates for retrieval changes.

## Trade-offs at a glance

| Metric | Question answered | Fix pointed to |
|---|---|---|
| Recall@50 | Candidate generation ceiling | Hybrid/chunking/rewriting |
| Precision@4 | Context signal density | Reranking/k tuning |
| nDCG@10 | Ranking quality | Fusion/reranker tuning |
| Segment recall | Where failure concentrates | Language/source-specific fixes |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Recall/precision/nDCG by segment | Decision-grade retrieval evidence | Aggregate single metric |
| Inter-rater agreement | Label quality | Unlabelled relevance assumptions |
| Holdout vs tuning-set gap | Overfitting detection | Static public sets |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Recall/precision/nDCG by segment, Inter-rater agreement, Holdout vs tuning-set gap watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Aggregate-only gates.** Segment regressions ship.
- **Tiny labelled sets.** Noise decisions. Size to detectable difference.
- **Stale query sets.** Drift unrepresented. Refresh/holdout rotation.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse aggregate-only gates in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Fund labelled query sets and segment gates as infrastructure.
- Size sets to decisions; report intervals.
- Rotate private holdouts; append production failures.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Sample real queries; graded relevance labelling.
2. Metric harness with segment slices and intervals.
3. CI gates; holdout rotation; refresh cadence.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Recall/precision/nDCG by segment, Inter-rater agreement, Holdout vs tuning-set gap by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: Recall vs precision vs nDCG?** A: Ceiling, density, graded ranking quality; together localise fixes.

**Q2: Labelled set construction?** A: Real traffic plus edge cases, graded judgements, agreement checks, segment tags, holdout.

**Q3: Gate design?** A: Per-segment non-regression with intervals and detectable-difference sizing.

## Practice problems (with solutions)

**P1.** Relevant 5, top-10 hits 4, top-4 hits 2. Metrics? **Solution:** Recall@10 80%, precision@10 40%, recall@4 40%, precision@4 50%.

**P2.** Recall@50 95%, nDCG low. Diagnosis? **Solution:** Ranking quality: relevant buried; rerank/fusion.

**P3.** 200 queries, recall delta 1.5pt. Decision-grade? **Solution:** Interval ~±4pt; enlarge or pair analysis.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Build labelled query set → Measure recall/precision/ranking → Slice by segment → Gate index/corpus changes → Refresh + holdout rotation — naming the metric watched at each stage (Recall/precision/nDCG by segment, Inter-rater agreement, Holdout vs tuning-set gap), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for retrieval metrics deep dive: recall, precision, ranking on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for retrieval metrics deep dive: recall, precision, ranking from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about retrieval metrics deep dive: recall, precision, ranking to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Recall ceilings, precision densities, nDCG ranks.
- Segment slices and intervals or metrics mislead.
- Labelled sets are infrastructure with refresh discipline.

## Sources

- Thakur et al., BEIR (2021) — https://arxiv.org/abs/2104.08663
- Es et al., RAGAS (2023) — https://arxiv.org/abs/2309.15217
- Manning et al., Introduction to Information Retrieval — https://nlp.stanford.edu/IR-book/
