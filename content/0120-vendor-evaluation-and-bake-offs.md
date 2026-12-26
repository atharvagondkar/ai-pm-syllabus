---
title: Vendor evaluation and bake-offs
group: TRACK B — AI Product Management (core to frontier)
order: 120
---
# Vendor evaluation and bake-offs
> Running a fair, decision-grade bake-off: harness, TCO, contracts, and exit terms.
## Thesis: what this is and why it decides products

A bake-off is a controlled experiment that ends in a contract: identical tasks, prompts, tools, and scoring across pinned candidate versions, judged on task success by segment, latency under load, cost per successful resolution, data terms, and exit provisions. Done well, it converts vendor marketing into evidence and negotiation leverage. Done poorly — different prompts per vendor, demo datasets, aggregate scores, no load test — it launders preference into false rigor. The PM owns the harness, the golden set, the decision criteria written before results arrive, and the contract terms (pinning, deprecation, price, data) that determine whether the winner stays a winner after signature.

## Core concepts, in the order you should reason about them

### 1. Decision criteria before results

Write the scorecard first: hard gates (residency, licence, rate limits), weighted criteria (segment quality, groundedness, refusal behaviour, latency, TCO, terms), and the decision rule. Criteria written after results rationalise favourites. Include the incumbent and a do-nothing baseline; bake-offs without baselines manufacture urgency.

### 2. Identical harness, pinned versions

Same golden set, prompts (adapted only where APIs force it, with adaptations logged), tools, temperature, and scoring rubric; pinned model versions with dates recorded. Blind scoring where human judgement is involved. Any asymmetry must be justified in writing or the comparison is void.

### 3. Golden set representativeness

Real task distribution: intents, languages, document types, difficulty, adversarial and out-of-scope cases, must-refuse/must-allow pairs. Stratified reporting by segment; aggregate-only results hide the segment that will generate incidents. Keep a private holdout vendors never see, rotated periodically.

### 4. Load, latency, and reliability testing

Concurrency at peak, prompt/output lengths at p95, rate-limit behaviour, timeout and retry characteristics, status history. A model that wins quality at concurrency one and queues at peak loses the bake-off. Test failure behaviour: what happens on vendor outage, and how fast fallback engages.

### 5. TCO and commercial terms

Token pricing at your length distribution, cached/reasoning token rules, committed-use discounts, price-change protection, and the error-cost term. Contract: version pinning, deprecation notice period, data retention/training-use/residency, sub-processors, audit rights, exit and data-export terms. Commercial terms are bake-off criteria, scored like quality.

### 6. Security and compliance review

Data-flow mapping, certifications, penetration-test summaries, incident history, sector outsourcing requirements. Engage security/legal in parallel with technical evaluation, not after selection — late compliance vetoes waste quarters.

### 7. Pilot design after selection

Shadow mode, then phased rollout against control with pre-agreed success and rollback thresholds. The bake-off winner earns a pilot, not a launch. Contractual exit ramps tied to pilot metrics protect against golden-set overfitting — yours or the vendor's.

## The mathematics that matters

$$
\text{Score}=\sum_j w_j \hat{s}_j \;\; \text{s.t. hard gates pass}, \qquad \mathrm{TCO}= \text{tokens}+\text{error handling}+\text{eval/ops}+\text{exit cost}
$$

Weighted scoring only among candidates passing hard gates; weights fixed before results. TCO includes error handling and exit cost, the two terms vendors omit. Sensitivity-test weights: if the winner flips under plausible weight changes, the decision is genuinely close — say so and decide on strategic criteria explicitly.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Vendor evaluation and bake-offs diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Criteria + gates</tspan><tspan x="98" dy="16">first</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Identical harness</tspan><tspan x="288" dy="16">bake-off</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Load + reliability</tspan><tspan x="478" dy="16">test</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">TCO + contract</tspan><tspan x="668" dy="16">scoring</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Pilot with exit</tspan><tspan x="858" dy="16">ramps</tspan></text></svg><figcaption>Vendor evaluation and bake-offs — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): bake-off that changed the answer twice

Hypothetical: three vendors for a claims-document copilot. Round 1, aggregate golden-set success: A 94.1%, B 93.6%, C 91.8% — A leads. Segment analysis: B beats A by 5 points on Hindi documents (30% of volume) and on must-allow sensitive cases; A over-refuses. Load test: A rate-limits at 60% of peak without an enterprise tier doubling cost; B sustains peak. TCO per successful resolution: B 22% below A once error handling and tier pricing count. Contract: B offers version pinning and 180-day deprecation notice; A offers neither. Decision: B primary, A for the hard English reasoning subset via router, pilot with rollback thresholds. Aggregate quality alone would have picked A and bought over-refusal, Hindi weakness, and a capacity wall. The bake-off's job is surfacing exactly these reversals before signature.

## Code sketch

```python
# Bake-off scorecard: gates first, weights fixed before results
GATES = ["residency", "licence", "rate_limit_peak", "zero_retention"]
WEIGHTS = {"segment_quality": .35, "groundedness": .2, "latency_p95": .15,
           "tco_per_success": .2, "contract_terms": .1}
for v in vendors:
    assert all(v.gate[g] for g in GATES), f"{v.name} fails hard gate"
    v.score = sum(WEIGHTS[k] * v.metric[k] for k in WEIGHTS)
# Log harness version, pinned model versions, prompt adaptations.
# Sensitivity-test weights; report where the decision flips.
```

The scorecard as code: gates cannot be traded away by quality, weights predate results, and sensitivity analysis is part of the deliverable.

## Trade-offs at a glance

| Stage | Evidence | Failure if skipped |
|---|---|---|
| Criteria + gates | Written scorecard pre-results | Rationalised favourites |
| Harness bake-off | Segment quality, groundedness, refusal | Demo-driven selection |
| Load test | p95 latency, rate limits at peak | Capacity wall post-launch |
| TCO + contract | Cost/success, pinning, exit terms | Lock-in, price shocks |
| Pilot | Shadow + phased rollout vs control | Golden-set overfit shipped |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Segment task success with intervals | Decision-grade quality evidence | Aggregate-only reporting |
| Cost per successful resolution | TCO including error handling | Token-price comparison |
| p95 latency at peak concurrency | Capacity realism | Concurrency-one benchmarks |
| Contract score | Pinning, deprecation, data, exit | Quality-only selection |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Segment task success with intervals, Cost per successful resolution, p95 latency at peak concurrency watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Different prompts per vendor.** Comparison void; favourite gets tuned prompts. Identical harness, logged adaptations.
- **Criteria after results.** Weights reverse-engineered to crown a favourite. Scorecard first, sensitivity-tested.
- **No load test.** Rate limits and tail latency discovered in production. Peak-concurrency testing is a gate.
- **Compliance engaged late.** Legal veto after selection wastes the quarter. Parallel security/legal review.
- **Winner-takes-all contract.** No pinning, deprecation, or exit terms. Negotiate before integration deepens leverage loss.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse different prompts per vendor in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Own the harness, golden set, and scorecard; vendors supply candidates, not evidence.
- Write gates, weights, and decision rule before seeing results; sensitivity-test the outcome.
- Score contract terms (pinning, deprecation, data, price protection, exit) alongside quality.
- Run security/legal in parallel; treat compliance as a gate, not a final review.
- Convert selection into a pilot with shadow mode, control comparison, and rollback thresholds.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Define gates, weights, decision rule; include incumbent baseline.
2. Build/refresh stratified golden set with private holdout.
3. Run identical harness on pinned versions; blind human scoring.
4. Load/reliability test; TCO and contract scoring.
5. Pilot winner with exit ramps; schedule re-bake-off.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Segment task success with intervals, Cost per successful resolution, p95 latency at peak concurrency by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: How do you run a model bake-off?** A: Gates first, criteria and weights written pre-results, identical harness on pinned versions, stratified golden set, load testing, TCO per successful resolution, contract scoring, then a pilot with rollback thresholds.

**Q2: Vendor wins aggregate quality but loses your largest segment. Decision?** A: Segment-weighted scoring or routing: aggregate wins do not ship. Re-weight by traffic and error cost, or split tiers.

**Q3: What contract terms matter most?** A: Version pinning, deprecation notice, data retention/residency/training-use, price protection, rate-limit commitments, exit and data export.

**Q4: How do you prevent bake-off gaming?** A: Private rotating holdout, blind scoring, identical harness, production-sample validation in pilot.

## Practice problems (with solutions)

**P1.** Weights: quality .5, cost .5. A quality 94 cost-score 60; B quality 92 cost-score 85. Winner? **Solution:** A: $47+30=77$; B: $46+42.5=88.5$. B wins; check sensitivity to quality weight.

**P2.** Golden set 300 cases, gap 1.5 points near 93%. Decision-grade? **Solution:** Interval half-width ~2.9 points; gap is noise. Enlarge set or decide on other criteria explicitly.

**P3.** Vendor refuses version pinning. Bake-off consequence? **Solution:** Score contract down, require regression-gate rights and deprecation notice, or gate out for regulated use.

**P4.** Pilot underperforms bake-off by 6 points. Hypotheses? **Solution:** Golden-set overfit, distribution shift, prompt/tool differences in production, segment mix change — diagnose by segment before blaming the model.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Criteria + gates first → Identical harness bake-off → Load + reliability test → TCO + contract scoring → Pilot with exit ramps — naming the metric watched at each stage (Segment task success with intervals, Cost per successful resolution, p95 latency at peak concurrency), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for vendor evaluation and bake-offs on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for vendor evaluation and bake-offs from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about vendor evaluation and bake-offs to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Gates first, weights before results, identical harness, pinned versions.
- Segment quality + load + TCO + contract decide; aggregate quality does not.
- Private holdout prevents gaming; pilot prevents overfit shipping.
- Negotiate pinning/deprecation/exit before leverage evaporates.
- Re-bake-off on a cadence; selection expires.

## Sources

- Liang et al., HELM (2022) — https://arxiv.org/abs/2211.09110
- NIST AI Risk Management Framework — https://www.nist.gov/itl/ai-risk-management-framework
- Anthropic, Building effective agents — https://www.anthropic.com/engineering/building-effective-agents
- OpenAI platform documentation — https://platform.openai.com/docs
- Mitchell et al., Model Cards (2019) — https://arxiv.org/abs/1810.03993
