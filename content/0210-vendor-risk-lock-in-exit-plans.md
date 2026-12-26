---
title: Vendor risk, lock-in, exit plans
group: TRACK B — AI Product Management (core to frontier)
order: 210
---

# vendor risk, lock-in, exit plans

> B9. AI strategy, economics and transformation [P0/L2]

## Definition
Vendor risk, lock-in and exit plans cover the exposure created by depending on external model and platform providers: price changes, model deprecation, quality drift, outages, data-use terms, provider viability and strategic conflict. An exit plan is the tested ability to move workloads to another provider or in-house within acceptable time, cost and quality loss.

## Intuition
Every vendor integration is a loan against future flexibility. The interest shows up as proprietary APIs, prompt formats tuned to one model, fine-tunes that cannot be exported, and data sitting in vendor systems. Lock-in is not always wrong — depth of integration buys capability — but it must be chosen knowingly, priced, and hedged where the dependency is critical.


## How it works / Formal theory
Map dependencies by criticality: which customer journeys fail if this vendor is down, reprices, or deprecates? Then assess lock-in surfaces: **API and prompt formats**, **fine-tuned models and embeddings** (embedding models are a classic trap — switching means re-embedding everything), **data residency and export**, **workflow integration depth**, and **commercial terms**. Mitigations: abstraction layer or gateway with multi-provider routing; portable eval sets so alternatives can be qualified quickly; version pinning with deprecation notice periods; contractual price caps, data-use prohibitions, audit and exit-assistance clauses; periodic exit drills where a workload actually runs on the fallback. Concentration risk matters at portfolio level: five features on one provider is one outage or price shock from a company-wide incident. Financial-services regulators increasingly expect exit strategies for critical ICT providers (e.g. under DORA in the EU and outsourcing guidelines in Singapore), so exit plans are compliance artefacts as well as engineering ones.

```
switching cost = re-integration + re-embedding/re-tuning + re-validation + quality delta × volume
exit plan credible only if switching cost and time are measured, not asserted
```

## Worked example (hypothetical)
Hypothetical: a lender's document AI depends on one vendor's proprietary extraction API and embeddings. Vendor announces 40% price rise and model deprecation in 90 days. Because the team had a gateway abstraction, portable evals (2,000 labelled documents) and a quarterly fallback drill, they qualify an alternative in 3 weeks: quality within 0.3 points, migration cost USD 60k, negotiation leverage restored — vendor moderates the rise. Without preparation, the same announcement forces acceptance or a panicked rebuild under deadline.

## Comparisons & trade-offs
| Mitigation | Protection | Cost | Limit |
|---|---|---|---|
| Gateway abstraction | Swap routing quickly | Platform effort | Deep features still vendor-specific |
| Portable eval sets | Qualify alternatives fast | Labelling upkeep | Evals must stay representative |
| Contractual protections | Price/deprecation notice | Negotiation effort | Vendor may refuse; enforcement slow |
| Multi-provider active-active | Outage resilience | Complexity, dual spend | Quality inconsistency |
| Exit drills | Proves the plan | Engineering time | Only as good as last drill |

## Failure modes & traps
- **Exit plan as document fiction**: written for audit, never tested; first real switch discovers undocumented dependencies.
- **Embedding lock-in**: vector stores built on proprietary embeddings; migration means re-embedding and re-validating retrieval.
- **Fine-tune hostage**: quality depends on vendor-hosted fine-tunes with no export; behaviour cannot be reproduced elsewhere.
- **Silent quality drift**: vendor updates models behind the same name; pin versions and monitor evals.
- **Data gravity**: logs, feedback and documents accumulated vendor-side without export rights or deletion proof.

## Deep dive: the mechanisms that decide quality

Most summaries of vendor risk, lock-in, exit plans stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Vendor risk dimensions

Financial viability, security posture, data practices, model change policy, concentration risk, and regulatory exposure across jurisdictions.

Judge vendor risk dimensions by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Contract protections

Data-use prohibitions, retention and deletion, change notification, SLA and credits, audit rights, price-change caps, and termination assistance.

Judge contract protections by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Technical hedges

Abstraction layers, portable prompts and evals, data export, and multi-provider readiness keep switching costs bounded.

Operationally, technical hedges should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Exit rehearsal

Periodically prove exit: run evals on an alternative provider, estimate migration effort, and update the plan. Unrehearsed exits fail under time pressure.

The practical test for exit rehearsal is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

## Formalism and measurement

Vendor risk is an expectation that hedges reduce; the formula justifies abstraction and rehearsal spending that looks like overhead until the disruption arrives.

$$
\text{Expected vendor risk cost} = P(\text{disruption or repricing}) \times \text{impact} \times (1 - \text{hedge effectiveness})
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: a single-provider dependency supports USD 5M annual margin. Annual probability of material disruption or adverse repricing is estimated at 12%, impact without hedges USD 1.2M in migration, downtime, and renegotiation from weakness: expected cost USD 144k yearly. An abstraction layer plus annual exit rehearsal costs USD 60k yearly and cuts impact by 70%, reducing expected cost to about USD 43k — total USD 103k against USD 144k, plus negotiating leverage the formula understates. Hedges are insurance with calculable premiums; present them that way in budget reviews.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Vendor risk, lock-in, exit plans flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Vendor assessed</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Contract</tspan><tspan x="237" dy="15">protections</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Abstraction</tspan><tspan x="402" dy="15">maintained</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Exit rehearsed</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a vendor risk register: concentration, contract protections, technical hedges, and rehearsed exit plans. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Provider concentration | Share of critical traffic per vendor | Early warning before users or auditors find the problem. |
| Exit readiness | Time and cost to migrate, from last rehearsal | Early warning before users or auditors find the problem. |
| Contract protection coverage | Key clauses present across vendor agreements | Early warning before users or auditors find the problem. |

The failure to design against first is this: a provider reprices or deprecates the model the product depends on, with no rehearsed alternative. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects dominate AI strategy because the underlying capability curve keeps moving. A feature that is a differentiator today becomes table stakes when the next model generation ships it natively, so the durable question is always what accumulates: proprietary data with consent to use it, workflow position, distribution, trust, or regulatory permission. Cost curves cut both ways — falling inference prices expand the addressable use cases while compressing the margin of anyone selling raw model access. Organisationally, AI features shift where scarce judgement sits, which changes hiring, support load, and who can credibly sign off on quality. The strategic error to avoid is evaluating each AI initiative as a standalone feature with standalone ROI; the portfolio effect — shared eval infrastructure, shared data pipelines, shared trust with customers — is usually where the compounding advantage actually lives.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Vendor offers discount for exclusivity. Evaluate how?**

Answer: Price the option you surrender: expected disruption cost, negotiating leverage, and exit cost growth. Exclusivity discounts rarely cover the risk term for critical dependencies.

**Practice 2. Why rehearse exit if you never plan to leave?**

Answer: Because rehearsal is what makes the threat credible in negotiation and the reality survivable in disruption. Unrehearsed plans are fiction.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether provider concentration is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit vendor risk dimensions — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: How do you balance deep integration against lock-in?** A: Integrate deeply where capability differentiates, abstract where commodity; price the switching cost explicitly and keep exit credible for critical journeys.
**Q: What contract terms matter most?** A: Data-use prohibition, version pinning and deprecation notice, price-change caps, export and deletion rights, audit rights, exit assistance.
**Q: How often do you test exit?** A: At least annually for critical providers, with measured time, cost and quality delta reported to risk governance.
**Q: Single provider for everything — acceptable?** A: Only with eyes open: concentration risk quantified, failover tested, and commercial protections in place; otherwise diversify critical paths.

## Cheat sheet
- Map dependencies by journey criticality; price switching cost.
- Watch embeddings, fine-tunes and data gravity as lock-in surfaces.
- Abstraction + portable evals + contract terms + exit drills.
- Pin model versions; monitor for silent drift.
- Regulators expect exit strategies for critical providers.

## Metrics and rollout
Maintain a vendor register: criticality, spend, data classes processed, contract protections, last exit-drill date and measured switching cost. Report concentration risk quarterly. Roll out mitigations by criticality — abstraction and evals first for customer-facing journeys, contractual fixes at renewal, drills on a calendar. When incidents or price changes occur, record actual impact against the plan; the gap between planned and real resilience is the metric that improves the next plan.

## Commercial and operational hedges
Diversify deliberately where criticality warrants: dual-provider routing for customer-facing journeys, contractual commitments on support response and incident communication, and financial-health monitoring of smaller vendors. Keep data export formats tested, not merely promised — export a sample quarterly and verify it loads into your environment. For fine-tunes and embeddings, document retraining and re-embedding procedures with time and cost estimates. Exit readiness also strengthens negotiation: vendors price differently when the customer demonstrably can leave. Treat the exit plan as a living operational capability with an owner and a drill calendar, reviewed whenever architecture or contracts change.

## Sources

- Iansiti & Lakhani, *Competing in the Age of AI* (Harvard Business Review Press, 2020).
- NIST, AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- Anthropic, “Building Effective Agents”: https://www.anthropic.com/engineering/building-effective-agents
