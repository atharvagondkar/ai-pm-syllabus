---
title: Platform vs point solutions
group: TRACK B — AI Product Management (core to frontier)
order: 206
---

# platform vs point solutions

> B9. AI strategy, economics and transformation [P0/L2]

## Definition
Platform versus point solutions is the choice between building a broad AI platform — shared models, data, evals, guardrails and tooling serving many use cases — and focused point solutions that solve one workflow deeply. Platforms promise leverage and consistency; point solutions promise speed, depth and clear ROI. Most organisations need a sequence, not a side.

## Intuition
Platforms built before use cases exist become elegant infrastructure nobody uses. Point solutions built without shared foundations become a patchwork of inconsistent quality, duplicated cost and ungovernable risk. The tension is timing: prove value in points, extract platform from what repeats, and resist both premature abstraction and permanent fragmentation.


## How it works / Formal theory
Assess with three questions. **Repetition**: how many use cases share the same capabilities — retrieval, extraction, guardrails, evals, human review? Shared needs justify platform investment. **Depth**: does winning require workflow-specific data, integrations and UX that a generic platform dilutes? **Governance**: do risk, regulation or brand require consistent controls across uses? A common maturity path: stage 1, point solutions with lightweight shared standards (gateway, eval format, logging); stage 2, platform team productises the repeated 70% with internal SLAs and developer experience; stage 3, platform enables new points in weeks. Vendor-side, the same choice appears as product strategy: horizontal platform (larger market, harder differentiation, longer sales) versus vertical point (clear ROI, faster wins, expansion path into adjacent workflows). Economics differ: platforms carry fixed cost amortised over use cases; points carry duplicated cost but direct revenue attribution. Measure platform success by use-case velocity and quality, never by platform features shipped.

```
build platform capability when: (# use cases × duplicated cost) > platform cost + coordination cost
and at least two real use cases already need it
```

## Worked example (hypothetical)
Hypothetical: an insurer builds three point solutions — claims triage, document extraction, agent copilot — each with its own retrieval, guardrails and evals. Duplicated spend is USD 600k yearly and quality is inconsistent; a regulator finding on one cannot be checked across others. They extract a platform: shared gateway, document pipeline, eval harness, review queue. Fourth use case (underwriting assistant) ships in 5 weeks instead of 5 months (hypothetical), reusing 70% of components. Points kept their workflow UX and domain data; the platform owned the repeated substrate.

## Comparisons & trade-offs
| Dimension | Platform | Point solution |
|---|---|---|
| Time to first value | Slow | Fast |
| Marginal use-case cost | Low after investment | Duplicated each time |
| Depth of workflow fit | Generic risk | Deep |
| Governance consistency | High | Fragmented |
| ROI attribution | Diffuse | Direct |
| Failure mode | Unused infrastructure | Ungovernable patchwork |

## Failure modes & traps
- **Platform-first vanity**: 18 months building for hypothetical use cases while competitors ship points that learn from users.
- **Lowest-common-denominator platform**: abstraction so generic every team builds workarounds.
- **Point-solution sprawl**: dozens of pilots, none production-grade, each a security and quality review.
- **Internal platform without customers**: no SLAs, no DX investment, adoption mandated rather than earned.
- **Vendor platform lock-in**: buying a platform whose roadmap and pricing then govern your product.

## Deep dive: the mechanisms that decide quality

Most summaries of platform vs point solutions stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Point solutions

Focused products solving one workflow deeply; faster to value, easier to sell, but each must re-earn distribution and integration.

The practical test for point solutions is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Platform plays

Shared capabilities — data, evals, agents, integrations — that multiple solutions build on. Platforms compound but demand patience and internal or external developer adoption.

The practical test for platform plays is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Sequencing

Point solutions often fund and inform platforms: win a workflow, extract shared capabilities, then generalise. Platform-first without a wedge usually starves.

Judge sequencing by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Platform metrics

Adoption by builders, time-to-build, and capability reuse distinguish real platforms from renamed feature collections.

The practical test for platform metrics is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

## Formalism and measurement

Leverage grows with the number of solutions genuinely reusing shared capabilities; a platform serving one solution is a point solution with overhead.

$$
\text{Platform leverage} = \frac{\text{solutions built} \times \text{shared capability reuse}}{\text{platform investment}}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: a company builds an AI platform for a year before shipping customer value; two internal teams eventually use it, reuse is partial, and competitors ship focused products meanwhile. Contrast a rival shipping a point solution for claims triage in a quarter, then extracting document ingestion, evals, and routing into shared capabilities adopted by four subsequent products. The second path's platform leverage is higher because adoption was earned through a wedge. Sequencing — wedge first, platform from proven reuse — is the usual winning order, and platform roadmaps should name the wedge products that justify each capability.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Platform vs point solutions flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Point solution</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Platform</tspan><tspan x="237" dy="15">capabilities</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Ecosystem</tspan><tspan x="402" dy="15">effects</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Sequencing</tspan><tspan x="567" dy="15">decision</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a platform sequencing plan: wedge solutions, capabilities to extract, adoption targets, and kill criteria. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Builder adoption | Teams or developers actively building on the platform | Early warning before users or auditors find the problem. |
| Capability reuse rate | Shared components used by multiple solutions | Early warning before users or auditors find the problem. |
| Time to build new solution | Elapsed time with versus without platform | Early warning before users or auditors find the problem. |

The failure to design against first is this: platform-first investment starves without a wedge, while competitors win workflows one by one. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects dominate AI strategy because the underlying capability curve keeps moving. A feature that is a differentiator today becomes table stakes when the next model generation ships it natively, so the durable question is always what accumulates: proprietary data with consent to use it, workflow position, distribution, trust, or regulatory permission. Cost curves cut both ways — falling inference prices expand the addressable use cases while compressing the margin of anyone selling raw model access. Organisationally, AI features shift where scarce judgement sits, which changes hiring, support load, and who can credibly sign off on quality. The strategic error to avoid is evaluating each AI initiative as a standalone feature with standalone ROI; the portfolio effect — shared eval infrastructure, shared data pipelines, shared trust with customers — is usually where the compounding advantage actually lives.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Leadership wants a platform before any product. Your argument?**

Answer: Propose wedge-first sequencing: ship a point solution that proves value and reveals which capabilities genuinely generalise, then platformise from evidence.

**Practice 2. How do you know a platform is real?**

Answer: Builders adopt it voluntarily, reuse is measurable, and time-to-build falls. Mandated adoption with no reuse is a tax, not a platform.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether builder adoption is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit point solutions — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: Platform or point solution first?** A: Point first to prove value and learn requirements, with shared standards from day one; platformise what demonstrably repeats across two or more production uses.
**Q: How do you fund a platform with diffuse ROI?** A: Chargeback or showback, velocity metrics for consuming teams, and duplicated-cost elimination; review against the counterfactual.
**Q: When should a vendor go platform?** A: When customers demand adjacent workflows, data compounds across them, and distribution supports longer sales; otherwise depth wins.
**Q: What belongs in the platform layer?** A: Gateway, identity/policy, retrieval and document pipelines, eval harness, guardrails, review queues, observability — not workflow UX or domain logic.

## Cheat sheet
- Prove value in points; extract platform from repetition.
- Platformise after two real use cases share a need.
- Platform owns substrate; points own workflow and domain data.
- Measure platform by consumer velocity and quality.
- Standards early (gateway, evals, logging) prevent sprawl.

## Metrics and rollout
Track duplicated-cost elimination, time-to-launch for new use cases, platform adoption share, consumer-team satisfaction, and quality consistency across points. Govern with a platform roadmap driven by consuming teams' needs, funded as product rather than overhead. Roll out platform capabilities incrementally behind the point solutions already in production, migrating one capability at a time with eval parity checks. Sunset point-level duplicates explicitly; a platform that coexists forever with the duplicates it replaced has added cost, not leverage.

## Sequencing and funding
Fund points from business outcomes and platform from the duplicated cost and velocity it demonstrably removes; mixing the budgets hides both. Set explicit platform adoption targets with dates, and sunset duplicated point-level components as platform equivalents reach parity. Staff the platform with product management and developer-experience skills, not only infrastructure engineers. For vendors, the platform-versus-point choice also shapes sales motion: points sell to workflow owners on ROI, platforms sell to technology leadership on consolidation — different buyers, cycles and proof points. Choosing consciously beats drifting into a platform story that point-solution evidence cannot support.

A useful test for platform readiness is the second-use-case test: when a second team independently builds the same capability, the platform case is proven; before that, it is speculation. Keep a visible backlog of candidate platform capabilities ranked by duplicated cost and risk, and promote from it as evidence arrives.

## Sources

- Iansiti & Lakhani, *Competing in the Age of AI* (Harvard Business Review Press, 2020).
- NIST, AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- Anthropic, “Building Effective Agents”: https://www.anthropic.com/engineering/building-effective-agents
