---
title: Progressive disclosure of AI reasoning/actions
group: TRACK B — AI Product Management (core to frontier)
order: 187
---

# progressive disclosure of AI reasoning/actions

> B8. AI UX and human–AI interaction [P0/L2]

## Definition
Progressive disclosure of AI reasoning and actions means showing the user a short, decision-relevant summary by default — what the AI did, what it will do next, and how confident it is — with detail available on demand: sources, tool calls, intermediate steps, and full traces. It borrows Nielsen's progressive-disclosure principle and applies it to agent behaviour: surface the minimum needed to trust or intervene, hide the rest behind expandable layers.

## Intuition
A wall of chain-of-thought is not transparency; it is noise that hides the one step that mattered. Users need to answer three questions fast: What happened? Is it right? Can I stop or fix it? Layering lets a casual user stop at layer one while an auditor or power user drills to the raw trace. Disclosure is therefore a routing problem: right detail, right person, right moment.


## How it works / Formal theory
A practical three-layer model: **Layer 1 — outcome card**: result, key inputs, confidence or caveat, undo/approve controls. **Layer 2 — step summary**: human-readable list of actions taken ("Searched 3 policy docs; compared 12 transactions; drafted reply"), each with source links. **Layer 3 — full trace**: prompts, tool arguments, retrieved chunks, model and version, timestamps, token counts. Two rules govern it. First, summarise actions and evidence, not raw internal reasoning: chain-of-thought can be unfaithful to the actual computation and may leak system prompts or other users' data, so expose *what was done and on what evidence*, which is checkable. Second, disclose *before* commitment for consequential steps ("About to email 400 customers — preview") and *after* for routine ones. Streaming step indicators ("Reading invoice… checking totals…") reduce perceived latency and let users interrupt early when the agent heads down a wrong path. Log the same trace server-side for audit regardless of what the UI shows.

```
disclosure_value = P(user catches an error | shown) × cost_of_error − attention_cost
show a layer by default only when disclosure_value > 0 for the typical user
```

## Worked example (hypothetical)
Hypothetical: an AI copilot prepares a credit memo. Layer 1 shows: "Recommendation: approve USD 250k limit. Based on 3 years of statements; one flag — revenue concentration 62% in top customer." Layer 2 expands to the five checks performed with document links and extracted figures. Layer 3 shows retrieval chunks and calculations. In usability testing (hypothetical), analysts catch a mis-extracted revenue figure in 80% of seeded-error cases with the layered view versus 35% with a paragraph of reasoning, because the number sits next to its source. Attention cost stays low: median time on layer 1 is 20 seconds.

## Comparisons & trade-offs
| Approach | Error detection | Cognitive load | Risk |
|---|---|---|---|
| Answer only | Low | Minimal | Blind trust, no audit |
| Full chain-of-thought dump | Low–medium | Very high | Unfaithful reasoning, leakage |
| Layered action + evidence | High | Low by default | Build cost, summary fidelity |
| Sources/citations only | Medium | Low | Misses wrong tool actions |

## Failure modes & traps
- **Summary that sanitises**: the layer-1 summary omits the failed check or low-confidence step. Summaries must surface exceptions first.
- **Reasoning theatre**: fluent explanation generated after the answer, rationalising rather than reporting. Prefer action logs and citations, which are records, over prose, which is generation.
- **Leakage through traces**: tool arguments may contain PII or secrets; layer 3 needs the same access control as the underlying data.
- **Disclosure as liability shield**: burying a material caveat in layer 3 does not count as informing the user.
- **Inconsistent granularity**: some steps detailed, others "did some analysis" — users learn the gaps are where errors hide.

## Deep dive: the mechanisms that decide quality

Most summaries of progressive disclosure of ai reasoning/actions stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Layered disclosure

Show the answer and its basis first; reasoning detail, sources, and tool actions on demand. Layering respects both the user who wants speed and the auditor who wants depth.

Judge layered disclosure by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Actions versus reasoning

What the agent did — tools called, records changed, messages sent — is usually more decision-relevant than its internal reasoning prose, and more truthful. Disclose actions prominently; treat reasoning summaries as explanations, not evidence.

Judge actions versus reasoning by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Uncertainty and alternatives

Disclose material uncertainty and plausible alternatives where the decision warrants it. A single confident answer hiding a close second option misleads by omission.

Operationally, uncertainty and alternatives should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Disclosure without overwhelm

Every disclosed element competes for attention. Test comprehension: users should be able to state what happened, why, and what to check — disclosure that fails that test is compliance theatre.

The practical test for disclosure without overwhelm is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

## Formalism and measurement

Disclosure earns its interface cost only if it measurably raises error detection or decision quality; measure it like any other feature.

$$
\text{Disclosure value} = P(\text{user catches error} \mid \text{disclosure}) - P(\text{catch} \mid \text{none})
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: in usability testing with seeded errors, users catch 22% of wrong answers from a bare response, 51% when sources and extracted evidence are shown beside the answer, and 54% when a long reasoning trace is added — while task time rises 40% with the trace. Evidence disclosure buys most of the detection; reasoning prose adds little beyond cost and a false sense of rigour. The design conclusion — answer, evidence, actions, trace on demand — follows from measuring detection, not from aesthetic preference for transparency. Teams should run seeded-error studies before finalising disclosure design on consequential features.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Progressive disclosure of AI reasoning/actions flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Answer first</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Evidence on</tspan><tspan x="237" dy="15">demand</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Actions logged</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Full trace</tspan><tspan x="567" dy="15">available</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a disclosure design validated by seeded-error testing: layers, defaults, and comprehension targets. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Seeded-error catch rate | User detection of planted errors, by disclosure design | Early warning before users or auditors find the problem. |
| Disclosure engagement | Share of users opening evidence or action logs | Early warning before users or auditors find the problem. |
| Comprehension score | Users correctly stating what the agent did and why | Early warning before users or auditors find the problem. |

The failure to design against first is this: long reasoning traces create an illusion of transparency while users catch no more errors. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects in AI user experience are mostly about learned behaviour. Users calibrate how much to check based on the last several outcomes they saw, not on your stated accuracy, so a run of fluent successes silently trains over-reliance right before the consequential failure. Copy, defaults, and ordering all teach a mental model of what the system is; if that model is wrong, users will ask for things outside the capability envelope and blame themselves or the product when it fails. Accessibility and language coverage are not polish here — an AI feature that only works well for fast typists writing standard English redistributes its benefits toward already-advantaged users. Finally, every feedback control you ship creates an expectation that feedback changes something; collecting signals you never act on, or never acknowledge, teaches users that the product does not listen, which is worse than not asking.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Why disclose actions over reasoning?**

Answer: Actions are verifiable facts about the world; reasoning text is generated prose that may not reflect the true computation. Audit and trust should anchor on actions and evidence.

**Practice 2. How do you test disclosure design?**

Answer: Seeded-error studies: plant known mistakes, measure catch rate and task time per design. Choose the design that maximises detection per minute of user attention.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether seeded-error catch rate is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit layered disclosure — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: Should you show chain-of-thought to users?** A: Generally no. Show actions, evidence and uncertainty. CoT may not reflect the true computation, can leak instructions, and overwhelms. Offer traces to technical users under access control.
**Q: How do you decide what is in layer 1?** A: Whatever changes the user's decision: outcome, material caveats, irreversible next steps, and the controls to approve or undo. Test with seeded errors to see what users actually catch.
**Q: Does disclosure slow users down?** A: Layered disclosure speeds routine cases (glance and go) and slows only flagged ones, which is the desired allocation of attention.
**Q: What about real-time agent actions?** A: Stream step labels with a stop control; pre-announce consequential tool calls. Post-hoc traces alone are too late for intervention.

## Cheat sheet
- Three layers: outcome card → step summary with sources → full trace.
- Disclose actions and evidence, not raw chain-of-thought.
- Exceptions and caveats belong in layer 1, never buried.
- Pre-disclose before irreversible steps; stream progress with interrupt.
- Same trace logged server-side for audit; access-control layer 3.

## Metrics and rollout
Measure disclosure by behaviour, not satisfaction scores: expansion rate of layer 2, seeded-error catch rate in usability tests, override rate after viewing evidence, and time-to-decision for routine versus flagged items. If nobody expands layer 2 and errors slip through, the layer-1 summary is failing to signal uncertainty; if everybody expands it, layer 1 is too thin. Roll out with the summary and sources first, since those carry most of the error-detection value, and add full traces for internal and audit users. Keep a fidelity check in your eval suite: sample sessions and verify the step summary matches the actual tool log, because a summary layer that drifts from reality is worse than none — it manufactures confidence.

## Sources

- Microsoft, Human-AI eXperience (HAX) Toolkit: https://www.microsoft.com/en-us/haxtoolkit/
- Google PAIR, People + AI Guidebook: https://pair.withgoogle.com/guidebook/
- Amershi et al., “Guidelines for Human-AI Interaction” (CHI 2019): https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/
