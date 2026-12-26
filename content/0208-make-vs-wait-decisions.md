---
title: Make-vs-wait decisions
group: TRACK B — AI Product Management (core to frontier)
order: 208
---

# make-vs-wait decisions

> B9. AI strategy, economics and transformation [P0/L2]

## Definition
Make-vs-wait decisions weigh building an AI capability now against waiting for better, cheaper models or mature vendor products. Waiting has option value — capability improves, prices fall, standards settle — but also cost: lost learning, lost data loops, lost market position. The decision is an investment-timing problem, not a technology preference.

## Intuition
In fast-moving AI, building early can mean paying premium prices to engineer around limitations that vanish, while waiting can mean arriving after competitors own the workflow and the feedback data. The question is never "will it be better later?" — it will — but "what do we gain by learning now, and what do we waste by building now?"


## How it works / Formal theory
Decompose the decision. **Learning value**: building now generates proprietary data, evals, user habit and organisational skill that waiting forfeits; these compound. **Waste risk**: work that better models obsolete — prompt engineering, fine-tunes, custom infrastructure. **Cost curve**: inference prices and capability improve measurably; estimate the saving from waiting one or two generations. **Competitive clock**: if rivals are embedding in the workflow, waiting cedes position that later capability cannot buy back. **Reversibility**: cheap prototypes preserve options; heavy platform builds burn them. A practical rule: build the appreciating shell now (workflow, data capture, evals, UX) on rented capability; wait on the depreciating core (custom models, heavy optimisation) until triggers fire. Define wait triggers explicitly — accuracy threshold on your benchmark, cost per task, vendor feature availability — with review dates, so waiting is a decision with an expiry, not procrastination. Quantify both sides in the same units: expected value of learning and position versus expected saving from capability and price improvements.

```
build now if: learning value + position value > waste risk + price/capability saving from waiting
wait if: capability gap is the binding constraint AND no compounding asset accrues meanwhile
```

## Worked example (hypothetical)
Hypothetical: a fintech considers an autonomous loan-document checker. Current models: 88% field accuracy, needs heavy human review; building full automation now costs USD 400k and still disappoints. But reviewer corrections are exactly the labelled data that will make future automation excellent, and two competitors are piloting with lenders. Decision: build the copilot shell now — extraction with review queue, correction capture, eval set — for USD 120k; wait on autonomy with a trigger of 97% accuracy on their benchmark at acceptable cost. Nine months later the trigger fires; autonomy ships on accumulated data. Pure waiting would have saved money and lost the data loop and the customer relationships.

## Comparisons & trade-offs
| Posture | Gains | Costs | Fits when |
|---|---|---|---|
| Build fully now | Position, learning, data | Waste, premium cost | Compounding assets at stake |
| Build shell, rent core | Learning + optionality | Some rework | Most common right answer |
| Prototype and wait | Cheap option, clarity | No position or data | Capability gap binding |
| Pure wait | Saves spend | Cedes market and learning | Commodity feature, no moat |
| Buy vendor now | Speed | Lock-in, generic | Non-differentiating need |

## Failure modes & traps
- **Waiting as avoidance**: no triggers, no review date, decision by drift while competitors learn.
- **Building the depreciating core**: custom models and prompt cathedrals that next generation obsoletes.
- **Ignoring the data clock**: feedback loops compound; late entrants cannot buy yesterday's corrections.
- **Assuming linear improvement**: capability jumps are lumpy; plan triggers, not dates.
- **Sunk-cost escalation**: continuing to build because of past spend after triggers say buy or wait.

## Deep dive: the mechanisms that decide quality

Most summaries of make-vs-wait decisions stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Make now

Building now buys learning, data, distribution, and customer lock-in, at the cost of building on today's capability and prices.

Operationally, make now should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Wait deliberately

Waiting buys better models, lower prices, and competitor lessons, at the cost of position and learning. Waiting is a decision with a price, not a default.

Judge wait deliberately by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Probe in between

Cheap probes — prototypes, evals, concierge tests — buy information that improves the make-wait decision itself. Most real answers are probes with triggers.

Judge probe in between by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Triggers and expiry

Define what evidence or market event flips the decision, and when the decision expires. Untriggered waiting becomes permanent deferral.

Operationally, triggers and expiry should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

## Formalism and measurement

The make-wait inequality forces both sides into numbers: learning and position value against cost decline and capability improvement from waiting.

$$
\text{Make if } V_{\text{learning}} + V_{\text{position}} > C_{\text{build now}} - C_{\text{build later}} + V_{\text{better capability later}}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: building a document-AI feature now costs USD 400k; in a year, better models might cut build cost to USD 250k and raise quality. But a year of operation generates labelled correction data worth an estimated USD 180k in quality advantage, plus three enterprise contracts at risk to a competitor shipping now, worth USD 300k margin. Learning plus position (480k) exceeds cost saving plus capability gain (150k plus quality value), so make now — but build with abstraction so the better model slots in. Reverse the numbers for a commodity feature with no data advantage, and waiting wins. The framework's value is making the trade explicit and revisitable.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Make-vs-wait decisions flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Opportunity</tspan><tspan x="72" dy="15">sized</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Cost of waiting</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Cost of</tspan><tspan x="402" dy="15">building now</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Decision with</tspan><tspan x="567" dy="15">triggers</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a make-wait decision record: inequality inputs, probe plan, flip triggers, and expiry date. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Decision trigger status | Evidence thresholds that flip make-wait choices | Early warning before users or auditors find the problem. |
| Learning rate | Data and eval assets accumulated per quarter of operation | Early warning before users or auditors find the problem. |
| Competitor position change | Market movement during waiting periods | Early warning before users or auditors find the problem. |

The failure to design against first is this: waiting by inertia while competitors accumulate data and position that later money cannot buy back. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects dominate AI strategy because the underlying capability curve keeps moving. A feature that is a differentiator today becomes table stakes when the next model generation ships it natively, so the durable question is always what accumulates: proprietary data with consent to use it, workflow position, distribution, trust, or regulatory permission. Cost curves cut both ways — falling inference prices expand the addressable use cases while compressing the margin of anyone selling raw model access. Organisationally, AI features shift where scarce judgement sits, which changes hiring, support load, and who can credibly sign off on quality. The strategic error to avoid is evaluating each AI initiative as a standalone feature with standalone ROI; the portfolio effect — shared eval infrastructure, shared data pipelines, shared trust with customers — is usually where the compounding advantage actually lives.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Models improve monthly. Why ever build now?**

Answer: Because learning, data, distribution, and contracts compound from operation, and abstraction lets you adopt better models later. Waiting is right only when those terms are small.

**Practice 2. How do probes help make-wait decisions?**

Answer: They convert uncertainty into evidence cheaply: capability evals, willingness-to-pay tests, and workflow fit, before committing build cost or surrendering position.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether decision trigger status is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit make now — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: When is waiting the right call?** A: When model capability is the binding constraint, no compounding asset accrues from starting, and a defined trigger will change the decision.
**Q: How do you build without wasting?** A: Invest in workflow, data capture, evals and UX on rented models; defer custom models and heavy optimisation.
**Q: How do you quantify learning value?** A: Labelled data accumulated, eval coverage, user habit and retention, and time saved later — estimated explicitly, even if roughly.
**Q: Competitor launched an agent. Panic-build?** A: Assess their real quality and your trigger metrics; respond with shell and learning if position is at stake, not with a rushed autonomy claim.

## Cheat sheet
- Compare learning + position value against waste + waiting savings.
- Build appreciating shell now; wait on depreciating core.
- Waiting needs triggers and review dates, or it is drift.
- Data loops compound — late starts cannot buy them back.
- Cheap prototypes preserve options; heavy builds burn them.

## Metrics and rollout
Maintain a decision log for major make-vs-wait calls: assumptions, triggers, review dates and outcomes, so the organisation learns its own forecasting accuracy. Track benchmark accuracy and cost per task against trigger thresholds monthly. When a trigger fires, act within the planned window — a trigger nobody monitors is decoration. Roll out post-wait builds using the data and evals accumulated during the shell phase, and report time-to-value versus the pure-wait counterfactual to keep the framework honest.

## Decision hygiene
Write make-vs-wait decisions down with assumptions, triggers and review dates, and revisit them on schedule rather than on enthusiasm. Separate the capability question (can models do this reliably yet?) from the position question (what do we lose by absence?) — conflating them produces both premature builds and indefinite waiting. Watch competitor behaviour for information, not instruction: their launch may signal market readiness or merely marketing. When waiting, spend the interval productively: data collection, eval building, workflow design, partnerships. Waiting that accumulates assets is strategy; waiting that accumulates only time is delay.

## Sources

- Iansiti & Lakhani, *Competing in the Age of AI* (Harvard Business Review Press, 2020).
- NIST, AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- Anthropic, “Building Effective Agents”: https://www.anthropic.com/engineering/building-effective-agents
