---
title: Tool design: contracts, schemas, idempotency, least privilege
group: TRACK B — AI Product Management (core to frontier)
order: 148
---
# Tool design: contracts, schemas, idempotency, least privilege
> Designing tools models use safely: contracts, error semantics, idempotency, authority. Split: 0148a–0148b.
## Thesis: what this is and why it decides products

Tool design is API design for a probabilistic caller: contracts precise enough for correct selection and arguments, schemas that prevent invalid calls, idempotency that makes retries safe, error semantics that enable recovery, and least-privilege authority that bounds misuse. Poor tool design manifests as wrong-tool selection, hallucinated arguments, duplicate side effects, and security incidents — all blamed on the model. Excellent tool design is invisible: models call correctly, errors self-correct, retries are safe, blast radius is bounded. Split pages 0148a–0148b cover contracts/schemas and idempotency/error-handling/least-privilege in depth.

## Core concepts, in the order you should reason about them

### 1. Tool contracts

Name, purpose, when to use/not use, argument semantics with units/examples, return shape, error classes, side effects, authority required. Contract written for model consumption and human review; versioned in behaviour bundle. Ambiguous contracts guarantee selection/argument errors.

### 2. Schema design

Typed parameters, enums over free text, required vs optional with defaults, constraints (ranges, patterns), additionalProperties closed. Identity/context injected by code, never parameters. Schema strictness prevents invalid calls by construction where constrained decoding applies.

### 3. Tool granularity and count

Too coarse: model cannot express needed action. Too fine: selection confusion, multi-call overhead. Curate toolsets per task, route subsets, merge overlapping tools. Selection accuracy measured as toolset grows; dozens of tools need tool-search/retrieval patterns.

### 4. Idempotency and safe retries

Write tools accept idempotency keys; duplicate calls return original result without duplicate effects. Read tools naturally idempotent. Retry policies distinguish safe (idempotent) from dangerous (non-idempotent writes) — status-check before retrying writes.

### 5. Error handling semantics

Structured errors: class (validation, not-found, unauthorised, rate-limit, unavailable), message, corrective guidance, retryability. Errors are observations the model acts on; instructive errors enable self-correction, exception dumps cause loops/fabrication.

### 6. Least privilege and authority tiers

Read vs write vs irreversible tiers; scoped credentials per tool; amount/recipient limits; approval gates for high-impact actions; sandboxing for code execution. Blast radius of fully manipulated model designed to be acceptable.

### 7. Return value shaping

Compact, task-relevant fields, units/timestamps/provenance, pagination bounds, untrusted content delimited. Verbose returns rot context and invite synthesis errors; shaped returns are accuracy features.

### 8. Tool evaluation

Selection accuracy, argument validity, error-recovery rate, task completion per toolset version. Golden tool-use cases including adversarial arguments and injection attempts. Tool changes regression-gated like prompt changes.

## The mathematics that matters

$$
\text{tool risk}=P(\text{misuse})\times \text{blast radius}, \qquad P(\text{correct call})=P(\text{selection})\times P(\text{arguments}\mid\text{selection})
$$

Reduce risk by lowering misuse probability (contracts, schemas, validation) and blast radius (least privilege, gates, idempotency) — both factors are design variables. Selection and argument accuracy measured separately localise contract vs schema fixes.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Tool design: contracts, schemas, idempotency, least privilege diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Write tool contracts</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Schema + validation</tspan><tspan x="288" dy="16">layer</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Idempotency + error</tspan><tspan x="478" dy="16">semantics</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Least-privilege</tspan><tspan x="668" dy="16">authority tiers</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Tool-use evaluation</tspan><tspan x="858" dy="16">gates</tspan></text></svg><figcaption>Tool design: contracts, schemas, idempotency, least privilege — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): payments tool redesign

Hypothetical: agent with generic execute_payment(amount, recipient, note) tool: selection fine, argument errors 6% (currency/unit confusion), duplicate payments on retry in drills, injection test achieves unauthorised recipient change. Redesign: separate prepare_payment (validates, returns confirmation summary with fees/limits) and confirm_payment (idempotency key, approval gate above threshold, recipient allowlist from account records — model cannot introduce new recipients), amounts as integer minor units with currency enum, structured errors. Drills: argument errors 0.4%, duplicates zero, injection blocked at allowlist/gate. Tool design converted a dangerous capability into a governable product feature.

## Code sketch

```python
@tool(scope="payments:prepare", idempotent=True)
def prepare_payment(amount_minor: int, currency: Literal["INR","SGD","USD"],
                    recipient_id: str) -> dict:
    """Validate a payment and return confirmation summary. Does NOT move money.
    recipient_id must be an existing saved recipient. Amount in minor units."""
    assert recipient_id in saved_recipients(user.id)   # allowlist in code
    assert 0 < amount_minor <= user.payment_limit
    return {"summary": ..., "confirmation_token": token, "fees": ...}
# confirm_payment(token, idempotency_key) gated by user approval.
```

Prepare/confirm separation, allowlists, minor-unit amounts, enum currency, idempotency, approval gates: blast radius engineered down.

## Trade-offs at a glance

| Design element | Prevents | Metric |
|---|---|---|
| Precise contracts/descriptions | Wrong-tool selection | Selection accuracy |
| Strict schemas/enums | Invalid arguments | Argument validity rate |
| Idempotency keys | Duplicate side effects | Duplicate-effect incidents = 0 |
| Structured instructive errors | Loops, fabrication | Error-recovery rate |
| Least privilege + gates | Manipulated irreversible actions | Red-team blast radius |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Selection + argument accuracy separately | Contract vs schema localisation | End-task success only |
| Error-recovery rate | Error semantics quality | First-call success only |
| Duplicate-effect incidents | Idempotency correctness | Retry rate without effect audit |
| Unauthorised-action red-team rate | Authority design | Happy-path tool testing |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Selection + argument accuracy separately, Error-recovery rate, Duplicate-effect incidents watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Generic powerful tools.** Blast radius unbounded. Task-scoped tools, prepare/confirm separation.
- **Model-supplied identity/recipients.** Injection becomes fraud. Allowlists and identity in code.
- **Non-idempotent writes with retries.** Duplicate payments/actions. Idempotency keys, status checks.
- **Exception-dump errors.** Loops and fabrication. Structured instructive errors.
- **Tool sprawl.** Selection confusion. Curate subsets, measure selection accuracy.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse generic powerful tools in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Review tool contracts with security as PRD artefacts; tier authority read/write/irreversible.
- Mandate idempotency, allowlists, approval gates for state-changing tools.
- Require selection/argument/error-recovery evals and injection red-teams for toolsets.
- Version tool contracts in behaviour bundle; regression-gate changes.
- Design return shaping and provenance as accuracy/security features.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Inventory actions; tier by authority and reversibility.
2. Write contracts/schemas; validation and shaping layers.
3. Idempotency, error semantics, approval gates.
4. Golden tool-use evals plus adversarial/injection suites.
5. Monitor selection/argument/recovery metrics; iterate contracts.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Selection + argument accuracy separately, Error-recovery rate, Duplicate-effect incidents by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: Tool design principles for agents?** A: Precise contracts, strict schemas, idempotency, instructive errors, least privilege with gates, shaped returns — API design for probabilistic callers.

**Q2: Idempotency in agent tools?** A: Keys deduplicate retries so duplicate calls have single effect; status-check before retrying writes; drills verify zero duplicates.

**Q3: Least privilege design?** A: Scoped credentials per tool, read/write/irreversible tiers, limits/allowlists, approval gates; blast radius of manipulated model bounded by construction.

**Q4: Tool selection accuracy dropping?** A: Curate subsets per task, sharpen when-not-to-use descriptions, merge overlaps, measure selection explicitly.

## Practice problems (with solutions)

**P1.** Selection 98%, argument validity 92%. Correct-call rate and fix priority? **Solution:** $0.98\times0.92\approx90.2\%$; schema/argument design is the lever.

**P2.** Retry after timeout on payment tool. Safe design? **Solution:** Idempotency key plus status query; never blind-retry non-idempotent writes.

**P3.** Model invents recipient from email content. Controls? **Solution:** Saved-recipient allowlist in code, prepare/confirm with user approval, injection evals.

**P4.** 40 tools, selection accuracy 84%. Interventions? **Solution:** Task-based subsets/tool retrieval, contract sharpening, merge overlaps; re-measure.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Write tool contracts → Schema + validation layer → Idempotency + error semantics → Least-privilege authority tiers → Tool-use evaluation gates — naming the metric watched at each stage (Selection + argument accuracy separately, Error-recovery rate, Duplicate-effect incidents), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for tool design: contracts, schemas, idempotency, least privilege on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for tool design: contracts, schemas, idempotency, least privilege from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about tool design: contracts, schemas, idempotency, least privilege to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Tools are APIs for probabilistic callers; contracts decide correctness.
- Schemas prevent invalid calls; validation enforces authority.
- Idempotency makes retries safe; gates bound blast radius.
- Instructive structured errors enable self-correction.
- Selection/argument/recovery measured separately.

## Sources

- Anthropic, Building effective agents — https://www.anthropic.com/engineering/building-effective-agents
- OpenAI, Function calling documentation — https://platform.openai.com/docs/guides/function-calling
- Anthropic, Tool use documentation — https://docs.anthropic.com/en/docs/build-with-claude/tool-use
- Model Context Protocol specification — https://modelcontextprotocol.io/
- OWASP Top 10 for LLM Applications — https://owasp.org/www-project-top-10-for-large-language-model-applications/
