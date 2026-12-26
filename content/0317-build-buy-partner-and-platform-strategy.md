---
title: Build/buy/partner and platform strategy
group: Latest — Dec 2026 update
order: 317
---

# Build/buy/partner and platform strategy

Build/buy/partner strategy decides which AI capabilities a company creates itself, purchases as products or APIs, or accesses through partnerships and ecosystems — including gateways, MCP tool ecosystems, model providers and data partners. Platform strategy is the adjacent choice: whether to expose your own capabilities as a platform others build on, and on what terms. Both decisions trade speed, differentiation, lock-in and exit costs, vendor risk, and control over data, quality and roadmap.

Model commoditisation moved value from owning intelligence to owning distribution, workflow, proprietary feedback, trust and unit economics. Inference is now a cost of goods sold that moves with token prices, cache hit rates, reasoning budgets and utilisation, so pricing, packaging and build-buy-partner choices must be made with arithmetic, not adjectives. The PM who can do cost-per-successful-task maths live, state the sensitivity that would flip the decision, and tie it to willingness to pay will beat the PM with a longer feature list.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Build/buy/partner and platform strategy flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Map</tspan><tspan x="85" dy="15">capabilities</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Build / buy /</tspan><tspan x="240" dy="15">partner</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Integrate +</tspan><tspan x="395" dy="15">govern</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Revisit</tspan><tspan x="550" dy="15">triggers</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Build-buy-partner decisions allocate scarce engineering to differentiating layers while renting commodity intelligence. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

In AI, the layers commoditise at different speeds. Foundation models improve monthly and are rentable by anyone; your proprietary data, workflow embedding, distribution and trust are not. Building what vendors will give away next quarter wastes scarce talent; buying the layer that differentiates you rents your moat from a landlord who can raise rent or compete. The PM skill is placing each capability on the right side of that line and keeping the exit door unlocked.

Anchor on cost per successful outcome, not cost per token or per seat. Tokens are an input whose price falls; outcomes are what customers renew for. Every strategic choice here — model tier, caching, reasoning budget, build versus buy, pricing meter — should be traceable to its effect on successful outcomes per dollar and on the moat that remains when a competitor rents the same model next quarter.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Capability mapping

Models, retrieval, evals, harness, data, distribution and trust layers assessed for differentiation and maturity separately.

### Build where you differentiate

Proprietary data, workflow depth, eval assets and customer trust usually justify building; foundation models and commodity infrastructure usually do not.

### Buy where speed and scale dominate

Model APIs, vector search, observability and annotation tooling mature faster than internal teams can match — with exit terms priced.

### Partner for distribution and data

Channels, data providers and platform ecosystems where partnership buys reach or rights that building cannot.

### Platform strategy

APIs, MCP servers, skills and marketplaces turn your product into infrastructure others build on — with governance and revenue-share design.

### Revisit triggers

Price shifts, capability jumps, vendor risk and regulation reopen decisions. Record triggers at decision time.

## 3. How it works, formally

Assess each capability on: differentiation (does it win customers?), data sensitivity, rate of external improvement, total cost at scale, switching cost, and organisational capability. A working rule:

```
build if differentiation x data_advantage is high AND external pace is manageable
buy if commodity, fast-moving externally, or compliance-heavy
partner if ecosystem access/distribution matters more than ownership
```

Architecture for optionality: an internal AI gateway abstracting model providers (routing, policy, metering, audit), standard interfaces such as MCP for tools, portable prompts/evals, and data stored in your formats. Lock-in hides in fine-tunes on vendor formats, proprietary agent frameworks, embeddings that cannot be exported, and pricing tiers that punish exit. Vendor-risk review covers viability, security posture, data terms (training use, retention, residency), deprecation policy, rate limits, and roadmap conflicts — including the vendor building your product. Contracts should secure version pinning, notice periods, data export/deletion, price protections, and termination assistance.

Platform strategy: exposing APIs/MCP servers can turn your product into infrastructure others depend on — distribution and switching costs in your favour — but commits you to versioning discipline, developer support, abuse prevention and pricing that shares value with builders. Decide what to open (commodity capabilities, integrations) versus keep proprietary (core workflow, data). Ecosystem participation — being present in marketplaces, agent registries and partner directories — is increasingly where AI distribution happens, as agents rather than humans do the discovering.

Governance keeps the strategy alive after the decision memo. Maintain a capability register: owner, vendor, data shared, contract renewal, exit plan status, and measured quality/cost versus alternatives. Review it quarterly because AI vendor quality, pricing and viability move faster than annual procurement cycles. Pilot discipline helps: time-boxed evaluations on real tasks with pre-agreed success criteria and exit criteria, rather than open-ended proofs of concept that drift into production by inertia. For partnerships, define data-sharing boundaries, co-marketing, support responsibilities and what happens to shared customers if the partnership ends — before launch, while goodwill is high.

The quantitative core can be written compactly:

$$
\text{Build if } \text{differentiation value} + \text{control value} > \text{build cost} + \text{opportunity cost} + \text{maintenance}
$$

Opportunity cost is the term teams omit: engineers building commodity layers are not building the moat. Control value — data rights, roadmap independence, compliance — is real but must be quantified, not asserted.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a fintech considers its AI stack. Models: buy via gateway with two providers routed by task, avoiding single-vendor dependence. Fraud-signal features from proprietary transaction data: build, because data advantage is the moat. Document OCR: buy, commodity and fast-improving. Customer-facing agent tools: expose an MCP server so enterprise clients' agents can check payment status — platform distribution — while keeping risk decisioning proprietary. Contract terms secured: no training on customer data, 12-month deprecation notice, export of prompts/evals/logs, price cap on renewal. When one model provider raises prices 35% (hypothetical), routing shifts volume within a week; the exit plan is exercised as a negotiation, not a crisis.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: building internal eval infrastructure costs 2 engineer-years plus maintenance; buying costs 180,000 dollars yearly with exportable data. Building a proprietary golden-set and grader programme costs 0.5 engineer-years and differentiates every model decision. Correct portfolio: buy the platform, build the eval assets. Layer-by-layer analysis beats ideology in both directions.

## 5. Code and artefacts

```markdown
# Decision record: retrieval layer
Options: build | buy (managed search) | partner (cloud native)
Differentiation: low (commodity) | Control need: ACL fidelity high
Decision: buy, with ACL conformance tests and export rights
Revisit triggers: price +30%, ACL incident, corpus > 50M docs
Owner: platform PM | Review: quarterly
```

Decision records with revisit triggers prevent both lock-in drift and annual re-litigation. Include exit cost and data portability in every buy decision while leverage exists.

## 6. Options, comparisons and trade-offs

| Choice | Speed | Differentiation | Lock-in risk | Best for |
|---|---|---|---|---|
| Build | Slow | High if data/workflow unique | Low vendor, high maintenance | Core moat capabilities |
| Buy API/product | Fast | Low-medium | Medium-high without abstraction | Commodity, fast-moving layers |
| Partner/ecosystem | Medium | Distribution-led | Shared roadmap risk | Reach, integrations, data access |
| Open-source self-host | Medium | Medium, customisable | Low vendor, ops burden | Data control, unit cost at scale |
| Platform (expose yours) | Slow to mature | Ecosystem moat | Commitment to builders | Infrastructure plays |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Building commodities:** a year replicating what vendors ship quarterly.
- **Renting the moat:** core differentiation dependent on one vendor's roadmap/pricing.
- **Lock-in by format:** fine-tunes, embeddings, frameworks that cannot leave.
- **Data-terms surprise:** vendor training on your/customer data by default.
- **Platform without discipline:** public APIs/MCP with no versioning, support or abuse controls.
- **No exit plan:** renewal shock with no tested alternative.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Maintain the capability map, force layer-by-layer economics, and protect differentiating assets — data, evals, workflow, trust — with build investment. Negotiate portability and price protection into every platform dependency.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Engineering allocation to differentiating layers | Strategy execution | Review quarterly against map |
| Vendor concentration and exit cost | Dependency risk | No single point of roadmap failure |
| Time to capability | Buy/partner value | Versus build estimate with opportunity cost |
| Platform adoption by partners | Ecosystem health | Active integrations, not signups |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: review cost per successful task, segment margins and routing or cache levers monthly with finance; re-run model bake-offs quarterly or on major releases; and revisit build-buy-partner records when their named triggers fire. Strategy in this market decays quarterly, so decisions need expiry dates and evidence refresh, not annual planning theatre.

Decision checklist for this topic:

- Verify engineering allocation to differentiating layers — strategy execution; enforce: review quarterly against map.
- Verify vendor concentration and exit cost — dependency risk; enforce: no single point of roadmap failure.
- Verify time to capability — buy/partner value; enforce: versus build estimate with opportunity cost.
- Verify platform adoption by partners — ecosystem health; enforce: active integrations, not signups.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Build our own model platform or buy?**

Model answer: Buy commodity serving and tooling; build eval assets, data pipelines and workflow layers that differentiate. Revisit when volume, data constraints or vendor pricing change the maths.

Follow-up to expect: What proves build? Sustained cost advantage at realistic utilisation plus control needs vendors cannot meet.

**Q2. Partner wants exclusivity. Evaluation?**

Model answer: Price the option value surrendered: distribution gained versus channels foreclosed, term, exit and performance clauses. Exclusivity without performance guarantees is a donation.

Follow-up to expect: Protections? Minimum commitments, sunset, carve-outs for existing customers.

### Rapid-fire follow-ups

**Q1. Build or buy an AI support agent?** A: Buy commodity model/agent plumbing, build on proprietary data, workflows and evals; gateway abstraction for provider optionality.

**Q2. How do you manage vendor lock-in?** A: Standard interfaces (MCP, portable prompts/evals), data in our formats, dual-provider routing, contractual export/deprecation terms, tested exit.

**Q3. When become a platform?** A: When others building on us creates distribution and switching costs exceeding support/versioning burden; open commodity layers, keep core proprietary.

**Q4. Vendor-risk checklist?** A: Viability, security, data terms, residency, deprecation, capacity, roadmap conflict, exit assistance.

**Q5. Partner versus build for distribution?** A: Partner where ecosystem access beats ownership; define data boundaries and end-of-partnership terms upfront.

## 10. Practice problems with solutions

**Problem 1.** Commodity layer, 3 engineer-years to build, buy at 150k/year. Decide?

Solution: Buy, unless control requirements vendors cannot meet are documented and priced.

**Problem 2.** Differentiating eval assets, vendor offers generic suite. Decide?

Solution: Build assets on bought platform; own golden sets and graders.

**Problem 3.** Vendor raises prices 40%. Preparedness?

Solution: Exit plan, abstraction layer, alternative bake-off results and contract protections decide leverage.

## 11. Cheat sheet

- Build differentiation + data advantage; buy commodities; partner for distribution.
- Gateway + standard interfaces (MCP) keep providers interchangeable.
- Lock-in hides in formats: fine-tunes, embeddings, frameworks.
- Contract for no-training, export, deprecation notice, price protection.
- Capability register reviewed quarterly; exit plans tested, not filed.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Capability mapping, Build where you differentiate, Buy where speed and scale dominate, Partner for distribution and data, Platform strategy, Revisit triggers); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Anthropic, Building Effective Agents: [https://www.anthropic.com/engineering/building-effective-agents](https://www.anthropic.com/engineering/building-effective-agents)
- Model Context Protocol specification: [https://modelcontextprotocol.io/specification/2026-07-28/](https://modelcontextprotocol.io/specification/2026-07-28/)
- NIST, AI Risk Management Framework: [https://www.nist.gov/itl/ai-risk-management-framework](https://www.nist.gov/itl/ai-risk-management-framework)
