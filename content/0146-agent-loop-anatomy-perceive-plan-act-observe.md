---
title: Agent loop anatomy
group: TRACK B — AI Product Management (core to frontier)
order: 146
---
# Agent loop anatomy
> Perceive–plan–act–observe: state, stopping conditions, recovery, and loop observability.
## Thesis: what this is and why it decides products

An agent loop cycles perceive (gather state/observations), plan (choose next action), act (tool call or output), observe (incorporate result) until goal, cap, or escalation. Anatomy matters because each phase has distinct failure modes and controls: perception misses or misreads state, planning loops or thrashes, actions misuse tools, observations get ignored or hallucinated. Production loops add explicit state management, stopping conditions, error recovery, checkpointing, and trajectory logging. Designing the loop — not picking the model — is most of agent engineering.

## Core concepts, in the order you should reason about them

### 1. Perceive: state assembly

Observations from tools, environment, user, memory assembled into working context with provenance and freshness. Perception failures: stale state, missing signals, context rot from accumulated observations. Structured state summaries beat raw observation replay at length.

### 2. Plan: next-action selection

Model chooses tool/action given goal, state, history. Planning failures: loops repeating actions, thrashing between strategies, premature completion claims, ignoring constraints. Plan artefacts (explicit task lists, sub-goals) externalise intent for monitoring and correction.

### 3. Act: tool execution

Validated, authorised, idempotent where possible, with timeouts. Action failures: wrong tool/arguments, unauthorised scope, irreversible side effects. Least privilege and approval gates bound blast radius per action class.

### 4. Observe: result incorporation

Tool results parsed, verified, integrated into state; errors interpreted for recovery. Observation failures: ignoring error results, hallucinating success, misreading partial results. Structured result schemas and verification checks prevent fantasy progress.

### 5. State and memory in the loop

Working state (goal, plan, findings, open items), episodic trajectory, long-term memory retrieval. State checkpointing enables resume after failure/interruption and human inspection. State design is loop design.

### 6. Stopping conditions

Goal verification (tests pass, criteria met), step/token/time/cost caps, no-progress detection, human escalation triggers. Agents that cannot tell done from stuck burn budget; explicit completion criteria with verification beat model self-assessment.

### 7. Recovery and replanning

Tool errors, dead ends, contradictory observations trigger replanning, backtracking, strategy switch, or escalation. Bounded retries with changed approach; identical retry loops are a named failure mode with detection.

### 8. Trajectory observability

Log every perceive/plan/act/observe cycle: state snapshot, chosen action, arguments, result, cost, latency. Trajectory logs power debugging, evaluation, audit, and failure taxonomy. Unlogged agents are undebuggable agents.

## The mathematics that matters

$$
\text{loop}: s_{t+1}=f(s_t, a_t, o_t), \quad a_t=\pi(\text{goal}, s_t), \quad \text{stop if } \mathrm{verify}(\text{goal}, s_t)\lor t\ge T_{\max}\lor \text{no-progress}
$$

State transition discipline: explicit state $s_t$, policy-chosen action, observation update, verified stopping. Systems that leave state implicit in chat history cannot checkpoint, verify, or recover reliably.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Agent loop anatomy diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Perceive state</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Plan next action</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Act via tools</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Observe + verify</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Stop / escalate /</tspan><tspan x="858" dy="16">repeat</tspan></text></svg><figcaption>Agent loop anatomy — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): research agent loop with recovery

Hypothetical: market-research agent gathering competitor pricing. Loop design: structured state (target list, findings table, sources, open questions), plan artefact updated each cycle, read-only browsing/search tools, observation verification (price claims require source URL and date), no-progress detection (3 cycles without new findings → replan/escalate), caps 40 steps/USD 3, checkpoint every cycle. Failure drill: source site blocks scraping → observation error structured → agent switches to search-cache tool, logs gap, continues; two targets unreachable → escalated with partial findings rather than fabricated prices. Completion verified against target-list coverage criteria, not model declaration. Task completion 87% fully, 11% partial-with-escalation, 2% failed — with trajectory logs explaining every outcome.

## Code sketch

```python
while not done(state):
    obs = perceive(state)                      # tools, memory, user input
    action = plan(goal, state, obs)            # model chooses next action
    result = execute(action, auth=user, timeout=30)   # validated, scoped
    state = update(state, action, verify(result))     # structured state
    checkpoint(state); log_trajectory(state, action, result)
    if caps_exceeded(state) or no_progress(state, window=3):
        return escalate(state)                 # partial findings, honest gaps
return verify_goal(state) or escalate(state)
```

Explicit state, verification of observations and goal, checkpointing, no-progress escalation: the loop as engineered system.

## Trade-offs at a glance

| Phase | Failure mode | Control |
|---|---|---|
| Perceive | Stale/missing state, rot | Structured state, freshness labels |
| Plan | Loops, thrashing, premature done | Plan artefacts, no-progress detection |
| Act | Tool misuse, irreversible effects | Validation, least privilege, gates |
| Observe | Ignored errors, hallucinated success | Structured results, verification |
| Stop | Never done / falsely done | Verified criteria + caps |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Task completion + partial/escalation rates | Loop effectiveness honestly split | Binary success hiding partial value |
| Steps/cost to completion distribution | Loop efficiency and tails | Mean steps only |
| Loop/thrash detection rate | Planning failure visibility | Unmonitored repetition |
| Recovery success after tool errors | Robustness evidence | Happy-path-only testing |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Task completion + partial/escalation rates, Steps/cost to completion distribution, Loop/thrash detection rate watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Implicit state in chat history.** No checkpoint/verify/recover. Structured state management.
- **Model-declared completion.** False done claims. Verified goal criteria.
- **Identical retry loops.** Budget burn without progress. No-progress detection, strategy change.
- **Hallucinated observation success.** Fantasy progress. Structured results, verification checks.
- **Unlogged trajectories.** Undebuggable failures. Full cycle logging.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse implicit state in chat history in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Spec loop anatomy in PRD: state schema, stopping criteria, caps, escalation, logging.
- Require verified completion criteria, not model self-assessment.
- Design recovery paths per tool error class; drill failures before launch.
- Budget trajectory evaluation and log review as operating costs.
- Set no-progress detection and partial-result escalation as features.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Define goal verification criteria and state schema.
2. Implement loop with caps, checkpointing, trajectory logging.
3. Tool validation/authorisation and structured observations.
4. Recovery/replanning policies; failure drills.
5. Trajectory-evaluate completion, tails, recovery; tune caps.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Task completion + partial/escalation rates, Steps/cost to completion distribution, Loop/thrash detection rate by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: Agent loop anatomy?** A: Perceive state, plan action, act via tools, observe/verify result, update structured state, stop on verified goal/caps/no-progress with escalation.

**Q2: Stopping conditions design?** A: Verified goal criteria plus step/token/time/cost caps and no-progress detection; never model declaration alone.

**Q3: Loop failure modes by phase?** A: Perception staleness, planning loops/thrash, action misuse, observation hallucination — each with named controls.

**Q4: Checkpointing value?** A: Resume after failure, human inspection, audit, debugging; explicit state makes it possible.

## Practice problems (with solutions)

**P1.** Agent repeats same failing tool call 8 times. Controls? **Solution:** No-progress detection, retry-with-changed-approach policy, escalation with partial state.

**P2.** Completion claimed, criteria unverified, findings incomplete. Fix? **Solution:** Verified goal criteria in code/tests; model proposes done, system verifies.

**P3.** State grows to 60k tokens of observations. Design? **Solution:** Structured state summary plus provenance pointers; raw replay rots context.

**P4.** Tool error rate 15%, recovery success 40%. Priority? **Solution:** Error-class recovery policies and alternative tools; measure completion impact.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Perceive state → Plan next action → Act via tools → Observe + verify → Stop / escalate / repeat — naming the metric watched at each stage (Task completion + partial/escalation rates, Steps/cost to completion distribution, Loop/thrash detection rate), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for agent loop anatomy on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for agent loop anatomy from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about agent loop anatomy to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Perceive–plan–act–observe with explicit structured state.
- Verified stopping; caps; no-progress escalation.
- Observations verified; errors structured for recovery.
- Checkpoint and log every cycle.
- Loop design is agent engineering.

## Sources

- Anthropic, Building effective agents — https://www.anthropic.com/engineering/building-effective-agents
- Yao et al., ReAct (2022) — https://arxiv.org/abs/2210.03629
- Shinn et al., Reflexion (2023) — https://arxiv.org/abs/2303.11366
- OpenAI Agents SDK documentation — https://platform.openai.com/docs/guides/agents
- LangGraph documentation — https://langchain-ai.github.io/langgraph/
