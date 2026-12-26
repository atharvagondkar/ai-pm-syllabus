---
title: AI roadmap under model uncertainty (capability overhang, planning for next model generation)
group: TRACK B — AI Product Management (core to frontier)
order: 207
---

# AI roadmap under model uncertainty (capability overhang, planning for next model generation)

> B9. AI strategy, economics and transformation [P0/L2]

## Definition
An AI roadmap under model uncertainty plans product development when the underlying capability improves unpredictably: capability overhang means models can already do more than products exploit, and each model generation can obsolete features, unlock use cases or collapse costs. Roadmapping here means sequencing bets that gain from model progress instead of being stranded by it.

## Intuition
Traditional roadmaps assume stable technology and uncertain demand. AI inverts this: demand is visible, but capability jumps arrive on vendors' schedules. A feature that needs six months of prompt engineering to barely work may be free with the next model; a workflow designed around today's limits may cap tomorrow's value. The skill is building the parts that appreciate — data, workflow, evals, distribution — while renting the parts that depreciate.


## How it works / Formal theory
Classify roadmap items by model sensitivity. **Appreciating assets**: proprietary data loops, eval sets, workflow integration, user trust, distribution — invest steadily. **Depreciating work**: prompt hacks, workarounds for current model weaknesses, bespoke fine-tunes for commodity skills — minimise, time-box, expect deletion. **Options**: prototypes that become viable when capability crosses a threshold — maintain cheaply, with trigger metrics defined ("when eval accuracy on X exceeds 95% at cost Y, productise"). Plan in horizons: now (ship on current models), next (design for likely capability, e.g. longer context, better tool use, lower prices), later (options). Build abstraction so model swaps are configuration plus eval gates, not rewrites. Use capability evaluations of your own tasks — a private benchmark suite — to detect when thresholds cross, rather than relying on vendor announcements. Communicate uncertainty honestly: commit to outcomes and review points, not feature dates that depend on third-party releases.

```
roadmap value = appreciating assets + options on capability − depreciating workarounds
every model generation: re-score, delete workarounds, exercise options
```

## Worked example (hypothetical)
Hypothetical: a team building contract review spends Q1 on chunking hacks because context limits truncate contracts. Their roadmap instead invests in clause-level eval sets, reviewer workflow and correction capture, with a trigger: when a model handles 200k tokens at target cost with clause accuracy above 93% on their benchmark, switch to whole-document analysis. Two quarters later a model crosses the threshold; switching takes three weeks because evals and workflow already exist, and the chunking code is deleted. A rival who invested in chunking sophistication spends the same quarter maintaining it.

## Comparisons & trade-offs
| Investment | If models improve fast | If models plateau |
|---|---|---|
| Data loops + evals | Appreciates; quality jumps captured | Still differentiates |
| Workflow integration | Appreciates | Appreciates |
| Prompt workarounds | Deleted, sunk cost | Necessary, pays off |
| Fine-tuning commodity skills | Obsoleted by base models | Durable advantage |
| Waiting for next model | Vindicated | Competitors take market |

## Failure modes & traps
- **Building the workaround cathedral**: months engineering around limits the next release removes.
- **Roadmap hostage to vendor dates**: committing launches to unreleased model capabilities.
- **No private benchmark**: cannot tell whether a new model actually helps your tasks; marketing decides.
- **Over-abstraction**: generic layers for every hypothetical model, slowing delivery today.
- **Ignoring cost curves**: pricing and architecture frozen while inference costs fall 5–10× per generation.

## Deep dive: the mechanisms that decide quality

Most summaries of ai roadmap under model uncertainty (capability overhang, planning for next model generation) stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Capability overhang

Models can often do more than products currently ask; roadmaps should probe the overhang with evals rather than assuming today's feature boundaries are capability boundaries.

Judge capability overhang by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Planning for the next generation

Design abstraction layers so model upgrades are configuration changes, and maintain evals that instantly reveal what a new model improves or breaks.

Operationally, planning for the next generation should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Bet sizing under uncertainty

Size investments by reversibility: cheap probes into uncertain capability, heavy investment only where value survives multiple model futures.

Operationally, bet sizing under uncertainty should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Avoiding roadmap hostage-taking

Do not promise customers capabilities dependent on unreleased models; sell outcomes you can deliver with today's stack, delight with tomorrow's.

Operationally, avoiding roadmap hostage-taking should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

## Formalism and measurement

Scenario-weighting roadmap value across model futures — faster, slower, cheaper, restricted — exposes plans that only work in one world.

$$
\text{Expected roadmap value} = \sum_{\text{futures}} P(\text{future}) \times \text{value of plan in that future}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: a roadmap invests heavily in prompt-engineering a workflow that the next model generation may perform natively. In the fast-capability future (40% probability) the investment is largely obsolete; in the slow future (60%) it pays for two years. Expected value may still favour a lighter version: build the workflow with clean abstraction and evals, so native capability becomes an upgrade rather than a rewrite. The planning discipline is naming futures, assigning rough probabilities, and preferring investments robust across them — especially evals, data, and workflow position, which appreciate in every future.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="AI roadmap under model uncertainty (capability overhang, planning for next model generation) flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Capability</tspan><tspan x="72" dy="15">trajectory</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Roadmap bets</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Abstraction</tspan><tspan x="402" dy="15">layers</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Re-plan</tspan><tspan x="567" dy="15">triggers</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a roadmap under uncertainty: scenarios, abstraction strategy, probe portfolio, and re-plan triggers. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Model swap effort | Engineering days to adopt a new model generation | Early warning before users or auditors find the problem. |
| Eval readiness for new models | Time from model release to measured impact | Early warning before users or auditors find the problem. |
| Roadmap robustness | Share of investments valuable across scenarios | Early warning before users or auditors find the problem. |

The failure to design against first is this: the roadmap is a bet on one model future, and the future that arrives makes it worthless. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects dominate AI strategy because the underlying capability curve keeps moving. A feature that is a differentiator today becomes table stakes when the next model generation ships it natively, so the durable question is always what accumulates: proprietary data with consent to use it, workflow position, distribution, trust, or regulatory permission. Cost curves cut both ways — falling inference prices expand the addressable use cases while compressing the margin of anyone selling raw model access. Organisationally, AI features shift where scarce judgement sits, which changes hiring, support load, and who can credibly sign off on quality. The strategic error to avoid is evaluating each AI initiative as a standalone feature with standalone ROI; the portfolio effect — shared eval infrastructure, shared data pipelines, shared trust with customers — is usually where the compounding advantage actually lives.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. New model drops and obsoletes a roadmap item. Failure?**

Answer: Only if the investment was irreversible and unhedged. With abstraction layers and evals, obsolescence of a workaround is good news arriving early.

**Practice 2. What investments are robust across model futures?**

Answer: Proprietary data, eval infrastructure, workflow embedding, distribution, and trust — assets whose value rises as models improve.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether model swap effort is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit capability overhang — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: How do you roadmap when models change quarterly?** A: Invest in appreciating assets, time-box workarounds, keep options with trigger metrics, and gate model swaps on private evals.
**Q: Build for today's model or tomorrow's?** A: Ship value today, design interfaces for tomorrow; never let current limits harden into architecture or UX.
**Q: How do you evaluate a new model release?** A: Run the private benchmark suite: quality by slice, cost, latency, failure modes; adopt where it wins, route where it doesn't.
**Q: What do you tell executives asking for dates?** A: Commit to outcomes, stage gates and review points; flag which items depend on external capability and what triggers them.

## Cheat sheet
- Invest in data, evals, workflow, trust — they appreciate with better models.
- Time-box prompt hacks and workarounds; expect to delete them.
- Options with trigger metrics beat speculative builds.
- Private benchmarks decide model adoption, not vendor claims.
- Commit to outcomes and gates, not vendor-dependent dates.

## Metrics and rollout
Maintain a capability dashboard: private benchmark scores per model generation, cost per task trend, workaround inventory with deletion dates, and options list with trigger status. Review the roadmap at each significant model release with a standard playbook: benchmark, re-score bets, delete obsoleted work, exercise triggered options. Report to leadership how much of the roadmap appreciated versus depreciated; that ratio is a health metric for strategy under uncertainty. Keep abstraction thin but real: routing, prompts and evals versioned so swaps are experiments, not projects.

## Communicating roadmap uncertainty
Stakeholders accept uncertainty they can see. Present the roadmap as committed outcomes, capability-dependent options with triggers, and explicit deletions expected when models improve. Show the private benchmark trend so executives watch the same evidence the team does. Protect the team from demo-driven pivots: every vendor keynote will suggest a new direction; the trigger framework decides which suggestions become work. Budget a fixed share of capacity for model-generation response — benchmarking, migration, workaround deletion — so each release is an opportunity with planned time, not an interruption.

## Sources

- Iansiti & Lakhani, *Competing in the Age of AI* (Harvard Business Review Press, 2020).
- NIST, AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- Anthropic, “Building Effective Agents”: https://www.anthropic.com/engineering/building-effective-agents
