---
title: Approval and intervention UX
group: TRACK B — AI Product Management (core to frontier)
order: 188
---

# approval and intervention UX

> B8. AI UX and human–AI interaction [P0/L2]

## Definition
Approval and intervention UX is the set of controls by which a human authorises, edits, redirects, pauses or stops AI actions — before execution (approval gates), during execution (interrupt, steer), and after execution (reject, revert). It operationalises human-in-the-loop: the design question is not whether a human is involved, but where their judgement is applied so it catches real errors without becoming a rubber stamp.

## Intuition
Approval is a scarce resource: human attention. Spend it where error cost is high and human judgement actually outperforms the model. If you gate everything, reviewers stop reading and approve reflexively — the gate becomes decoration that adds latency and false assurance. If you gate nothing, the first visible failure destroys trust. The craft is allocating attention by risk.


## How it works / Formal theory
Design four elements. **Trigger policy**: which actions need approval — by irreversibility, value threshold, novelty, low model confidence, or policy sensitivity. **Review payload**: what the approver sees — proposed action, diff against current state, evidence, confidence, and what happens if rejected; never just "Approve?" with no context. **Actions available**: approve, edit-then-approve, reject with reason, escalate, and bulk-approve for homogeneous low-risk batches with sampling. **Queue mechanics**: SLA timers, delegation, expiry (stale approvals auto-cancel), and separation of duties for high-value items (requester ≠ approver). Measure reviewer behaviour: approval rate, median review time, override rate. A 99.5% approval rate with 2-second reviews signals a broken gate — either the model is so good the gate should be sampled, or reviewers have given up. Intervention during execution needs a visible stop control and checkpointing so stopping leaves a consistent state, not half-written records.

```
gate an action when: P(error) × cost_of_error > review_cost + delay_cost
sample-review when error cost is low but drift detection still matters
```

## Worked example (hypothetical)
Hypothetical: an AI agent processes supplier invoice payments. Policy: auto-pay under USD 1,000 from known vendors with matching PO; approval required above USD 1,000, for new vendors, or when bank details changed. Of 5,000 monthly invoices, 4,200 auto-pay, 800 enter the queue. Reviewers see invoice image, extracted fields, PO match status and bank-detail diff. Median review is 45 seconds; rejection rate 6%, mostly duplicate invoices. The bank-detail-change rule catches the highest-value fraud pattern while the queue stays small enough that reviewers still read. If everything were gated, 5,000 reviews at 45 seconds is 62 hours monthly — and quality would collapse.

## Comparisons & trade-offs
| Pattern | Catches errors | Latency | Failure risk |
|---|---|---|---|
| Approve every action | In theory | High | Rubber-stamping |
| Risk-based gates | Where it matters | Low overall | Threshold gaming, missed classes |
| Post-hoc sampling review | Drift, not single errors | None | Harm already done |
| Edit-then-approve | Yes, and improves data | Medium | Reviewer becomes unpaid operator |
| Two-person rule | Fraud, collusion-resistant | Highest | Bottlenecks, diffusion of responsibility |

## Failure modes & traps
- **Context-free approval**: approver cannot verify, so they trust the AI — the gate adds accountability theatre, not safety. If a human cannot realistically check it, redesign the payload or drop the gate.
- **Alert fatigue**: too many low-value gates; the one critical approval gets clicked through.
- **Stale approvals**: approving a proposal whose underlying data changed hours ago; bind approval to a state version and expire it.
- **No reject path with feedback**: rejections without reasons teach the system nothing and frustrate reviewers.
- **Blame sink**: using approval to transfer liability to the reviewer for model behaviour they could not assess. Regulators and courts see through this.

## Deep dive: the mechanisms that decide quality

Most summaries of approval and intervention ux stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Approval request design

A good request states the action, its consequence, the evidence, and the deadline, in the channel where the approver actually works. Vague requests get vague approvals.

Judge approval request design by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Edit as a first-class outcome

Approvers often want to adjust rather than accept or reject; inline editing captures that judgement and generates training signal. Binary gates waste the most informative response.

Operationally, edit as a first-class outcome should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Queue and fatigue management

Batch low-stakes approvals, escalate ageing items, and monitor approval latency and overturn rates for fatigue. The queue is part of the control system.

The practical test for queue and fatigue management is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Intervention during execution

For long-running agents, users need pause, redirect, and stop controls mid-task, with state preserved. Intervention only at the end is supervision in name only.

The practical test for intervention during execution is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

## Formalism and measurement

A composite intuition: healthy approval shows meaningful overturns, low escapes, and review times compatible with actually reading the evidence.

$$
\text{Approval quality} \approx \text{overturn rate} \times \text{escape rate}^{-1} \times \text{review time adequacy}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: an approvals queue handles 800 items daily. Median review time falls from 45 seconds to 6 seconds over a quarter while overturn rate falls from 9% to 0.8% and escapes found by audit rise from 0.3% to 1.9%. The interface did not change; queue volume doubled and approvers adapted by skimming. Fixes are systemic: raise auto-approval thresholds for low-value items to cut volume, batch similar items with diffs highlighted, and seed known-bad items to measure catch rate continuously. Approval UX is therefore also workforce design — the best interface cannot rescue an impossible queue.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Approval and intervention UX flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Approval</tspan><tspan x="72" dy="15">requested</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Evidence shown</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Approve edit</tspan><tspan x="402" dy="15">reject</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Decision logged</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is an approval UX spec: request format, edit affordances, queue rules, fatigue monitoring, and mid-task intervention controls. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Overturn and edit rates | Share of requests changed by approvers | Early warning before users or auditors find the problem. |
| Escape rate | Bad actions approved, found by audit | Early warning before users or auditors find the problem. |
| Review time distribution | Median and tail time per approval | Early warning before users or auditors find the problem. |

The failure to design against first is this: approval queues grow until skimming is rational, and the control exists only in the process diagram. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects in AI user experience are mostly about learned behaviour. Users calibrate how much to check based on the last several outcomes they saw, not on your stated accuracy, so a run of fluent successes silently trains over-reliance right before the consequential failure. Copy, defaults, and ordering all teach a mental model of what the system is; if that model is wrong, users will ask for things outside the capability envelope and blame themselves or the product when it fails. Accessibility and language coverage are not polish here — an AI feature that only works well for fast typists writing standard English redistributes its benefits toward already-advantaged users. Finally, every feedback control you ship creates an expectation that feedback changes something; collecting signals you never act on, or never acknowledge, teaches users that the product does not listen, which is worse than not asking.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Approvals are near-instant and universal. Healthy?**

Answer: Almost certainly not: check review times, seed known-bad items, and audit escapes. Instant universal approval indicates fatigue, poor evidence display, or thresholds set where nothing matters.

**Practice 2. Why make edit a first-class outcome?**

Answer: Edits capture expert judgement in usable form, improve the immediate outcome, and label exactly where agent judgement diverged — signal binary gates discard.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether overturn and edit rates is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit approval request design — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: How do you stop rubber-stamping?** A: Fewer, higher-value gates; rich review payloads; monitor approval rate and review time; seed known-bad items to test reviewer vigilance; rotate and cap queue load.
**Q: When is human approval the wrong control?** A: When volume or speed exceeds human capacity, or the human has no informational advantage. Then use constraints, simulations, sampling and post-hoc audit instead.
**Q: What metrics for an approval queue?** A: Queue age vs SLA, approval/override rates, seeded-error catch rate, downstream error rate of approved items, reviewer time per decision.
**Q: How do approvals interact with autonomy over time?** A: Earn autonomy: start gated, publish accuracy by action class, relax thresholds where sustained performance and low harm justify it, tighten automatically on incidents.

## Cheat sheet
- Gate by risk: irreversibility × value × novelty × low confidence.
- Payload = proposed action + diff + evidence + consequence of rejection.
- 99%+ approval with seconds-long reviews = broken gate; sample instead.
- Expire stale approvals; separate requester and approver for high value.
- Capture rejection reasons; they are training and policy data.

## Metrics and rollout
Run the queue as an operations product: track arrival rate, reviewer capacity, queue age percentiles, SLA breach rate, and decision quality measured by downstream outcomes of approved and rejected items. Staffing maths matters — if arrivals exceed reviewer throughput at quality-preserving review times, the answer is narrower gates or better models, not faster clicking. Roll out gates conservatively for a new action class, publish weekly accuracy and override data, and pre-commit to the thresholds at which gates relax or tighten, so autonomy changes are evidence-driven rather than vibes-driven. Include reviewer experience in the roadmap: keyboard shortcuts, batch handling and clear diffs are safety features, because a miserable queue produces careless approvals.

## Sources

- Microsoft, Human-AI eXperience (HAX) Toolkit: https://www.microsoft.com/en-us/haxtoolkit/
- Google PAIR, People + AI Guidebook: https://pair.withgoogle.com/guidebook/
- Amershi et al., “Guidelines for Human-AI Interaction” (CHI 2019): https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/
