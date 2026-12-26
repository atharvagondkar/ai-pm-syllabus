---
title: Launch go/no-go thresholds and rollback triggers
group: TRACK B — AI Product Management (core to frontier)
order: 181
---


# Launch go/no-go thresholds and rollback triggers

## Definition
Launch thresholds are pre-agreed, measurable criteria an AI system must meet to ship or expand: quality by slice, harm limits, latency and cost ceilings, operational readiness. Rollback triggers are the pre-agreed conditions under which a launched system is reverted, throttled or paused, with named authority and a rehearsed mechanism. Both convert launch from an argument into a decision procedure.

## Intuition
Aviation does not debate at the end of the runway whether the weather feels acceptable; minima are published in advance, and below them you do not take off, whoever is waiting. Rollback triggers are the same discipline after takeoff: defined conditions for returning to the airport, decided calmly on the ground. AI launches need minima because demo enthusiasm and deadline pressure are exactly the weather that bends judgement.


## How it works / Formal theory
Thresholds span four families. Quality: headline and per-slice scores on golden sets, with sample sizes adequate to resolve the threshold. Harm: zero-tolerance categories (safety, compliance, privacy) plus harm-weighted failure ceilings. Performance: latency percentiles and cost per successful task under realistic load. Readiness: monitoring, alerting, rollback rehearsed, support briefed, incident owner named.

Set thresholds from stakes and alternatives, not aspiration. The relevant comparison is the status quo — human process, previous model, no feature — including its error rate, which is rarely zero.

```
go if: quality >= threshold per critical slice
       AND zero severity-5 failures in eval + shadow
       AND p95 latency and cost/task within ceilings
       AND rollback rehearsed, monitoring live, owner named
no-go is a decision with a fix list, not a verdict on the team
```

Rollback triggers mirror thresholds in production terms: harm signal, sustained quality or success drop versus control, cost or latency breach, error-rate spike. Each trigger names the metric, window, threshold, action (full rollback, throttle to previous version, disable feature flag) and who may pull it without escalation. Speed matters: a trigger that requires a meeting is a suggestion. Partial rollback options — by segment, region or feature — should exist where blast radius can be contained more precisely.

Decisions and overrides are recorded: who approved launch against which numbers, who overrode a trigger and why. This record is what makes the next launch smarter and audits survivable.

## Worked example
Hypothetical: launching an AI triage assistant for insurance claims. Thresholds: routing accuracy at least 92% overall and 88% in each language slice, zero missed fraud-flag cases in eval, p95 latency under 3 seconds, cost per claim below the manual baseline. Eval: 93% overall, one language at 86% — no-go for that slice, go for others with the weak slice routed to humans. Two weeks later the slice clears 89% after corpus work and launches. In production, a rollback trigger on escalation-rate spike fires during a storm-related surge; investigation shows genuine volume change, not quality failure, and the trigger is refined with volume normalisation. The system of thresholds caught a real gap, permitted a partial launch, and improved itself — each outcome better than a binary ship/delay argument.

## Comparisons & trade-offs
| Decision style | Speed | Risk | Learning | Fits |
|---|---|---|---|---|
| Pre-agreed thresholds + triggers | Fast when green | Bounded | Recorded, cumulative | Consequential launches |
| Stakeholder judgement on demo | Fast | Unbounded tail | Anecdotal | Prototypes only |
| Zero-risk absolutism | Never ships | Opportunity cost | None | Nothing; status quo has risks too |
| Ship and monitor vaguely | Fast | Incidents as discovery | Expensive | Low-stakes, reversible only |

## Failure modes & traps
- **Thresholds set after seeing results:** minima negotiated to fit the weather; the procedure becomes theatre.
- **Headline-only thresholds:** slice failures launch inside a passing average.
- **No zero-tolerance category:** severity-5 harm averaged against tone improvements.
- **Rollback unrehearsed or unauthorised:** trigger fires, mechanism fails or nobody dares pull it.
- **Status quo assumed perfect:** AI held to 100% against a human process at 91%.
- **Overrides unrecorded:** the organisation relearns the same lesson at full price.

## Deep dive: the mechanisms that decide quality

Most summaries of launch go/no-go thresholds and rollback triggers stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Pre-agreed thresholds

Go/no-go criteria written before results arrive — quality floors by slice, safety limits, cost ceilings, latency budgets — prevent motivated reasoning at the launch meeting.

The practical test for pre-agreed thresholds is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Evidence package

The decision needs eval results with margins, canary data, failure analysis, operational readiness, and rollback rehearsal, in one package a sceptic can audit.

Judge evidence package by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Decision rights and override

Name who decides, who can veto on safety or compliance grounds, and how overrides are recorded with accountable ownership. Ambiguous authority defaults to shipping.

Judge decision rights and override by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Rollback triggers

Post-launch triggers mirror launch thresholds: metric breaches, incident classes, or complaint patterns that automatically pause or roll back without a fresh debate.

Operationally, rollback triggers should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

## Formalism and measurement

Using the lower confidence bound against the floor, rather than the point estimate, makes small samples fail safe instead of passing on luck.

$$
\text{Ship if } \forall\ \text{gated slices } s: \hat{p}_s - z \cdot SE_s \geq \text{floor}_s
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: a safety slice must pass at 98% or better. The eval shows 98.6% on 350 cases: standard error is sqrt(0.986 x 0.014 / 350) = 0.63 points, so the 95% lower bound is about 97.4% — below the floor. Point-estimate thinking ships; lower-bound thinking requires more cases or a better system. Enlarging the safety slice to 1,500 cases at the same rate gives a lower bound near 98.0%, a defensible pass. The argument at the launch meeting is then about evidence sufficiency, which is the right argument, instead of about optimism, which is not.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Launch go/no-go thresholds and rollback triggers flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Thresholds</tspan><tspan x="72" dy="15">pre-agreed</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Evidence</tspan><tspan x="237" dy="15">reviewed</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Go or no-go</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Rollback</tspan><tspan x="567" dy="15">triggers armed</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a launch decision record: thresholds, evidence package, decision and dissent, rollback triggers, and owners. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Threshold adherence | Launches meeting all pre-agreed floors | Early warning before users or auditors find the problem. |
| Override frequency and outcomes | Recorded overrides and their subsequent results | Early warning before users or auditors find the problem. |
| Rollback trigger performance | Breaches detected and acted on within target time | Early warning before users or auditors find the problem. |

The failure to design against first is this: launch criteria are negotiated after results are known, so thresholds bend to fit the desired answer. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects are where evaluation programmes quietly succeed or fail. A metric that becomes a target invites optimisation against its blind spots, so every headline number needs a paired counter-metric that would move if the team were gaming the first. Sampling choices are equally consequential: an eval set drawn only from easy, recent, English-language, high-volume traffic will certify a system that fails exactly the users with the least recourse. Judge and rubric drift mean last quarter's score is not automatically comparable to this quarter's, so versioning the instrument is as important as versioning the model. And evaluation has an opportunity cost — every hour of labelling spent re-confirming a stable slice is an hour not spent probing a new failure class — which is why mature teams budget eval effort by decision value: what launch, rollback, or investment decision will this measurement actually change?

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. All thresholds pass except one slice on a small sample. Options?**

Answer: Gather more evidence on that slice, narrow the launch to exclude it, add compensating controls, or record an accountable override. What you must not do is silently redefine the threshold.

**Practice 2. Why pre-agree rollback triggers?**

Answer: Because post-incident debate is slow and motivated. Pre-agreed triggers convert rollback into procedure executed at machine-relevant speed.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether threshold adherence is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit pre-agreed thresholds — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: How do you set launch thresholds?**
A: From stakes and the status-quo baseline: quality per critical slice, zero-tolerance harm categories, latency and cost ceilings, readiness checks — agreed before results are seen.

**Q: Quality passes overall, one slice fails. Ship?**
A: Partial launch excluding or human-routing the failing slice, with a fix plan and re-test. Binary thinking wastes both safety and speed.

**Q: What makes a rollback trigger real?**
A: Named metric, window, threshold, action and authorised puller, with the mechanism rehearsed. Anything requiring a meeting is a suggestion.

**Q: Stakeholder pushes to ship below threshold. Response?**
A: Show the numbers against pre-agreed minima, name the specific risk and its owner, offer partial launch or a dated fix path. If overridden, record who accepted the risk.

**Q: Thresholds versus canary gates?**
A: Launch thresholds govern initial exposure; canary gates govern expansion. Same discipline, applied at each stage of exposure.

## Cheat sheet
- Minima agreed before results; below them, no takeoff.
- Thresholds: quality per slice, harm zero-tolerance, latency, cost, readiness.
- Compare against the real status quo, not perfection.
- Partial launch beats binary ship/delay when one slice fails.
- Rollback triggers: metric, window, threshold, action, authorised puller, rehearsed.
- Record decisions and overrides; audits and learning both need it.

## Sources

- OpenAI, “Working with evals” (developer documentation): https://platform.openai.com/docs/guides/evals
- Hamel Husain, “Your AI Product Needs Evals”: https://hamel.dev/blog/posts/evals/
- Zheng et al., “Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena” (2023): https://arxiv.org/abs/2303.16634
