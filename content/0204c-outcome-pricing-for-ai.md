---
title: Outcome and resolution pricing for AI
group: TRACK B — AI Product Management (core to frontier)
order: 204.3
---

# Outcome and resolution pricing for AI

## Definition

Outcome pricing charges for verified results — resolved tickets, completed tasks, recovered payments, qualified leads — rather than seats or consumption. It aligns vendor and customer incentives most tightly: the vendor profits by succeeding efficiently, the customer pays only for value received. The catch is measurement: outcome definitions, verification, attribution windows, and dispute processes become product surfaces both sides must trust. Where outcomes are crisply verifiable in systems of record, outcome pricing is increasingly the winning AI model; where outcomes are fuzzy or delayed, it collapses into billing arguments.

## Deep dive: the mechanisms that decide quality

Most summaries of outcome and resolution pricing for ai stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Outcome definition

Resolved means what, exactly: no reopen within a window, customer confirmation, quality thresholds. Definitions must be machine-checkable in shared systems.

The practical test for outcome definition is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Verification and attribution

Who measures, from which system of record, with what audit rights. Attribution windows decide which results the AI caused.

Judge verification and attribution by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Risk sharing

Outcome pricing transfers performance risk to the vendor; pricing must include failure cost, and contracts need quality floors and remedies.

Operationally, risk sharing should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Hybrid structures

Platform fees cover fixed costs and commitment; outcome components price value. Pure outcome pricing can starve vendors during ramp-up.

Judge hybrid structures by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

## Formalism and measurement

Revenue follows verified value; margin depends on cost per outcome including failures, which the vendor now owns — the incentive alignment is the point.

$$
\text{Revenue} = \text{platform fee} + \text{verified outcomes} \times \text{price per outcome}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: an AI support agent priced at USD 0.90 per verified resolution plus USD 500 platform fee. A customer with 20,000 tickets and 55% verified resolution pays 11,000 x 0.90 + 500 = USD 10,400 monthly, against roughly USD 44,000 human cost for those resolutions. Vendor inference at USD 0.09 per resolution plus failure and support costs leaves healthy margin, and every quality improvement directly raises vendor revenue. The definition — resolved, no reopen in 72 hours, CSAT not negative — is verified in the customer's own helpdesk, making disputes rare. Outcome pricing turned quality engineering into revenue engineering.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Outcome and resolution pricing for AI flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Outcome defined</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Result verified</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Outcome billed</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Margin verified</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is an outcome pricing design: definition, verification in shared systems, attribution windows, quality floors, and hybrid structure. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Verified outcome rate | Outcomes meeting definition over attempts | Early warning before users or auditors find the problem. |
| Cost per verified outcome | Fully loaded vendor cost per billed result | Early warning before users or auditors find the problem. |
| Dispute rate | Billed outcomes contested by customers | Early warning before users or auditors find the problem. |

The failure to design against first is this: fuzzy outcome definitions convert every invoice into a negotiation and destroy trust in the model. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects dominate AI strategy because the underlying capability curve keeps moving. A feature that is a differentiator today becomes table stakes when the next model generation ships it natively, so the durable question is always what accumulates: proprietary data with consent to use it, workflow position, distribution, trust, or regulatory permission. Cost curves cut both ways — falling inference prices expand the addressable use cases while compressing the margin of anyone selling raw model access. Organisationally, AI features shift where scarce judgement sits, which changes hiring, support load, and who can credibly sign off on quality. The strategic error to avoid is evaluating each AI initiative as a standalone feature with standalone ROI; the portfolio effect — shared eval infrastructure, shared data pipelines, shared trust with customers — is usually where the compounding advantage actually lives.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. When is outcome pricing wrong?**

Answer: When outcomes are unverifiable, long-delayed, or weakly attributable to the AI. Then usage or seat hybrids align better without billing disputes.

**Practice 2. Customer games the outcome definition. Defence?**

Answer: Machine-checkable definitions in shared systems, audit rights, quality floors, and periodic definition reviews agreed contractually.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether verified outcome rate is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit outcome definition — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Failure modes and traps

- Outcome definitions neither side can verify mechanically.
- Attribution windows capturing results the AI did not cause.
- Vendor pricing ignoring failure and support costs.
- Quality degradation hidden inside outcome counts.

The common thread is that each failure is detectable before it is expensive, provided the metrics above are actually watched by a named owner. Treat this list as a pre-mortem checklist at design review: for every item, point to the control, the signal, and the response — or record the residual risk explicitly at the right authority level.

## Interview questions and model answers

**Q: Why does outcome pricing change engineering incentives?**
A: Vendor revenue rises with verified success and falls with failure cost, so quality, reliability, and efficiency work pays directly — alignment seat and usage models only approximate.

**Q: Platform fee in outcome pricing: why?**
A: Covers fixed costs, commitment, and ramp-up periods before outcome volume matures, stabilising both sides' planning.

## Cheat sheet

- Outcome definition: Resolved means what, exactly: no reopen within a window, customer confirmation, quality thresholds.
- Verification and attribution: Who measures, from which system of record, with what audit rights.
- Risk sharing: Outcome pricing transfers performance risk to the vendor; pricing must include failure cost, and contracts need quality floors and remedies.
- Hybrid structures: Platform fees cover fixed costs and commitment; outcome components price value.
- Measure against the simpler baseline; complexity must earn its cost.
- Bound the downside in code and process, not in intentions.

## Sources

- Iansiti & Lakhani, *Competing in the Age of AI* (Harvard Business Review Press, 2020).
- NIST, AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- Anthropic, “Building Effective Agents”: https://www.anthropic.com/engineering/building-effective-agents
