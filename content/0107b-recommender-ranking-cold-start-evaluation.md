---
title: Recommender Ranking, Cold Start & Evaluation — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 107.2
---

# Recommender Ranking, Cold Start & Evaluation — Complete Deep Dive

Ranking stage orders retrieved candidates by predicted value; cold start handles new users/items with no history; evaluation determines whether recommendations create retained satisfied users or merely clicks. This lesson covers learning-to-rank features/objectives, multi-objective re-ranking diversity/freshness/fairness, exploration bandits, cold-start strategies onboarding/content/popularity/context, offline evaluation temporal splits and bias, online A/B/interleaving, long-term retention/satisfaction measurement, feedback loops and ecosystem health. Companion 0107a collaborative/content/hybrid foundations, 0083c ranking metrics. Product excellence recommender is objective governance plus experimentation discipline, not model architecture alone.

This lesson is written to expert depth for an AI product manager: intuition first, then the formal core with derivations in KaTeX, a fully worked numerical example, runnable-style code, comparisons, failure modes, product decisions, interview questions with model answers, practice problems with solutions, and a cheat sheet. Read it actively — recompute every number, and for each formula ask what decision it changes, what assumption it hides, and what breaks when that assumption fails in production data.

## 1. Intuition and mental model

Retrieval finds plausible candidates; ranking decides attention allocation scarce slots. Predicted click probability alone allocates clickbait; expected long-term value incorporates satisfaction, retention, revenue, diversity, creator fairness, freshness. Cold user unknown taste: popularity/context/onboarding preferences/exploration learn quickly. Cold item unknown appeal: content features, creator history, exploration impressions test. Evaluation offline historical logs biased previous policy; online experiments randomised user outcome decisive, long-term holdouts retention. Every recommendation impression is experiment/data generation policy future model inherits.

<svg viewBox="0 0 640 170" width="100%" height="auto" role="img" aria-label="Flow diagram: Candidates retrieved to Rank by predicted value to Diversity / exploration re-rank to Online experiment &amp; feedback" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="85" dy="0">Candidates</tspan><tspan x="85" dy="16">retrieved</tspan></text>
<line x1="152" y1="80" x2="171" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="175" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="240" dy="0">Rank by</tspan><tspan x="240" dy="16">predicted value</tspan></text>
<line x1="307" y1="80" x2="326" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="330" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="395" dy="0">Diversity /</tspan><tspan x="395" dy="16">exploration</tspan><tspan x="395" dy="16">re-rank</tspan></text>
<line x1="462" y1="80" x2="481" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="485" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="550" dy="0">Online</tspan><tspan x="550" dy="16">experiment &amp;</tspan><tspan x="550" dy="16">feedback</tspan></text>
</svg>

*Figure 1: The working flow for recommender ranking, cold start and evaluation — Candidates retrieved → Rank by predicted value → Diversity / exploration re-rank → Online experiment & feedback. Keep this chain in mind: most production failures are a break in one link, not a mysterious property of the model.*

## 2. Formal core and derivations

$$s_{ui}=w_1P(click)+w_2P(complete)+w_3E[revenue]+w_4\text{retention value}-w_5\text{complaint risk}$$

Multi-objective ranking score scalarisation weights strategy; predicted components calibrated, constraints diversity/fairness/freshness re-ranking.

$$\text{MMR: }\arg\max_i\left[\lambda Rel(i)-(1-\lambda)\max_{j\in S}Sim(i,j)\right]$$

Maximal marginal relevance diversity re-ranking relevance vs redundancy selected set S. Determinantal point processes principled diversity alternative.

$$\text{Exploration: }\epsilon\text{-greedy / UCB / Thompson sampling over candidate arms/context}$$

Bandit exploration learn new user/item preferences, regret cost bounded slots/context. Propensity logging off-policy evaluation.

$$\text{Cold user posterior: }P(\theta_u\mid onboarding, context, early interactions)\ \text{Bayesian update}$$

Cold start as uncertainty: prior popularity/context, onboarding elicitation, active exploration update profile rapidly, uncertainty-aware ranking.

$$\text{Offline NDCG temporal split} \neq \text{online retention/satisfaction causal effect}$$

Offline ranking quality screening; online randomised experiment primary long-term outcome, guardrails diversity/fairness/complaints/revenue.

### Derivation / step-by-step reasoning

1. Ranking model features user/item/context/cross, objectives pointwise CTR, pairwise preference, listwise NDCG, multi-task click/complete/purchase/retention heads.
2. Re-ranking constraints diversity category/creator caps, freshness decay, deduplication, policy/safety filters, business rules transparent governance.
3. Cold start playbook user onboarding, content/context/popularity prior, exploration budget, item content/creator features, staged exposure quality gate.
4. Offline evaluation temporal/user splits, popularity baseline, recall/NDCG/diversity/coverage/novelty, position-bias IPS correction, simulation limits.
5. Online evaluation interleaving ranking sensitivity, A/B user randomisation retention/satisfaction/revenue, long-term holdout, ecosystem exposure metrics.

Notice what the derivation buys you as a PM. It tells you which quantities are estimated from data, which are chosen by you (thresholds, costs, hyperparameters, label definitions), and which are assumptions you are silently making about the world. In model reviews, separate those three buckets explicitly: arguments about data are settled with diagnostics, arguments about choices are settled with costs and strategy, and arguments about assumptions are settled with experiments or monitoring. Conflating them is how teams talk past each other for weeks.

## 3. Mechanism in depth

### Learning-to-rank objectives

Pointwise predicted engagement, pairwise/listwise order, multi-task value heads. Label definition click/complete/purchase/retention horizon determines behaviour.

**Product implication.** Objective label horizon aligned long-term value, component calibration.

**Watch out.** CTR model ranking clickbait, retention objective claimed.

### Diversity, freshness, serendipity

Intra-list diversity category/creator/topic, freshness recency decay news/trends, novelty unexpected relevant. Trade immediate relevance long-term satisfaction/discovery.

**Product implication.** Diversity/freshness parameters experiment retention/satisfaction, segment preferences.

**Watch out.** Top20 near-duplicates relevance optimal list value poor.

### Exploration and bandits

New user/item uncertainty exploration slots, contextual bandits personalise explore, regret budget, propensity logging. Exploitation-only feedback narrowing.

**Product implication.** Exploration budget/segments, learning speed vs short-term metric cost reported.

**Watch out.** No exploration cold items/users never learn, catalogue stagnation.

### Cold user strategies

Onboarding preference elicitation, popularity/context/demographic priors privacy, session behaviour rapid adaptation, explicit controls. First-session experience retention critical.

**Product implication.** Cold cohort funnel/retention slices, onboarding friction vs signal value test.

**Watch out.** New user generic popular list churn before personalisation learns.

### Cold item strategies

Content embeddings, creator/source history, metadata quality gate, exploration impressions target audience, early engagement velocity. Spam/low-quality cold item abuse controls.

**Product implication.** Cold item exposure/success slices creator fairness, quality moderation.

**Watch out.** New items zero exposure established catalogue lock-in.

### Offline evaluation bias

Historical logs previous policy position/popularity bias, temporal leakage random split, popularity baseline strength. IPS/doubly robust off-policy, interleaving bridge.

**Product implication.** Temporal split, IPS correction, popularity baseline, offline-online correlation tracking.

**Watch out.** Random split NDCG launch decision online failure.

### Online experimentation and holdouts

User randomisation, network effects creator marketplace interference, long-term retention holdout, novelty effects, guardrails ecosystem. Experiment duration seasonality.

**Product implication.** Primary retention/satisfaction, guardrails revenue/diversity/fairness/complaints, holdout policy.

**Watch out.** Short CTR A/B winner long-term retention/ecosystem harm.

### Feedback loops ecosystem health

Exposure→interaction→training loop concentration, creator incentives gaming, filter bubbles, catalogue coverage. Diversity/exploration/fairness constraints counter.

**Product implication.** Exposure Gini, coverage, creator segment success, user diversity satisfaction dashboard.

**Watch out.** Engagement optimisation ecosystem collapse delayed.

## 4. Worked numerical example

Ranking candidates predicted click/complete/retention value: A click.20 complete.05, B click.12 complete.10. Weights click1 complete3. Cold user onboarding 5 preferences, exploration slots2/20. Offline NDCG hybrid.52 popularity.35, online CTR+8% retention flat complaints+12%.

1. Score A $=.20+3(.05)=.35$; B $=.12+3(.10)=.42$ rank B first despite lower CTR — objective weights change allocation satisfaction.
2. Exploration 10% slots cold items/users learning; short-term CTR cost measured, information value future retention/catalogue health.
3. Offline NDCG gain large, online CTR gain but retention flat complaints up: objective/metric mismatch clickbait/diversity issue; re-rank diversity, complete/satisfaction heads, guardrail investigation before rollout.
4. Cold cohort retention slice: onboarding+exploration cohort D30 retention +4 points vs popularity only, experiment user-randomised; scale onboarding friction monitored completion.

**Interpretation.** Ranking allocation objective governance + exploration/cold-start learning + online long-term evaluation. CTR/NDCG alone insufficient recommender success.

Redo this calculation with the numbers changed by roughly twenty percent in each direction. If your decision flips under small perturbations, the honest output is not a point answer but a sensitivity statement: here is the range over which the decision holds, and here is the measurement that would narrow it. That habit — reporting the stability of a conclusion, not just the conclusion — is what separates expert product judgment from dashboard reading.

## 5. Code

```python
# Multi-objective ranking + diversity re-rank + exploration sketch
score = (1.0*p_click + 3.0*p_complete + 2.0*retention_value
         - 2.0*complaint_risk)
ranked = candidates[score.argsort()[::-1]]
selected = mmr_rerank(ranked, lambda_diversity=0.7, k=18)
selected += explore_slots(cold_items_or_users, k=2)  # propensity logged
# Constraints: category/creator caps, freshness, safety/policy filters.
# Offline: temporal NDCG/recall/diversity/coverage, popularity baseline.
# Online: user A/B retention/satisfaction primary, CTR/revenue/diversity guardrails.
```

- Component predictions calibrated comparable value units, weights versioned strategy decision.
- Exploration propensities logged off-policy evaluation, budget segment explicit.
- Re-ranking constraints transparent rules vs learned score auditability.

Treat the code as a specification, not a demo. Every line encodes a decision a PM should be able to defend: what data is allowed in, what is held out, what metric is computed, and what would be logged in production so the same calculation can be repeated after launch. If a prototype cannot be re-run on next month's data with the same semantics, it is not evidence yet — it is an anecdote with syntax.

## 6. Comparisons and trade-offs

| Stage | Decision | Metric | Guardrail |
|---|---|---|---|
| Retrieval | Candidate sources | Recall@K source contribution | Coverage/latency |
| Ranking | Predicted value order | NDCG, component calibration | CTR vs satisfaction |
| Re-ranking | Diversity/freshness/constraints | Intra-list diversity, exposure Gini | Relevance loss bounded |
| Exploration | Uncertainty slots | Learning speed, regret cost | Short-term metric budget |
| Online experiment | Ship/iterate/kill | Retention/satisfaction/revenue | Complaints/fairness/ecosystem |

Recommender ranking system objective weights, diversity/exploration re-ranking, cold-start learning, online long-term evaluation governance.

### Diagnostics checklist

Before trusting any result on recommender ranking, cold start and evaluation, run five diagnostics. First, slice performance by segment, time period and input source; aggregates conceal concentrated failure. Second, compare against the simplest credible baseline and state the improvement in business units, not only in metric points. Third, inspect the worst errors individually — twenty read failures teach more than a fourth decimal of aggregate score. Fourth, test sensitivity: perturb thresholds, costs, prevalence or horizon and report where the decision flips. Fifth, verify the production path end to end — feature freshness, latency, logging, fallback behaviour — because a correct model behind a broken pipeline is a broken product. Record all five in the launch review; absence of a diagnostic is itself a finding.

Record the comparison as a decision, not a preference: options considered, evidence for each, costs assumed, operating region or population where the choice holds, and the trigger that would reopen it. Future teams inherit the context that made the choice rational, and can tell whether changed conditions invalidate it or whether it still stands. This decision record — a short paragraph in the launch review — prevents both cargo-culting the choice into unsuitable settings and relitigating it from scratch every quarter. Where evidence is thin, say so explicitly and size the rollout to the uncertainty: shadow mode, canary, or limited segment first, with the measurement that will resolve the open question named in advance.

## 7. Failure modes and traps

**CTR objective clickbait.** Multi-objective satisfaction/retention weights guardrails.

**Diversity collapse duplicates.** MMR/constraints intra-list diversity metrics.

**Cold start neglect.** Onboarding/content/exploration cohort slices.

**Offline bias launch.** Temporal/IPS/popularity baseline online experiment.

**Ecosystem feedback concentration.** Exposure/coverage/creator guardrails exploration.

## 8. PM decisions, metrics and launch judgment

- Objective weights/constraints strategy sign-off versioned.
- Cold user/item cohort metrics onboarding/exploration design.
- Diversity/freshness/exposure fairness guardrail dashboard.
- Offline temporal evaluation + online retention experiment plan.
- Exploration budget/propensity logging learning value reporting.
- Long-term holdout ecosystem health review.
- User controls explanation reset personalisation privacy.
- Review recommender objective and exposure outcomes with product, trust, creator and commercial stakeholders together, because ranking weights silently allocate attention, revenue and opportunity across the ecosystem.

Frame the launch decision before seeing results: primary metric, guardrails, minimum improvement worth shipping, evaluation population, and rollback trigger. Pre-committing prevents the most common self-deception in AI products — searching across metrics, segments and thresholds until something looks good, then narrating that as the plan. If the result misses the bar, the options are improve, narrow the scope, add a human in the loop, or kill; quietly moving the bar is not on the list.

In a launch or interview setting, present recommender ranking, cold start and evaluation as a decision package rather than a model description: the decision being changed, the population and period it applies to, the baseline policy it must beat, the primary metric in business units, guardrails by segment, operating constraints such as latency, capacity and review staffing, and the rollback trigger if realised performance diverges from the offline estimate. State the largest uncertainty explicitly and name the cheapest measurement that would reduce it, whether that is a labelled audit sample, a shadow deployment, a canary experiment or a slice analysis on recent data. This framing forces the technical material in this lesson — formulas, thresholds, curves and diagnostics — to connect to an accountable product choice, and it exposes missing evidence before users or revenue absorb the cost of discovering it.

Roll out in stages that generate evidence: shadow mode (score without acting, compare against current policy), canary (small traffic share, guardrails watched), then gradual ramp with pre-committed rollback triggers. At each stage, compare realised outcomes against the offline estimate and explain the gap before proceeding — the gap is where leakage, shift, workflow friction and user adaptation reveal themselves. Budget for the unglamorous assets that make this possible: decision logging with model version and inputs, label pipelines with maturity tracking, dashboards sliced by segment, and an owner for weekly quality review. Products fail less from weak algorithms than from missing feedback infrastructure, and that infrastructure is a PM deliverable as much as an engineering one.

## 9. Interview questions with model answers

**Q1. Ranking objective design?**

Multi-component predicted value click/complete/revenue/retention/complaint weights strategy, diversity constraints re-rank.

**Q2. Cold user playbook?**

Onboarding elicitation, popularity/context prior, session adaptation, exploration, explicit controls, cohort retention evaluation.

**Q3. Cold item playbook?**

Content/creator features, quality gate, targeted exploration impressions, early velocity, fairness exposure slices.

**Q4. Offline vs online evaluation?**

Temporal NDCG/recall screening bias-aware; online user A/B retention/satisfaction causal decisive, interleaving ranking sensitivity.

**Q5. Diversity trade-off?**

MMR relevance-redundancy lambda experiment long-term satisfaction/discovery vs immediate CTR.

## 10. Practice problems with solutions

**Problem 1.** A click.3 complete.02, B click.15 complete.1 weights1,3 scores?

**Solution.** A.36 B.45 rank B.

**Problem 2.** Exploration2/20 slots percentage?

**Solution.** 10%.

**Problem 3.** NDCG up CTR up retention flat complaints up decision?

**Solution.** Investigate objective/diversity, do not rollout solely CTR.

**Problem 4.** Cold item zero impressions learning issue?

**Solution.** No feedback, exploration/content prior needed.

**Problem 5.** MMR lambda1 effect?

**Solution.** Pure relevance no diversity penalty.

## 11. Cheat sheet

| Concept | Rule / formula |
|---|---|
| Ranking score | Multi-objective value weights |
| Re-rank | MMR diversity/freshness/constraints |
| Cold start | Prior+onboarding/content+exploration |
| Offline | Temporal NDCG bias-aware baseline |
| Online | Retention/satisfaction A/B holdout |
| Ecosystem | Exposure/coverage/creator guardrails |

## 12. Mastery check

You have mastered recommender ranking, cold start and evaluation when you can, without notes: state the mental model in two sentences; write and derive the core formulas; recompute the worked example and explain its sensitivity; read the code and name every leakage, evaluation and logging decision in it; choose between the compared approaches for a stated cost structure; diagnose each failure mode from observable symptoms; and defend a ship / no-ship decision with a primary metric, guardrails and a rollback trigger. If any item is shaky, redo the numbers rather than re-reading the prose — this material is learned by computing and deciding, not by highlighting.

Keep a short decision log for this topic in your product work: the framing chosen, alternatives rejected, evidence relied upon, costs and capacities assumed, guardrails set, and the date or trigger for revisiting the decision. Expert practice is not only reaching good answers once, but making reasoning inspectable so teams can update it when data, costs, regulation or user behaviour change. That habit compounds across models and launches, and it is often the visible difference between senior product judgment and enthusiastic model advocacy in reviews with engineering, risk and executive stakeholders.

## Sources

- Covington et al., Deep Neural Networks for YouTube Recommendations (2016): [https://research.google/pubs/deep-neural-networks-for-youtube-recommendations/](https://research.google/pubs/deep-neural-networks-for-youtube-recommendations/)
- Carbonell & Goldstein, Maximal Marginal Relevance (1998): [https://dl.acm.org/doi/10.1145/290941.291025](https://dl.acm.org/doi/10.1145/290941.291025)
- Joachims et al., Unbiased Learning-to-Rank with Biased Feedback (2017): [https://arxiv.org/abs/1608.04468](https://arxiv.org/abs/1608.04468)
- Aggarwal, Recommender Systems: The Textbook: [https://link.springer.com/book/10.1007/978-3-319-29659-3](https://link.springer.com/book/10.1007/978-3-319-29659-3)
