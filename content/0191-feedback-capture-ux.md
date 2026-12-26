---
title: Feedback capture UX
group: TRACK B — AI Product Management (core to frontier)
order: 191
---

# feedback capture UX

> B8. AI UX and human–AI interaction [P0/L2]

## Definition
Feedback capture UX is how a product collects user judgement on AI outputs — thumbs up/down, edits, regenerations, corrections, ratings, free text — and routes it into evaluation, training and product decisions. Done well, it is the cheapest labelled data you will ever get; done badly, it is a button nobody presses whose data nobody trusts.

## Intuition
Explicit feedback is sparse and biased; implicit feedback is plentiful and ambiguous. The design problem is capturing signal at the moment of judgement with near-zero effort, then interpreting it honestly. A thumbs-down tells you something failed but not what; an edit tells you exactly what the right answer was. The most valuable feedback is often a by-product of the workflow itself.


## How it works / Formal theory
Layer the signals by cost and value. **Implicit**: acceptance without edit, edit distance between AI draft and sent version, regeneration count, abandonment, escalation to human, downstream outcome (ticket reopened, payment disputed). **Explicit lightweight**: thumbs, star rating, reason chips ("Wrong amount", "Wrong tone", "Missing info") shown after a thumbs-down. **Explicit rich**: correction field, "show me the right answer", free-text with optional contact. Design rules: ask at the point of use, not in a later survey; one tap maximum for the common case; always close the loop visibly ("Thanks — this helps improve extraction") and occasionally substantively (tell users when a reported issue is fixed). Route data with full context: prompt, output, model version, retrieved sources, user action — feedback without the artefact is unactionable. Correct for bias: dissatisfied users over-report; power users dominate; feedback on visible failures misses silent wrong answers. Triangulate with sampled human review of unflagged outputs. Privacy: feedback may contain PII; consent and retention rules apply, and users must know whether corrections train models.

```
signal value ≈ specificity × representativeness × actionability ÷ user effort
edits > reason chips > thumbs > star ratings > surveys
```

## Worked example (hypothetical)
Hypothetical: an AI drafts support replies; agents send 30,000 monthly. Thumbs capture is 1.2% of drafts. Edit-distance tracking covers 100%: 62% sent unchanged, 28% lightly edited, 10% heavily rewritten. Clustering heavy edits shows 40% involve adding a policy exception the model missed. The team adds that policy to retrieval and a reason chip "Missing exception". Heavy-rewrite rate falls to 6% in a month (hypothetical), worth roughly 1,200 fewer rewrites × 3 minutes = 60 agent-hours monthly. The implicit signal found the problem; the chip confirmed the fix.

## Comparisons & trade-offs
| Signal | Coverage | Specificity | Bias risk |
|---|---|---|---|
| Accept/edit distance | ~100% | High | Low effort ≠ correct |
| Thumbs up/down | 1–5% typical | Low | Negativity and power-user bias |
| Reason chips | Subset of thumbs | Medium | Chip taxonomy shapes answers |
| Corrections | Low | Highest | Only motivated users |
| Outcome metrics | High, delayed | Medium | Confounded by other factors |

## Failure modes & traps
- **Feedback into a void**: collecting ratings nobody reviews; users learn it is pointless and stop. Publish internally what changed because of feedback.
- **Treating thumbs as ground truth**: training or gating releases on biased sparse labels; use them for triage, validate with sampled review.
- **Asking too often**: rating prompts after every response create fatigue and gaming; sample instead.
- **Missing context**: a thumbs-down with no stored prompt/output/version cannot be reproduced or fixed.
- **Punishing honesty**: if corrections are used to judge the employee giving them, feedback stops or turns dishonest.

## Deep dive: the mechanisms that decide quality

Most summaries of feedback capture ux stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Timing and specificity

Ask at the moment users can judge, about the specific output, with options that map to failure classes. Generic satisfaction prompts produce generic data.

Operationally, timing and specificity should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Friction budgeting

Every feedback control spends user attention; keep the common path to one tap, with optional detail. High-friction forms select for extreme opinions.

The practical test for friction budgeting is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Routing and response

Feedback must route to owners with triage SLAs, and users should see acknowledgement and, where possible, resulting change. Unrouted feedback is a suggestion box over a bin.

The practical test for routing and response is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Abuse and manipulation resistance

Feedback channels attract spam, gaming, and coordinated manipulation, especially where feedback trains models. Rate limits, weighting, and audit samples protect the signal.

Operationally, abuse and manipulation resistance should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

## Formalism and measurement

Value factorises across capture, content, and organisational response; optimising only the widget leaves the other terms at zero.

$$
\text{Feedback value} = \text{response rate} \times \text{specificity} \times \text{action rate}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: a generic five-star prompt after each session gets 2% response, mostly extremes, and no owner — value near zero. Inline per-answer controls with failure-class options ('wrong figure', 'missing step', 'tone') get 11% response on consequential answers, route to weekly error analysis, and 30% of clusters produce fixes within a month. Same users, same product; the difference is timing, specificity, and routing. Feedback UX is therefore an organisational design problem wearing a widget costume, and PMs should budget for the routing and response system, not only the control.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Feedback capture UX flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Moment of</tspan><tspan x="72" dy="15">judgement</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Feedback</tspan><tspan x="237" dy="15">captured</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Signal routed</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">User</tspan><tspan x="567" dy="15">acknowledged</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a feedback capture design: placement, failure-class options, routing and triage SLAs, and user acknowledgement copy. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Feedback response rate by context | Share of judged outputs receiving feedback | Early warning before users or auditors find the problem. |
| Actionable share | Feedback mapping to a failure class and owner | Early warning before users or auditors find the problem. |
| Time to acknowledgement | User-visible response to submitted feedback | Early warning before users or auditors find the problem. |

The failure to design against first is this: feedback is collected, never routed, and users learn the product does not listen. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects in AI user experience are mostly about learned behaviour. Users calibrate how much to check based on the last several outcomes they saw, not on your stated accuracy, so a run of fluent successes silently trains over-reliance right before the consequential failure. Copy, defaults, and ordering all teach a mental model of what the system is; if that model is wrong, users will ask for things outside the capability envelope and blame themselves or the product when it fails. Accessibility and language coverage are not polish here — an AI feature that only works well for fast typists writing standard English redistributes its benefits toward already-advantaged users. Finally, every feedback control you ship creates an expectation that feedback changes something; collecting signals you never act on, or never acknowledge, teaches users that the product does not listen, which is worse than not asking.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Feedback volume is high but nothing improves. Diagnosis?**

Answer: Check specificity and routing: generic sentiment without failure classes or owners cannot become fixes. Instrument the path from submission to shipped change.

**Practice 2. Why map options to failure classes?**

Answer: Because classes connect feedback to taxonomy, prioritisation, and eval cases. Free text alone requires expensive reclassification and loses trend comparability.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether feedback response rate by context is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit timing and specificity — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: Users barely use thumbs. What do you do?** A: Lean on implicit signals — edits, regeneration, escalation — and add reason chips at failure moments. Sampled expert review covers silent errors.
**Q: How does feedback become model improvement?** A: Triage clusters → add cases to the golden eval set → fix prompt/retrieval/model → verify on evals before release. Feedback that skips the eval set causes whack-a-mole.
**Q: How do you handle biased feedback?** A: Weight by segment, compare against random-sample review, and report feedback metrics with coverage rates so nobody mistakes 1% of users for all users.
**Q: Should users know feedback trains the model?** A: Yes — state it plainly, offer opt-out where required, and separate service-improvement use from training use in consent.

## Cheat sheet
- Edits are the richest signal; thumbs are triage, not truth.
- One tap at point of use; reason chips after negative ratings.
- Store full artefact context with every feedback item.
- Correct for sparsity and negativity bias with sampled review.
- Close the loop: show users feedback changed something.

## Metrics and rollout
Report feedback health with denominators: coverage rate per signal, distribution across user segments, time from feedback cluster to shipped fix, and the share of eval-set cases sourced from real feedback. Set a service level for triage — for instance, top clusters reviewed weekly with an owner and a disposition — so collection never outruns response. Roll out implicit signals first because they need no user behaviour change, then lightweight explicit capture at failure moments, then correction flows for expert users. Guard the dataset: deduplicate, strip PII, version the taxonomy of reason chips, and keep a held-out random sample for unbiased quality measurement that feedback selection cannot contaminate.

## Operating the feedback loop
Assign an owner for the weekly triage: cluster new feedback, label severity, decide fix type (prompt, retrieval, data, model, UX copy), and record disposition so contributors can see outcomes. Publish a short internal changelog linking shipped fixes to the feedback that prompted them; this sustains participation better than any incentive scheme. Watch for feedback manipulation — coordinated ratings, competitors poisoning corrections, employees gaming quality scores — by weighting trusted sources and validating clusters against sampled review before acting. Finally, retire feedback prompts that no longer inform decisions; every ask spends user goodwill, and the budget should go to moments where the signal changes what the team does next.

## Sources

- Microsoft, Human-AI eXperience (HAX) Toolkit: https://www.microsoft.com/en-us/haxtoolkit/
- Google PAIR, People + AI Guidebook: https://pair.withgoogle.com/guidebook/
- Amershi et al., “Guidelines for Human-AI Interaction” (CHI 2019): https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/
