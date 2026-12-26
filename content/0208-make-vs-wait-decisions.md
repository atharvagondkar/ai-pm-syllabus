---
title: make-vs-wait decisions
group: TRACK B — AI Product Management (core to frontier)
order: 208
---
# make-vs-wait decisions

> B9. AI strategy, economics and transformation [P0/L2]

## Definition
Make-vs-wait decisions weigh building an AI capability now against waiting for better, cheaper models or mature vendor products. Waiting has option value — capability improves, prices fall, standards settle — but also cost: lost learning, lost data loops, lost market position. The decision is an investment-timing problem, not a technology preference.

## Intuition
In fast-moving AI, building early can mean paying premium prices to engineer around limitations that vanish, while waiting can mean arriving after competitors own the workflow and the feedback data. The question is never "will it be better later?" — it will — but "what do we gain by learning now, and what do we waste by building now?"

## Diagram

```text
Build now if learning + position value > waste risk of waiting
Wait if capability gap binds and no compounding asset accrues
```

## How it works / Formal theory
Decompose the decision. **Learning value**: building now generates proprietary data, evals, user habit and organisational skill that waiting forfeits; these compound. **Waste risk**: work that better models obsolete — prompt engineering, fine-tunes, custom infrastructure. **Cost curve**: inference prices and capability improve measurably; estimate the saving from waiting one or two generations. **Competitive clock**: if rivals are embedding in the workflow, waiting cedes position that later capability cannot buy back. **Reversibility**: cheap prototypes preserve options; heavy platform builds burn them. A practical rule: build the appreciating shell now (workflow, data capture, evals, UX) on rented capability; wait on the depreciating core (custom models, heavy optimisation) until triggers fire. Define wait triggers explicitly — accuracy threshold on your benchmark, cost per task, vendor feature availability — with review dates, so waiting is a decision with an expiry, not procrastination. Quantify both sides in the same units: expected value of learning and position versus expected saving from capability and price improvements.

```
build now if: learning value + position value > waste risk + price/capability saving from waiting
wait if: capability gap is the binding constraint AND no compounding asset accrues meanwhile
```

## Worked example (hypothetical)
Hypothetical: a fintech considers an autonomous loan-document checker. Current models: 88% field accuracy, needs heavy human review; building full automation now costs $400k and still disappoints. But reviewer corrections are exactly the labelled data that will make future automation excellent, and two competitors are piloting with lenders. Decision: build the copilot shell now — extraction with review queue, correction capture, eval set — for $120k; wait on autonomy with a trigger of 97% accuracy on their benchmark at acceptable cost. Nine months later the trigger fires; autonomy ships on accumulated data. Pure waiting would have saved money and lost the data loop and the customer relationships.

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

## Interview follow-ups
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
