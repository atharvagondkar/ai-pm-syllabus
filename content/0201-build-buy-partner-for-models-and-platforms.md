---
title: Build/buy/partner for models and platforms
group: TRACK B — AI Product Management (core to frontier)
order: 201
---

# build/buy/partner for models and platforms

> B9. AI strategy, economics and transformation [P0/L2]

## Definition
Build/buy/partner for AI is the sourcing decision for models and platforms: build proprietary capability, buy vendor products or APIs, or partner for distribution, data or regulated capability. The decision balances speed, differentiation, cost at scale, data control, vendor risk and the organisation's actual ability to operate what it builds.

## Intuition
Build what differentiates and what you must control; buy what is commodity and fast-moving; partner where someone else owns distribution, licence or data you cannot replicate quickly. The classic errors are symmetric: building a mediocre in-house model to feel sovereign, or renting the core of your product from a vendor who can raise prices, deprecate the model, or become your competitor.


## How it works / Formal theory
Score each layer of the stack separately — foundation model, fine-tuning, retrieval, evals, guardrails, orchestration, UX — because the right answer differs per layer. Criteria: **differentiation** (does owning this win customers?), **speed** (time to value), **total cost** (build + operate + talent versus licence + inference at forecast volume), **data control** (training use, residency, deletion), **risk** (lock-in, deprecation, provider viability), **capability** (can you hire and retain the team?). Use real-options thinking: buying now preserves the option to build later when volume or differentiation justifies it; building now burns the option. Contract terms are product decisions: price-change caps, model-version pinning and deprecation notice, data-use prohibitions, audit rights, exit assistance and data export. Hybrid patterns dominate in practice: buy the frontier model, build the eval sets and workflow, partner for distribution. Revisit on triggers: volume thresholds where inference spend exceeds build cost, quality gaps, vendor incidents, regulatory change.

```
build if: differentiation high AND volume × margin justifies fixed cost AND team exists
buy if: commodity, fast-moving, speed matters, exit is credible
partner if: counterpart owns licence, data or distribution you lack
```

## Worked example (hypothetical)
Hypothetical: a lender needs document-understanding for loan applications: 2M documents yearly. Vendor API at USD 0.08/document = USD 160k yearly, live in 6 weeks, accuracy 96%. Building: two ML engineers plus platform time, ~USD 450k first year, 6 months, uncertain accuracy, but marginal cost near USD 0.01/document at scale and full data control. Decision: buy now with version pinning, data-use prohibition and export rights; build the eval set and correction loop in-house; revisit building when volume passes 6M documents or accuracy requirements exceed vendor capability. Speed and optionality beat sovereignty at current scale.

## Comparisons & trade-offs
| Option | Speed | Control | Cost shape | Main risk |
|---|---|---|---|---|
| Build | Slow | Full | Fixed, talent-heavy | Mediocre quality, key-person loss |
| Buy API/product | Fast | Contractual | Variable, scales with use | Lock-in, price/deprecation shocks |
| Partner | Medium | Shared | Revenue share | Misaligned incentives, dependency |
| Open-weight self-host | Medium | High | Infra + ops | Ops burden, capability lag |

## Failure modes & traps
- **Sovereignty theatre**: building commodity capability badly while competitors ship.
- **Core rented, no exit**: product depends on one vendor's model behaviour with no abstraction, evals or fallback.
- **TCO fantasy**: comparing licence fees against build salaries while ignoring operations, on-call, and talent retention.
- **Data terms unread**: vendor training on your data, unclear residency or deletion, discovered during audit.
- **Partner as strategy substitute**: partnership announcements replacing product and distribution work.

## Deep dive: the mechanisms that decide quality

Most summaries of build/buy/partner for models and platforms stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Build where differentiation lives

Build the layers that encode your advantage — data, evals, workflow, trust surfaces. Building commodity layers burns scarce talent on undifferentiated maintenance.

The practical test for build where differentiation lives is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Buy where markets are efficient

Buy models, infrastructure, and tooling where vendors compete and switching is feasible. Buying speed is rational when the layer will not differentiate.

Operationally, buy where markets are efficient should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Partner where assets are complementary

Partner for distribution, licences, data, or domain capability you lack, with contracts covering data use, quality SLAs, and exit.

The practical test for partner where assets are complementary is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Total cost and exit analysis

Compare fully loaded costs: integration, evaluation, compliance, switching, and the cost of vendor failure or repricing. Preserve exit through abstraction layers and data portability.

Judge total cost and exit analysis by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

## Formalism and measurement

Total cost of ownership including expected exit cost reverses many build-buy decisions that licence-price comparison gets wrong.

$$
\text{TCO} = \text{licence} + \text{integration} + \text{evaluation} + \text{compliance} + P(\text{exit}) \times \text{switching cost}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: a vendor platform costs USD 300k yearly versus USD 520k to build and run internally. Adding integration USD 80k, vendor-specific evaluation and compliance USD 60k, and expected exit cost — 35% chance of switching within three years at USD 400k migration, annualised about USD 47k — vendor TCO approaches USD 487k, near parity, while internal build accumulates reusable eval and data assets. The decision may still favour buying for speed, but now it is an informed trade rather than a licence-price illusion. Re-run the arithmetic at each renewal, when switching costs have grown.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Build/buy/partner for models and platforms flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Requirements</tspan><tspan x="72" dy="15">defined</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Build buy</tspan><tspan x="237" dy="15">partner</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Total cost</tspan><tspan x="402" dy="15">compared</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Exit preserved</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a build-buy-partner analysis with TCO, differentiation logic, contract protections, and exit plan. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Fully loaded TCO by option | Licence, integration, evaluation, compliance, exit expectation | Early warning before users or auditors find the problem. |
| Switching cost estimate | Migration effort if vendor relationship ends | Early warning before users or auditors find the problem. |
| Asset accumulation by option | Reusable capability built under each path | Early warning before users or auditors find the problem. |

The failure to design against first is this: a cheap vendor choice becomes expensive lock-in because exit cost was never priced. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects dominate AI strategy because the underlying capability curve keeps moving. A feature that is a differentiator today becomes table stakes when the next model generation ships it natively, so the durable question is always what accumulates: proprietary data with consent to use it, workflow position, distribution, trust, or regulatory permission. Cost curves cut both ways — falling inference prices expand the addressable use cases while compressing the margin of anyone selling raw model access. Organisationally, AI features shift where scarce judgement sits, which changes hiring, support load, and who can credibly sign off on quality. The strategic error to avoid is evaluating each AI initiative as a standalone feature with standalone ROI; the portfolio effect — shared eval infrastructure, shared data pipelines, shared trust with customers — is usually where the compounding advantage actually lives.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Vendor is half the build cost. Decide?**

Answer: Not on licence alone: add integration, evaluation, compliance, expected exit cost, and asset accumulation. Speed may still justify buying, explicitly.

**Practice 2. Which layers should almost never be outsourced?**

Answer: Those encoding differentiation and accountability: proprietary data pipelines, eval definitions, and customer trust surfaces. Vendors can supply models; they cannot own your definition of good.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether fully loaded tco by option is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit build where differentiation lives — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: When would you build your own model?** A: When the capability differentiates, volume makes unit economics work, data control demands it, and the team exists to operate it — rarely for general foundation capability.
**Q: How do you avoid vendor lock-in while buying?** A: Abstraction layer, portable eval sets, version pinning, export rights, multi-provider readiness tested in practice, and contractual deprecation notice.
**Q: Build vs buy for evals?** A: Build the eval sets and quality judgement — that is proprietary knowledge — buy tooling around them.
**Q: What triggers revisiting the decision?** A: Volume/cost thresholds, quality ceiling, vendor risk events, regulation, or capability shifts that change differentiation.

## Cheat sheet
- Decide per stack layer, not once for "AI".
- Build differentiation and control points; buy commodity speed; partner for licence/data/distribution.
- Compare total cost at forecast volume, including operations and talent.
- Contract terms are product: data use, version pinning, exit, price caps.
- Buying now preserves the build option; set revisit triggers.

## Metrics and rollout
Track per-vendor spend, quality against your evals, incident and deprecation history, and switching-cost estimate updated annually. Maintain a tested fallback for critical paths — an untested exit plan is a hope. Roll out sourcing changes behind the abstraction layer with eval gates, so swapping providers is an experiment with measured quality, cost and latency rather than a migration project. Report build/buy outcomes honestly: time-to-value achieved, unit cost versus forecast, and whether differentiation materialised.

## Negotiation and portfolio view
Sourcing decisions interact: concentrating volume with one vendor buys discounts and support but raises concentration risk; spreading across vendors preserves leverage and fallback at the cost of complexity. Negotiate with evidence — your eval results, forecast volume, and a credible alternative are worth more than relationship talk. Include roadmap transparency, incident SLAs and model-change notification in agreements, not only price. Review the sourcing portfolio annually against capability shifts: yesterday's buy may become today's build as volume grows, and yesterday's build may become a commodity to retire. The decision is a portfolio to rebalance, not a one-time verdict.

## Sources

- Iansiti & Lakhani, *Competing in the Age of AI* (Harvard Business Review Press, 2020).
- NIST, AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- Anthropic, “Building Effective Agents”: https://www.anthropic.com/engineering/building-effective-agents
