---
title: Function calling in depth
group: TRACK B — AI Product Management (core to frontier)
order: 149
---
# Function calling in depth
> Parallel calls, streaming, error recovery, evaluation, and production runtime design for tool use.
## Thesis: what this is and why it decides products

Function calling in production is a runtime system: parallel and dependent call scheduling, streaming partial arguments, validation and authorisation layers, error recovery loops, cost/latency accounting, and trajectory evaluation. Page 0117 covered the mechanism; this page covers operating it at scale and quality. The recurring lessons: models propose, code disposes; argument accuracy and selection accuracy are separate metrics; error recovery design decides robustness; and tool-use evals must include adversarial, ambiguous, and failure-injected cases — not only happy paths where the right call is obvious.

## Core concepts, in the order you should reason about them

### 1. Parallel vs dependent calls

Independent lookups parallelise for latency; dependent calls sequence on results. Runtime executes parallel batches with per-call timeouts, partial-failure handling, clearly labelled results. Models over-parallelise dependent calls or under-parallelise independent ones — eval both patterns, guide via descriptions/examples.

### 2. Streaming tool calls

Partial argument streaming enables early validation and UI progress; execution waits for complete validated arguments. Streaming UX shows intended action before execution for trust and cancellation on consequential calls.

### 3. Validation and authorisation runtime

Schema validation, semantic checks (existence, ownership, limits), authorisation against user entitlements, rate limiting per tool/user. Rejections return structured corrective errors. Runtime is the security boundary; model output is untrusted input.

### 4. Error recovery loops

Bounded retries with corrective feedback, alternative-tool fallback, clarification requests, escalation. Recovery success rate measured by error class. Unbounded self-correction loops burn budget; caps with honest partial results.

### 5. Tool choice control

Auto vs required vs specific-tool forcing; tool subsetting per turn/task; disabling tools for pure-generation turns. Choice control shapes behaviour for workflows embedded in agents and prevents tool misuse on conversational turns.

### 6. Cost/latency accounting

Per-call tokens (schemas, results), steps, tool latency, retry overhead attributed per task/segment. Tool-result verbosity is usually the hidden cost driver. Budgets and alerts per task class.

### 7. Function-calling evaluation

Golden cases: selection accuracy, argument exactness, parallel/dependent correctness, error recovery, refusal/clarification on ambiguous or unauthorised requests, injection resistance. Trajectory scoring, not only final answer.

### 8. Provider differences and portability

Tool formats, parallel-call semantics, strict-schema support, and error behaviours vary by provider/model. Abstraction layer plus per-provider eval suites prevent portability surprises during model swaps.

## The mathematics that matters

$$
\text{latency}\approx\sum_{\text{sequential steps}}\left(\text{model TTFT}+\max_{\text{parallel batch}}\text{tool latency}\right), \qquad P(\text{task})=\prod_s P(\text{call}_s)P(\text{recover}_s)
$$

Parallelism compresses latency to batch maxima; recovery probability per step rescues task success from per-call imperfection. Runtime design optimises both: schedule independent calls together, engineer recovery per error class.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Function calling in depth diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Model proposes calls</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Validate + authorise</tspan><tspan x="288" dy="16">batch</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Execute</tspan><tspan x="478" dy="16">parallel/sequential</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Recover errors</tspan><tspan x="668" dy="16">bounded</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Synthesise with</tspan><tspan x="858" dy="16">provenance</tspan></text></svg><figcaption>Function calling in depth — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): runtime hardening for support agent

Hypothetical: support agent task success 84%, p95 latency 9.2s. Trajectory analysis: dependent calls wrongly parallelised (stale arguments) 5% of tasks; verbose tool results averaging 4,800 tokens/step inflating cost and rot; error recovery absent — first tool error ends task in 7%; selection confusion between two overlapping account tools. Fixes: dependency guidance in descriptions plus runtime sequencing for flagged tools; result shaping to ~700 tokens; structured errors with bounded corrective retries (recovery rate 71% of tool errors); merge overlapping tools. Success 84%→92.5%, p95 latency 9.2s→4.1s, cost/task −44%. Runtime and tool design, same model.

## Code sketch

```python
async def run_tool_batch(calls, user):
    results = {}
    for call in calls:
        validate_schema(call); authorise(call, user)     # untrusted input
    # parallel where independent, sequential where dependent
    outcomes = await gather_with_timeouts(calls, timeout_s=10)
    for call, outcome in outcomes.items():
        results[call.id] = outcome or structured_error(call, outcome)
    return results   # labelled per call; bounded recovery loop in caller
```

Validation/authorisation before execution, dependency-aware scheduling, per-call timeouts, labelled structured results.

## Trade-offs at a glance

| Runtime concern | Design | Metric |
|---|---|---|
| Parallel/dependent scheduling | Dependency flags, batch execution | Latency p95, stale-argument errors |
| Validation/authorisation | Schema + semantic + entitlement checks | Invalid/unauthorised call rate |
| Error recovery | Corrective retries, fallback, escalation | Recovery rate by error class |
| Result shaping | Compact provenance-marked returns | Tokens/step, synthesis accuracy |
| Choice control | Subsetting, forcing, disabling | Selection accuracy by turn type |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Selection/argument/parallel correctness | Call quality decomposition | Final-answer-only eval |
| Error-recovery rate by class | Runtime robustness | First-attempt success only |
| Tokens and latency per task distribution | Runtime economics | Mean cost hiding tails |
| Injection/unauthorised call block rate | Security boundary evidence | Happy-path tool evals |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Selection/argument/parallel correctness, Error-recovery rate by class, Tokens and latency per task distribution watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Executing unvalidated model output.** Security and correctness breach. Validation/authorisation runtime always.
- **Wrongly parallelised dependent calls.** Stale arguments, wrong synthesis. Dependency design and evals.
- **Verbose results rotting context.** Cost and distraction. Shaping with provenance.
- **No recovery design.** First error ends task. Bounded corrective loops, fallbacks.
- **Provider format assumptions.** Model swap breaks tool use. Abstraction plus per-provider evals.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse executing unvalidated model output in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Spec tool runtime: validation, authorisation, scheduling, recovery, accounting in PRD.
- Require trajectory evals including failure injection and adversarial cases.
- Budget tokens/latency per task class with tail alerts.
- Design streaming/progress UX for consequential tool actions with cancellation.
- Maintain provider abstraction and per-provider tool-use regression suites.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Instrument trajectory logging: calls, arguments, results, errors, cost.
2. Golden tool-use evals: selection, arguments, parallelism, recovery, injection.
3. Harden runtime: validation, scheduling, shaping, bounded recovery.
4. Latency/cost optimisation by segment; tail budgets.
5. Regression-gate tool/model changes; production trajectory sampling.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Selection/argument/parallel correctness, Error-recovery rate by class, Tokens and latency per task distribution by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: Parallel function calling design?** A: Independent calls batch for latency with per-call timeouts and labelled results; dependent calls sequence. Eval over/under-parallelisation patterns.

**Q2: Error recovery in tool use?** A: Structured instructive errors, bounded corrective retries, alternative tools, clarification/escalation; recovery rate measured by error class.

**Q3: Function-calling evaluation?** A: Trajectory scoring: selection, argument exactness, parallelism correctness, recovery, refusal/clarification, injection resistance — not final answer alone.

**Q4: Provider portability?** A: Abstraction layer over formats/semantics plus per-provider regression suites; tool behaviour varies by model.

## Practice problems (with solutions)

**P1.** Three independent tools 400/600/900ms. Parallel vs sequential latency? **Solution:** Parallel ~900ms batch max vs 1,900ms sequential, plus model time.

**P2.** Per-call success 94%, recovery rescues 70% of failures, 4 calls. Task success approx? **Solution:** Effective per call $0.94+0.06\times0.7=0.982$; task $0.982^4\approx93\%$.

**P3.** Tool results 4,800 tokens/step, 5 steps. Context/cost concern? **Solution:** 24k tokens of results alone, re-sent each step — shape results, summarise state.

**P4.** Model calls tools on conversational turns unnecessarily. Controls? **Solution:** Tool choice settings, subsetting by turn intent, descriptions with when-not-to-use, eval by turn type.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Model proposes calls → Validate + authorise batch → Execute parallel/sequential → Recover errors bounded → Synthesise with provenance — naming the metric watched at each stage (Selection/argument/parallel correctness, Error-recovery rate by class, Tokens and latency per task distribution), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for function calling in depth on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for function calling in depth from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about function calling in depth to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Runtime is the product: validation, scheduling, recovery, accounting.
- Selection, arguments, parallelism, recovery measured separately.
- Structured errors + bounded retries rescue task success.
- Shape results; verbosity is cost and rot.
- Adversarial/failure-injected evals, not happy paths only.

## Sources

- OpenAI, Function calling documentation — https://platform.openai.com/docs/guides/function-calling
- Anthropic, Tool use documentation — https://docs.anthropic.com/en/docs/build-with-claude/tool-use
- Anthropic, Building effective agents — https://www.anthropic.com/engineering/building-effective-agents
- Schick et al., Toolformer (2023) — https://arxiv.org/abs/2302.04761
- Model Context Protocol specification — https://modelcontextprotocol.io/
