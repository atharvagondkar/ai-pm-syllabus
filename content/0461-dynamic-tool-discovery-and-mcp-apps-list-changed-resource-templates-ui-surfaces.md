---
title: 'Dynamic tool discovery and MCP Apps: list_changed, resource templates, UI surfaces'
group: Latest — Dec 2026 update
order: 461
---
# Dynamic tool discovery and MCP Apps: list_changed, resource templates, UI surfaces

> L5. Agent protocols & interoperability deep dive (2026)

## Definition

Dynamic tool discovery and MCP Apps is the discipline of handling list_changed, resource templates, UI surfaces, list_changed notifications as one designed system rather than as emergent behaviour of a model, a protocol or a vendor default. Tool catalogues that change at runtime (list_changed notifications, resource templates/subscriptions, interactive MCP App UI resources) change consent, versioning and support burden vs static tools. The definition matters because each noun in the title is a place where production systems quietly fail: unnamed, it is unowned; unowned, it is unmeasured; unmeasured, it is discovered by users.

## Intuition

The moving parts are list_changed, resource templates, UI surfaces, list_changed notifications; the design question is how they compose under failure, cost pressure and adversarial input, not whether each works in isolation.  The intuition to carry into interviews and design reviews is that the mechanism is the easy part. What separates a demo from a product is everything around it: who is allowed, what is verified, what it costs when it fails, and how you know. As a PM your artefact is a decision with a metric, a guardrail and a kill threshold — not a diagram. State who owns the outcome, what evidence would reverse the call, and what you will refuse to claim to stakeholders.

## How it works / Formal framework

Decompose the design into components that can each be specified, tested and rolled back independently, then compose them behind explicit gates. Concretely, design and test each component on its own terms:

- **List_changed.** Specify its inputs, outputs, owner and failure signal; if it cannot fail independently in a test, it is not yet designed.
- **Resource templates.** Define the negative cases first — denied, expired, duplicated, stale — because the happy path is the least informative test you will run.
- **UI surfaces.** Version it with the rest of the deployable unit so a production outcome maps to exactly one configuration, and rehearse its rollback.
- **List_changed notifications.** Instrument it before launch: volume, latency, cost and error taxonomy, sliced by segment, with an alert a named human owns.
- **Subscriptions.** Bound it explicitly — scope, budget, time and blast radius — and make the bound fail closed rather than degrade silently.

The quantitative spine of the decision is:

$$\text{context budget}=\text{system}+\text{tools}+\text{retrieved}+\text{memory}+\text{history}\le\text{model window}-\text{output reserve}$$

Every segment competes for one finite window and every pause point re-runs code: assembly is a budgeting function with an overflow policy, and resume semantics are part of the design, not an implementation detail. Measure: discovery-to-first-success, breakage after catalogue change, re-consent completion. Report these by segment and by hard slice, never only as a global average, and pair every headline metric with a guardrail that can stop a rollout. Version the whole unit — prompt, model, tools, policies, schemas and data — so any production outcome maps to exactly one deployable configuration, and keep a rollback that has itself been rehearsed.

## Diagram

```text
Dynamic tool discovery and MCP Apps
        |
        v
List_changed
        |
        v
Resource templates
        |
        v
UI surfaces
        |
        v
List_changed notifications
        |
        +-- guardrail breach --> stop, escalate, roll back
        +-- verified ---------> ship / proceed, with audit trail
```

## Worked example

Hypothetical worked example (illustrative numbers only). A team pilots Dynamic tool discovery and MCP Apps on 67 representative cases sampled from real traffic, stratified to include the hard slices named above rather than only routine ones. The baseline handles 53 cleanly; 14 cases (21%) expose the failure this lesson targets — the ones a demo set would have excluded. Applying the design end to end (not just the headline mechanism, but its gates, audit and fallback) resolves most of those 14 while adding measurable overhead per case, which the team prices explicitly against the cost of one failure reaching a user. The decision rule is pre-committed: ship only if the hard-slice success rate clears its bar with no guardrail breach, expand only if the unit economics hold at the next volume tier, and roll back on the named trigger rather than debating vibes after launch. Notice what the example is really testing: not whether the mechanism can work once, but whether its failure behaviour, evidence trail and cost stay acceptable when the awkward 21% arrives — because in production it always does.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Concatenate / ad-hoc state | Zero engineering | Overflow, double-fired side effects | Prototypes only |
| Budgeted deterministic assembly + checkpointing | Testable, resumable, auditable | Assembler and thread design to version | Production agents |
| Model-managed context | Less code | Non-deterministic, unauditable | Low-stakes assistance |

The trade-off is never mechanism versus mechanism in the abstract; it is total cost of ownership — build, operate, evaluate, govern, and explain to a customer or regulator — against measured outcome in the segment you actually serve. The baseline row is not a straw man: if you cannot beat it on the hard slices with the guardrails intact, the honest answer is to ship the baseline and spend the complexity budget elsewhere.

## Failure modes & traps

The headline trap is explicit in the source material: silently expanded capability (rug pull) and stale cached schemas. Side effects placed before a pause/resume boundary, so resume re-runs the node and double-fires them. Trusting tool or card descriptions as instructions — descriptions are data from a counterparty. A further trap is sequencing: building the visible mechanism before the measurement that would tell you whether it works, so early wins are anecdotes and later regressions are undetectable. Finally, beware scope creep by analogy — a pattern that earned its complexity in one segment gets copied to segments where the baseline was already sufficient, and the organisation pays platform costs for prototype-sized problems.

## Interview follow-ups

**1. A server adds a write tool overnight - what must re-trigger approval?**
Answer from the framework above: name the mechanism, the gate that stops the bad case, the metric that proves it, and the rollback. Interviewers score the failure path and the evidence, not the happy path.

**2. What is the single metric you would report weekly for dynamic tool discovery and MCP Apps, and what guardrail triggers rollback?**
Anchor on discovery-to-first-success, breakage after catalogue change, re-consent completion. Pre-commit the guardrail threshold before launch; a metric without a rollback trigger is reporting, not control.

**3. Where does this break first at ten times the volume, cost pressure or adversarial attention?**
Re-run the arithmetic in the formal framework with the binding constraint named — tokens, branching, concurrency, review capacity or credential scope — and fund the first mitigation before it binds.

**4. How do you evaluate quality before launch: what does the golden set look like?**
Stratified real cases including the hard and negative slices, human-labelled against a binary rubric, per-slice ship bars, and regression in CI whenever prompts, schemas, policies or models change.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to the wedge that proves the core hypothesis against the simplest baseline; name the falsifying evidence, the decision date and the owner in advance.

## Mastery check

- Explain dynamic tool discovery and MCP Apps from first principles, including where the baseline wins.
- Map one product flow to static vs dynamic discovery and price the governance
- Re-derive the worked-example arithmetic on your own numbers and state your ship / kill thresholds.
- Name the top three failure modes, their detection signals and their containment.
- Defend the design against the strongest alternative in the comparison table, by segment.

## Sources

- Teja Konakalla https://lnkd.in/p/dBsusaXk (seed
- dynamic-discovery gap from existing-state audit)
- Creator posts above are starting points, not authority: re-verify fast-changing protocol, vendor and pricing claims against primary documentation, and treat reported numbers as author claims until replicated.
