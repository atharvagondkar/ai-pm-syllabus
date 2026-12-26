---
title: Undo and reversibility
group: TRACK B — AI Product Management (core to frontier)
order: 186
---

# undo and reversibility

> B8. AI UX and human–AI interaction [P0/L2]

## Definition
Undo and reversibility mean an AI action can be inspected, cancelled before it commits, or compensated after it commits, restoring the user to a state equivalent to before the action — or explicitly stating what cannot be restored. In product terms it is a property of the action, not a button: a draft email is fully reversible, a sent payment is only compensable via refund, and a disclosed secret is irreversible. Good AI UX classifies every tool call into these three classes before deciding how much autonomy to grant.

## Intuition
Users forgive a wrong suggestion; they do not forgive a wrong irreversible action taken on their behalf. Reversibility converts model error from a catastrophe into a nuisance, which is what makes higher autonomy acceptable. Think of it as insurance priced in friction: the cheaper and more complete the undo, the less confirmation you need up front. Conversely, where undo is impossible, friction must move earlier — previews, confirmations, cooling-off periods.


## How it works / Formal theory
Classify actions on two axes: reversibility (full / compensable / irreversible) and blast radius (one record, one account, many customers, external parties). Then set the control proportionally.

```
expected harm ≈ P(error) × cost_if_wrong × (1 − recovery_rate)
autonomy allowed when expected harm < friction cost of confirming every action
```

Implementation patterns: (1) **Draft-first** — AI writes to a staging state (draft, proposed change-set, dry-run diff) and commit is a separate step. (2) **Soft delete / versioning** — records carry versions and tombstones so restore is a pointer move, not a reconstruction. (3) **Compensating transactions** (saga pattern) — each step has a paired inverse: payment → refund, booking → cancellation, message → correction notice. (4) **Undo window** — delayed commit, e.g. "send in 30 seconds, tap to cancel", Gmail-style. (5) **Idempotency keys** so a retried action does not double-commit while the user is undoing. Every AI action should log actor, inputs, before-state and after-state so undo is computed from data, not guessed by the model. Never let the model itself perform undo by free-form generation; undo must be a deterministic inverse operation.

## Worked example (hypothetical)
Hypothetical: an AI assistant re-categorises 10,000 expense transactions for a finance team. Error rate on ambiguous merchants is 4%, so 400 records are wrong. With versioned records and a bulk "revert this run" action, recovery takes one click and 2 minutes; expected harm is near zero, so no per-item confirmation is needed. Contrast auto-paying those expenses: the same 4% error on an average USD 80 item is USD 3,200 misdirected, recovery via refund succeeds only 70% of the time and takes days. Same model, same accuracy — reversibility, not accuracy, decides that categorisation can be autonomous and payment cannot.

## Comparisons & trade-offs
| Mechanism | Recovery completeness | Friction | Best for |
|---|---|---|---|
| Draft / preview then commit | Full | Medium, every time | External messages, documents |
| Undo window (delayed commit) | Full within window | Low | Sends, deletes |
| Versioning / soft delete | Full | None until needed | Records, configs, prompts |
| Compensating transaction | Partial, slow | None up front | Payments, bookings |
| Confirmation dialog | Prevents, does not recover | High, habituates | Irreversible, high-value acts |

## Failure modes & traps
- **Fake undo**: a button that hides the item in UI but the downstream system already consumed it (webhook fired, email sent). Test undo end-to-end, not visually.
- **Undo that the model improvises**: asking the LLM to "reverse what you did" creates a second stochastic action. Inverses must be code.
- **Partial cascade**: reverting the parent record but not notifications, ledger entries or third-party syncs it triggered.
- **Expired undo**: window shorter than the time users need to notice the error; error discovery is often hours later, so keep version history beyond the toast.
- **Confirmation fatigue**: confirming everything trains users to click through, destroying protection exactly where it matters.

## Deep dive: the mechanisms that decide quality

Most summaries of undo and reversibility stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Reversibility as autonomy licence

Cheap, reliable undo permits bolder automation: the cost of error collapses, so approval gates can relax. Designing reversibility is often higher-leverage than improving accuracy.

Operationally, reversibility as autonomy licence should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Versioning and audit

Undo requires knowing prior state: versioned records, before-images, and action logs that attribute changes to agent runs. Without them, undo is a promise the system cannot keep.

Judge versioning and audit by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Partial and bulk undo

Users need to revert one item, one run, or one rule's effects, with previews of what will change. Bulk revert of an agent run is the feature that makes large-scale automation survivable.

Judge partial and bulk undo by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Irreversible action honesty

Some actions cannot be undone — sent messages, settled payments, disclosed data. The interface must say so before commitment and gate accordingly, never implying a safety net that does not exist.

Operationally, irreversible action honesty should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

## Formalism and measurement

Expected harm depends on error probability, reversibility r, loss L if irreversible, and undo cost — showing why raising r often beats lowering error rate.

$$
E[\text{harm}] = P(\text{error}) \times \left( (1-r) \times L + r \times C_{\text{undo}} \right)
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: an agent re-categorises 10,000 expense records with 4% error. With versioning and bulk revert, r is near 1 and undo costs minutes: expected harm is trivial, so autonomy is justified. The same agent paying those expenses: r falls to about 0.7 (refunds sometimes fail), L averages USD 80, so expected harm per item = 0.04 x (0.3 x 80 + 0.7 x 5) = 0.04 x 27.5 = USD 1.10, or USD 11,000 across the run. Identical model, identical accuracy; reversibility decides the product design. Teams that invest in versioning and compensation actions buy autonomy more cheaply than teams chasing the last accuracy points.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Undo and reversibility flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Action taken</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Version</tspan><tspan x="237" dy="15">recorded</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Undo offered</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">State restored</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a reversibility map: every agent action, its undo mechanism, versioning requirement, and gate consequence. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Undo success rate | Reversions completing fully and correctly | Early warning before users or auditors find the problem. |
| Time to revert | Minutes from noticing error to restored state | Early warning before users or auditors find the problem. |
| Irreversible action share | Agent actions with no undo path, by type | Early warning before users or auditors find the problem. |

The failure to design against first is this: bulk automation without bulk undo turns a small error rate into a large manual cleanup. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects in AI user experience are mostly about learned behaviour. Users calibrate how much to check based on the last several outcomes they saw, not on your stated accuracy, so a run of fluent successes silently trains over-reliance right before the consequential failure. Copy, defaults, and ordering all teach a mental model of what the system is; if that model is wrong, users will ask for things outside the capability envelope and blame themselves or the product when it fails. Accessibility and language coverage are not polish here — an AI feature that only works well for fast typists writing standard English redistributes its benefits toward already-advantaged users. Finally, every feedback control you ship creates an expectation that feedback changes something; collecting signals you never act on, or never acknowledge, teaches users that the product does not listen, which is worse than not asking.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Accuracy improves from 96% to 98%. Relax gates?**

Answer: Compare with reversibility investment: halving errors versus making errors cheap to reverse. Often undo buys more expected-harm reduction per engineering week, and it also de-risks unknown failure classes.

**Practice 2. What must exist before bulk agent actions ship?**

Answer: Versioned before-state, run-level attribution, bulk revert with preview, and a rehearsed recovery procedure. Without them, scale multiplies cleanup cost.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether undo success rate is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit reversibility as autonomy licence — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: Which AI actions would you never make autonomous?** A: Irreversible ones with external blast radius — sending money, deleting data permanently, messaging customers, changing access permissions. Those get draft-first plus explicit approval regardless of model accuracy.
**Q: How do you measure reversibility quality?** A: Undo success rate, time-to-restore, percentage of AI actions with a tested inverse, and residual loss after recovery. Target: 100% of autonomous actions have a deterministic inverse or compensating path.
**Q: Undo window or confirmation dialog?** A: Undo window for frequent low-stakes actions because it preserves flow and catches errors users notice immediately; confirmation for rare high-stakes ones where prevention beats recovery.
**Q: What if a third party already acted on the AI's output?** A: Then you are in compensation and communication territory: correction notice, refund, audit record of who saw what. Design so externalisation is the last, gated step.

## Cheat sheet
- Three classes: fully reversible, compensable, irreversible — classify every tool call.
- Autonomy budget rises with recovery rate; expected harm = P(error) × cost × (1 − recovery).
- Patterns: draft-first, undo window, versioning/soft-delete, saga compensation, idempotency keys.
- Undo is deterministic code with before/after state logged; never model-improvised.
- Gate the externalising step; keep history longer than error-discovery time.

## Metrics and rollout
Instrument every autonomous action with its reversibility class and track undo rate, undo success rate, median time from action to undo, and residual loss after recovery, sliced by action type. A rising undo rate on one class usually signals a quality or targeting problem, not user indecision; a near-zero undo rate alongside complaints signals users cannot find or do not trust the undo. Roll out autonomy in the order of reversibility: drafts first, then versioned record changes, then compensable external actions with approval, and irreversible actions last or never. In design reviews, require each proposed tool to name its inverse operation and its failure state before it ships; "we will add undo later" should block launch for anything beyond drafts, because retrofitting before-state capture after data has mutated is often impossible.

## Sources

- Microsoft, Human-AI eXperience (HAX) Toolkit: https://www.microsoft.com/en-us/haxtoolkit/
- Google PAIR, People + AI Guidebook: https://pair.withgoogle.com/guidebook/
- Amershi et al., “Guidelines for Human-AI Interaction” (CHI 2019): https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/
