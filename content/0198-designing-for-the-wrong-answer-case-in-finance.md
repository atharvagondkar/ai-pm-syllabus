---
title: Designing for the wrong-answer case in finance
group: TRACK B — AI Product Management (core to frontier)
order: 198
---

# designing for the wrong-answer case in finance

> B8. AI UX and human–AI interaction [P0/L2]

## Definition
Designing for the wrong-answer case in finance means assuming the AI will sometimes be incorrect about amounts, rates, eligibility, dates or advice — and building the product so those errors are caught before money moves, are visible when they occur, and are remediable afterwards. It is the application of safety engineering to financial AI: error is a design input, not an embarrassment.

## Intuition
In most software, a wrong answer costs a retry. In finance, a wrong answer can cost money, credit standing, regulatory standing and trust that takes years to rebuild. A misstated fee, a hallucinated exchange rate, a wrongly denied claim — each is small in probability and large in consequence. The design question flips from "how accurate is the model?" to "what happens on the day it is wrong, at scale, to a vulnerable customer?"


## How it works / Formal theory
Layer defences by error type. **Numeric errors**: never let the model generate amounts freehand where a system of record exists — retrieve balances, rates and fees from deterministic sources and let the model phrase, not compute; validate extracted numbers against source documents and arithmetic checks (totals equal sum of parts). **Eligibility and decision errors**: rules engines decide, models explain; adverse outcomes carry reasons, appeal paths and human review. **Advice errors**: constrain to education and general information unless licensed; suitability checks before personalised recommendations. **Stale-data errors**: timestamp every figure shown ("Rate as of 09:41 SGT") and expire quotes. Structural patterns: confirmation screens restating amount, recipient and fees before commitment; cooling-off and undo windows; transaction limits for AI-initiated actions; pre-commit simulation ("this will leave your balance at X"); post-error remediation playbooks — proactive correction notices, automatic refunds, fee waivers — designed before launch, not improvised during an incident. Quantify with expected loss and set error budgets per journey: a balance enquiry tolerates different accuracy than a payment instruction.

```
expected loss per journey = volume × P(wrong) × P(undetected) × avg loss
design target: drive P(undetected) and avg loss down, not only P(wrong)
```

Regulatory overlay: consumer-protection rules, fair-treatment obligations and complaint-handling requirements mean wrong answers create casework, redress and reporting duties; design the audit trail (what was shown, when, from which data) so any individual answer can be reconstructed.

## Worked example (hypothetical)
Hypothetical: an AI assistant answers "what will this international transfer cost?" Model-generated fees are wrong 3% of the time. Redesign: fee and FX rate retrieved from the pricing engine, model only formats; quote screen shows amount, fee, rate, recipient amount and expiry (60 seconds); confirmation restates recipient name and account; if the executed fee differs from the quoted fee, the difference is auto-refunded with a notification. Hypothetical outcome: wrong-quote complaints fall 90%, and residual errors cost the bank small refunds instead of ombudsman cases. Accuracy of the model barely changed; the system around it did.

## Comparisons & trade-offs
| Defence | Error caught | Cost | Limit |
|---|---|---|---|
| Retrieve, don't generate numbers | Hallucinated figures | Integration work | Source data can still be stale |
| Confirmation restatement | User/model mismatch | One tap friction | Habituation on frequent actions |
| Limits + undo windows | Large irreversible loss | Slower completion | Doesn't help wrong advice |
| Human review of adverse outcomes | Wrong denials | Ops cost, latency | Reviewer quality variance |
| Auto-remediation | Residual harm | Refund cost | Needs detection to trigger |

## Failure modes & traps
- **Fluent wrongness**: a confident, well-formatted wrong fee is believed; formatting must not outrun verification.
- **Confirmation that repeats the error**: restating the model's wrong number confirms nothing; confirmation must source from systems of record.
- **Silent correction**: fixing an error without telling affected customers; regulators expect proactive redress.
- **Vulnerable-customer blindness**: error impact concentrates on users least able to absorb or contest it; test journeys with that lens.
- **Advice creep**: educational content sliding into personalised recommendation without licensing or suitability process.
- **No reconstruction**: unable to show what a customer was told; every financial answer needs a stored artefact.

## Deep dive: the mechanisms that decide quality

Most summaries of designing for the wrong-answer case in finance stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Assume the wrong answer

In finance, design from the premise that the system will sometimes be confidently wrong about money. Every flow needs detection, containment, and recourse paths.

The practical test for assume the wrong answer is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Deterministic computation

Figures should come from calculators, ledgers, and rules engines — not language-model arithmetic. The model explains; systems of record compute.

Judge deterministic computation by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Verification affordances

Show sources, inputs, and calculation steps so users and reviewers can check figures cheaply. Verification cost decides whether checking happens.

Operationally, verification affordances should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Recourse and remediation

When wrong answers cause loss, users need clear dispute paths, correction timelines, and accountability. Recourse design is part of the product, not legal's afterthought.

Judge recourse and remediation by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

## Formalism and measurement

Wrong-answer risk factorises into volume, error rate, action rate, and loss size — each term has a design lever, and volume growth silently scales total exposure.

$$
E[\text{loss}] = \text{volume} \times P(\text{wrong}) \times P(\text{acted on}) \times \text{average loss}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: an assistant answers 200,000 balance and fee questions monthly, wrong on 1.5%, users act on 40% of wrong answers, average loss USD 60. Expected monthly loss = 200,000 x 0.015 x 0.40 x 60 = USD 72,000, before complaints and regulatory cost. Routing figures through deterministic account APIs cuts P(wrong) to 0.2%; showing source and timestamp cuts P(acted on) for residual errors; clear recourse caps loss. Combined, expected loss falls below USD 5,000. The design conversation changes once the multiplication is on the table: small error rates at financial scale are large absolute harms.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Designing for the wrong-answer case in finance flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Wrong answer</tspan><tspan x="72" dy="15">possible</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Evidence and</tspan><tspan x="237" dy="15">checks</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">User</tspan><tspan x="402" dy="15">verification</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Harm contained</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a wrong-answer design: deterministic computation boundaries, verification display, recourse paths, and loss monitoring. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Wrong-answer rate on figures | Audited error rate for monetary claims | Early warning before users or auditors find the problem. |
| Acted-on rate | Wrong answers users acted upon before correction | Early warning before users or auditors find the problem. |
| Remediation time and cost | Dispute resolution speed and total redress | Early warning before users or auditors find the problem. |

The failure to design against first is this: a confident wrong figure at scale creates customer loss, complaints, and regulatory exposure disproportionate to the error rate. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects in AI user experience are mostly about learned behaviour. Users calibrate how much to check based on the last several outcomes they saw, not on your stated accuracy, so a run of fluent successes silently trains over-reliance right before the consequential failure. Copy, defaults, and ordering all teach a mental model of what the system is; if that model is wrong, users will ask for things outside the capability envelope and blame themselves or the product when it fails. Accessibility and language coverage are not polish here — an AI feature that only works well for fast typists writing standard English redistributes its benefits toward already-advantaged users. Finally, every feedback control you ship creates an expectation that feedback changes something; collecting signals you never act on, or never acknowledge, teaches users that the product does not listen, which is worse than not asking.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Error rate is only 1.5%. Acceptable for finance answers?**

Answer: Multiply by volume, action rate, and loss. At scale, 1.5% can mean thousands of harmed customers monthly. Acceptability is an expected-loss and fairness judgement, not a percentage aesthetic.

**Practice 2. Why must the model not compute figures?**

Answer: Language models approximate arithmetic unreliably and unauditably. Deterministic systems compute; the model retrieves, explains, and cites — with the calculation inspectable.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether wrong-answer rate on figures is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit assume the wrong answer — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: Model is 99% accurate on fee answers. Ship it?** A: At 1M answers monthly, 1% is 10,000 wrong fees. Ship only with retrieval-sourced numbers, quote expiry and auto-remediation; accuracy alone doesn't clear the bar.
**Q: Where do you put friction in a payment journey?** A: At commitment, restating amount, recipient and total cost from systems of record; friction proportional to value and irreversibility.
**Q: A wrong answer reached 5,000 customers. First moves?** A: Stop the source, identify affected customers from audit logs, proactive correction and redress, regulator notification assessment, then root-cause. Communication before customers discover it themselves.
**Q: How do error budgets work here?** A: Per journey, define tolerable wrong-answer rate and loss; breach triggers autonomy reduction or feature pause, pre-agreed with risk owners.

## Cheat sheet
- Retrieve numbers from systems of record; model phrases, never computes money.
- Confirmation restates amount/recipient/fees from source data, with quote expiry.
- Rules decide eligibility; models explain; adverse outcomes get reasons and appeal.
- Design remediation before launch: correction notices, auto-refunds, redress.
- Store every financial answer artefact for reconstruction and complaints.

## Metrics and rollout
Track wrong-answer rate by journey via sampled review and complaint coding, detection source (system, user, regulator), time-to-remediation, and redress cost per 10,000 interactions. Report these to risk governance alongside growth metrics so trade-offs are explicit. Roll out financial AI in widening circles: read-only information, then prepared actions with confirmation, then bounded autonomy with limits — each stage gated on measured error and remediation performance. Pre-write customer communication templates for the top failure scenarios; the worst day is the wrong day to draft them.

## Sources

- Microsoft, Human-AI eXperience (HAX) Toolkit: https://www.microsoft.com/en-us/haxtoolkit/
- Google PAIR, People + AI Guidebook: https://pair.withgoogle.com/guidebook/
- Amershi et al., “Guidelines for Human-AI Interaction” (CHI 2019): https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/
