---
title: Proactive/background agents
group: TRACK B — AI Product Management (core to frontier)
order: 160
---


# Proactive/background agents

## Definition
Proactive or background agents work without being prompted in the moment: they run on schedules, watch for events, and initiate contact or action when conditions are met — a daily briefing, a price-drop alert, a draft prepared before a meeting, a stuck process nudged. The defining shift is initiative: the system decides when to speak, which makes relevance, timing and restraint the core product problems.

## Intuition
A reactive assistant is a good employee who answers questions. A proactive agent is a chief of staff who walks in and says "this needs you now, and here is the draft." That is enormously valuable when right and infuriating when wrong: every interruption spends trust. The product is therefore mostly a judgement about when *not* to speak.


## How it works / Formal theory
The architecture: triggers (schedule, event stream, threshold crossing), a relevance filter, preparation (gather context, draft the artefact), a delivery decision (interrupt now, batch into a digest, or stay silent), and feedback capture. Each stage needs its own quality bar, because errors multiply: a real event, poorly judged, badly timed, is still a bad interruption.

The governing trade-off is precision versus recall of interruptions. Users forgive a missed low-value alert; they disable a system that cries wolf. In practice, proactive systems should start high-precision and earn recall.

```
value per interruption = P(relevant) x benefit if relevant
                         - interruption cost - trust erosion if wrong
ship only when expected value is clearly positive
```

Controls that make initiative acceptable: explicit subscriptions ("watch this, tell me if X"), quiet hours and channel choice, frequency caps, one-tap feedback ("useful / not now / never this"), and visible reasoning ("because the price fell 12% since Tuesday"). Autonomy should also be tiered: notify, prepare a draft, act within an envelope — each tier opt-in separately. Background action without notification is the highest tier and needs the strongest audit trail.

Evaluation is longitudinal: acceptance rate of suggestions, disable/mute rate, time saved claimed versus measured, and — hardest — the counterfactual of what would have been missed. Short-term click rates reward clickbait interruptions; retention and mute rate tell the truth.

## Worked example
Hypothetical: an agent watches a merchant's settlements and alerts on anomalies. Version one alerts on any day-over-day change over 5%: 22 alerts a week, 3 genuinely useful, mute rate 31% within a month. Version two learns each merchant's weekday seasonality, alerts only on deviations from expected pattern with a prepared explanation and suggested action, caps at 3 alerts a week, and batches low-severity items into a Monday digest: 4 alerts a week, 3 useful, mute rate 4%. Recall of true anomalies barely changed; precision and restraint transformed the product.

There is also a cold-start problem unique to proactive systems: the agent must learn what a user values without spamming them during the learning. The honest solution is explicit preference capture at setup — topics, thresholds, channels, quiet hours — refined by feedback, rather than silent inference from behaviour. Users who configured the watch forgive its occasional misses; users who never asked to be interrupted forgive nothing. Consent, in other words, is not a legal wrapper on proactive design; it is the mechanism that makes the precision problem solvable.

## Comparisons & trade-offs
| Mode | User value | Interruption cost | Trust risk | Fits |
|---|---|---|---|---|
| Immediate alert | High when urgent | High | High if wrong | Fraud, outages, deadlines |
| Digest/batch | Medium | Low | Low | Trends, summaries, FYIs |
| Prepared draft, silent | High, discovered in flow | Near zero | Low | Meetings, replies, reports |
| Autonomous action + report | Highest | Low | Highest | Proven, bounded, reversible |
| Reactive only | On demand | Zero | None | Baseline; misses time-sensitive value |

## Failure modes & traps
- **Crying wolf:** low-precision alerts train users to ignore or disable the system permanently.
- **Trigger without judgement:** firing on raw events instead of relevance to this user, now.
- **No frequency cap or quiet hours:** technically correct alerts at 3 a.m.
- **Opaque initiative:** acting or alerting without showing why; users cannot calibrate trust or correct the system.
- **Feedback ignored:** "not useful" taps that change nothing teach users the controls are decorative.
- **Autonomy creep:** notify quietly becomes act, without fresh consent.
- **Measuring clicks:** optimising interruption copy for engagement instead of outcomes and mute rate.

## Deep dive: the mechanisms that decide quality

Most summaries of proactive/background agents stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Trigger quality and false positives

A proactive agent is judged by its interruptions: every false alarm spends trust that true positives must re-earn. Trigger precision matters more than recall until trust is established, which inverts the usual machine-learning instinct.

The practical test for trigger quality and false positives is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Initiative versus intrusion

The line between helpful and creepy is consent, context, and reversibility: acting on data the user forgot they shared, at a moment they did not choose, needs a higher bar than responding to a request. Make the trigger legible — why now, based on what — in the notification itself.

The practical test for initiative versus intrusion is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Background execution safety

Unattended agents need the full envelope discipline: budgets, permissions, idempotency, and a kill switch, because nobody is watching when they misbehave at 3 a.m. Stale triggers must expire rather than fire late into a changed world.

Operationally, background execution safety should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Notification economics

Attention is the scarce resource being spent. Batch, summarise, respect quiet hours, and measure dismissal and disable rates as first-class quality signals — a disabled proactive feature has zero recall regardless of model quality.

Judge notification economics by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

## Formalism and measurement

False alerts cost more trust than true alerts earn — the asymmetry factor lambda is why proactive systems must launch conservative and earn the right to be bolder with measured precision.

$$
\text{Trust balance} \approx \sum \left( \text{value of true alerts} - \lambda \cdot \text{cost of false alerts} \right), \quad \lambda > 1
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: a proactive agent warns about unusual account activity. In a month it fires 1,000 alerts; 180 are genuine issues worth USD 25 each in prevented loss and goodwill, while 820 are false alarms costing an estimated USD 4 each in attention and annoyance, with lambda of 2 reflecting trust asymmetry. Trust balance = 180 x 25 - 2 x 820 x 4 = 4,500 - 6,560 = negative — the feature is net harmful despite catching real problems. Raising the trigger threshold to fire 400 alerts with 150 genuine gives 150 x 25 - 2 x 250 x 4 = 3,750 - 2,000 = positive 1,750. Lower recall, higher precision, healthier product: the opposite of the instinct to catch everything.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Proactive/background agents flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Trigger fires</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Agent prepares</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Notify or act</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">User feedback</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a trigger policy: firing conditions, precision target, expiry, quiet hours, and the disable-rate threshold that forces a threshold review. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Alert precision | Share of proactive alerts users judge worth receiving | Early warning before users or auditors find the problem. |
| Disable and dismissal rates | Users turning the feature off or ignoring it | Early warning before users or auditors find the problem. |
| Action rate on true alerts | Genuine alerts that lead to the intended user action | Early warning before users or auditors find the problem. |

The failure to design against first is this: false-positive interruptions train users to disable the feature, after which even perfect detection reaches nobody. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects decide whether an agent feature survives contact with production. Every additional step multiplies the chance of a silent deviation, so reliability must be budgeted per step, not quoted per demo. Latency and cost also compound: a design that is charming at three tool calls can be unusable at thirty, both because the user waits and because each intermediate artefact becomes context that later steps must re-read. State is the third compounding quantity — the longer a task runs, the more its working memory diverges from the systems of record it touches, and the more a resume, retry, or partial failure needs an explicit reconciliation rule rather than a hopeful re-run. Finally, autonomy changes the user's job from doing to supervising, and supervision is itself work that must be designed, staffed, and measured; an agent that saves ten minutes of execution but creates twelve minutes of checking has negative value no matter how impressive the trajectory looks in a launch review.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Recall is 95% but users are disabling the feature. What is wrong?**

Answer: Precision and interruption cost: users experience the false alarms, not the recall statistic. Raise thresholds, batch low-urgency items, explain triggers, and optimise the trust balance rather than detection recall alone.

**Practice 2. Why must background triggers expire?**

Answer: Because the world changes: a reminder, price alert, or prepared action based on stale state can be wrong or harmful when it finally fires. Expiry plus re-validation at fire time keeps proactive action grounded in current facts.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether alert precision is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit trigger quality and false positives — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: How do you decide an agent may interrupt?**
A: Expected value: probability of relevance times benefit, minus interruption and trust cost. Start high-precision, use subscriptions and caps, and let users tune.

**Q: Alert versus digest versus silent draft?**
A: Urgency and actionability decide: immediate only when delay destroys value; digest for awareness; silent preparation when the artefact will be found in flow.

**Q: Metrics for proactive features?**
A: Suggestion acceptance, mute/disable rate, precision of alerts sampled by humans, retention of the feature at 30/90 days — not click-through.

**Q: How does autonomy tiering work?**
A: Notify, then prepare, then act within an envelope, each separately opted in, with audit and easy demotion. Evidence earns each tier.

**Q: Biggest design mistake?**
A: Treating initiative as a capability demo instead of a trust budget. Every interruption is a withdrawal; the system must deposit more value than it withdraws.

## Cheat sheet
- Initiative shifts the problem to relevance, timing and restraint.
- Precision before recall; crying wolf gets the feature disabled.
- Triggers need a relevance filter and a delivery decision, not raw firing.
- Subscriptions, quiet hours, frequency caps, one-tap feedback.
- Tier autonomy: notify, prepare, act — separately consented.
- Judge by acceptance and mute rate over months, not clicks.

## Sources

- Anthropic, “Building Effective Agents” (engineering guide): https://www.anthropic.com/engineering/building-effective-agents
- Yao et al., “ReAct: Synergizing Reasoning and Acting in Language Models” (2022): https://arxiv.org/abs/2210.03629
- Model Context Protocol documentation: https://modelcontextprotocol.io/
