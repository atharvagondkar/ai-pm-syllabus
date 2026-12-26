---
title: Expectation setting and capability communication
group: TRACK B — AI Product Management (core to frontier)
order: 189
---

# expectation setting and capability communication

> B8. AI UX and human–AI interaction [P0/L2]

## Definition
Expectation setting and capability communication is how a product tells users — before and during use — what an AI feature can and cannot do, how reliable it is, what data it uses, and where its boundaries lie. It includes naming, onboarding copy, empty-state prompts, confidence cues, refusal behaviour and error messages. Its goal is calibrated expectations: users attempt tasks the system handles well and route around tasks it handles badly.

## Intuition
Most AI disappointment is a mismatch problem, not a quality problem. A summariser that users treat as an oracle disappoints; the same summariser framed as a first draft delights. Because LLM interfaces accept any text, users assume unbounded competence — the blank chat box is an unlimited promise. Every design choice either narrows that promise honestly or lets users discover limits through failure, which costs trust disproportionately.


## How it works / Formal theory
Communicate on four dimensions. **Scope**: name the job narrowly ("Draft a reply from this thread") rather than "Ask AI anything"; offer example prompts that span the supported range, including one that shows a boundary. **Reliability**: state it in usable terms — "Usually accurate on amounts; always check account numbers" beats a percentage users cannot act on. Where numbers help, use frequencies from your evals: "Gets the total right about 19 times in 20 on invoices like this." **Data**: what it reads, what it remembers, what leaves the device or company. **Recourse**: what to do when it is wrong — edit, regenerate, escalate to a human. Mechanically: capability statements at first use, just-in-time hints when users stray out of scope ("I can't move money, but I can prepare the payment for your approval"), and refusals that redirect rather than dead-end. Keep claims consistent with measured eval performance; marketing copy that outruns the eval set is a future churn and complaints problem. Re-communicate when capability changes materially — silent model upgrades shift behaviour users had calibrated to.

```
trust gap = promised capability − delivered capability
churn and complaints scale with the gap, not with absolute quality
```

## Worked example (hypothetical)
Hypothetical: a bank launches an AI assistant in its app. Version A banner: "Meet your AI banker — ask anything." Users ask for loan decisions, tax advice and rate predictions; 38% of sessions end in refusal or wrong answers; CSAT 2.9/5. Version B: "I can explain transactions, find documents, and prepare payments for your approval. I can't give financial advice or move money on my own." Example prompts show three supported tasks. Out-of-scope attempts fall to 9%, task completion rises, CSAT 4.2/5 — same model, same tools. The copy did the work by routing demand to competence.

## Comparisons & trade-offs
| Technique | Sets scope | Cost | Risk |
|---|---|---|---|
| Narrow naming + examples | Strongly | Low | Undersells real capability |
| Capability list in onboarding | Medium | Low | Unread, forgotten |
| Just-in-time boundary hints | Strongly, in context | Medium | Interrupts flow if overused |
| Confidence display | Reliability only | Medium | Misread as guarantee |
| Human-like persona/avatar | Weakens calibration | Low | Over-attribution of competence |

## Failure modes & traps
- **Anthropomorphic overpromise**: a name, face and "I understand how you feel" invite users to expect judgement and memory the system lacks.
- **Disclaimer dumping**: legalistic fine print nobody reads, while the headline promises magic. The headline is the expectation.
- **Silent capability drift**: model swap changes tone, refusal rate or accuracy; users experience it as the product becoming unreliable.
- **Refusal without redirect**: "I can't help with that" for in-scope-adjacent requests teaches users the feature is useless.
- **Demo-driven expectations**: launch videos show cherry-picked successes; support inherits the gap.

## Deep dive: the mechanisms that decide quality

Most summaries of expectation setting and capability communication stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Honest capability framing

State what the feature does, for whom, and how well, in the surfaces where users form expectations — onboarding, empty states, marketing copy. Overclaiming borrows adoption against future trust.

Operationally, honest capability framing should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Limits and failure disclosure

Name known limitations and failure modes before users discover them consequentially. Disclosed limits increase appropriate use; discovered limits decrease all use.

Operationally, limits and failure disclosure should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Examples that teach scope

Worked examples, including refusals and escalations, teach the capability envelope faster than feature lists. Show boundary cases, not only successes.

Judge examples that teach scope by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Consistency across surfaces

Sales decks, help centres, and in-product copy must tell the same capability story. Inconsistency surfaces as complaints, churn, and regulatory attention.

The practical test for consistency across surfaces is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

## Formalism and measurement

Satisfaction tracks the gap between promise and experience more than absolute quality; expectation setting is therefore a quality lever independent of the model.

$$
\text{Expectation gap} = \text{promised capability} - \text{experienced capability}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: two launches of the same assistant at 88% task success. Launch A markets 'handles your support queue autonomously'; users expect near-perfection, experience 12% failures as betrayal, and CSAT lands at 3.1. Launch B positions 'resolves routine tickets, escalates the rest with context'; the same 88% exceeds the framed promise and CSAT lands at 4.3, with higher retention. Nothing about the system changed. Expectation setting is not spin — B's framing is more accurate — and accuracy here is both ethical and commercially superior, because trust compounds and disappointment churns.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Expectation setting and capability communication flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Capability</tspan><tspan x="72" dy="15">stated</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Limits stated</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Examples shown</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Trust</tspan><tspan x="567" dy="15">calibrated</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a capability communication kit: approved claims, limits, examples, and refusal copy, consistent across surfaces. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Expectation gap survey | Promised versus experienced capability, by cohort | Early warning before users or auditors find the problem. |
| Out-of-scope request rate | Requests beyond the stated capability envelope | Early warning before users or auditors find the problem. |
| Trust and retention by cohort | Repeat use after first failure experience | Early warning before users or auditors find the problem. |

The failure to design against first is this: marketing overclaims autonomy, users discover limits consequentially, and trust collapses below the honest baseline. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects in AI user experience are mostly about learned behaviour. Users calibrate how much to check based on the last several outcomes they saw, not on your stated accuracy, so a run of fluent successes silently trains over-reliance right before the consequential failure. Copy, defaults, and ordering all teach a mental model of what the system is; if that model is wrong, users will ask for things outside the capability envelope and blame themselves or the product when it fails. Accessibility and language coverage are not polish here — an AI feature that only works well for fast typists writing standard English redistributes its benefits toward already-advantaged users. Finally, every feedback control you ship creates an expectation that feedback changes something; collecting signals you never act on, or never acknowledge, teaches users that the product does not listen, which is worse than not asking.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Sales wants stronger claims than evals support. Your move?**

Answer: Bring eval evidence with margins, propose accurate framing that still sells the genuine strength, and record the claim-to-evidence mapping. Overclaims convert to churn and regulatory risk with interest.

**Practice 2. Why show refusal examples in onboarding?**

Answer: They teach scope boundaries before stakes are real, reducing out-of-scope requests and the frustration of discovering limits mid-task.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether expectation gap survey is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit honest capability framing — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: How do you communicate accuracy without confusing users?** A: Task-specific, frequency-based, tied to an action: "Check account numbers — they're the most common error." Avoid raw model confidence unless calibrated and tested for comprehension.
**Q: A stakeholder wants "AI-powered, ask anything" marketing. Response?** A: Show the mismatch cost with data: refusal rate, CSAT and complaint drivers from a pilot; propose copy that is ambitious inside the proven scope.
**Q: How do you handle capability improvements?** A: Version the promise: announce expanded scope, update examples, re-run expectation testing; don't let users discover changes by accident.
**Q: Where does expectation setting live besides copy?** A: Affordances — constrained inputs, templates, suggested prompts, disabled actions — communicate scope more reliably than paragraphs.

## Cheat sheet
- Blank chat box = unlimited promise; narrow it with naming, examples, affordances.
- Communicate scope, reliability, data use, recourse.
- Frequencies tied to actions beat percentages and disclaimers.
- Refusals redirect to what is possible; never dead-end.
- Keep copy ≤ measured eval performance; re-announce capability changes.

## Metrics and rollout
Measure expectation quality directly: out-of-scope attempt rate, refusal rate, first-session task success, and the share of support contacts that are really capability mismatches ("why can't it just…"). Segment by acquisition channel, since marketing-driven users arrive with different promises than in-product discoverers. Test copy the way you test features: A/B the naming, example prompts and boundary hints, and judge on completed tasks and repeat use rather than click-through. When a model upgrade expands capability, treat it as a relaunch of the promise — update examples, notify users of the new scope, and watch whether attempts shift. Expectation setting is never finished; it is maintained against every model, pricing and marketing change.

## Sources

- Microsoft, Human-AI eXperience (HAX) Toolkit: https://www.microsoft.com/en-us/haxtoolkit/
- Google PAIR, People + AI Guidebook: https://pair.withgoogle.com/guidebook/
- Amershi et al., “Guidelines for Human-AI Interaction” (CHI 2019): https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/
