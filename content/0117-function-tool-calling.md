---
title: Function / tool calling
group: TRACK B — AI Product Management (core to frontier)
order: 117
---
# Function / tool calling
> Models propose, code disposes: tool schemas, execution loops, and authority boundaries. Deep dive: 0149.
## Thesis: what this is and why it decides products

Tool calling lets a model request actions — query a database, call an API, run code — by emitting structured calls that your code validates, authorises, executes, and returns as results. It is the bridge from language to state, and therefore where AI products gain real capability and real risk. The governing principle: the model proposes, deterministic code disposes. Permissions, parameter validation, idempotency, and audit live in your code, never in the prompt. This page covers the mechanism and product design; page 0149 goes deep on contracts, error handling, and evaluation of tool use at scale.

## Core concepts, in the order you should reason about them

### 1. The call loop

You declare tools with names, descriptions, and JSON Schemas; the model either answers or emits one or more tool calls with arguments; your code executes and appends results; the model continues until it answers or hits step/cost caps. Every iteration re-sends growing context — tool loops are token multipliers, so step caps and result-size limits are product requirements.

### 2. Tool descriptions as interface design

The model chooses tools from names and descriptions: write them like API docs for a smart but literal colleague — purpose, when to use, when not to, argument semantics, units, examples. Overlapping tools confuse selection; too many tools (dozens) degrade choice accuracy. Curate toolsets per task, route to subsets, and eval selection accuracy explicitly.

### 3. Argument accuracy and validation

Models hallucinate arguments: wrong IDs, invented enum values, stale dates. Validate every argument in code — types, ranges, existence, ownership by the authenticated user — and return structured errors the model can correct. Never execute raw model output against production systems; the validation layer is the security boundary.

### 4. Authority and least privilege

Tools execute with scoped credentials: read-only where possible, per-user authorisation checks, amount limits, approval gates for irreversible actions. Prompt injection through tool results or retrieved content must not be able to widen authority — enforcement in code, not instructions. Design the blast radius of a fully manipulated model and make it acceptable.

### 5. Parallel calls and dependencies

Models can emit parallel calls for independent lookups, cutting latency; dependent calls must sequence. Your runtime should execute independent calls concurrently with timeouts, handle partial failure, and return per-call results clearly labelled. Ambiguity about which result answers which call is a common source of confident wrong synthesis.

### 6. Tool results as context

Results consume context and can rot it: huge JSON payloads, irrelevant fields, stale caches. Shape results for the model — summarise, paginate, include provenance and timestamps, mark untrusted content as data. Result design is context engineering with security consequences.

### 7. Error handling the model can use

Return errors as structured, instructive results ('card_id not found; ask user to confirm last 4 digits') rather than exceptions or silence. Bounded retries, fallback tools, and escalation paths prevent loops. Log every call, argument set, result, and latency for audit and eval mining.

## The mathematics that matters

$$
\text{cost/task}\approx\sum_{s=1}^{S}\left(p_{\text{in}}T_{\text{in},s}+p_{\text{out}}T_{\text{out},s}\right), \qquad P(\text{task success})\approx\prod_{s=1}^{S}P(\text{correct call}_s)
$$

Each step $s$ re-sends accumulated context, so cost grows superlinearly with steps when results are verbose; success probability multiplies across steps, so per-call accuracy must be high or verified. Both equations argue for fewer, better-designed tools, compact results, step caps, and verification at state-changing steps.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Function / tool calling diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Model proposes call</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Validate + authorise</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Execute tool</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Return shaped result</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Answer or next step</tspan></text></svg><figcaption>Function / tool calling — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): balance-and-transactions assistant

Hypothetical: user asks 'Can I afford the EMI due Friday?' Model calls get_balance and get_scheduled_debits in parallel, then computes headroom. Design choices that decide success: tools scoped to the authenticated user (model cannot supply another customer ID — it is injected by code, not an argument); amounts returned with currency and as-of timestamps; scheduled debits include pending holds; a calculator tool does arithmetic instead of the model. Eval on 800 golden cases: correct tool selection 98%, argument validity after code validation 100% (invalid rejected and corrected), final answer accuracy 96.5%, mean 2.3 steps, cost USD 0.011/task. Remove the calculator and answer accuracy falls to 91% on arithmetic slips; remove timestamping and stale-balance errors appear. Tool design details are accuracy features.

## Code sketch

```python
TOOLS = [{"type":"function","function":{
  "name":"get_balance",
  "description":"Current cleared balance for the authenticated user. "
                "Use for affordability questions; returns amount, currency, as_of.",
  "parameters":{"type":"object","properties":{},  # no user_id: injected by code
                "additionalProperties":False}}}]
def execute(call, user):
    assert call.name in ALLOWED[user.role]          # least privilege
    args = validate(call.arguments)                  # types, ranges, enums
    return shape_result(backend.get_balance(user.id), provenance=True)
```

Note what the model cannot do: name another user, exceed its tool allowlist, or pass unvalidated arguments. Authority is architectural. Descriptions tell the model when to call; code decides whether the call happens.

## Trade-offs at a glance

| Design choice | Gain | Risk if neglected |
|---|---|---|
| User identity injected by code | No cross-user access | Model-supplied IDs → data leakage |
| Compact shaped results | Context economy, less rot | Verbose payloads → cost, distraction |
| Structured instructive errors | Model self-corrects | Loops, silent failure |
| Step/cost caps | Bounded spend and latency | Runaway agent loops |
| Approval gates on writes | Reversibility, audit | Irreversible manipulated actions |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Tool selection accuracy | Correct tool chosen per golden case | Aggregate task success hides selection vs argument errors |
| Argument validity rate | Calls passing validation first try | Retries mask prompt/schema defects |
| Steps and cost per task | Distribution, not mean | Tail loops dominate spend |
| Task success with grounded synthesis | Final answer correct given tool results | Correct calls, wrong synthesis still fails users |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Tool selection accuracy, Argument validity rate, Steps and cost per task watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Model-supplied identity or authority.** Prompt injection becomes data breach. Inject identity in code; authorise every call server-side.
- **Tool sprawl.** Dozens of overlapping tools degrade selection. Curate per task; route to subsets; eval selection.
- **Verbose raw results.** Context rot and cost explosion. Shape, summarise, paginate, timestamp results.
- **Silent or exception errors.** Model loops or fabricates around failure. Structured instructive errors with bounded retries.
- **No step/cost caps.** Loops burn budget and latency. Caps with graceful degradation are launch requirements.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse model-supplied identity or authority in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Write tool contracts (purpose, arguments, errors, authority) as PRD artefacts reviewed with security.
- Spec step caps, cost budgets, timeouts, and approval gates per tool class: read vs write vs irreversible.
- Require tool-selection and argument-accuracy evals separately from end-task success.
- Design result shaping and provenance display; users should see what the answer is based on.
- Log calls for audit; mine logs for new golden cases and tool-design fixes.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Inventory actions; classify read/write/irreversible and authority needed.
2. Design minimal toolset with precise descriptions and schemas.
3. Implement validation, authorisation, shaping, caps, logging in code.
4. Eval selection, arguments, synthesis separately on golden cases.
5. Red-team injection through results and retrieved content before launch.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Tool selection accuracy, Argument validity rate, Steps and cost per task by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: How does function calling work?** A: Tools are declared with schemas; the model emits structured calls; your code validates, authorises, executes, and returns results; the loop repeats until answer or caps. Model proposes, code disposes.

**Q2: How do you prevent tool misuse via prompt injection?** A: Least-privilege scoped credentials, identity injected by code, argument validation, approval gates on irreversible actions, untrusted results treated as data. Enforcement in code, never prompt instructions.

**Q3: Tool selection accuracy is dropping as you add tools. Fixes?** A: Curate and route tool subsets per task, sharpen descriptions with when-not-to-use, merge overlapping tools, eval selection explicitly.

**Q4: Why do tool loops get expensive?** A: Each step re-sends growing context including verbose results; cost is superlinear in steps. Compact results, step caps, caching, fewer calls.

## Practice problems (with solutions)

**P1.** Per-call accuracy 97%, 5-step task, no verification. Success ceiling? **Solution:** $0.97^5\approx86\%$ — add verification or reduce steps.

**P2.** Mean steps 2.3, p95 steps 9. Product concern? **Solution:** Tail drives cost/latency; cap steps, investigate looping cases, add progress UX or async.

**P3.** Model calls get_balance with another user's ID from a pasted email. Defence? **Solution:** Identity injected by code, not an argument; server-side authorisation rejects cross-user access regardless of prompt.

**P4.** Tool returns 40k tokens of JSON. Fixes? **Solution:** Shape/summarise server-side, paginate, return only fields the task needs with provenance.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Model proposes call → Validate + authorise → Execute tool → Return shaped result → Answer or next step — naming the metric watched at each stage (Tool selection accuracy, Argument validity rate, Steps and cost per task), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for function / tool calling on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for function / tool calling from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about function / tool calling to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Model proposes, code validates/authorises/executes.
- Identity and authority injected by code, never model arguments.
- Descriptions are interface design; curate toolsets.
- Compact, timestamped, provenance-marked results.
- Step/cost caps and structured errors prevent loops.

## Sources

- OpenAI, Function calling documentation — https://platform.openai.com/docs/guides/function-calling
- Anthropic, Tool use documentation — https://docs.anthropic.com/en/docs/build-with-claude/tool-use
- Schick et al., Toolformer (2023) — https://arxiv.org/abs/2302.04761
- Yao et al., ReAct (2022) — https://arxiv.org/abs/2210.03629
- Anthropic, Building effective agents — https://www.anthropic.com/engineering/building-effective-agents
