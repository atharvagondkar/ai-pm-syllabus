---
title: AI moats after model commoditisation
group: Latest — Dec 2026 update
order: 318
---

# AI moats after model commoditisation

As foundation-model capability commoditises — frontier quality available to all via API, prices falling, open-weight models closing gaps — durable AI moats shift to assets models cannot copy: proprietary data and feedback loops, workflow embedding and switching costs, distribution, trust and regulatory position, and unit-cost advantage. An AI moat analysis asks, for each claimed advantage, whether a competitor with the same models and enough capital could replicate it within a year, and what compounds with scale.

Model commoditisation moved value from owning intelligence to owning distribution, workflow, proprietary feedback, trust and unit economics. Inference is now a cost of goods sold that moves with token prices, cache hit rates, reasoning budgets and utilisation, so pricing, packaging and build-buy-partner choices must be made with arithmetic, not adjectives. The PM who can do cost-per-successful-task maths live, state the sensitivity that would flip the decision, and tie it to willingness to pay will beat the PM with a longer feature list.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="AI moats after model commoditisation flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Commodity model</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Proprietary</tspan><tspan x="240" dy="15">assets</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Workflow +</tspan><tspan x="395" dy="15">trust</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Compounding</tspan><tspan x="550" dy="15">loop</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: After model commoditisation, moats live in data, distribution, workflow embedding, trust and learning speed. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

If your product is a prompt wrapped around a rented model, your competitor is one weekend and the same API key away. Features demo well and defend badly. What defends is accumulation: outcome-labelled data from real usage, deep integration into how a customer's team actually works, being the default in a channel, licences and audit history that take years, and a cost structure that lets you price profitably where others bleed. Moats are stocks that build over time, not flows you can buy this quarter.

Anchor on cost per successful outcome, not cost per token or per seat. Tokens are an input whose price falls; outcomes are what customers renew for. Every strategic choice here — model tier, caching, reasoning budget, build versus buy, pricing meter — should be traceable to its effect on successful outcomes per dollar and on the moat that remains when a competitor rents the same model next quarter.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Data moats

Proprietary, consented, refreshed outcome data that improves quality measurably. Static datasets decay; flywheels compound.

### Distribution moats

Embedded presence in workflows, platforms and channels where switching means retraining teams and migrating state.

### Workflow depth

Encoding domain process, exceptions and approvals competitors cannot copy from a demo. Depth is built with customers, not prompts.

### Trust and compliance moats

Certifications, auditability, permission models and incident history that enterprise buyers price into renewals.

### Eval and reliability moats

Superior measurement and reliability evidence win regulated and high-stakes segments where demos do not.

### Speed of learning

Cycle time from failure to fix to eval to release. In commoditised markets, learning velocity is the meta-moat.

## 3. How it works, formally

Evaluate five moat sources. (1) Proprietary data/feedback: consented, outcome-labelled, refreshed by usage; value depends on exclusivity, relevance and loop speed, not raw volume. (2) Workflow embedding: integrations, stored state, team habits, approvals and records inside your system; switching means migrating process, not just data. (3) Distribution: default placement, partnerships, marketplace/agent-registry presence, brand search demand. (4) Trust/regulatory: licences, certifications, audit trails, safety record, enterprise procurement approval — slow to earn, slow to lose. (5) Unit-cost edge: routing, caching, small-model specialisation and infrastructure that sustain margin at prices rivals cannot match.

Test each claim:

```
moat_strength ≈ exclusivity x compounding_rate x relevance_to_buying_decision
                / replication_cost_and_time
```

Network effects exist in some AI products (shared templates, community evals, multi-sided agent marketplaces) but are rarer than claimed; data flywheels similarly need proof of measured quality gain per loop. Model access itself is a moat only with exclusive rights or capability leads that persist — historically brief. Strategy follows: invest engineering in data capture, workflow depth and distribution; rent model capability through abstraction layers; price to capture value while funding the compounding assets.

Defensibility also has a time dimension. Ask how the moat behaves under three shocks: the model layer gets ten times cheaper, a platform giant bundles your feature free, and regulation raises compliance bars. Data and workflow moats strengthen under the first, distribution and trust under the second and third; feature and prompt moats die under all three. Capital allocation should follow that stress test. Equally, moats can be bought only slowly: acquiring data assets, licences or distribution takes time and integration care, which is precisely why they defend. PMs should report moat metrics alongside growth — feedback-labelled volume, workflow depth per account, default-channel share, audit pass rate, cost-per-success gap versus market — so strategy reviews see accumulation, not just revenue.

The quantitative core can be written compactly:

$$
\text{Moat strength} \approx \frac{\text{quality or cost advantage} \times \text{durability}}{\text{imitation cost for a funded rival}}
$$

Advantages rented from model vendors have near-zero durability. Test every claimed moat by asking what remains if a competitor licenses the same model tomorrow and hires well. Invest where the denominator is high: proprietary data rights, embedded workflow, trust evidence.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: two AI contract-review startups use identical frontier models. Startup A competes on interface polish; churn is high, pricing pressured. Startup B embeds into law firms' document systems, accumulates 400k outcome-labelled clause decisions under client consent (accepted, edited, rejected with reasons), passes enterprise security reviews, and routes routine clauses to a specialised small model at one-fifth the cost. B's accuracy on firm-specific playbooks measurably improves each quarter, switching would mean losing playbook history and re-auditing a vendor, and B can price 20% below A at better margin (hypothetical). Same models; entirely different defensibility. B's moat is data plus workflow plus trust plus cost — none purchasable off the shelf.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: two support-agent vendors use the same frontier model. Vendor A has 2 years of consented resolution outcomes, deep CRM workflow embedding and audited reliability evidence; Vendor B has a polished demo. In enterprise evaluations A wins 70% of deals at 1.4x price (teaching numbers) because switching costs and trust dominate model parity. The moat budget follows: data rights in contracts, workflow depth, eval transparency.

## 5. Code and artefacts

```markdown
# Moat audit (quarterly)
Asset | Advantage today | Durability | Imitation cost | Investment
Outcome data flywheel | +4pts quality | compounding | high (rights+time) | expand consent
Workflow embedding | renewal 94% | high | high | deepen approvals
Prompt library | +1pt | weeks | low | stop over-investing
Eval evidence | enterprise wins | medium | medium | publish reliability reports
```

The audit forces honesty about which assets compound. Prompt tricks and model access score low on durability; data rights, embedding and trust evidence score high. Reallocate roadmap accordingly.

## 6. Options, comparisons and trade-offs

| Claimed moat | Replication difficulty | Compounds? | Failure mode |
|---|---|---|---|
| Prompt/feature wrapper | Trivial | No | Copied in a release cycle |
| Proprietary outcome data | High if consented/exclusive | Yes, with usage | Consent gaps, stale data |
| Workflow embedding | High | Yes, with depth | Shallow integration, export ease |
| Distribution/default | Medium-high | Yes | Platform bundling |
| Trust/regulatory | High, time-based | Slowly | Single incident can crack it |
| Unit-cost edge | Medium | With scale/optimisation | Rivals optimise too |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Wrapper delusion:** interface and prompts mistaken for defensibility.
- **Data-volume vanity:** terabytes of unlabelled, unconsented, irrelevant data.
- **Flywheel without proof:** loop claimed, quality gain never measured.
- **Model-exclusivity dependence:** moat expiring with the next model release.
- **Distribution rented, not owned:** single channel partner can reprice or compete.
- **Trust as slogan:** no audit, certification or incident record behind the claim.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Direct investment to compounding assets, negotiate data rights in every enterprise contract, and measure moat strength through win/loss, renewal and price-premium evidence rather than internal belief.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Win rate and price premium vs model-parity rivals | Moat evidence | Win/loss coded by reason |
| Renewal and expansion rate | Embedding depth | By workflow-integration tier |
| Quality delta from proprietary data | Data moat reality | Ablation against public-data baseline |
| Failure-to-fix cycle time | Learning velocity | From incident to regression case to release |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: review cost per successful task, segment margins and routing or cache levers monthly with finance; re-run model bake-offs quarterly or on major releases; and revisit build-buy-partner records when their named triggers fire. Strategy in this market decays quarterly, so decisions need expiry dates and evidence refresh, not annual planning theatre.

Decision checklist for this topic:

- Verify win rate and price premium vs model-parity rivals — moat evidence; enforce: win/loss coded by reason.
- Verify renewal and expansion rate — embedding depth; enforce: by workflow-integration tier.
- Verify quality delta from proprietary data — data moat reality; enforce: ablation against public-data baseline.
- Verify failure-to-fix cycle time — learning velocity; enforce: from incident to regression case to release.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Competitor licenses the same model. Why do you still win?**

Model answer: Proprietary outcome data, embedded workflow, trust and compliance evidence, distribution and faster learning cycles — each with measured effect on quality, renewal or price.

Follow-up to expect: Which is weakest? Name it and the investment closing it; honesty beats moat theatre.

**Q2. Is our prompt library a moat?**

Model answer: No: prompts leak, models change and rivals replicate behaviour. Convert prompt insight into eval assets, data and workflow depth that persist.

Follow-up to expect: What about fine-tuning? Only with proprietary data and measured durable advantage.

### Rapid-fire follow-ups

**Q1. Models commoditise — where is your moat?** A: Proprietary outcome data, workflow embedding, distribution, trust/regulatory position, unit-cost edge; evidence and compounding rate for each.

**Q2. Is a data flywheel automatically a moat?** A: No — needs exclusivity, consent, outcome labels, measured quality gain and loop speed rivals cannot match.

**Q3. Platform giant bundles your feature free. Response?** A: Deepen workflow/data/trust where bundling is shallow, own a segment, integrate rather than fight on feature parity.

**Q4. How do you measure moat building?** A: Labelled feedback volume, workflow depth per account, default-channel share, audit/certification status, cost-per-success gap.

**Q5. Where invest next engineering rupee?** A: In compounding assets — capture, embedding, distribution — while renting model capability behind abstraction.

## 10. Practice problems with solutions

**Problem 1.** Advantage lasts until next model release. Moat class?

Solution: Temporary feature lead; harvest revenue, invest proceeds in durable assets.

**Problem 2.** Data rights absent in enterprise contracts. Consequence?

Solution: Flywheel stalls in the segment that matters; renegotiate with isolation and value exchange.

**Problem 3.** Reliability evidence wins regulated deals. Investment?

Solution: Eval infrastructure, audit trails, published reliability reporting.

## 11. Cheat sheet

- Rented models defend nothing; accumulation defends.
- Five moats: data/feedback, workflow, distribution, trust/regulatory, unit cost.
- Stress-test: 10× cheaper models, free bundling, higher regulation.
- Prove flywheel gain on held-out quality, or it is a slogan.
- Report moat metrics beside growth metrics.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Data moats, Distribution moats, Workflow depth, Trust and compliance moats, Eval and reliability moats, Speed of learning); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Anthropic, Building Effective Agents: [https://www.anthropic.com/engineering/building-effective-agents](https://www.anthropic.com/engineering/building-effective-agents)
- NIST, AI Risk Management Framework: [https://www.nist.gov/itl/ai-risk-management-framework](https://www.nist.gov/itl/ai-risk-management-framework)
- Sculley et al., Hidden Technical Debt in Machine Learning Systems: [https://papers.nips.cc/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html](https://papers.nips.cc/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html)
