---
title: Structured data + LLM: text-to-SQL, semantic layers
group: TRACK B — AI Product Management (core to frontier)
order: 139
---
# Structured data + LLM: text-to-SQL, semantic layers
> Asking questions of databases safely: schema linking, semantic layers, validation, and governed metrics.
## Thesis: what this is and why it decides products

Business questions over structured data — revenue by segment, fraud rate trend, cohort retention — tempt text-to-SQL: let the LLM write queries. Raw text-to-SQL over production schemas fails on ambiguous definitions ('active user', 'revenue'), schema complexity, joins, and silent wrong answers that look precise. Semantic layers and metrics stores fix definitions centrally: governed metrics, dimensions, and joins defined once, queried by humans and LLMs alike. The mature architecture: LLM interprets intent and selects governed metrics/dimensions or drafts SQL within guardrails, deterministic layers validate and execute read-only with limits, results return with definitions and provenance. Numbers demand definition governance more than generation fluency.

## Core concepts, in the order you should reason about them

### 1. Text-to-SQL mechanics and failure modes

Schema linking (which tables/columns), join path selection, filter/aggregation correctness, dialect specifics. Errors are silent: plausible SQL, wrong grain, double-counted joins, timezone/filter mistakes. Execution accuracy on benchmarks overstates production reliability over messy schemas.

### 2. Semantic layers

Central definitions of metrics, dimensions, entities, and joins (dbt Semantic Layer, Cube, LookML-style modelling) exposed via APIs. LLM selects metrics/dimensions/filters; layer generates correct SQL. Definitions governed, versioned, tested — 'revenue' means one thing everywhere.

### 3. Metrics stores and governed KPIs

Predefined, owned metrics with owners, definitions, freshness, and quality checks. Assistant answers cite metric definitions and as-of timestamps. Ungoverned ad-hoc metrics from LLM SQL are how organisations get five revenue numbers.

### 4. Schema context engineering

Relevant schema subset retrieval, column descriptions, example queries, value dictionaries for categorical fields, join hints. Dumping entire warehouse schema into context rots and leaks; curated semantic context wins.

### 5. Validation and execution guardrails

Read-only credentials, query cost/time limits, row limits, SQL parsing/allowlisting (no DDL/DML), result sanity checks (ranges, row counts), dry-run cost estimation. Generated SQL is untrusted code executed under least privilege.

### 6. Result interpretation and provenance

LLM explains results with definitions, filters, time ranges, caveats; charts rendered by code from result data. Numbers in prose must match result set exactly — template values from data, do not let model retype figures.

### 7. Evaluation: execution accuracy and definition fidelity

Golden question sets with expected results (execution accuracy), definition-selection accuracy, refusal behaviour for ambiguous/ungoverned questions. Ambiguity handling — clarifying question versus assumed definition — is a product decision with eval coverage.

## The mathematics that matters

$$
P(\text{correct answer})=P(\text{intent})\times P(\text{definition})\times P(\text{query})\times P(\text{interpretation}), \qquad \text{semantic layer raises }P(\text{definition}),P(\text{query})\to\sim1
$$

Each factor multiplies; raw text-to-SQL gambles on all four. Semantic layers collapse definition and query-construction risk into governed code, leaving intent interpretation — where LLMs are strong — as the main variable. Architecture follows the multiplication.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Structured data + LLM: text-to-SQL, semantic layers diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Interpret intent</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Select governed</tspan><tspan x="288" dy="16">metrics</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Validate + execute</tspan><tspan x="478" dy="16">read-only</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Render results +</tspan><tspan x="668" dy="16">definitions</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Clarify if ambiguous</tspan></text></svg><figcaption>Structured data + LLM: text-to-SQL, semantic layers — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): metrics assistant with semantic layer

Hypothetical: finance team assistant over warehouse. Raw text-to-SQL pilot: execution accuracy 71% on 300 golden questions; failures dominated by definition ambiguity (gross vs net revenue), join double-counting, timezone boundaries. Semantic-layer redesign: 140 governed metrics with owners/definitions, LLM selects metric/dimensions/filters via structured output, layer generates SQL, read-only execution with cost limits, answers cite definitions and as-of time. Execution accuracy 94%, definition-selection accuracy 96%, ambiguous questions trigger clarification in 88% of labelled ambiguous cases. Remaining failures: intent misreading on novel questions — routed to analyst review queue that becomes new governed metrics. Governance, not generation, delivered trust.

## Code sketch

```python
# LLM selects governed metrics; semantic layer writes the SQL
selection = llm.structured(schema=MetricSelection, prompt=question)
# {metric: "net_revenue", dimensions: ["segment"], filters: {...}, grain: "month"}
assert selection.metric in GOVERNED_METRICS          # no invented metrics
sql = semantic_layer.compile(selection)              # tested joins/definitions
rows = warehouse.query(sql, readonly=True, max_rows=10_000, timeout_s=30)
answer = render(rows, definition=METRICS[selection.metric].definition,
                as_of=rows.freshness)                # numbers templated from data
```

Intent interpretation by LLM, definition and SQL by governed layer, execution least-privilege, numbers templated from results with definitions attached.

## Trade-offs at a glance

| Approach | Definition risk | Query risk | Flexibility |
|---|---|---|---|
| Raw text-to-SQL | High (ambiguous) | High (joins/grain) | Unbounded |
| Semantic layer selection | Governed | Compiled/tested | Within modelled metrics |
| Predefined reports + LLM narration | None | None | Low |
| Analyst-in-loop queue | Managed | Reviewed | High, slower |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Execution accuracy on golden questions | End-to-end correctness | SQL validity as proxy |
| Definition-selection accuracy | Governed metric choice | Assuming intent equals definition |
| Clarification correctness on ambiguous set | Ambiguity behaviour | Forced answering |
| Query cost/timeout rate | Execution guardrail load | Unbounded generated SQL |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Execution accuracy on golden questions, Definition-selection accuracy, Clarification correctness on ambiguous set watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Silent wrong numbers.** Plausible SQL, wrong grain/definitions. Semantic layer, golden execution evals.
- **Definition anarchy.** Five revenue numbers across teams. Governed metrics with owners.
- **Model retyping figures.** Prose numbers drift from results. Template values from data.
- **Unbounded generated SQL.** Cost blowouts, data exposure. Read-only, limits, allowlisting.
- **Schema dumping into context.** Rot and leakage. Curated semantic context retrieval.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse silent wrong numbers in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Fund semantic layer/metrics governance as the product; LLM interface is the thin layer.
- Require execution-accuracy golden sets and ambiguity behaviour in launch gates.
- Spec read-only execution, cost/row limits, and SQL allowlisting with data engineering/security.
- Answers must cite metric definitions, filters, and as-of freshness.
- Analyst review queue converts novel questions into governed metrics over time.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Inventory priority questions and metric definitions with owners.
2. Build semantic layer for governed metrics/dimensions/joins.
3. LLM metric-selection interface with clarification behaviour.
4. Execution guardrails and provenance rendering.
5. Golden execution evals; analyst queue for novel/ambiguous.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Execution accuracy on golden questions, Definition-selection accuracy, Clarification correctness on ambiguous set by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: Text-to-SQL risks in production?** A: Silent wrong answers: definition ambiguity, join double-counting, grain/timezone errors. Semantic layers govern definitions and compile tested SQL; LLM handles intent.

**Q2: What is a semantic layer?** A: Central governed definitions of metrics, dimensions, entities, joins exposed via API; queries select metrics, layer generates correct SQL consistently.

**Q3: Ambiguous question handling?** A: Clarify when definitions diverge materially; eval clarification correctness on labelled ambiguous sets.

**Q4: Execution safety?** A: Read-only credentials, cost/row/time limits, SQL allowlisting, sanity checks — generated SQL is untrusted code.

## Practice problems (with solutions)

**P1.** Intent 95%, definition 80%, query 85%, interpretation 98%. Correct-answer rate? **Solution:** $0.95\times0.80\times0.85\times0.98\approx63\%$ — definition/query governance is the lever.

**P2.** Join fan-out double-counts revenue. Semantic-layer prevention? **Solution:** Tested join paths with grain declarations; metrics defined at correct grain, compiled consistently.

**P3.** User asks ungoverned metric. Behaviour options? **Solution:** Clarify, offer nearest governed metric with definition, or analyst queue — never invent definition silently.

**P4.** Result rows 2M from generated query. Guardrails? **Solution:** Row/cost limits, aggregation enforcement, timeout, dry-run estimation before execution.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Interpret intent → Select governed metrics → Validate + execute read-only → Render results + definitions → Clarify if ambiguous — naming the metric watched at each stage (Execution accuracy on golden questions, Definition-selection accuracy, Clarification correctness on ambiguous set), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for structured data + llm: text-to-sql, semantic layers on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for structured data + llm: text-to-sql, semantic layers from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about structured data + llm: text-to-sql, semantic layers to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Numbers need definition governance more than generation fluency.
- LLM interprets intent; semantic layer defines and compiles.
- Execution accuracy on golden questions is the metric.
- Read-only, limited, allowlisted execution always.
- Cite definitions, filters, freshness with every answer.

## Sources

- dbt Semantic Layer documentation — https://docs.getdbt.com/docs/use-dbt-semantic-layer/dbt-sl
- Cube semantic layer documentation — https://cube.dev/docs/
- Yu et al., Spider text-to-SQL benchmark (2018) — https://arxiv.org/abs/1809.08887
- Li et al., BIRD benchmark (2023) — https://arxiv.org/abs/2305.03111
- OpenAI platform documentation — https://platform.openai.com/docs
