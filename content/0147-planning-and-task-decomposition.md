---
title: Planning and task decomposition
group: TRACK B — AI Product Management (core to frontier)
order: 147
---
# Planning and task decomposition
> Breaking goals into executable steps: plan representations, replanning, and decomposition evaluation.
## Thesis: what this is and why it decides products

Planning converts goals into ordered, executable sub-tasks with dependencies, resources, and verification criteria. Decomposition quality decides agent success more than raw model intelligence: well-scoped sub-tasks with clear inputs/outputs succeed and compose; vague mega-steps fail opaquely. Planning approaches range from implicit next-action selection, through explicit plan artefacts revised as observations arrive, to search over plan trees with evaluators. PM concerns: plan visibility for user trust and correction, replanning triggers, sub-task verification, cost of planning itself, and knowing when predefined workflows beat generated plans.

## Core concepts, in the order you should reason about them

### 1. Decomposition principles

Sub-tasks sized to model/tool competence, clear input/output contracts, explicit dependencies, verification criteria per step. Too coarse: opaque failure. Too fine: coordination overhead and compounding steps. Decomposition mirrors good engineering task breakdown — because it is.

### 2. Plan representations

Ordered lists, DAGs with dependencies/parallelism, hierarchical plans (phases → tasks → actions). Representation determines schedulability, parallelism, progress tracking, and user visibility. Structured plan artefacts (schema-validated) beat prose plans for execution and monitoring.

### 3. Planning approaches

Implicit (next action only, ReAct-style), explicit upfront plan then execute, plan-and-replan on observation, tree search with value evaluation (Tree-of-Thoughts), hierarchical planning with sub-agents. Cost/robustness trade-offs measured per task class.

### 4. Replanning triggers

Tool failures, contradictory observations, dead ends, budget pressure, user correction. Replanning policies: local repair vs global replan, bounded replans, plan-change logging. Rigid plan execution in changing environments is a named failure mode.

### 5. Sub-task verification

Each sub-task output checked: schema, tests, source verification, rubric. Verification gates composition — downstream steps consume verified inputs. Unverified decomposition compounds errors exactly like unplanned loops.

### 6. Parallelism and dependencies

Independent sub-tasks execute concurrently (research branches, document sections); dependent steps sequence. DAG scheduling cuts latency; dependency errors cause wasted work or invalid composition. Declare dependencies explicitly in plan schema.

### 7. Plan visibility and user control

Showing plans before/during execution builds trust and enables correction — especially consequential or expensive tasks. Approval gates on plan, mid-course steering, and progress reporting are UX features with adoption consequences.

### 8. Planning cost

Planning tokens, search branches, evaluator calls consume budget. Over-planning trivial tasks wastes; under-planning complex tasks fails. Planning depth allocated by task complexity and error cost, measured by completion uplift per planning token.

## The mathematics that matters

$$
P(\text{plan success})=\prod_i P(\text{subtask}_i\mid \text{verified inputs}), \qquad \text{planning yield}=\frac{\Delta \mathrm{Completion}}{\Delta \text{planning tokens}}
$$

Decomposition succeeds when sub-task contracts and verification raise per-step probabilities enough to offset step count. Planning yield allocates planning depth: fund search/replanning where completion uplift per token is highest.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Planning and task decomposition diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Decompose goal to</tspan><tspan x="98" dy="16">sub-tasks</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Declare dependencies</tspan><tspan x="288" dy="16">+ verification</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Execute with</tspan><tspan x="478" dy="16">checkpoints</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Replan on triggers</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Verify composition</tspan></text></svg><figcaption>Planning and task decomposition — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): report-generation planning

Hypothetical: quarterly market report agent. Implicit planning baseline: completion (all sections, sourced, coherent) 58%, frequent missing sections and duplicated research. Explicit hierarchical plan: phases (scope, gather per segment in parallel, analyse, draft, verify citations), sub-task contracts with output schemas, verification per section (source coverage, numeric checks), replanning when sources unavailable. Completion 86%, cost +22% (planning/verification tokens), latency −30% via parallel gathering. User-visible plan with approval before gathering phase increased stakeholder trust and caught scope errors early in 9% of runs. Decomposition and verification, not a bigger model, delivered the gain.

## Code sketch

```python
class SubTask(BaseModel):
    id: str; goal: str; inputs: list[str]; depends_on: list[str]
    output_schema: str; verify: str          # how completion is checked
    budget_steps: int
plan = planner.decompose(goal)               # schema-validated DAG
for task in topological_order(plan):
    result = execute(task, verified_inputs(task))
    assert verify(task, result) or replan(plan, task, result)
# Plan visible to user; approval gate before expensive phases.
```

Structured plan DAG with contracts, verification, budgets, replanning hooks, user visibility.

## Trade-offs at a glance

| Approach | Strength | Cost/risk |
|---|---|---|
| Implicit next-action | Flexible, simple | No global coherence, loops |
| Explicit upfront plan | Visibility, schedulability | Rigidity without replanning |
| Plan-and-replan | Adaptive with structure | Replan thrash if unbounded |
| Tree search + evaluator | Hard-problem quality | Compute cost, evaluator bias |
| Predefined workflow | Predictability, audit | Brittle to novelty |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Completion rate by planning approach | Planning value evidence | Assuming planning helps |
| Sub-task verification pass/fail | Decomposition quality localisation | End-to-end only |
| Replan frequency and recovery rate | Adaptivity health | Rigid or thrashing plans |
| Planning tokens vs completion uplift | Planning yield | Over-planning trivial tasks |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Completion rate by planning approach, Sub-task verification pass/fail, Replan frequency and recovery rate watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Vague mega-steps.** Opaque failure, no verification. Contract-sized sub-tasks.
- **Rigid plan execution.** Environment changed, plan did not. Replanning triggers.
- **Unverified sub-task composition.** Errors compound downstream. Verification gates.
- **Over-planning trivial tasks.** Cost/latency waste. Planning depth by complexity.
- **Invisible plans for consequential tasks.** Trust and correction lost. Plan visibility and approval gates.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse vague mega-steps in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Require plan representation and verification criteria in agent PRDs.
- Allocate planning depth by task complexity/error cost; measure planning yield.
- Design plan visibility, approval, and steering UX for consequential tasks.
- Spec replanning triggers and bounds; log plan changes.
- Compare generated plans against predefined workflows per task class.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Analyse task structure; define sub-task contract patterns.
2. Implement structured plan generation with dependencies/budgets.
3. Verification per sub-task; replanning policies.
4. Plan visibility/approval UX.
5. Evaluate completion/yield by planning approach; tune depth.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Completion rate by planning approach, Sub-task verification pass/fail, Replan frequency and recovery rate by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: Good task decomposition properties?** A: Competence-sized sub-tasks, clear contracts, explicit dependencies, verification per step, budgets — mirrors engineering breakdown.

**Q2: Planning approaches trade-off?** A: Implicit flexibility vs explicit coherence vs search quality, priced in planning tokens and measured by completion uplift.

**Q3: Replanning design?** A: Triggers (failure, contradiction, dead end, budget), local vs global repair, bounded replans, change logging.

**Q4: Plan visibility value?** A: Trust, early scope correction, steering for consequential/expensive tasks.

## Practice problems (with solutions)

**P1.** Sub-task success 92% each, 8 sub-tasks, verified inputs. Plan success approx? **Solution:** $0.92^8\approx51\%$ without recovery; verification/retry per sub-task raises effective rate.

**P2.** Planning tokens +40%, completion +2pt on trivial tasks. Decision? **Solution:** Over-planning; reduce depth for that class, reallocate to complex tasks.

**P3.** Parallel branches duplicate research. Plan defect? **Solution:** Dependency/scope declaration missing; partition sub-task scopes explicitly.

**P4.** Plan fails at step 3 of 10, environment changed. Policy? **Solution:** Local repair or global replan by trigger class; bounded, logged, verified.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Decompose goal to sub-tasks → Declare dependencies + verification → Execute with checkpoints → Replan on triggers → Verify composition — naming the metric watched at each stage (Completion rate by planning approach, Sub-task verification pass/fail, Replan frequency and recovery rate), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for planning and task decomposition on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for planning and task decomposition from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about planning and task decomposition to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Decomposition quality decides agent success.
- Structured plan DAG: contracts, dependencies, verification, budgets.
- Replan on triggers; rigid plans fail changing environments.
- Planning depth by yield: completion uplift per token.
- Visible plans build trust and catch scope errors.

## Sources

- Yao et al., Tree of Thoughts (2023) — https://arxiv.org/abs/2305.10601
- Anthropic, Building effective agents — https://www.anthropic.com/engineering/building-effective-agents
- Wang et al., Plan-and-Solve Prompting (2023) — https://arxiv.org/abs/2305.04091
- OpenAI Agents SDK documentation — https://platform.openai.com/docs/guides/agents
- LangGraph documentation — https://langchain-ai.github.io/langgraph/
