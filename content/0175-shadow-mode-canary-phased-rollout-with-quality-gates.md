---
title: Shadow mode, canary, phased rollout with quality gates
group: TRACK B — AI Product Management (core to frontier)
order: 175
---


# Shadow mode, canary, phased rollout with quality gates

## Definition
Shadow mode runs a new model or system on live traffic without showing its outputs to users, comparing them against the incumbent. Canary release exposes a small percentage of real users, then expands in phases. Quality gates are the pre-agreed metrics and thresholds that decide whether each phase expands, holds or rolls back. Together they are how probabilistic systems earn production exposure gradually, with evidence at each step.

## Intuition
A new pilot does not start with a full passenger load in a storm. They fly the simulator, then supervised routes, then solo. Shadow mode is the simulator with real weather data; canary is the supervised route with a few passengers; phased rollout is earning the full schedule. Skipping stages does not save time; it converts discoverable problems into incidents.


## How it works / Formal theory
Shadow mode: duplicate live inputs to the candidate, log outputs, compare quality (judge-scored sample), latency, cost and disagreement patterns against production. It catches distribution surprises safely, but cannot measure user behaviour — acceptance, edits, follow-ups — because users never saw the output. It also costs double inference on shadowed traffic, so sample rather than mirror everything when volume is high.

Canary: route a small, representative slice of users (1-5% typical) to the candidate with online metrics live: task success, acceptance/edit/override rates, escalation, latency, cost, harm signals. Phases expand — 5%, 25%, 50%, 100% — each gated. Gate criteria are written before the canary starts, including rollback triggers and who can pull them, because mid-incident is the wrong time to negotiate thresholds.

```
phase gate example (hypothetical):
expand if: task success within 1 pt of control, harm signals zero
           severity-5, p95 latency +<20%, cost/task +<15%
rollback if: any severity-5 harm, success drop >3 pts sustained 1 hr
```

Sample size discipline applies: a 1% canary of a low-traffic feature may take days to resolve a 2-point quality difference; plan phase durations from traffic and the effect size you must detect, not from impatience. Segment canaries carefully — early adopters and one geography may not represent the whole; a canary that excludes the risky segment proves little about it.

## Worked example
Hypothetical: replacing the model behind a claims assistant. Shadow on 20% sampled traffic for a week: judge-scored quality equal, but disagreements cluster on multi-vehicle claims where the candidate omits a required question. Fix, re-shadow clean. Canary 5% for three days: task success 87% versus 86% control, escalation flat, cost per task down 18%. Expand 25%, then 100% over two weeks, gates green throughout. Total elapsed: three weeks. The shadow phase caught, for free, a defect that a direct launch would have turned into mishandled claims and rework — the economic case for staging in one episode.

Communication during rollout is part of the mechanism, not decoration. Support teams need to know a canary is live, which users are in it, and how to report suspected issues with the identifiers engineers need. Users in regulated or high-stakes contexts may need disclosure that an AI system is assisting. A technically perfect rollout that surprises support or users converts small defects into trust incidents; brief the humans around the system with the same care as the gates themselves.

## Comparisons & trade-offs
| Stage | Real users affected | Measures | Cost | Misses |
|---|---|---|---|---|
| Offline evals | None | Golden-set quality | Low | Real distribution, behaviour |
| Shadow mode | None | Quality on live inputs, disagreement | Double inference on sample | User acceptance, edits |
| Canary | Small slice | Online metrics, harm, cost | Blast radius contained | Rare segments, slow effects |
| Phased rollout | Growing | Same, at scale | Monitoring effort | Long-term drift |
| Big-bang launch | Everyone | Everything, too late | Incident risk | Nothing — that is the problem |

## Failure modes & traps
- **Gates invented mid-rollout:** thresholds negotiated under pressure always bend toward shipping.
- **Canary slice unrepresentative:** only happy-path users or one region; risky segments untested until 100%.
- **Underpowered phases:** expanding before the sample can detect the harm you care about.
- **Shadow forever:** endless comparison without a decision rule or date.
- **Rollback untested:** the trigger fires and nobody knows if rollback actually works; rehearse it.
- **Watching averages only:** segment-level harm diluted in overall metrics during expansion.

## Deep dive: the mechanisms that decide quality

Most summaries of shadow mode, canary, phased rollout with quality gates stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Shadow mode

Run the new system on production traffic without user impact, comparing outputs offline. Shadow mode catches distribution surprises safely but cannot measure user behaviour change.

Judge shadow mode by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Canary cohorts

Expose a small, representative slice of real users with heightened monitoring and pre-agreed rollback triggers. Cohort selection must avoid concentrating risk on vulnerable users.

Judge canary cohorts by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Phased expansion with gates

Each expansion step requires quality, cost, and safety metrics inside thresholds for a defined window. Phases are evidence checkpoints, not calendar milestones.

Operationally, phased expansion with gates should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Rollback readiness

Rollback must be rehearsed: model, prompt, and configuration versions pinned, data migrations reversible, and decision authority named. An unrehearsed rollback is a second incident waiting inside the first.

Judge rollback readiness by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

## Formalism and measurement

Phased rollout is exposure management: total expected harm is the sum over phases, so small early cohorts buy information at bounded risk.

$$
\text{Exposure} = \sum_{\text{phases}} \text{users}_{\text{phase}} \times \text{duration}_{\text{phase}} \times P(\text{harm})
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: a new assistant version has an unknown severe-failure rate, prior estimate 0.5% of sessions. Shipping to 1,000,000 monthly users immediately exposes an expected 5,000 severe failures before detection. A canary of 5,000 users for three days exposes about 25 expected failures while estimating the rate within roughly plus or minus 0.2 points — enough to distinguish 0.5% from a disastrous 2%. If the canary measures 1.8%, rollback prevents the remaining exposure; if it measures 0.4%, expansion proceeds with evidence. The canary did not slow the launch meaningfully; it converted an unbounded bet into a priced experiment.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Shadow mode, canary, phased rollout with quality gates flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Shadow mode</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Canary cohort</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Phased</tspan><tspan x="402" dy="15">expansion</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Full rollout or</tspan><tspan x="567" dy="15">rollback</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a rollout plan: shadow criteria, canary cohort definition, phase gates, rollback triggers, and decision owners. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Canary quality delta | Quality, safety, and cost versus control cohort | Early warning before users or auditors find the problem. |
| Rollback trigger hits | Threshold breaches and time to rollback decision | Early warning before users or auditors find the problem. |
| Exposure before detection | Users affected before a regression was caught | Early warning before users or auditors find the problem. |

The failure to design against first is this: a full launch discovers a severe failure class at maximum exposure because no phase was small enough to learn safely. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects are where evaluation programmes quietly succeed or fail. A metric that becomes a target invites optimisation against its blind spots, so every headline number needs a paired counter-metric that would move if the team were gaming the first. Sampling choices are equally consequential: an eval set drawn only from easy, recent, English-language, high-volume traffic will certify a system that fails exactly the users with the least recourse. Judge and rubric drift mean last quarter's score is not automatically comparable to this quarter's, so versioning the instrument is as important as versioning the model. And evaluation has an opportunity cost — every hour of labelling spent re-confirming a stable slice is an hour not spent probing a new failure class — which is why mature teams budget eval effort by decision value: what launch, rollback, or investment decision will this measurement actually change?

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Shadow results look perfect. Skip canary?**

Answer: No: shadow cannot measure user behaviour, trust, or downstream actions. It de-risks output quality; canary de-risks the socio-technical system. Both gates earn their place.

**Practice 2. Canary metrics are noisy at small cohort size. Response?**

Answer: Extend duration, enrich instrumentation, or accept wider margins with stricter rollback triggers — but do not expand exposure merely to get cleaner numbers on a possibly harmful change.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether canary quality delta is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit shadow mode — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: Shadow versus canary — what does each prove?**
A: Shadow proves quality on live inputs without user risk, but not user behaviour. Canary proves online metrics on a small real slice. You need both for consequential changes.

**Q: How do you set phase gates?**
A: Pre-agreed thresholds on task success, harm, latency and cost versus control, with rollback triggers and named authority, written before exposure starts.

**Q: Canary looks fine after a day. Expand?**
A: Only if the sample can detect the effect sizes that matter, including in risky segments. Duration follows statistics, not enthusiasm.

**Q: When is big-bang acceptable?**
A: Trivially reversible, low-stakes changes with strong offline evidence — and even then, a brief canary is cheap insurance.

**Q: Rollback criteria?**
A: Any severity-5 harm, sustained quality drop beyond threshold, cost or latency breach — defined in advance, rehearsed, executable in minutes.

## Cheat sheet
- Shadow: live inputs, no user exposure, no behaviour signal.
- Canary: small representative slice, online metrics, contained blast radius.
- Gates and rollback triggers written before rollout starts.
- Phase duration from sample-size maths, not impatience.
- Segment metrics during expansion; averages hide harm.
- Rehearse rollback before you need it.

## Sources

- OpenAI, “Working with evals” (developer documentation): https://platform.openai.com/docs/guides/evals
- Hamel Husain, “Your AI Product Needs Evals”: https://hamel.dev/blog/posts/evals/
- Zheng et al., “Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena” (2023): https://arxiv.org/abs/2303.16634
