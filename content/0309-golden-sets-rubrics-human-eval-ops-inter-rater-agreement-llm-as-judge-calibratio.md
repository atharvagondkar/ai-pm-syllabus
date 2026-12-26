---
title: Golden sets, rubrics, human eval ops, inter-rater agreement, LLM-as-judge calibration and biases
group: Latest — Dec 2026 update
order: 309
---

# Golden sets, rubrics, human eval ops, inter-rater agreement, LLM-as-judge calibration and biases

A golden set is a curated, labelled collection of representative tasks with expected outcomes or scoring criteria, used to measure AI quality consistently across versions. Rubrics define what good means per dimension; human eval operations produce trustworthy labels; inter-rater agreement measures whether humans applying the rubric actually agree; and LLM-as-judge uses a model to score at scale, calibrated against those human labels with known biases. Together they are the measurement system every other AI claim depends on.

Evals became the core PM skill because model capability stopped being the bottleneck: measurement is. Anthropic's January 2026 eval guidance, the tau-bench reliability results and the LLM-as-judge literature all converge on one lesson — a single success rate on an easy set is marketing, while sliced, calibrated, repeated-trial measurement with known grader error is engineering. Every launch, pricing and autonomy decision in this syllabus ultimately rests on whether the measurement system can detect the change you care about at the slice where harm or value concentrates.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Golden sets, rubrics, human eval ops, inter-rater agreement, LLM-as-judge calibration and biases flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Golden set</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Rubric + humans</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Calibrated</tspan><tspan x="395" dy="15">judge</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Gated decisions</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Split the bundle: golden sets, rubrics, human operations, agreement statistics and judge calibration are five systems. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Without a golden set, every model change is an opinion contest. With a bad one — too easy, stale, leaked into training, labelled inconsistently — it is worse: false confidence with charts. Think of it as your product's weighing scale: it must cover the real distribution including hard and high-risk cases, be recalibrated as the product evolves, and never be quietly adjusted to make the current release look good.

Treat the eval as a measurement instrument with its own error bars. The task set defines the population, the rubric defines the construct, the grader adds noise and bias, and the sample size decides what change you can detect. Reporting a score without its slice sizes, grader agreement and version pins is like reporting revenue without currency or period: the number is not wrong, it is uninterpretable.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Golden set design

Stratified production sample plus failures, adversarial and high-risk slices, sized for the delta you must detect, versioned, leak-free, with a frozen core and rotating fresh slice.

### Rubric design

Separate dimensions — correctness, groundedness, policy, tone — with anchored examples; binary per dimension often beats vague 1-5 scales. The rubric is the definition of good; write it like a spec.

### Human eval operations

Trained raters, blind double-labelling, adjudication, drift checks and expert raters for high-risk domains. Labelling is permanent COGS proportional to release velocity and risk.

### Inter-rater agreement

Cohen's kappa per dimension: above 0.8 strong, 0.6-0.8 usable, below 0.4 the rubric or training is broken. Low agreement is information about your definition, not rater failure alone.

### LLM-as-judge calibration

Judge model plus rubric, calibrated against human labels with agreement reported per dimension; pairwise for relative quality, pointwise for gates. Version judge model and prompt with the product.

### Judge biases

Position, verbosity, self-preference, style-over-substance and leniency drift. Mitigate with order randomisation, length controls, different judge family, anchored rubrics and human audit of judge-passed samples.

## 3. How it works, formally

Build the set from production sampling (stratified by task, segment, difficulty, risk), known failure cases, adversarial/red-team cases, and synthetic edge cases validated by humans. Size follows statistics: to detect a 3-point quality change around 85% with reasonable confidence you need several hundred cases per slice, not thirty demos. Rubrics score dimensions separately — correctness, groundedness, tone, policy compliance, completeness — with anchored examples per score level; binary pass/fail per dimension often beats vague 1–5 scales.

Human ops: trained raters, blind double-labelling on a sample, adjudication of disagreements, rater drift checks. Inter-rater agreement via Cohen's kappa:

```
kappa = (observed_agreement - chance_agreement) / (1 - chance_agreement)
kappa > 0.8 strong; 0.6-0.8 usable; < 0.4 rubric or training is broken
```

LLM-as-judge: prompt a strong model with rubric and reference where available; calibrate on human-labelled data, reporting judge-human agreement per dimension; use pairwise comparisons for relative quality and pointwise for gates. Known judge biases: position bias (prefers first/last answer), verbosity bias (longer = better), self-preference (favours its own model family's outputs), style-over-substance, and leniency drift across judge versions. Mitigations: randomise order, length controls, judge from a different family, anchored rubrics, periodic recalibration, and human audit of judge-passed samples. Version everything: golden set, rubric, judge model/prompt — a score change must be attributable to the product, not the ruler.

Operating cadence keeps the system honest. Refresh a portion of the golden set monthly from recent production so it tracks distribution shift, while keeping a frozen core for longitudinal comparison; report both. Quarantine any case that enters training or prompt examples — leaked cases must be retired from measurement. Budget for labelling as a permanent cost of goods, roughly proportional to release velocity and risk: high-risk domains need expert raters, not generic crowd labels. Publish an internal eval card per release: set version, slice sizes, kappa, judge calibration, known blind spots. When stakeholders dispute a score, the eval card turns the argument into a checkable claim about cases, not taste.

The quantitative core can be written compactly:

$$
\kappa = \frac{p_o - p_e}{1 - p_e}, \qquad n \approx \frac{z^2 p(1-p)}{e^2} \; \text{for margin } e
$$

Kappa corrects observed agreement $p_o$ for chance agreement $p_e$. The sample-size sketch reminds PMs that detecting a 3-point change near 85% needs several hundred cases per slice. Report kappa, slice sizes and judge-human agreement beside every quality claim, or the claim is uninterpretable.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a team claims quality rose from 81% to 88% after a model swap. Audit finds the golden set had 120 easy cases, judge was the same model family as the product, and answers got 40% longer — verbosity bias. Rebuilt system: 900 stratified cases including 150 hard/risk cases, rubric with five binary dimensions, double-labelled sample with kappa 0.74, judge from a different family calibrated to 89% human agreement, order randomised. True quality: 84% → 85.5%, with groundedness down 2 points on finance cases. The launch decision changes from celebrate to fix groundedness first. Measurement quality, not model quality, was the bottleneck.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: raters agree on 86% of cases; chance agreement given label distribution is 58%. Kappa $=(0.86-0.58)/(1-0.58)=0.28/0.42\approx0.67$: usable, with rubric tightening needed on the disagreeing dimension. Separately, a judge agreeing with humans 89% overall but only 74% on finance groundedness must not gate finance releases. Per-dimension calibration is where judge programmes earn or lose trust.

## 5. Code and artefacts

```python
def cohens_kappa(a_labels, b_labels):
    n = len(a_labels)
    po = sum(x == y for x, y in zip(a_labels, b_labels)) / n
    labels = set(a_labels) | set(b_labels)
    pe = sum((a_labels.count(l)/n) * (b_labels.count(l)/n) for l in labels)
    return (po - pe) / (1 - pe)

# Gate rule example: ship only if kappa >= 0.6 per dimension
# and judge-human agreement >= 0.85 on the gating slice.
```

Compute kappa per dimension and per slice, not once globally. Keep the golden set, rubric, judge prompt and judge model under version control together; a score change must be attributable to the product, not the ruler.

## 6. Options, comparisons and trade-offs

| Method | Scale | Trust | Cost | Blind spot |
|---|---|---|---|---|
| Human expert labels | Low | Highest | High | Slow, drift without ops |
| Crowd raters + rubric | Medium | Medium if kappa tracked | Medium | Domain nuance |
| LLM-as-judge calibrated | High | Medium-high per dimension | Low | Biases, judge version drift |
| Deterministic checks | High | High for checkable facts | Low | Only what is formalisable |
| User feedback signals | Very high | Low-medium | Low | Selection and effort bias |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Golden-set leakage:** eval cases in training/prompts; scores inflate silently.
- **Easy-set complacency:** demos and happy paths only; hard slices unmeasured.
- **Rubric mush:** "rate quality 1–5" with no anchors; kappa near zero.
- **Judge self-preference and verbosity bias** mistaken for product improvement.
- **Stale set:** last year's distribution judging this year's product.
- **Single-number reporting:** mean hiding a failing high-risk slice.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Fund eval operations as permanent infrastructure with an eval card per release: set version, slice sizes, kappa, judge calibration, known blind spots. Refuse launch claims from uncalibrated judges or demo-sized sets, and budget expert labelling for high-risk slices.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Kappa per rubric dimension | Definition clarity | Below 0.4: fix rubric before measuring product |
| Judge-human agreement per slice | Judge trustworthiness | No gating where agreement is weak |
| Golden-set freshness and leakage checks | Measurement validity | Retire leaked cases immediately |
| Slice sizes vs detectable delta | Statistical power | Report intervals with every delta |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: refresh a rotating slice of the golden set from production monthly while keeping a frozen core, recalibrate judges against fresh human labels, audit grader agreement per dimension and publish an eval card with every release. Measurement systems drift like products do; without scheduled recalibration, gates quietly stop meaning what the launch review thinks they mean.

Decision checklist for this topic:

- Verify kappa per rubric dimension — definition clarity; enforce: below 0.4: fix rubric before measuring product.
- Verify judge-human agreement per slice — judge trustworthiness; enforce: no gating where agreement is weak.
- Verify golden-set freshness and leakage checks — measurement validity; enforce: retire leaked cases immediately.
- Verify slice sizes vs detectable delta — statistical power; enforce: report intervals with every delta.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Quality jumped 7 points after a model swap. Believe it?**

Model answer: Suspect the ruler first: set, rubric, judge version, leakage, verbosity shift and slice mix. Re-score the old model under the new ruler and audit judge-passed samples before celebrating.

Follow-up to expect: What settles it? Frozen-core comparison with calibrated judge and human audit on the delta cases.

**Q2. Can LLM-as-judge replace human eval?**

Model answer: For scale between human calibrations, yes; as sole authority, no. Judges carry position, verbosity and self-preference biases and drift with versions. Humans define good, judges approximate it under audit.

Follow-up to expect: Cost argument? Judge cost per label is low; miscalibrated gates are expensive.

### Rapid-fire follow-ups

**Q1. How do you build a golden set?** A: Stratified production sample plus failures, adversarial and risk slices; sized for the delta I need to detect; versioned and refreshed.

**Q2. Raters disagree constantly. Fix?** A: Measure kappa per dimension, tighten rubric anchors with examples, retrain, adjudicate; low kappa means the definition of good is unclear.

**Q3. Can we just use LLM-as-judge?** A: Yes with calibration against humans, bias controls (order, length, different family), and ongoing audit; report judge-human agreement.

**Q4. Score jumped 7 points overnight?** A: Suspect the ruler first: set, rubric, judge version, leakage, verbosity shift; then believe the product improved.

**Q5. How often refresh?** A: Frozen core for trend plus rotating fresh production slice; retire leaked cases immediately.

## 10. Practice problems with solutions

**Problem 1.** Agreement 78%, chance 50%. Kappa?

Solution: $(0.78-0.50)/0.50=0.56$: marginal; tighten rubric anchors and retrain.

**Problem 2.** Detect 2-point change near 90% with margin 1 point. Rough n?

Solution: $n\approx1.96^2\times0.9\times0.1/0.01^2\approx3{,}457$ per slice by the simple sketch; paired designs reduce this.

**Problem 3.** Judge prefers longer answers; new model is verbose. Controls?

Solution: Length-controlled scoring, pairwise with order randomisation, human audit, report length beside quality.

## 11. Cheat sheet

- Golden set: stratified, hard cases included, versioned, leak-free.
- Rubric: separate dimensions, anchored examples, binary where possible.
- Kappa >0.8 strong, <0.4 fix rubric/training.
- Judge biases: position, verbosity, self-preference — control and calibrate.
- Report slices, not just the mean; version the ruler with the product.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Golden set design, Rubric design, Human eval operations, Inter-rater agreement, LLM-as-judge calibration, Judge biases); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Zheng et al., Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena: [https://arxiv.org/abs/2306.05685](https://arxiv.org/abs/2306.05685)
- Anthropic, Demystifying Evals for AI Agents: [https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- Cohen, A Coefficient of Agreement for Nominal Scales: [https://journals.sagepub.com/doi/10.1177/001316446002000104](https://journals.sagepub.com/doi/10.1177/001316446002000104)
