---
title: 'Anti-slop economics: review capacity, autonomy without accountability, and software-factory quality gates'
group: Latest — Dec 2026 update
order: 480
---
# Anti-slop economics: review capacity, autonomy without accountability, and software-factory quality gates

> L7. Agent harness, context & memory deep dive (2026)

## Definition

Anti-slop economics is the discipline of handling forward pressure, back pressure, review capacity, expected-pain planning as one designed system rather than as emergent behaviour of a model, a protocol or a vendor default. Slop = producer effort << consumer understanding effort; generation cost ->0 while review cost stays constant, so autonomy without accountability externalises cost to reviewers/users. The definition matters because each noun in the title is a place where production systems quietly fail: unnamed, it is unowned; unowned, it is unmeasured; unmeasured, it is discovered by users.

## Intuition

The moving parts are forward pressure, back pressure, review capacity, expected-pain planning; the design question is how they compose under failure, cost pressure and adversarial input, not whether each works in isolation. Forward pressure (auto-started work) must be matched by back pressure (agentic review/tests, CI, linters, formal checks); plan/spec depth by expected pain = P(change) x cost of change; SlopCodeBench-style evidence that unattended code evolution degrades (speaker-reported ~15% top scores). Distinct from cost-per-successful-task (unit economics) and harness components (what exists): this is quality-capacity planning and where human review remains non-negotiable. The intuition to carry into interviews and design reviews is that the mechanism is the easy part. What separates a demo from a product is everything around it: who is allowed, what is verified, what it costs when it fails, and how you know. As a PM your artefact is a decision with a metric, a guardrail and a kill threshold — not a diagram. State who owns the outcome, what evidence would reverse the call, and what you will refuse to claim to stakeholders.

## How it works / Formal framework

Decompose the design into components that can each be specified, tested and rolled back independently, then compose them behind explicit gates. Concretely, design and test each component on its own terms:

- **Forward pressure.** Specify its inputs, outputs, owner and failure signal; if it cannot fail independently in a test, it is not yet designed.
- **Back pressure.** Define the negative cases first — denied, expired, duplicated, stale — because the happy path is the least informative test you will run.
- **Review capacity.** Version it with the rest of the deployable unit so a production outcome maps to exactly one configuration, and rehearse its rollback.
- **Expected-pain planning.** Instrument it before launch: volume, latency, cost and error taxonomy, sliced by segment, with an alert a named human owns.
- **Quality gates.** Bound it explicitly — scope, budget, time and blast radius — and make the bound fail closed rather than degrade silently.

The quantitative spine of the decision is:

$$\text{expected pain}=P(\text{later change})\times\text{cost of change}\qquad\text{slop}=\frac{\text{consumer understanding effort}}{\text{producer effort}}\gg1$$

Generation cost collapsed while review cost did not: plan depth by expected pain and match forward pressure with back pressure, or the factory manufactures unreviewable inventory. Measure: review minutes per accepted change, escaped-defect/rework rate, % PRs merged unreviewed, incidents per agent-authored change. Report these by segment and by hard slice, never only as a global average, and pair every headline metric with a guardrail that can stop a rollout. Version the whole unit — prompt, model, tools, policies, schemas and data — so any production outcome maps to exactly one deployable configuration, and keep a rollback that has itself been rehearsed.

## Diagram

```text
Anti-slop economics
        |
        v
Forward pressure
        |
        v
Back pressure
        |
        v
Review capacity
        |
        v
Expected-pain planning
        |
        +-- guardrail breach --> stop, escalate, roll back
        +-- verified ---------> ship / proceed, with audit trail
```

## Worked example

Hypothetical worked example (illustrative numbers only). A team pilots Anti-slop economics on 50 representative cases sampled from real traffic, stratified to include the hard slices named above rather than only routine ones. The baseline handles 30 cleanly; 20 cases (40%) expose the failure this lesson targets — the ones a demo set would have excluded. Applying the design end to end (not just the headline mechanism, but its gates, audit and fallback) resolves most of those 20 while adding measurable overhead per case, which the team prices explicitly against the cost of one failure reaching a user. The decision rule is pre-committed: ship only if the hard-slice success rate clears its bar with no guardrail breach, expand only if the unit economics hold at the next volume tier, and roll back on the named trigger rather than debating vibes after launch. Notice what the example is really testing: not whether the mechanism can work once, but whether its failure behaviour, evidence trail and cost stay acceptable when the awkward 40% arrives — because in production it always does.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Human reviews everything | Accountability clear | Review bottleneck, shadow shortcuts | Low volume, high risk |
| Tiered factory gates | Speed where blast radius is low | Gate engineering and metrics to run | Mixed change classes |
| Lights-out factory | Maximum throughput | Slop and escaped defects | Only proven low-risk classes |

The trade-off is never mechanism versus mechanism in the abstract; it is total cost of ownership — build, operate, evaluate, govern, and explain to a customer or regulator — against measured outcome in the segment you actually serve. The baseline row is not a straw man: if you cannot beat it on the hard slices with the guardrails intact, the honest answer is to ship the baseline and spend the complexity budget elsewhere.

## Failure modes & traps

Measuring factory success by PRs or tokens instead of accepted, surviving changes. Removing human review before back-pressure gates exist. A further trap is sequencing: building the visible mechanism before the measurement that would tell you whether it works, so early wins are anecdotes and later regressions are undetectable. Finally, beware scope creep by analogy — a pattern that earned its complexity in one segment gets copied to segments where the baseline was already sufficient, and the organisation pays platform costs for prototype-sized problems.

## Interview follow-ups

**1. Eng wants lights-out factory, review queue already saturated — sequence the gates?**
Answer from the framework above: name the mechanism, the gate that stops the bad case, the metric that proves it, and the rollback. Interviewers score the failure path and the evidence, not the happy path.

**2. What is the single metric you would report weekly for anti-slop economics, and what guardrail triggers rollback?**
Anchor on review minutes per accepted change, escaped-defect/rework rate, % PRs merged unreviewed, incidents per agent-authored change. Pre-commit the guardrail threshold before launch; a metric without a rollback trigger is reporting, not control.

**3. Where does this break first at ten times the volume, cost pressure or adversarial attention?**
Re-run the arithmetic in the formal framework with the binding constraint named — tokens, branching, concurrency, review capacity or credential scope — and fund the first mitigation before it binds.

**4. How do you evaluate quality before launch: what does the golden set look like?**
Stratified real cases including the hard and negative slices, human-labelled against a binary rubric, per-slice ship bars, and regression in CI whenever prompts, schemas, policies or models change.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to the wedge that proves the core hypothesis against the simplest baseline; name the falsifying evidence, the decision date and the owner in advance.

## Mastery check

- Explain anti-slop economics from first principles, including where the baseline wins.
- Build the smallest end-to-end version with gates, audit and a rehearsed rollback.
- Re-derive the worked-example arithmetic on your own numbers and state your ship / kill thresholds.
- Name the top three failure modes, their detection signals and their containment.
- Defend the design against the strongest alternative in the comparison table, by segment.

## Sources

- Dex Horthy https://www.youtube.com/watch?v=-NFMsM2y0Vk
- seed list https://app.notion.com/p/AI-Engineering-in-8-Days-4237da2f4526809f8709e68647d53bbc
- Creator posts above are starting points, not authority: re-verify fast-changing protocol, vendor and pricing claims against primary documentation, and treat reported numbers as author claims until replicated.
