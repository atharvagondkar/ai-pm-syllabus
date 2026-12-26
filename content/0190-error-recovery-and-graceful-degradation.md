---
title: Error recovery and graceful degradation
group: TRACK B — AI Product Management (core to frontier)
order: 190
---

# error recovery and graceful degradation

> B8. AI UX and human–AI interaction [P0/L2]

## Definition
Error recovery and graceful degradation describe how an AI feature behaves when the model, a tool, or the data fails: the user still completes their task by another route, understands what happened, and loses no work. Graceful degradation means capability steps down in planned tiers — full AI, reduced AI, deterministic fallback, human handoff — instead of falling off a cliff from magic to error page.

## Intuition
AI systems fail probabilistically and partially: timeouts, rate limits, malformed outputs, empty retrieval, a tool returning stale data. Traditional software fails binary; AI fails fuzzy. Users judge the product at the failure moment. A feature that says "I couldn't read that scan — type the total or upload a clearer photo" retains trust; one that spins and dies teaches users to avoid it.


## How it works / Formal theory
Map failure classes and assign each a recovery: **model errors** (wrong but fluent) → verification cues, citations, edit affordances; **output-format errors** → schema validation, automatic repair/retry with constrained decoding; **tool/API errors** → retry with backoff, cached or stale-labelled data, queue for later; **retrieval emptiness** → say so, widen search, offer manual path; **safety refusals** → explain boundary, redirect; **latency** → streaming, progress states, async completion with notification. Design degradation tiers explicitly:

```
Tier 0 full AI → Tier 1 smaller/faster model → Tier 2 deterministic rules/templates
→ Tier 3 manual workflow preserved → Tier 4 human support with context attached
```

Rules: never lose user input; preserve partial results and label them partial; make retry idempotent so recovery doesn't duplicate actions; carry context into human handoff so users don't repeat themselves; and instrument every fallback — fallback rate is a product metric, not just an ops metric. Circuit breakers stop hammering a failing provider and flip tiers automatically; feature flags let you degrade a misbehaving capability without a deploy.

## Worked example (hypothetical)
Hypothetical: an invoice-extraction feature processes 20,000 invoices monthly. Provider outage for 3 hours would previously have blocked month-end close. With tiers: requests queue with a visible "processing delayed, ETA 2 hours" state; a smaller on-prem model handles single-page invoices at 91% field accuracy (vs 97%), flagged for review; multi-page invoices route to manual entry with the image pre-attached. Result (hypothetical): close completes on time, 1,900 invoices auto-processed, 300 manually keyed, zero lost. The fallback rate spike also triggers a provider review — degradation data becomes vendor leverage.

## Comparisons & trade-offs
| Failure | Bad recovery | Graceful recovery |
|---|---|---|
| Model timeout | Spinner, then error | Stream partial, queue async, notify |
| Malformed JSON output | Crash / raw text shown | Schema repair, retry, template fallback |
| Empty retrieval | Hallucinated answer | "No matching policy found" + broaden/manual |
| Tool returns stale data | Silent use | Label age, offer refresh |
| Refusal | Dead-end apology | Boundary + nearest allowed help |

## Failure modes & traps
- **Silent degradation**: quietly switching to a weaker model or stale cache; users notice quality drop without explanation and lose trust. Label the tier when it affects output.
- **Retry storms**: naive retries multiply cost and can duplicate side effects without idempotency keys.
- **Fallback that hallucinates**: when retrieval fails, the model answers from memory — the worst failure, because it looks like success.
- **Losing the user's work**: form resets on error; always persist drafts.
- **Untested fallbacks**: degradation paths that only run during incidents are broken when needed; game-day them.

## Deep dive: the mechanisms that decide quality

Most summaries of error recovery and graceful degradation stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Graceful degradation tiers

Define degraded modes in advance: full AI, constrained AI, deterministic fallback, human handoff, honest unavailability. Each tier needs triggers, copy, and quality floors.

Judge graceful degradation tiers by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Error communication

Say what happened, what it affects, what the user should do, and what happens next — without blaming the user or hiding behind anthropomorphic apology.

Operationally, error communication should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Retry and idempotency in UX

Retries must not duplicate charges, messages, or submissions; show progress and state so users do not retry manually into duplication.

Operationally, retry and idempotency in ux should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Learning from degradation

Every fallback activation is data: frequency, cause, user outcome. Degradation that is never analysed becomes the permanent product for some slice.

Judge learning from degradation by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

## Formalism and measurement

Fallback design reduces the impact term, which is often cheaper and faster than reducing failure probability — and it caps worst cases that averages hide.

$$
\text{User harm} = P(\text{failure}) \times \left( \text{impact} - \text{mitigation from fallback} \right)
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: a payments assistant fails to complete 3% of requests. Without fallback, those users abandon or flood support at USD 12 handling cost: expected harm per request 0.03 x 12 = USD 0.36. With a deterministic fallback flow completing 80% of failed cases in-product and warm handoff for the rest, impact per failure falls to about USD 3: expected harm 0.03 x 3 = USD 0.09. A model improvement cutting failure to 2% without fallback yields USD 0.24 — worse than the fallback investment. Resilience engineering routinely beats accuracy engineering on user harm per unit effort, and product plans should price both.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Error recovery and graceful degradation flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Failure</tspan><tspan x="72" dy="15">detected</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Fallback</tspan><tspan x="237" dy="15">engaged</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">User informed</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Recovery</tspan><tspan x="567" dy="15">completed</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a degradation design: tiers, triggers, user copy, idempotent retry behaviour, and activation analytics. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Fallback activation and success rates | How often tiers engage and complete the task | Early warning before users or auditors find the problem. |
| Abandonment after failure | Users leaving following an AI error | Early warning before users or auditors find the problem. |
| Repeat failure rate | Same user or slice failing repeatedly | Early warning before users or auditors find the problem. |

The failure to design against first is this: provider outage or model failure becomes total feature failure because no degraded mode was designed. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects in AI user experience are mostly about learned behaviour. Users calibrate how much to check based on the last several outcomes they saw, not on your stated accuracy, so a run of fluent successes silently trains over-reliance right before the consequential failure. Copy, defaults, and ordering all teach a mental model of what the system is; if that model is wrong, users will ask for things outside the capability envelope and blame themselves or the product when it fails. Accessibility and language coverage are not polish here — an AI feature that only works well for fast typists writing standard English redistributes its benefits toward already-advantaged users. Finally, every feedback control you ship creates an expectation that feedback changes something; collecting signals you never act on, or never acknowledge, teaches users that the product does not listen, which is worse than not asking.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Why design degradation before launch rather than after incidents?**

Answer: Because fallback tiers need product decisions — copy, data access, staffing — that cannot be improvised during an outage, and untested fallbacks fail when invoked.

**Practice 2. Retry button causing duplicate submissions: root cause?**

Answer: Missing idempotency and unclear state display. Fix with deduplication keys, disabled states during processing, and explicit confirmation of what already happened.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether fallback activation and success rates is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit graceful degradation tiers — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: How do you prioritise which failures to design for?** A: By frequency × user cost from logs and evals: timeouts and empty retrieval usually beat exotic model errors. Every top failure class gets a named recovery and an owner.
**Q: When should the system retry vs ask the user?** A: Retry transient, idempotent failures automatically with backoff; ask when the fix needs user information (clearer image, missing field) or a consequential choice.
**Q: How do you measure recovery quality?** A: Task completion rate during incidents, fallback-tier distribution, time-to-complete vs baseline, repeat-contact rate after handoff.
**Q: What is the minimum viable degradation?** A: Preserve input, explain plainly, offer the pre-AI manual path. If the AI feature's failure blocks the underlying task entirely, the architecture is wrong.

## Cheat sheet
- Plan tiers: full AI → smaller model → rules/templates → manual → human with context.
- Never lose input; label partial/stale results; idempotent retries.
- Empty retrieval must say so — never answer from memory silently.
- Fallback rate is a product metric; alert and review it.
- Test degradation paths before incidents do it for you.

## Metrics and rollout
Define service-level objectives per tier: for example, 99.5% of requests complete at tier 0 or 1, 99.9% complete at any tier including manual, and zero requests lose user input. Alert on tier distribution shifts, not only on hard errors, because a silent slide into fallback is an incident in slow motion. Roll out degradation in reverse order of glamour: manual path preservation and input persistence first, then queueing and async completion, then model fallbacks. Run quarterly game days that kill the primary provider in staging and verify each tier, the user messaging, and the support macros. Post-incident reviews should report how many users were degraded, for how long, and what they were told — that is the user-facing truth of reliability.

## Sources

- Microsoft, Human-AI eXperience (HAX) Toolkit: https://www.microsoft.com/en-us/haxtoolkit/
- Google PAIR, People + AI Guidebook: https://pair.withgoogle.com/guidebook/
- Amershi et al., “Guidelines for Human-AI Interaction” (CHI 2019): https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/
