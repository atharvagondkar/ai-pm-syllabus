---
title: Workflow vs agent
group: TRACK B — AI Product Management (core to frontier)
order: 145
---
# Workflow vs agent
> Deterministic steps vs model-directed loops: choosing autonomy level by task structure and risk.
## Thesis: what this is and why it decides products

Workflows execute predefined steps with LLM calls at fixed points; agents let the model direct its own loop — choosing tools, sequencing, and stopping. Workflows are predictable, testable, and cheap; agents handle open-ended tasks where steps cannot be predefined, at the cost of compounding errors, runaway spend, and harder evaluation. Anthropic's guidance is the industry consensus: start with the simplest pattern that works, add agency only where task structure demands it. The PM decision is autonomy allocation per task: determinism where steps are known and errors costly, agency where exploration is the value — with budgets, guardrails, and human gates scaling with autonomy.

## Core concepts, in the order you should reason about them

### 1. Workflow patterns

Prompt chaining (sequential steps with gates), routing (classify then specialised paths), parallelisation (sectioning/voting), orchestrator–workers with predefined decomposition, evaluator–optimiser loops with fixed criteria. Control flow in code; LLM supplies judgement inside steps. Testable step-wise, cost predictable.

### 2. Agent pattern

Model in a loop with tools and environment feedback: perceive, plan, act, observe, repeat until goal or caps. Control flow emerges from model decisions. Suits open-ended research, coding, investigation where path depends on intermediate findings.

### 3. Decision criteria

Task predictability (can steps be predefined?), error cost and reversibility, latency/cost budgets, evaluation feasibility, environment feedback quality. Known steps + high error cost → workflow. Unknown path + verifiable progress + bounded blast radius → agent.

### 4. Compounding error arithmetic

Per-step success multiplies across steps; agent loops with 95% step accuracy over 20 steps succeed ~36% without verification/recovery. Workflows constrain steps and insert deterministic checks, raising effective per-step reliability. Verification, checkpointing, and human gates are how agents survive arithmetic.

### 5. Cost and latency predictability

Workflow cost is bounded by design; agent cost is a distribution with a long tail (loops, retries, exploration). Budgets, step caps, and timeouts convert agent tails into managed degradation. Pricing products on mean agent cost loses money on tail tasks.

### 6. Hybrid architectures

Workflow spine with agent pockets: deterministic intake, validation, and commit steps; agent exploration inside bounded sub-tasks with budgets and verified outputs. Most production 'agents' that work are hybrids with agency carefully fenced.

### 7. Evaluation differences

Workflows: step-wise and end-to-end golden tests. Agents: trajectory evaluation, task completion, tool-call correctness, cost/latency distributions, failure taxonomy over sampled runs. Agent eval is heavier — budget it as part of autonomy cost.

## The mathematics that matters

$$
P(\text{success})\approx\prod_{s=1}^{S}p_s, \qquad \mathbb{E}[\text{cost}]=\sum_s \mathbb{E}[\text{cost}_s]\ \text{with tail governed by caps}
$$

Step success multiplies; verification steps raise effective $p_s$ by catching errors before they compound. Agent economics live in the tail: cap steps/tokens/time and design degradation, or tail tasks define your margin and latency reputation.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Workflow vs agent diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Classify task</tspan><tspan x="98" dy="16">structure</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Workflow spine first</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Agent pockets where</tspan><tspan x="478" dy="16">needed</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Budgets +</tspan><tspan x="668" dy="16">verification gates</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Trajectory</tspan><tspan x="858" dy="16">evaluation</tspan></text></svg><figcaption>Workflow vs agent — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): claims processing: workflow spine, agent pocket

Hypothetical: insurance claims intake. Deterministic workflow: document ingestion, extraction with schema validation, eligibility rules in code, fraud-score model, payment calculation — all predefined, auditable. Agent pocket: complex cases (conflicting documents, unusual circumstances) routed to a bounded investigation agent with read-only tools, 15-step cap, structured findings output verified against source documents, human adjuster approval before decision. Results: 78% claims fully workflow-processed at USD 0.40/claim; complex 22% agent-assisted at USD 3.10 with adjuster time down 45%; error rate lower than previous fully manual complex handling. Full-agent design for all claims was rejected: cost tail, audit gaps, compounding errors on routine cases where determinism wins.

## Code sketch

```python
# Hybrid: deterministic spine, fenced agent pocket
def process_claim(claim):
    docs = ingest_and_extract(claim)              # workflow step, schema-validated
    if rules_engine.straight_through(docs):       # deterministic decision
        return pay(calculate(docs))
    findings = investigation_agent.run(           # bounded agency
        docs, tools=READ_ONLY, max_steps=15, budget_usd=2.0,
        output_schema=Findings)                   # verified structured output
    return adjuster_review(claim, findings)       # human gate before decision
```

Agency fenced by read-only tools, step/cost caps, structured verified output, human approval. The spine stays deterministic and auditable.

## Trade-offs at a glance

| Dimension | Workflow | Agent |
|---|---|---|
| Control flow | Code-defined | Model-directed |
| Predictability | High: cost/latency/steps | Distribution with tail |
| Best for | Known steps, high error cost | Open-ended, exploratory |
| Evaluation | Step + end-to-end tests | Trajectory + completion + cost |
| Failure mode | Brittle to novel cases | Compounding errors, loops |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Task completion by autonomy tier | Where agency earns its cost | Aggregate success hiding tier economics |
| Steps/cost/latency distributions | Tail management | Mean-only agent economics |
| Verification catch rate | Error compounding control | Unverified loop trust |
| Human-gate override rate | Autonomy calibration | Gates as rubber stamps |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Task completion by autonomy tier, Steps/cost/latency distributions, Verification catch rate watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Agent for predefined tasks.** Cost tail and compounding errors where workflow suffices. Simplest pattern first.
- **Uncapped loops.** Runaway spend/latency. Step, token, time, cost caps with degradation.
- **No verification between steps.** Errors compound silently. Deterministic checks and structured outputs.
- **Agency without blast-radius design.** Irreversible actions by manipulated model. Least privilege, approval gates.
- **Workflow brittleness ignored.** Novel cases forced through fixed paths. Agent/human pockets for exceptions.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse agent for predefined tasks in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Allocate autonomy per task in PRD with error-cost and predictability justification.
- Default workflow; require evidence that agency earns cost/risk on open-ended segments.
- Spec caps, verification gates, human approvals scaling with autonomy.
- Budget trajectory evaluation as part of agent cost.
- Price from tail cost per completion, not mean steps.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Classify tasks by step predictability and error cost.
2. Build workflow spine with deterministic checks.
3. Fence agent pockets: tools, caps, structured outputs, human gates.
4. Trajectory-evaluate completion, cost tails, failure taxonomy.
5. Expand autonomy only on measured segment evidence.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Task completion by autonomy tier, Steps/cost/latency distributions, Verification catch rate by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: Workflow vs agent: how choose?** A: Predefined steps and high error cost favour workflows; open-ended paths with verifiable progress favour agents. Start simplest, hybridise with fenced agency, cap tails.

**Q2: Compounding errors in agents?** A: Step success multiplies; 95% over 20 steps is ~36% without verification. Deterministic checks, checkpointing, human gates raise effective reliability.

**Q3: Agent cost management?** A: Step/token/time/cost caps, difficulty routing, structured outputs, degradation paths; price from tail cost per completion.

**Q4: Production agent architecture pattern?** A: Workflow spine, agent pockets: deterministic intake/commit, bounded exploration inside, verified outputs, human approval for irreversible actions.

## Practice problems (with solutions)

**P1.** Step accuracy 97%, 12 steps, no verification. Success? **Solution:** $0.97^{12}\approx69\%$; add verification or shorten chain.

**P2.** Agent mean cost USD 0.80, p95 USD 6.50, price USD 1.50/task. Problem? **Solution:** Tail destroys margin; cap budgets, route hard tasks, price tiers.

**P3.** Routine task, known steps, agent proposal. Response? **Solution:** Workflow: predictability and auditability win; agency adds cost/risk without value.

**P4.** Novel-case rate 20% breaks workflow. Design? **Solution:** Exception routing to fenced agent/human pocket; workflow spine retained.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Classify task structure → Workflow spine first → Agent pockets where needed → Budgets + verification gates → Trajectory evaluation — naming the metric watched at each stage (Task completion by autonomy tier, Steps/cost/latency distributions, Verification catch rate), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for workflow vs agent on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for workflow vs agent from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about workflow vs agent to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Simplest pattern first; agency must earn its cost.
- Workflow = code control flow; agent = model-directed loop.
- Step success multiplies; verification defeats compounding.
- Cap tails: steps, tokens, time, cost.
- Hybrid spine-and-pockets is the production pattern.

## Sources

- Anthropic, Building effective agents — https://www.anthropic.com/engineering/building-effective-agents
- Yao et al., ReAct (2022) — https://arxiv.org/abs/2210.03629
- Wang et al., Survey on LLM-based autonomous agents (2023) — https://arxiv.org/abs/2308.11432
- OpenAI Agents SDK documentation — https://platform.openai.com/docs/guides/agents
- LangGraph documentation — https://langchain-ai.github.io/langgraph/
