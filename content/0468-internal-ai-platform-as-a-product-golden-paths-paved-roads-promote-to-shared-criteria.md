---
title: 'Internal AI platform as a product: golden paths, paved roads, promote-to-shared criteria'
group: TRACK B — AI Product Management (core to frontier)
order: 468
---
# Internal AI platform as a product: golden paths, paved roads, promote-to-shared criteria

> B9. AI strategy, economics and transformation [P0/L2]

## Definition

Internal AI platform as a product is the discipline of handling golden paths, paved roads, promote-to-shared criteria as one designed system rather than as emergent behaviour of a model, a protocol or a vendor default. Platform PM for internal AI - golden paths/templates/playgrounds, democratisation vs governance tension, promote a team solution to shared service only on real demand, avoid becoming the bottleneck. The definition matters because each noun in the title is a place where production systems quietly fail: unnamed, it is unowned; unowned, it is unmeasured; unmeasured, it is discovered by users.

## Intuition

The moving parts are golden paths, paved roads, promote-to-shared criteria; the design question is how they compose under failure, cost pressure and adversarial input, not whether each works in isolation.  The intuition to carry into interviews and design reviews is that the mechanism is the easy part. What separates a demo from a product is everything around it: who is allowed, what is verified, what it costs when it fails, and how you know. As a PM your artefact is a decision with a metric, a guardrail and a kill threshold — not a diagram. State who owns the outcome, what evidence would reverse the call, and what you will refuse to claim to stakeholders.

## How it works / Formal framework

Decompose the design into components that can each be specified, tested and rolled back independently, then compose them behind explicit gates. Concretely, design and test each component on its own terms:

- **Golden paths.** Specify its inputs, outputs, owner and failure signal; if it cannot fail independently in a test, it is not yet designed.
- **Paved roads.** Define the negative cases first — denied, expired, duplicated, stale — because the happy path is the least informative test you will run.
- **Promote-to-shared criteria.** Version it with the rest of the deployable unit so a production outcome maps to exactly one configuration, and rehearse its rollback.

The quantitative spine of the decision is:

$$\text{effective authority}=\text{grant}\cap\text{scope}\cap\text{validity window}\cap\text{not-revoked}$$

Authority is an intersection, re-evaluated at use time: a grant that has expired, exceeded scope, or been revoked authorises nothing, however convincing the original approval looked. Measure: paved-road adoption, time-to-first-production-agent, duplicate wrappers retired, platform NPS of builder teams. Report these by segment and by hard slice, never only as a global average, and pair every headline metric with a guardrail that can stop a rollout. Version the whole unit — prompt, model, tools, policies, schemas and data — so any production outcome maps to exactly one deployable configuration, and keep a rollback that has itself been rehearsed.

## Diagram

```text
Internal AI platform as a product
        |
        v
Golden paths
        |
        v
Paved roads
        |
        v
Promote-to-shared criteria
        |
        +-- guardrail breach --> stop, escalate, roll back
        +-- verified ---------> ship / proceed, with audit trail
```

## Worked example

Hypothetical worked example (illustrative numbers only). A team pilots Internal AI platform as a product on 66 representative cases sampled from real traffic, stratified to include the hard slices named above rather than only routine ones. The baseline handles 48 cleanly; 18 cases (27%) expose the failure this lesson targets — the ones a demo set would have excluded. Applying the design end to end (not just the headline mechanism, but its gates, audit and fallback) resolves most of those 18 while adding measurable overhead per case, which the team prices explicitly against the cost of one failure reaching a user. The decision rule is pre-committed: ship only if the hard-slice success rate clears its bar with no guardrail breach, expand only if the unit economics hold at the next volume tier, and roll back on the named trigger rather than debating vibes after launch. Notice what the example is really testing: not whether the mechanism can work once, but whether its failure behaviour, evidence trail and cost stay acceptable when the awkward 27% arrives — because in production it always does.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Trust the caller / discovery layer | Fast to ship | Discovery mistaken for permission | Never for writes or regulated data |
| Gate execution only | Stops bad calls | Agent still sees and tries forbidden tools; schema-token waste | Small, trusted tool sets |
| Filter discovery + gate execution + audit | Defence in depth, least privilege | Policy and registry operations to run | Enterprise and multi-tenant agents |

The trade-off is never mechanism versus mechanism in the abstract; it is total cost of ownership — build, operate, evaluate, govern, and explain to a customer or regulator — against measured outcome in the segment you actually serve. The baseline row is not a straw man: if you cannot beat it on the hard slices with the guardrails intact, the honest answer is to ship the baseline and spend the complexity budget elsewhere.

## Failure modes & traps

The headline trap is explicit in the source material: centralisation friction driving shadow AI. Long-lived shared credentials in agent context, which turn one prompt injection into standing access. Logging full sensitive payloads into the audit trail and recreating the leak you were preventing. A further trap is sequencing: building the visible mechanism before the measurement that would tell you whether it works, so early wins are anecdotes and later regressions are undetectable. Finally, beware scope creep by analogy — a pattern that earned its complexity in one segment gets copied to segments where the baseline was already sufficient, and the organisation pays platform costs for prototype-sized problems.

## Interview follow-ups

**1. 40 teams built own LLM wrappers - what do you centralise vs leave?**
Answer from the framework above: name the mechanism, the gate that stops the bad case, the metric that proves it, and the rollback. Interviewers score the failure path and the evidence, not the happy path.

**2. What is the single metric you would report weekly for internal AI platform as a product, and what guardrail triggers rollback?**
Anchor on paved-road adoption, time-to-first-production-agent, duplicate wrappers retired, platform NPS of builder teams. Pre-commit the guardrail threshold before launch; a metric without a rollback trigger is reporting, not control.

**3. Where does this break first at ten times the volume, cost pressure or adversarial attention?**
Re-run the arithmetic in the formal framework with the binding constraint named — tokens, branching, concurrency, review capacity or credential scope — and fund the first mitigation before it binds.

**4. How do you evaluate quality before launch: what does the golden set look like?**
Stratified real cases including the hard and negative slices, human-labelled against a binary rubric, per-slice ship bars, and regression in CI whenever prompts, schemas, policies or models change.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to the wedge that proves the core hypothesis against the simplest baseline; name the falsifying evidence, the decision date and the owner in advance.

## Mastery check

- Explain internal AI platform as a product from first principles, including where the baseline wins.
- Write promote/deprecate criteria and adoption metrics
- Re-derive the worked-example arithmetic on your own numbers and state your ship / kill thresholds.
- Name the top three failure modes, their detection signals and their containment.
- Defend the design against the strongest alternative in the comparison table, by segment.

## Sources

- Ash Salem (slug ashsisalem) https://www.linkedin.com/posts/ashsisalem_genai-enterprisearchitecture-platformengineering-activity-7413734673450754048-oO1M
- Creator posts above are starting points, not authority: re-verify fast-changing protocol, vendor and pricing claims against primary documentation, and treat reported numbers as author claims until replicated.
