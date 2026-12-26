---
title: Tool contracts and schemas deep dive
group: TRACK B — AI Product Management (core to frontier)
order: 148.1
---
# Tool contracts and schemas deep dive
> Split page from 0148: naming, descriptions, parameter design, return contracts.
## Thesis: what this is and why it decides products

Tool contracts — names, descriptions, parameter schemas, return shapes — determine whether models select correctly and call validly. Contract design is interface design for probabilistic callers: unambiguous purpose, when-not-to-use guidance, typed constrained parameters, examples, shaped returns. This split page covers contract craftsmanship and its measurement.

## Core concepts, in the order you should reason about them

### 1. Naming and purpose clarity

Verb-object names, single responsibility, no overlapping tools. Purpose statements distinguishing near neighbours explicitly.

### 2. Descriptions as instructions

When to use, when not to, argument semantics, units, side effects, examples of correct calls. Descriptions tested by selection accuracy, revised from failure cases.

### 3. Parameter schema design

Types, enums, ranges, required/optional defaults, closed additionalProperties. Identity/context injected, never parameters. Constrained decoding compatibility.

### 4. Return contracts

Shaped fields, units/timestamps/provenance, pagination, error shapes. Return design affects synthesis accuracy and context cost.

### 5. Examples in contracts

Correct call examples for ambiguous tools; error-recovery examples. Example coverage from failure taxonomy.

### 6. Contract versioning

Tool changes as behaviour-bundle changes; regression evals; deprecation coordination with prompts/agents.

## The mathematics that matters

$$
P(\text{correct call})=P(\text{selection}\mid\text{contract})\times P(\text{arguments}\mid\text{schema})
$$

Contract clarity drives selection; schema strictness drives argument validity. Measure separately to localise revisions.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Tool contracts and schemas deep dive diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="72" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Inventory actions,</tspan><tspan x="98" dy="16">single-responsibility</tspan><tspan x="98" dy="16">tools</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Write contracts +</tspan><tspan x="288" dy="16">schemas</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Selection/argument</tspan><tspan x="478" dy="16">evals</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Revise from failure</tspan><tspan x="668" dy="16">cases</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Version + regression</tspan><tspan x="858" dy="16">gate</tspan></text></svg><figcaption>Tool contracts and schemas deep dive — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): contract revision from failure mining

Hypothetical: get_account vs get_customer selection confusion 11%; argument errors on date ranges 8%. Revisions: rename to get_account_balance/get_customer_profile, when-not-to-use lines, ISO date parameters with examples, enum account_type. Selection confusion 11%→2%, argument validity 92%→98.5%. Contract words, measured like code.

## Code sketch

```python
TOOL = {"name": "get_account_balance",
 "description": "Current cleared balance for ONE account. Use for balance/"
   "affordability questions. Do NOT use for profile/contact details "
   "(use get_customer_profile). Amounts returned in minor units + currency.",
 "parameters": {"type":"object","additionalProperties":False,
   "properties":{"account_id":{"type":"string","pattern":"^ACC-[0-9]+$"}},
   "required":["account_id"]}}
```

Name, purpose, when-not-to-use, units, constrained parameter: contract craftsmanship.

## Trade-offs at a glance

| Element | Rule | Metric |
|---|---|---|
| Name/purpose | Single responsibility, distinct neighbours | Selection accuracy |
| Description | When/when-not, units, examples | Selection + argument validity |
| Parameters | Typed, enum, constrained, closed | Argument validity rate |
| Returns | Shaped, provenance, bounded | Synthesis accuracy, tokens |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Selection accuracy by tool pair | Contract clarity localisation | Aggregate task success |
| Argument validity rate | Schema effectiveness | Retry-masked errors |
| Return-token distribution | Shaping economy | Unbounded payloads |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Selection accuracy by tool pair, Argument validity rate, Return-token distribution watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Overlapping tools.** Selection confusion. Merge/rename/distinguish.
- **Free-text parameters.** Invalid values. Enums/patterns/types.
- **Verbose returns.** Rot/cost. Shaped bounded returns.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse overlapping tools in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Review contracts as PRD artefacts with selection/argument evals.
- Revise contracts from mined failure cases, versioned.
- Close schemas; inject identity; constrain parameters.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Tool inventory and responsibility design.
2. Contract/schema drafting with examples.
3. Selection/argument evals; failure mining; revision.
4. Versioning and regression gates.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Selection accuracy by tool pair, Argument validity rate, Return-token distribution by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: Tool contract design rules?** A: Single responsibility, when/when-not descriptions, typed constrained schemas, shaped returns, examples.

**Q2: Selection confusion fixes?** A: Rename, distinguish neighbours, subset toolsets, measure confusion pairs.

**Q3: Parameter design?** A: Enums, ranges, patterns, closed objects; identity injected by code.

## Practice problems (with solutions)

**P1.** Selection 89%, argument validity 98%. Fix priority? **Solution:** Contracts/descriptions/toolset curation.

**P2.** Free-text currency argument errors. Schema fix? **Solution:** Enum of supported currencies, minor-unit integer amounts.

**P3.** Return payload 6k tokens average. Contract revision? **Solution:** Shaped fields, pagination, provenance-only metadata.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Inventory actions, single-responsibility tools → Write contracts + schemas → Selection/argument evals → Revise from failure cases → Version + regression gate — naming the metric watched at each stage (Selection accuracy by tool pair, Argument validity rate, Return-token distribution), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for tool contracts and schemas deep dive on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for tool contracts and schemas deep dive from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about tool contracts and schemas deep dive to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Contracts decide selection; schemas decide argument validity.
- When-not-to-use is half the description.
- Measure confusion pairs; revise from failures.

## Sources

- Anthropic, Building effective agents — https://www.anthropic.com/engineering/building-effective-agents
- OpenAI, Function calling documentation — https://platform.openai.com/docs/guides/function-calling
- Model Context Protocol specification — https://modelcontextprotocol.io/
