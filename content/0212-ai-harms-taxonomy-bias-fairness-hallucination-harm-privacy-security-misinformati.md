---
title: AI harms taxonomy (bias/fairness, hallucination harm, privacy, security, misinformation, over-reliance, exclusion)
group: TRACK B — AI Product Management (core to frontier)
order: 212
---

# AI harms taxonomy (bias/fairness, hallucination harm, privacy, security, misinformation, over-reliance, exclusion)

> B10. Responsible AI, safety, security, privacy, governance [P0/L2]

## Definition
An AI harms taxonomy is a structured catalogue of ways AI systems can hurt people and organisations: bias and unfair discrimination, hallucination and misinformation, privacy violation, security compromise, over-reliance and deskilling, exclusion, manipulation, and environmental cost. The taxonomy turns vague concern into checkable categories for design review, testing and incident classification.

## Intuition
Teams cannot mitigate harms they have not named. A taxonomy forces the question "which of these could our feature cause, to whom, how badly, and how would we know?" before launch, when fixes are cheap. It also prevents the common failure of treating safety as only content moderation while the real harm is a wrongly denied loan or a leaked document.


## How it works / Formal theory
For each harm class, assess likelihood, severity, affected population and detectability. **Bias/fairness**: training data and proxy variables produce disparate outcomes in credit, hiring, fraud flags. **Hallucination harm**: fabricated facts acted upon — wrong fees, invented policy, false citations. **Privacy**: memorisation, retrieval leakage across tenants, inference of sensitive traits. **Security**: prompt injection, data exfiltration via tools, excessive agency. **Misinformation**: scaled generation of false content, impersonation, deepfakes. **Over-reliance**: automation bias, deskilling, loss of human judgement capacity. **Exclusion**: language, disability, connectivity or literacy barriers locking groups out. **Manipulation**: persuasive personalisation exploiting vulnerability. Frameworks to anchor: NIST AI Risk Management Framework (govern, map, measure, manage), ISO/IEC 42001, and regulator guidance such as MAS FEAT principles in Singapore finance. For each relevant harm, define a test (bias metrics by segment, hallucination rate on golden sets, red-team scenarios), a mitigation (data fixes, guardrails, human oversight, scope limits) and a residual-risk owner who signs off.

```
risk priority = severity × likelihood × scale ÷ detectability
low detectability raises priority: silent harms outrank loud ones
```

## Worked example (hypothetical)
Hypothetical: a lender reviews an AI pre-screening tool with the taxonomy. Bias: approval-rate gap across ethnic proxies in training data — test disparate impact, mitigate with feature review and threshold analysis. Hallucination: explanation letters citing wrong reasons — constrain to reason codes from the decision engine. Privacy: documents from one applicant surfacing in another's summary — tenant isolation tests. Exclusion: English-only interface in a multilingual market — language roadmap. Over-reliance: officers rubber-stamping — seeded-error checks. Each harm gets an owner, a metric and a launch gate; two launch blockers are found that a generic safety review would have missed.

## Comparisons & trade-offs
| Harm | Typical signal | Primary mitigation |
|---|---|---|
| Bias/discrimination | Outcome gaps by segment | Data/feature review, fairness metrics, appeal paths |
| Hallucination | Wrong facts in sampled outputs | Retrieval grounding, verification, scope limits |
| Privacy leakage | Cross-tenant or memorised data | Isolation, minimisation, redaction |
| Security | Injection, exfiltration in red team | Least privilege, tool controls, screening |
| Over-reliance | Acceptance of seeded errors | Calibration design, audit sampling |
| Exclusion | Completion gaps by group | Accessibility, language, channel parity |

## Failure modes & traps
- **Taxonomy as checklist theatre**: boxes ticked with no tests, metrics or owners behind them.
- **Average-user thinking**: harms concentrate on minorities, vulnerable users and edge cases; segment the analysis.
- **Only content harms**: focusing on offensive output while decision harms go unexamined.
- **No incident feedback**: real harms not classified back into the taxonomy, so the catalogue never learns.
- **Residual risk unowned**: risks noted, nobody accountable for accepting them.

## Deep dive: the mechanisms that decide quality

Most summaries of ai harms taxonomy (bias/fairness, hallucination harm, privacy, security, misinformation, over-reliance, exclusion) stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Bias and fairness harms

Systematic disadvantage to protected or vulnerable groups through data, design, or deployment choices — measured by outcome disparities, not intentions.

Judge bias and fairness harms by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Hallucination and misinformation harms

Confident falsehoods causing financial, health, or reputational damage, scaled by automation and user trust.

Judge hallucination and misinformation harms by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Privacy and security harms

Data leakage, re-identification, injection, and exfiltration through AI surfaces, including tools and memory.

The practical test for privacy and security harms is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Over-reliance and exclusion harms

Deskilling, automation bias, and services that work worse for minorities, disabled users, or low-resource languages — harms of distribution, not only of error.

Judge over-reliance and exclusion harms by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

## Formalism and measurement

Risk factorises into probability, severity, and exposure; AI scaling acts on the third term, which is why small error rates become large harms.

$$
\text{Harm risk} = P(\text{harm event}) \times \text{severity} \times \text{population exposed}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: a benefits-advice assistant gives materially wrong guidance in 0.8% of sessions. At 50,000 monthly sessions with severity averaging USD 300 in lost benefits and remediation, expected monthly harm = 50,000 x 0.008 x 300 = USD 120,000, concentrated among users least able to absorb it. Controls map to terms: grounding and verification cut probability, escalation and recourse cut severity, staged rollout and slice restrictions cut exposure while evidence accumulates. A harms taxonomy earns its keep by forcing each identified harm through this arithmetic to a control and an owner, rather than listing concerns in a workshop document.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="AI harms taxonomy (bias/fairness, hallucination harm, privacy, security, misinformation, over-reliance, exclusion) flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Harms</tspan><tspan x="72" dy="15">identified</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Severity</tspan><tspan x="237" dy="15">assessed</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Controls</tspan><tspan x="402" dy="15">designed</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Residual risk</tspan><tspan x="567" dy="15">owned</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a harms register: taxonomy, severity and exposure estimates, controls, residual risk, and accountable owners. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Harm incidents by class | Confirmed harms per taxonomy class, severity-weighted | Early warning before users or auditors find the problem. |
| Disparity metrics | Outcome gaps across protected and vulnerable groups | Early warning before users or auditors find the problem. |
| Residual risk register | Harms remaining after controls, with owners | Early warning before users or auditors find the problem. |

The failure to design against first is this: harms are listed in a workshop and never converted into controls, metrics, or owners. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects are the substance of AI risk management, because harms rarely arrive as the single dramatic failure in the slide deck. They arrive as drift: a threshold tuned for one population applied to another, a vendor model updated silently, an oversight queue whose staffing did not grow with volume until review became rubber-stamping. Accountability diffuses across the model vendor, the platform team, and the product team unless one named owner holds the whole chain. Regulation also moves — obligations that are guidance today become audit requirements tomorrow — so records created now, in a form an independent reviewer can reconstruct, are an asset whose value only becomes visible under scrutiny. The mature posture is to treat every control as a product surface with its own users, metrics, and failure modes, rather than as paperwork appended after the real design is finished.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Why quantify exposure separately from probability?**

Answer: Because scaling decisions change exposure independently. A system acceptable for 1,000 users may be unacceptable for 1,000,000 at the same error rate.

**Practice 2. A harm has no current control. Options?**

Answer: Reduce exposure, add human oversight, restrict the use case, or accept residual risk explicitly at the right authority level with monitoring — never leave it unowned.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether harm incidents by class is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit bias and fairness harms — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: How do you assess AI harms for a new feature?** A: Walk the taxonomy with product, risk and domain owners; score severity, likelihood, scale and detectability; assign tests, mitigations and residual-risk owners before launch.
**Q: Which harm worries you most in finance?** A: Silent decision harms — bias and wrong adverse outcomes — because they scale, hide in averages, and carry regulatory and redress consequences.
**Q: How do harms connect to evals?** A: Each material harm becomes an eval slice: fairness metrics, hallucination rate, leakage tests, seeded-error acceptance.
**Q: Who can stop a launch on harm grounds?** A: A named risk owner with pre-agreed thresholds; if nobody can say no, the taxonomy is decoration.

## Cheat sheet
- Classes: bias, hallucination, privacy, security, misinformation, over-reliance, exclusion, manipulation.
- Score severity × likelihood × scale ÷ detectability; silent harms rank high.
- Every material harm: test, mitigation, owner, launch gate.
- Anchor in NIST AI RMF / ISO 42001 / sector principles.
- Classify incidents back into the taxonomy to keep it alive.

## Metrics and rollout
Track harm indicators on the same dashboard as growth: fairness gaps, hallucination rates, leakage and injection test results, complaint themes, seeded-error acceptance. Roll out taxonomy review as a stage gate proportional to risk tier — lightweight for internal tools, deep for customer decisions. Review the taxonomy itself after incidents and regulatory updates. Publish internally which harms blocked or reshaped launches; that visibility is what makes the process real rather than ceremonial.

## From taxonomy to engineering backlog
Each material harm should generate concrete backlog items: an eval slice, a guardrail, a UX change, a monitoring alert, a policy decision. If a taxonomy review produces no backlog, it was theatre. Prioritise by risk score and assign owners with dates, tracking harm-mitigation work in the same system as feature work so trade-offs are visible. Revisit the taxonomy when capabilities change — agents with tool access add security and over-reliance harms that chatbots did not have; multimodal input adds privacy and exclusion considerations. The taxonomy is a living risk register, reviewed on capability change, incident and regulatory update.

## Sources

- NIST, AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- OWASP, Top 10 for LLM Applications: https://owasp.org/www-project-top-10-for-large-language-model-applications/
- EU AI Act text and summaries: https://artificialintelligenceact.eu/
