---
title: Live data: tools and APIs
group: TRACK B — AI Product Management (core to frontier)
order: 143
---
# Live data: tools and APIs
> Fresh state through tools: API design for models, authorisation, caching, and failure handling.
## Thesis: what this is and why it decides products

Live data — balances, prices, availability, order status, rates — must come from systems of record at query time through tools/APIs, never from model memory or indexed snapshots. Tool-mediated access gives freshness, authorisation, audit, and exact values; it also introduces latency, API reliability, rate limits, and integration maintenance as product concerns. Designing APIs for model consumption differs from human-developer APIs: compact shaped results, instructive errors, idempotency, and least-privilege scopes. The architecture decision per data type: static knowledge retrieves, live state tools, behaviour tunes — mixing these up creates staleness, leakage, and wrong-number incidents.

## Core concepts, in the order you should reason about them

### 1. Freshness requirements by data type

Classify data by staleness tolerance: reference rates (seconds), balances (real-time), policy documents (versioned), product catalogue (minutes/hours). Freshness class decides tool vs cache vs index, with as-of timestamps surfaced to users for consequential values.

### 2. API design for model consumers

Endpoints scoped to tasks, compact responses with only needed fields, units/currency explicit, timestamps and provenance included, pagination bounded. Verbose legacy APIs rot context and invite synthesis errors; shaping layer between enterprise APIs and model is standard.

### 3. Authorisation and scoping

Tools execute with authenticated user entitlements, least-privilege scopes, amount/action limits. Read tools separated from write tools; writes gated by confirmation/approval and idempotency keys. Model never supplies identity or widens scope.

### 4. Reliability: timeouts, retries, fallbacks

API latency tails, rate limits, partial outages: timeouts per tool, bounded retries with backoff for idempotent reads, circuit breakers, graceful degradation ('live balance unavailable; last known as of… with warning' or escalate). Silent stale fallback is a defect.

### 5. Caching live data safely

Short-TTL caches for expensive/stable-enough data, keyed by user/entitlement and data version, invalidation on writes. Cache correctness audits; staleness indicators where cached values shown. Finance values default to no-cache or seconds-TTL with explicit as-of.

### 6. Error semantics models can act on

Structured errors distinguishing not-found, unauthorised, validation, rate-limit, unavailable — each with model-actionable guidance (clarify, retry later, escalate). Exception dumps and silent empties cause fabrication around failures.

### 7. Observability and audit

Log tool calls, arguments (redacted), results provenance, latency, errors per request. Audit trail answers 'where did this number come from' — regulatory and debugging necessity.

### 8. API versioning and change management

Tool contracts versioned; backend changes regression-tested against golden tool-use cases; deprecation coordination. Model behaviour depends on tool descriptions/schemas — changes are behaviour-bundle changes.

## The mathematics that matters

$$
\text{staleness risk}=P(\text{data changed since fetch})\times C_{\text{stale decision}}, \qquad \text{tool latency budget}=\sum \text{critical-path tool p95}
$$

Cache/index decisions price staleness risk against latency/cost saving per data class. Tool latency on the critical path sums into user-perceived latency; parallelise independent calls and budget p95 per tool in surface SLOs.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Live data: tools and APIs diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Classify freshness</tspan><tspan x="98" dy="16">per data type</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Design shaped tool</tspan><tspan x="288" dy="16">APIs</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Authorise + scope</tspan><tspan x="478" dy="16">execution</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="72" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0"></tspan><tspan x="668" dy="16">Timeout/retry/fallback</tspan><tspan x="668" dy="16">policy</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Audit provenance +</tspan><tspan x="858" dy="16">as-of</tspan></text></svg><figcaption>Live data: tools and APIs — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): live balance with safe degradation

Hypothetical: assistant answers affordability using get_balance and get_scheduled_debits tools, shaped responses with currency/as-of, identity injected by code. API p95 latency 380ms each, parallelised; timeout 1.5s, one retry for idempotent reads. Outage drill: balance API down → assistant states live balance unavailable, offers last-known value from 2 hours ago clearly labelled stale, and human handoff; it does not estimate. Golden eval: numeric accuracy 99.2% (values templated from tool results), stale-value incidents zero, task success during simulated outage 81% via degradation path. Freshness, authorisation, and honest degradation — not model cleverness — make live-data answers trustworthy.

## Code sketch

```python
@tool(scope="accounts:read", idempotent=True, timeout_s=1.5)
def get_balance(user) -> dict:   # identity injected; model supplies no ids
    bal = core_banking.balance(user.id)
    return {"amount": str(bal.amount), "currency": bal.currency,
            "as_of": bal.timestamp.isoformat(), "source": "core_banking"}
# Errors structured: {"error": "unavailable", "retry_after_s": 30,
#                     "guidance": "tell user live balance is unavailable"}
```

Scoped, idempotent, timeout-bounded tool returning shaped, timestamped, provenance-marked values; structured errors with guidance.

## Trade-offs at a glance

| Data type | Access pattern | Staleness control |
|---|---|---|
| Balances/live state | Tool per query | As-of timestamp, no silent cache |
| Rates/prices | Tool or seconds-TTL cache | TTL + as-of display |
| Catalogue/reference | Cached/indexed with version | Invalidation on publish |
| Policy documents | Retrieval with version filters | Effective-date governance |
| Writes/actions | Gated tool + idempotency | Confirmation, approval, audit |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Numeric accuracy vs system of record | Live-data correctness | Fluency of explanation |
| Tool latency p95 / timeout rate | Surface SLO adherence | Mean API latency |
| Stale-value incident rate | Freshness discipline | Cache hit rate alone |
| Degradation-path success | Outage behaviour quality | Happy-path-only testing |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Numeric accuracy vs system of record, Tool latency p95 / timeout rate, Stale-value incident rate watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Indexing live state into RAG.** Guaranteed staleness, permission risk. Tools for state.
- **Silent stale fallback.** Old values presented as live. Label staleness or abstain/escalate.
- **Verbose legacy API responses.** Context rot, synthesis errors. Shaping layer with units/timestamps.
- **Model-supplied identity/scope.** Injection becomes data access. Identity injected, least privilege.
- **Unbounded retries/timeouts.** Latency cascades. Bounded, idempotency-aware policies.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse indexing live state into rag in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Classify data freshness and assign tool/cache/index pattern per class in PRD.
- Require shaped tool responses with units, timestamps, provenance; numbers templated from results.
- Spec timeout/retry/fallback and honest degradation behaviour; drill outages.
- Separate read/write tools; gate writes with confirmation, idempotency, audit.
- Version tool contracts in behaviour bundle; regression-test backend changes.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Inventory data types by freshness, sensitivity, authorisation.
2. Design shaped, scoped tools with structured errors.
3. Implement timeout/retry/circuit-breaker and degradation paths.
4. Golden evals: numeric accuracy, outage behaviour, injection resistance.
5. Audit logging and freshness dashboards in production.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Numeric accuracy vs system of record, Tool latency p95 / timeout rate, Stale-value incident rate by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: Live data via RAG index or tools?** A: Tools: freshness, authorisation, exact values, audit. Indexing live state guarantees staleness and permission risk.

**Q2: API design for models vs developers?** A: Task-scoped, compact shaped results, explicit units/timestamps/provenance, instructive structured errors, idempotency, least-privilege scopes.

**Q3: Tool API outage behaviour?** A: Honest degradation: state unavailability, label any stale value with as-of, offer handoff; never estimate live values.

**Q4: Caching live finance data?** A: Seconds-TTL at most with entitlement-scoped keys and as-of display; correctness audits; default no-cache for balances.

## Practice problems (with solutions)

**P1.** Balance API p95 900ms, debits 700ms, sequential vs parallel latency? **Solution:** Sequential ~1.6s critical path; parallel ~900ms — parallelise independent calls.

**P2.** Cache TTL 5 min on exchange rates, decisions cost-sensitive. Evaluate. **Solution:** Staleness risk priced: rate movement within TTL times decision cost; shorten TTL or fetch live with as-of.

**P3.** Tool returns 30k-token JSON. Fixes? **Solution:** Shaping layer: needed fields, units, timestamps, pagination bounds.

**P4.** Write tool retried after timeout, duplicate payment risk. Control? **Solution:** Idempotency keys, status-check before retry, confirmation gates.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Classify freshness per data type → Design shaped tool APIs → Authorise + scope execution → Timeout/retry/fallback policy → Audit provenance + as-of — naming the metric watched at each stage (Numeric accuracy vs system of record, Tool latency p95 / timeout rate, Stale-value incident rate), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for live data: tools and apis on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for live data: tools and apis from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about live data: tools and apis to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Live state via tools; static knowledge via retrieval.
- Shaped, timestamped, provenance-marked results; numbers templated.
- Identity injected, least privilege, read/write separation.
- Honest degradation beats silent staleness or estimation.
- Tool contracts versioned in behaviour bundle.

## Sources

- OpenAI, Function calling documentation — https://platform.openai.com/docs/guides/function-calling
- Anthropic, Tool use documentation — https://docs.anthropic.com/en/docs/build-with-claude/tool-use
- Anthropic, Building effective agents — https://www.anthropic.com/engineering/building-effective-agents
- OWASP Top 10 for LLM Applications — https://owasp.org/www-project-top-10-for-large-language-model-applications/
- Model Context Protocol specification — https://modelcontextprotocol.io/
