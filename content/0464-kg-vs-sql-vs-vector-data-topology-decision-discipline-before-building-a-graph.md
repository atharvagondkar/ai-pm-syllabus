---
title: 'KG vs SQL vs vector: data-topology decision discipline before building a graph'
group: TRACK B — AI Product Management (core to frontier)
order: 464
---
# KG vs SQL vs vector: data-topology decision discipline before building a graph

> B5. Search, RAG and knowledge systems [P0/L2, P1/L3]

## Definition

KG vs SQL vs vector is the discipline of handling data-topology decision discipline before building a graph as one designed system rather than as emergent behaviour of a model, a protocol or a vendor default. Choose by question shape and data topology - relational/aggregation to SQL/semantic layer, similarity to vector, multi-hop entity relationships/global synthesis to KG/GraphRAG; audit ~30 real questions by hops/aggregation/semantic need first. The definition matters because each noun in the title is a place where production systems quietly fail: unnamed, it is unowned; unowned, it is unmeasured; unmeasured, it is discovered by users.

## Intuition

The moving parts are data-topology decision discipline before building a graph; the design question is how they compose under failure, cost pressure and adversarial input, not whether each works in isolation.  The intuition to carry into interviews and design reviews is that the mechanism is the easy part. What separates a demo from a product is everything around it: who is allowed, what is verified, what it costs when it fails, and how you know. As a PM your artefact is a decision with a metric, a guardrail and a kill threshold — not a diagram. State who owns the outcome, what evidence would reverse the call, and what you will refuse to claim to stakeholders.

## How it works / Formal framework

Decompose the design into components that can each be specified, tested and rolled back independently, then compose them behind explicit gates. Concretely, design and test each component on its own terms:

- **Data-topology decision discipline before building a graph.** Specify its inputs, outputs, owner and failure signal; if it cannot fail independently in a test, it is not yet designed.

The quantitative spine of the decision is:

$$\text{traversal cost}\approx\sum_{h=1}^{H}\prod_{i=1}^{h}\text{branching}_i\qquad\text{vs}\qquad\text{join cost}\approx H\times\text{scan/index probes}$$

Graph traversal wins when relationship hops dominate and branching is bounded; it loses when the question is aggregation over many rows, where columnar SQL is built for exactly that scan. Measure: answer accuracy by question class, cost per correct answer, ontology maintenance hours. Report these by segment and by hard slice, never only as a global average, and pair every headline metric with a guardrail that can stop a rollout. Version the whole unit — prompt, model, tools, policies, schemas and data — so any production outcome maps to exactly one deployable configuration, and keep a rollback that has itself been rehearsed.

## Diagram

```text
KG vs SQL vs vector
        |
        v
Gate / policy check
        |
        v
Execute
        |
        v
Verify + audit
        |
        +-- guardrail breach --> stop, escalate, roll back
        +-- verified ---------> ship / proceed, with audit trail
```

## Worked example

Hypothetical worked example (illustrative numbers only). A team pilots KG vs SQL vs vector on 88 representative cases sampled from real traffic, stratified to include the hard slices named above rather than only routine ones. The baseline handles 65 cleanly; 23 cases (26%) expose the failure this lesson targets — the ones a demo set would have excluded. Applying the design end to end (not just the headline mechanism, but its gates, audit and fallback) resolves most of those 23 while adding measurable overhead per case, which the team prices explicitly against the cost of one failure reaching a user. The decision rule is pre-committed: ship only if the hard-slice success rate clears its bar with no guardrail breach, expand only if the unit economics hold at the next volume tier, and roll back on the named trigger rather than debating vibes after launch. Notice what the example is really testing: not whether the mechanism can work once, but whether its failure behaviour, evidence trail and cost stay acceptable when the awkward 26% arrives — because in production it always does.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| SQL / semantic layer | Aggregations, governed metrics | Multi-hop paths become join chains | Counts, sums, filters |
| Vector retrieval | Similarity, fuzzy language | No explicit relationships or provenance | Single-fact and semantic lookup |
| Graph / GraphRAG | Multi-hop, global synthesis | Extraction, ontology and maintenance cost | Relationship and why questions |

The trade-off is never mechanism versus mechanism in the abstract; it is total cost of ownership — build, operate, evaluate, govern, and explain to a customer or regulator — against measured outcome in the segment you actually serve. The baseline row is not a straw man: if you cannot beat it on the hard slices with the guardrails intact, the honest answer is to ship the baseline and spend the complexity budget elsewhere.

## Failure modes & traps

The headline trap is explicit in the source material: graph swamp - ungoverned extraction worse than documents. Selling correlational extracted edges as causal mechanism — a cited path is not proof of why. Building the graph before auditing real questions by shape, then discovering most were aggregations. A further trap is sequencing: building the visible mechanism before the measurement that would tell you whether it works, so early wins are anecdotes and later regressions are undetectable. Finally, beware scope creep by analogy — a pattern that earned its complexity in one segment gets copied to segments where the baseline was already sufficient, and the organisation pays platform costs for prototype-sized problems.

## Interview follow-ups

**1. Team wants a KG for faster queries - what evidence makes you say SQL/vector is enough?**
Answer from the framework above: name the mechanism, the gate that stops the bad case, the metric that proves it, and the rollback. Interviewers score the failure path and the evidence, not the happy path.

**2. What is the single metric you would report weekly for kG vs SQL vs vector, and what guardrail triggers rollback?**
Anchor on answer accuracy by question class, cost per correct answer, ontology maintenance hours. Pre-commit the guardrail threshold before launch; a metric without a rollback trigger is reporting, not control.

**3. Where does this break first at ten times the volume, cost pressure or adversarial attention?**
Re-run the arithmetic in the formal framework with the binding constraint named — tokens, branching, concurrency, review capacity or credential scope — and fund the first mitigation before it binds.

**4. How do you evaluate quality before launch: what does the golden set look like?**
Stratified real cases including the hard and negative slices, human-labelled against a binary rubric, per-slice ship bars, and regression in CI whenever prompts, schemas, policies or models change.

**5. What would you deliberately not build in v1, and what evidence changes your mind?**
Cut to the wedge that proves the core hypothesis against the simplest baseline; name the falsifying evidence, the decision date and the owner in advance.

## Mastery check

- Explain kG vs SQL vs vector from first principles, including where the baseline wins.
- Classify 30 questions and defend the routing
- Re-derive the worked-example arithmetic on your own numbers and state your ship / kill thresholds.
- Name the top three failure modes, their detection signals and their containment.
- Defend the design against the strongest alternative in the comparison table, by segment.

## Sources

- Nhung Nguyen https://lnkd.in/p/dh5MwNeF
- Creator posts above are starting points, not authority: re-verify fast-changing protocol, vendor and pricing claims against primary documentation, and treat reported numbers as author claims until replicated.
