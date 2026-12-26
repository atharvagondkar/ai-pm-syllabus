---
title: Proactive agents and ambient AI
group: Latest — Dec 2026 update
order: 300
---

# Proactive agents and ambient AI

A proactive agent initiates contact or action without being asked in the moment: it watches triggers — calendar changes, price moves, deadlines, sensor or account events — and decides whether to notify, prepare work, or act. Ambient AI is the broader posture: assistance woven into background context rather than a chat window the user must open. The defining product problems are consent (what may it watch and do), timing (when is an interruption worth it), notification fatigue, and trust calibration through transparent opt-out and undo.

The centre of gravity in AI products has moved from the model call to the system around it: the loop, tools, state, verification, permissions and recovery that turn a stochastic model into a dependable colleague. Anthropic's engineering guidance makes the same point from production experience — start with the simplest composable pattern, curate the smallest set of high-signal tokens, and grade outcomes in the environment rather than the final message. A PM who specs only the prompt is speccing perhaps a fifth of the product; the rest is where reliability, cost and trust are won or lost.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Proactive agents and ambient AI flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Signals</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Judge relevance</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Act or suggest</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Learn from</tspan><tspan x="550" dy="15">response</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Proactive agents act on signals before being asked; precision, timing and consent decide whether they delight or spam. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

A reactive assistant is judged on answer quality; a proactive one is judged on judgement — mostly on the messages it chose not to send. Every unsolicited ping spends trust; a useful one earns it back with interest. Think of a good chief of staff: they interrupt rarely, batch the rest into a briefing, explain why now, and never book the flight without a standing rule. The design centre is therefore the interruption policy, not the generation quality.

Think of the system as a control loop with a stochastic controller. The model proposes, the harness disposes: tools execute under policy, state is checkpointed, verifiers check, budgets bound the blast radius, and recovery paths handle the inevitable bad step. Reliability comes from shortening the distance between an error and its detection, which is why verification placement, step size and reversibility matter more than raw model intelligence once you pass a capability threshold.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Signal quality

Calendar, location, transactions, documents and device state vary wildly in predictive value. Rank signals by measured precision per intervention type, not by data availability.

### Interruption economics

Every proactive nudge spends attention and trust. Budget interruptions per user per day and price false positives explicitly in the objective.

### Consent and control

Opt-in scopes, quiet hours, per-category toggles and easy dismissal with memory. Proactivity without granular control becomes surveillance with notifications.

### Timing

The same correct suggestion is helpful before a deadline and insulting after it. Model time-to-value decay per intervention class.

### Suggest versus act

Low-risk reversible actions may execute; consequential ones propose with one-tap approval. The autonomy envelope applies with extra strictness because the user did not ask.

### Feedback learning

Dismissals, edits and completions are labels. Learn per user and per category, and watch for feedback loops that narrow the agent's world.

## 3. How it works, formally

The system has four parts: triggers (event streams, schedules, thresholds), a relevance model (is this important to this user now), a policy layer (consent scope, quiet hours, frequency caps, action authority), and delivery (silent preparation, batched digest, immediate alert, or autonomous action with undo). A useful decision rule:

```
interrupt if P(important) x value_if_timely  >  interruption_cost + P(wrong) x harm
```

Estimate these from behaviour: open/act rate, dismiss rate, opt-out rate, and time-to-act. Tier authority explicitly: Level 0 observe and summarise; Level 1 suggest; Level 2 prepare (draft, hold, pre-fill); Level 3 act within pre-approved bounds (pay bills under a limit, rebook within policy); Level 4 act broadly — rarely justified. Consent must be granular per data source and per action class, revocable in one tap, with a visible log of what the agent did and why. Batching into a morning brief converts many low-value interruptions into one high-value ritual; immediate alerts should be reserved for expiring value (fraud, gate change, price error).

The quantitative core can be written compactly:

$$
\text{Net value} = P(\text{useful}) \times \text{value} - P(\text{false alarm}) \times \text{attention cost} - \text{privacy cost}
$$

Proactivity is a precision game: at low precision, attention and trust costs swamp occasional wins and users disable the feature entirely, taking future value to zero. Optimise expected net value per interruption, with a hard cap on interruption rate, rather than engagement with notifications.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a finance app launches proactive alerts. Version one sends an average of 3.1 pushes/day; open rate 6%, opt-out 22% in a month. The team introduces tiers: fraud and failed payments immediate; spending insights batched into a Sunday digest; bill reminders only when balance is projected insufficient. Pushes fall to 0.4/day, open rate rises to 31%, opt-out drops to 5% (all hypothetical). The insight: projected-insufficiency reminders prevented a hypothetical 1,900 failed payments monthly, while generic "you spent more on dining" alerts had near-zero action rate and most of the fatigue. Value concentrated in a few trigger types; the rest was noise wearing a smart costume.

Cold start is the fragile phase. With no behavioural history, relevance estimates are guesses, so launch with explicit user-set triggers and high-confidence event types, then earn broader latitude as action and dismissal data accumulate. Onboarding should let users pick alert categories and quiet hours in plain language, preview example messages, and set authority limits before the first interruption arrives. Early opt-outs are disproportionately informative: interview or survey a sample, classify whether timing, relevance, accuracy or creepiness drove the exit, and fix the dominant class before scaling volume. A proactive system that survives its first month with trust intact has usually found its few valuable triggers.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: 100 nudges a month per user, 25% useful worth 6 dollars of saved effort, 75% false alarms costing 1.50 dollars of attention and annoyance: net $25\times6 - 75\times1.5 = 150 - 112.5 = 37.5$ dollars, before privacy cost and disablement risk. Raising precision to 45% at half the volume gives $22.5\times6 - 27.5\times1.5 \approx 93.75$ dollars. Fewer, better interruptions win; the roadmap is precision, not coverage.

## 5. Code and artefacts

```python
def maybe_intervene(signal, user, policy):
    p_useful = model.predict(signal, user.history)
    value = policy.value_of(signal.kind)
    cost = policy.attention_cost(user, signal.kind)
    if user.interruptions_today >= policy.daily_cap: return None
    if p_useful * value - (1 - p_useful) * cost < policy.threshold:
        return None                      # silence is a feature
    return propose(signal, explain=signal.evidence)
```

The threshold and daily cap are product policy, tuned from dismissal and disablement data. Every intervention carries its evidence ('because your flight lands at 18:40') so users can judge and correct the agent's model of them.

## 6. Options, comparisons and trade-offs

| Mode | User effort | Trust risk | Value timing | Example |
|---|---|---|---|---|
| Reactive chat | High, must ask | Low | On demand | "Summarise my week" |
| Batched digest | Low, one ritual | Low | Delayed but predictable | Morning brief |
| Immediate alert | Interruption | Medium-high if wrong | Expiring value | Fraud, flight change |
| Autonomous action + undo | Minimal | High without bounds | Immediate | Auto-pay under limit |
| Silent preparation | None until needed | Low | At moment of need | Draft reply waiting |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Notification fatigue:** volume kills the channel; users disable notifications and lose fraud alerts too.
- **Creepy inference:** acting on data the user forgot they shared; always show the trigger ("because your flight lands at 6pm").
- **Wrong-but-confident action:** autonomous booking/payment errors with no undo.
- **Consent dark patterns:** bundled permissions, buried opt-out; regulators and users punish both.
- **Alert inequity:** relevance models trained on power users spam everyone else.
- **Feedback blindness:** no dismiss-reason capture, so the relevance model never learns.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Launch proactive features category by category with precision gates, interruption budgets and disablement as a first-class metric. Resist growth-team pressure for volume; a disabled agent has zero lifetime value. Publish what signals are used and let users inspect and delete them.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Precision per intervention category | Whether nudges earn attention | Gate categories independently |
| Dismissal and disablement rate | Trust burn | Disablement spike halts rollout |
| Interruptions per user per day | Attention budget | Hard cap enforced in policy |
| Time saved per accepted action | Real value | Validate with user studies, not clicks |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: weekly trace and failure review with error taxonomy counts, monthly autonomy-envelope and budget review, and eval-suite refresh as production distribution shifts. Promote autonomy only on accumulated evidence, demote automatically on threshold breaches, and keep a named owner for each harness component. Agent systems degrade silently; cadence is what converts degradation into detected, owned work.

Decision checklist for this topic:

- Verify precision per intervention category — whether nudges earn attention; enforce: gate categories independently.
- Verify dismissal and disablement rate — trust burn; enforce: disablement spike halts rollout.
- Verify interruptions per user per day — attention budget; enforce: hard cap enforced in policy.
- Verify time saved per accepted action — real value; enforce: validate with user studies, not clicks.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Engagement with notifications is up; is the feature working?**

Model answer: Not necessarily: clicks can signal confusion or annoyance. Judge by accepted-action value, dismissal and disablement rates, and precision per category over time.

Follow-up to expect: What would make you kill a category? Precision below gate after tuning, or disablement concentrated in a segment.

**Q2. How do you handle a wrong proactive financial action?**

Model answer: It should have been a suggestion: unprompted consequential actions need stricter envelopes, confirmation and instant undo, plus incident review of the signal that fired.

Follow-up to expect: Prevention? Precision gates per category and simulation on historical signals before launch.

### Rapid-fire follow-ups

**Q1. Design a proactive agent for banking.** A: Start with high-value, low-ambiguity triggers — fraud, failed payments, insufficient-balance projection — immediate; insights batched; action authority tiered with limits and undo; measure opt-out and prevented harm.

**Q2. How do you decide to interrupt?** A: Expected value rule using P(important), timeliness value, interruption cost and harm-if-wrong; tune with open/dismiss/opt-out data and frequency caps.

**Q3. How do you earn trust?** A: Explain the trigger, show the log, granular consent, easy opt-out per category, start at suggest-level and promote authority after demonstrated accuracy.

**Q4. Metrics?** A: Action rate per alert type, opt-out and notification-disable rate, prevented-loss value, digest engagement, complaint rate. Never raw sends.

**Q5. Biggest risk?** A: Fatigue destroying the channel for critical alerts, and autonomous action without bounds; both are policy failures, not model failures.

## 10. Practice problems with solutions

**Problem 1.** Precision 20%, value 10, attention cost 3. Intervene?

Solution: Expected net $0.2\times10-0.8\times3=-0.4$: stay silent or improve the signal.

**Problem 2.** Users disable after week two. Likely cause?

Solution: Novelty masked low precision; interruption budget too high. Cut volume, raise threshold.

**Problem 3.** Name three consent controls.

Solution: Per-category opt-in, quiet hours, signal inspection and deletion, daily cap control.

## 11. Cheat sheet

- Proactive value = judgement about when not to speak.
- Interrupt only if P(important) × timely value > interruption cost + harm risk.
- Tier authority: observe → suggest → prepare → act-within-bounds.
- Batch low-urgency into digests; reserve pushes for expiring value.
- Show trigger, log actions, granular consent, one-tap opt-out, undo.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Signal quality, Interruption economics, Consent and control, Timing, Suggest versus act, Feedback learning); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Anthropic, Building Effective Agents: [https://www.anthropic.com/engineering/building-effective-agents](https://www.anthropic.com/engineering/building-effective-agents)
- Park et al., Generative Agents: [https://arxiv.org/abs/2304.03442](https://arxiv.org/abs/2304.03442)
- NIST, AI Risk Management Framework: [https://www.nist.gov/itl/ai-risk-management-framework](https://www.nist.gov/itl/ai-risk-management-framework)
