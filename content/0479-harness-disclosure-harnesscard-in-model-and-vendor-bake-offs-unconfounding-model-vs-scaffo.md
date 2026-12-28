---
title: 'Harness disclosure (HarnessCard) in model and vendor bake-offs: unconfounding model vs scaffold'
group: Latest — Dec 2026 update
order: 479
---
# Harness disclosure (HarnessCard) in model and vendor bake-offs: unconfounding model vs scaffold

> L4. AI economics, strategy & governance (2026)

## Definition

Harness disclosure (HarnessCard) in model and vendor bake-offs is the discipline of handling HarnessCard disclosure, common-harness cell, as-shipped stack, cost per successful task as one designed system rather than as emergent behaviour of a model, a protocol or a vendor default. Agent scores confound model with harness (retries, verifier, tool descriptions, context budget, human interventions); demand a disclosure card, run common-harness vs as-shipped 2x2, price scaffold vs intelligence, contract export of skills/memory/traces/evals. The definition matters because each noun in the title is a place where production systems quietly fail: unnamed, it is unowned; unowned, it is unmeasured; unmeasured, it is discovered by users.

## Intuition

The moving parts are HarnessCard disclosure, common-harness cell, as-shipped stack, cost per successful task; the design question is how they compose under failure, cost pressure and adversarial input, not whether each works in isolation. Distinct from model bake-offs (316), benchmark literacy (313) and version attribution (381), none of which isolate harness confounding in procurement. The intuition to carry into interviews and design reviews is that the mechanism is the easy part. What separates a demo from a product is everything around it: who is allowed, what is verified, what it costs when it fails, and how you know. As a PM your artefact is a decision with a metric, a guardrail and a kill threshold — not a diagram. State who owns the outcome, what evidence would reverse the call, and what you will refuse to claim to stakeholders.

## How it works / Formal framework

Decompose the design into components that can each be specified, tested and rolled back independently, then compose them behind explicit gates. Concretely, design and test each component on its own terms:

- **HarnessCard disclosure.** Specify its inputs, outputs, owner and failure signal; if it cannot fail independently in a test, it is not yet designed.
- **Common-harness cell.** Define the negative cases first — denied, expired, duplicated, stale — because the happy path is the least informative test you will run.
- **As-shipped stack.** Version it with the rest of the deployable unit so a production outcome maps to exactly one configuration, and rehearse its rollback.
- **Cost per successful task.** Instrument it before launch: volume, latency, cost and error taxonomy, sliced by segment, with an alert a named human owns.
- **Export rights.** Bound it explicitly — scope, budget, time and blast radius — and make the bound fail closed rather than degrade silently.

The quantitative spine of the decision is:

$$\text{placement score}=f(\text{owner},\text{change cadence},\text{testability},\text{blast radius})\qquad\text{hard limits}\in\text{code, never prompt}$$

Where a capability lives determines who can change it, how it is tested and what breaks when it is wrong; deterministic enforcement belongs in code, judgement in the model. Measure: cost per successful task, interventions/task, interval overlap. Report these by segment and by hard slice, never only as a global average, and pair every headline metric with a guardrail that can stop a rollout. Version the whole unit — prompt, model, tools, policies, schemas and data — so any production outcome maps to exactly one deployable configuration, and keep a rollback that has itself been rehearsed.

## Diagram

```text
Harness disclosure (HarnessCard) in model and vendor bake-offs
        |
        v
HarnessCard disclosure
        |
        v
Common-harness cell
        |
        v
As-shipped stack
        |
        v
Cost per successful task
        |
        +-- guardrail breach --> stop, escalate, roll back
        +-- verified ---------> ship / proceed, with audit trail
```

## Worked example

Hypothetical worked example (illustrative numbers only). A team pilots Harness disclosure (HarnessCard) in model and vendor bake-offs on 43 representative cases sampled from real traffic, stratified to include the hard slices named above rather than only routine ones. The baseline handles 26 cleanly; 17 cases (40%) expose the failure this lesson targets — the ones a demo set would have excluded. Applying the design end to end (not just the headline mechanism, but its gates, audit and fallback) resolves most of those 17 while adding measurable overhead per case, which the team prices explicitly against the cost of one failure reaching a user. The decision rule is pre-committed: ship only if the hard-slice success rate clears its bar with no guardrail breach, expand only if the unit economics hold at the next volume tier, and roll back on the named trigger rather than debating vibes after launch. Notice what the example is really testing: not whether the mechanism can work once, but whether its failure behaviour, evidence trail and cost stay acceptable when the awkward 40% arrives — because in production it always does.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Prompt-only fix | Fastest to write | Advisory, talkable-around | Prototypes with no side effects |
| Placed by class (memory/skill/protocol/rule/tool) | Versioned, testable, bounded blast radius | Placement discipline to maintain | Production agents |
| Fine-tune it in | Stable high-volume behaviour | Retraining/versioning cost | Measured, stable behaviour |

The trade-off is never mechanism versus mechanism in the abstract; it is total cost of ownership — build, operate, evaluate, govern, and explain to a customer or regulator — against measured outcome in the segment you actually serve. The baseline row is not a straw man: if you cannot beat it on the hard slices with the guardrails intact, the honest answer is to ship the baseline and spend the complexity budget elsewhere.

## Failure modes & traps

Putting hard limits in the system prompt and calling it a guardrail. Loading every skill and memory every turn, then blaming the model for context rot. A further trap is sequencing: building the visible mechanism before the measurement that would tell you whether it works, so early wins are anecdotes and later regressions are undetectable. Finally, beware scope creep by analogy — a pattern that earned its complexity in one segment gets copied to segments where the baseline was already sufficient, and the organisation pays platform costs for prototype-sized problems.

## Interview follow-ups

**1. Vendor +12pts with a different scaffold — sign or not?**
Answer from the framework above: name the mechanism, the gate that stops the bad case, the metric that proves it, and the rollback. Interviewers score the failure path and the evidence, not the happy path.

**2. What is the single metric you would report weekly for harness disclosure (HarnessCard) in model and vendor bake-offs, and what guardrail triggers rollback?**
Anchor on cost per successful task, interventions/task, interval overlap. Pre-commit the guardrail threshold before launch; a metric without a rollback trigger is reporting, not control.

**3. Where does this break first at ten times the volume, cost pressure or adversarial attention?**
Re-run the arithmetic in the formal framework with the binding constraint named — tokens, branching, concurrency, review capacity or credential scope — and fund the first mitigation before it binds.

**4. How do you evaluate quality before launch: what does the golden set look like?**
Stratified real cases including the hard and negative slices, human-labelled against a binary rubric, per-slice ship bars, and regression in CI whenever prompts, schemas, policies or models change.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to the wedge that proves the core hypothesis against the simplest baseline; name the falsifying evidence, the decision date and the owner in advance.

## Mastery check

- Explain harness disclosure (HarnessCard) in model and vendor bake-offs from first principles, including where the baseline wins.
- One-page bake-off report with disclosure gaps
- Re-derive the worked-example arithmetic on your own numbers and state your ship / kill thresholds.
- Name the top three failure modes, their detection signals and their containment.
- Defend the design against the strongest alternative in the comparison table, by segment.

## Sources

- Melanie (Peiyao) Li https://www.linkedin.com/posts/peiyaoli_aiagents-agentengineering-agentskills-activity-7455132092365074432-Zws0
- Field Guide pulse https://www.linkedin.com/pulse/field-guide-agent-harness-engineering-architecture-behind-kumar-qzn6f (secondary
- verify HarnessCard primary before teaching)
- Creator posts above are starting points, not authority: re-verify fast-changing protocol, vendor and pricing claims against primary documentation, and treat reported numbers as author claims until replicated.
