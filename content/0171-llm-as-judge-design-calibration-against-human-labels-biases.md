---
title: LLM-as-judge (design, calibration against human labels, biases)
group: TRACK B — AI Product Management (core to frontier)
order: 171
---


# LLM-as-judge (design, calibration against human labels, biases)

## Definition
LLM-as-judge uses a language model to score or compare outputs against a rubric, replacing or augmenting human raters. Done well, it makes evaluation fast, cheap and continuous. Done carelessly, it manufactures precise-looking numbers encoding the judge's biases. The discipline is design (rubric, prompt, output format), calibration (measuring agreement with human labels), and bias control.

## Intuition
A judge model is a junior examiner: tireless, consistent in its own way, and possessed of strong unexamined preferences — for longer answers, confident tone, familiar phrasing, and its own family's style. You would not let a junior examiner grade finals unsupervised on day one; you would mark alongside them, compare, and keep auditing. Calibration is that supervision, made statistical.


## How it works / Formal theory
Design choices: pointwise rubric scoring versus pairwise comparison; rubric with anchored levels and examples; requiring the judge to cite evidence or reason before scoring (reasoning first generally improves consistency); structured output for parsing; temperature low for stability; judge model at least as capable as the system being judged, ideally from a different family to reduce self-preference.

Calibration: label a representative sample with humans, run the judge on the same items, and measure agreement — correlation for scores, kappa for categories, per-slice breakdowns. Human-human agreement is the ceiling. Where judge and humans diverge systematically, fix the rubric wording first, then judge prompt, then consider a different judge. Re-calibrate whenever the system, rubric or judge model changes; calibration is a perishable good.

Known biases to test explicitly: position bias in pairwise (preferring first/second), verbosity bias (longer wins), self-preference (own-family outputs), authority bias (confident tone, citations present regardless of correctness), and formatting bias. Mitigations: order swapping, length controls, blinding identity, evidence requirements, and adversarial calibration items designed to trigger each bias.

```
judge usefulness ~ agreement with humans x coverage x speed
report: kappa/correlation overall AND per slice AND per category
a judge at kappa 0.75 overall but 0.3 on safety items is not calibrated
```

Cost economics favour judges for volume: thousands of cases nightly, every prompt change regression-tested. Humans then concentrate on calibration samples, disagreements and novel failure discovery — the highest-judgement work.

## Worked example
Hypothetical: a team adopts a judge for support-answer quality. Initial judge-human kappa: 0.52. Error review shows the judge rewards long, thorough-looking answers that humans mark down for burying the actual answer, and misses missing-disclosure failures entirely. Rubric revision: separate dimensions for directness and disclosure, disclosure as a pass/fail gate, evidence citation required. Kappa rises to 0.74 overall, 0.81 on disclosure. The judge now scores 2,000 cases nightly; humans label 150 a week for calibration and review judge-flagged failures. The rubric got better for humans too — a common side effect worth expecting.

Judge prompts themselves need version control and change discipline equal to production prompts. A well-meaning tweak to judge instructions mid-quarter silently breaks trend comparability, and quality movements get attributed to the product when the ruler changed. Treat judge changes as measurement changes: version them, re-calibrate, dual-run old and new judges through a transition window, and annotate every chart. The judge is part of the instrument; instruments get calibrated, not casually adjusted.

## Comparisons & trade-offs
| Evaluator | Speed/cost | Consistency | Judgement | Role |
|---|---|---|---|---|
| Human raters | Slow, expensive | Varies; needs training | Best on nuance, stakes | Calibration, adjudication, discovery |
| LLM judge | Fast, cheap | High self-consistency | Biased in known ways | Volume scoring, regression |
| Programmatic checks | Instant | Perfect | Only listed properties | Format, policy, exact constraints |
| User feedback | Real but sparse | Noisy, self-selected | Ground truth of satisfaction | Sampling signal, online signal |

## Failure modes & traps
- **Uncalibrated judge:** scores trusted because they look precise.
- **Overall agreement hiding slice failure:** calibrated on average, wrong on safety or a language.
- **Self-preference:** judge from the same family as the system, unexamined.
- **Verbosity and position bias** deciding pairwise comparisons.
- **Rubric the judge cannot apply:** vague dimensions produce confident noise; if humans cannot agree, the judge cannot either.
- **Calibration decay:** system or judge changed, calibration assumed eternal.

## Deep dive: the mechanisms that decide quality

Most summaries of llm-as-judge (design, calibration against human labels, biases) stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Judge design

A judge is a model plus a rubric plus exemplars plus output format. Design it like a product: anchored scales, forced justification before score, and structured output that downstream analysis can consume.

Operationally, judge design should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Calibration against human labels

Judge scores mean little until compared with human labels on the same items: agreement rate, bias by slice, and error patterns. Calibration is per category, because judges are reliably good at some judgements and systematically wrong at others.

Judge calibration against human labels by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Known biases

Position bias in pairwise judging, verbosity bias, self-preference for own-family outputs, and authority bias toward confident tone. Countermeasures include order swapping, length controls, and human spot-checks on slices where bias concentrates.

Judge known biases by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Judge versioning and drift

Changing the judge model or rubric changes the instrument; scores before and after are not comparable. Version judges, re-calibrate on change, and keep a human-labelled anchor set to detect drift.

Judge judge versioning and drift by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

## Formalism and measurement

Judge-human agreement only means something relative to the human-human ceiling on the same rubric; report both, per category, or the number is theatre.

$$
\text{Judge agreement} = \frac{\text{items where judge and human concur}}{\text{items}}, \quad \text{interpreted against human-human agreement}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: humans agree with each other at kappa 0.78 on a support-quality rubric. An LLM judge agrees with the adjudicated human label on 91% of items overall — but per category, agreement is 96% on tone, 89% on completeness, and 71% on policy correctness, where the judge systematically misses missing-disclosure failures. Using the judge for tone and completeness gating while routing policy correctness to deterministic checks plus human sampling gives speed where the judge is trustworthy and rigour where it is not. The aggregate 91% would have justified using the judge everywhere, including exactly where it fails.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="LLM-as-judge (design, calibration against human labels, biases) flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Rubric for</tspan><tspan x="72" dy="15">judge</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Judge scores</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Calibrate vs</tspan><tspan x="402" dy="15">humans</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Monitor judge</tspan><tspan x="567" dy="15">drift</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a judge calibration report: rubric, human agreement ceiling, per-category judge agreement, bias probes, and approved uses. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Judge-human agreement by category | Concordance with adjudicated labels, per class | Early warning before users or auditors find the problem. |
| Bias probes | Position, verbosity, and self-preference test results | Early warning before users or auditors find the problem. |
| Judge drift | Agreement on a fixed anchor set over time | Early warning before users or auditors find the problem. |

The failure to design against first is this: the judge's systematic blind spot becomes the product's blind spot, at machine scale and with false confidence. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects are where evaluation programmes quietly succeed or fail. A metric that becomes a target invites optimisation against its blind spots, so every headline number needs a paired counter-metric that would move if the team were gaming the first. Sampling choices are equally consequential: an eval set drawn only from easy, recent, English-language, high-volume traffic will certify a system that fails exactly the users with the least recourse. Judge and rubric drift mean last quarter's score is not automatically comparable to this quarter's, so versioning the instrument is as important as versioning the model. And evaluation has an opportunity cost — every hour of labelling spent re-confirming a stable slice is an hour not spent probing a new failure class — which is why mature teams budget eval effort by decision value: what launch, rollback, or investment decision will this measurement actually change?

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Judge agrees with humans 92% overall. Approve for launch gating?**

Answer: Not without per-category agreement and bias probes. Aggregates hide the category where the judge is systematically wrong, which is usually the category that matters.

**Practice 2. Why swap order in pairwise judging?**

Answer: To measure and cancel position bias: if the verdict flips with presentation order, the judge is measuring layout, not quality, and those items need human review or a better rubric.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether judge-human agreement by category is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit judge design — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: How do you trust an LLM judge?**
A: Calibrate against human labels on representative samples, per slice and category, with human-human agreement as ceiling; re-calibrate on any change to system, rubric or judge.

**Q: Judge-human kappa 0.55. Ship decisions on it?**
A: Not for gating. Diagnose divergences, fix rubric first, use the judge for ranking and triage meanwhile, humans for decisions.

**Q: Which biases do you test?**
A: Position, verbosity, self-preference, authority/confidence, formatting — with adversarial calibration items and order swapping.

**Q: Pointwise or pairwise judging?**
A: Pairwise for relative choices, pointwise rubric for absolute thresholds and trends. Many programmes run both.

**Q: Judge model choice?**
A: At least as capable as the system judged, preferably different family, low temperature, structured output, evidence before score.

## Cheat sheet
- Judge = fast junior examiner with known biases; supervise statistically.
- Calibrate against human labels per slice; human agreement is the ceiling.
- Rubric fixes precede judge swaps; vague rubrics defeat any judge.
- Test position, verbosity, self-preference and authority biases explicitly.
- Humans for calibration and discovery; judge for volume and regression.
- Re-calibrate on every system, rubric or judge change.

## Sources

- OpenAI, “Working with evals” (developer documentation): https://platform.openai.com/docs/guides/evals
- Hamel Husain, “Your AI Product Needs Evals”: https://hamel.dev/blog/posts/evals/
- Zheng et al., “Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena” (2023): https://arxiv.org/abs/2303.16634
