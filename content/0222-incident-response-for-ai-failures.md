---
title: Incident response for AI failures
group: TRACK B — AI Product Management (core to frontier)
order: 222
---

# incident response for AI failures

> B10. Responsible AI, safety, security, privacy, governance [P0/L2]

## Definition
Incident response for AI failures is the prepared capability to detect, contain, communicate, remediate and learn from AI-specific incidents: wrong outputs at scale, biased decisions, data leakage, agent misbehaviour, provider outages and safety failures. It extends classic incident management with AI-specific detection, rollback of models and prompts, and customer redress.

## Intuition
AI incidents differ from ordinary outages: the system can be up, fast and confidently wrong. Detection may come from customers or social media rather than alarms. Response must therefore include quality monitoring, the ability to degrade or disable AI behaviour quickly, and remediation for people already affected — not only fixing the system going forward.


## How it works / Formal theory
Prepare before incidents: **detection** — quality monitors, drift and fairness alerts, complaint-theme tracking, provider status, anomaly detection on override and escalation rates; **severity levels** defined by customer harm, scale, regulatory exposure and reversibility; **containment levers** — feature flags to disable or degrade AI, model/prompt rollback, routing to human queues, rate limits, kill switches for agents; **roles** — incident commander, product, engineering, risk/compliance, communications, customer operations; **communication templates** for customers, partners and regulators, pre-approved in structure. During: declare early, contain first (stop the harm), preserve evidence (logs, model and prompt versions, affected population), assess scope from audit records, remediate affected customers proactively — corrections, refunds, reversed decisions — and meet regulatory notification duties. After: blameless postmortem with root cause across data, model, prompt, retrieval, guardrails and process; corrective actions tracked to closure; eval sets updated with incident cases so regression is tested. Game-day exercises rehearse AI scenarios, including the confidently-wrong-at-scale case.

```
AI incident severity = harm per customer × customers affected × duration undetected
detection speed is a severity multiplier — invest in quality monitoring
```

## Worked example (hypothetical)
Hypothetical: a model update causes an assistant to quote outdated fees to 40,000 customers over 6 hours. Detection: complaint-theme alert plus sampled-output quality monitor flag fee mismatches. Containment: feature flag reverts to previous model and prompt within 25 minutes; fee answers temporarily served from pricing engine only. Scope: audit logs identify affected sessions and quoted figures. Remediation: proactive messages, automatic refunds of differences, regulator notification assessment. Postmortem: stale cache plus missing eval slice for fee changes; both fixed, incident cases added to regression suite. Total customer harm contained to small refunds instead of an ombudsman wave.

## Comparisons & trade-offs
| Incident type | Detection | Containment | Remediation |
|---|---|---|---|
| Wrong outputs at scale | Quality monitors, complaints | Rollback, degrade, disable | Corrections, refunds, reversed decisions |
| Bias discovered | Fairness monitoring, audit | Pause decisions, human review | Re-decide affected cases, redress |
| Data leakage | Security alerts, reports | Revoke access, kill agent | Notification, regulator duties |
| Provider outage | Health checks | Failover, queue, manual path | Service credits, backlog clearance |
| Agent misbehaviour | Tool-call anomalies | Kill switch, privilege revoke | Undo actions, customer contact |

## Failure modes & traps
- **Uptime-only monitoring**: system green while outputs are wrong; quality signals must page.
- **No kill switch**: team debates while harm scales; containment levers must be pre-built and authorised.
- **Evidence destruction**: logs rotated or versions overwritten before investigation.
- **Silent fixes**: correcting the system without remediating affected customers; regulators and trust both suffer.
- **Postmortem without eval updates**: same failure recurs next model release.

## Deep dive: the mechanisms that decide quality

Most summaries of incident response for ai failures stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Detection and severity

Monitoring, user reports, and audit findings feed severity classification that accounts for harm scale, vulnerable users, and regulatory notification duties.

Judge detection and severity by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Containment options

Feature restriction, model rollback, threshold tightening, tool revocation, or full shutdown — pre-authorised so containment is fast.

Operationally, containment options should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### User remediation

Identification of affected users, correction, compensation where owed, and clear communication. Remediation completeness is part of incident closure.

The practical test for user remediation is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Postmortem and prevention

Blameless analysis, eval cases capturing the failure, control fixes with owners and dates, and verification that fixes hold.

Operationally, postmortem and prevention should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

## Formalism and measurement

Containment speed multiplies harm; pre-authorised shutdown and rollback options are therefore harm-reduction investments, not pessimism.

$$
\text{Incident harm} \approx \text{harm rate} \times \text{time to contain} + \text{unremediated residual}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: a faulty model update causes wrong fee explanations at 400 users per hour. Detection takes 2 hours; containment debate — who may roll back, what breaks if we do — takes 5 more. Harm accrues across 2,800 users. With pre-agreed rollback triggers and rehearsed authority, containment lands 30 minutes after detection: about 1,000 users affected, and remediation identification from traces is straightforward. The difference was not engineering talent; it was decision rights and rehearsal decided before the incident. AI incident response must be designed with the same specificity as launch plans, including regulatory notification clocks.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Incident response for AI failures flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Incident</tspan><tspan x="72" dy="15">detected</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Containment</tspan><tspan x="237" dy="15">applied</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Users</tspan><tspan x="402" dy="15">remediated</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Postmortem</tspan><tspan x="567" dy="15">actions</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is an AI incident response plan: severity tiers, containment authority, remediation process, notification duties, and rehearsal cadence. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Time to detect and contain | Hours from onset to detection and containment | Early warning before users or auditors find the problem. |
| Affected user identification | Share of harmed users identified and remediated | Early warning before users or auditors find the problem. |
| Postmortem action closure | Preventive actions completed on schedule | Early warning before users or auditors find the problem. |

The failure to design against first is this: containment waits on improvised authority while harm accrues at machine speed. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects are the substance of AI risk management, because harms rarely arrive as the single dramatic failure in the slide deck. They arrive as drift: a threshold tuned for one population applied to another, a vendor model updated silently, an oversight queue whose staffing did not grow with volume until review became rubber-stamping. Accountability diffuses across the model vendor, the platform team, and the product team unless one named owner holds the whole chain. Regulation also moves — obligations that are guidance today become audit requirements tomorrow — so records created now, in a form an independent reviewer can reconstruct, are an asset whose value only becomes visible under scrutiny. The mature posture is to treat every control as a product surface with its own users, metrics, and failure modes, rather than as paperwork appended after the real design is finished.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Why pre-authorise shutdown?**

Answer: Because harm scales with containment time and incident-time debate is slow and motivated. Pre-agreed triggers convert shutdown into procedure.

**Practice 2. When is an AI incident closed?**

Answer: When harm is contained, affected users remediated, regulatory duties met, and preventive actions verified — not when the model is patched.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether time to detect and contain is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit detection and severity — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: AI is confidently wrong at scale. First hour?** A: Declare incident, contain via rollback or disable, preserve evidence, scope affected customers from logs, start communications and remediation planning.
**Q: How do you detect AI incidents?** A: Quality and fairness monitors, complaint themes, override/escalation anomalies, sampled human review — not uptime alone.
**Q: Who communicates with customers and regulators?** A: Pre-assigned owners with templates; proactive, specific communication beats waiting for discovery.
**Q: What makes AI postmortems different?** A: Root cause spans data, model, prompt, retrieval and guardrails; corrective actions include new eval cases and monitoring thresholds.

## Cheat sheet
- Detect quality failures, not only outages.
- Pre-build containment: flags, rollback, kill switches, human routing.
- Preserve evidence; scope affected customers from audit logs.
- Remediate people, not only systems: corrections, refunds, reversals.
- Incident cases enter regression evals permanently.

## Metrics and rollout
Track time-to-detect, time-to-contain, affected-customer count, remediation completion and repeat-incident rate. Roll out readiness through game days covering wrong-at-scale, leakage and provider-outage scenarios, with communications and compliance at the table. Maintain runbooks per AI feature with containment levers and owners. Review incident metrics in governance forums; a falling time-to-detect is evidence that monitoring investment works.

## Readiness as a launch requirement
No consequential AI feature should launch without a named incident owner, containment levers tested in production-like conditions, monitoring that can detect quality failure, and customer remediation paths agreed with operations and compliance. Include AI scenarios in organisational crisis exercises, not only engineering game days, so communications, legal and executive decision-making are rehearsed. Maintain a severity matrix with notification duties per jurisdiction and sector. After every incident, update runbooks, evals and monitoring, and verify corrective actions closed. Readiness is perishable: rehearse on a calendar, especially after major model or autonomy changes.

Customer remediation should be budgeted and authorised in advance — refund authority, decision-reversal process, communication templates — so incident teams are not negotiating approvals while harm continues. Speed of redress is part of incident severity in regulators' and customers' eyes, and pre-authorisation is what makes speed possible.

## Sources

- NIST, AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- OWASP, Top 10 for LLM Applications: https://owasp.org/www-project-top-10-for-large-language-model-applications/
- EU AI Act text and summaries: https://artificialintelligenceact.eu/
