---
title: TAG / table-augmented & text-to-SQL: structured data questions done safely
group: Latest — Dec 2026 update
order: 359
---

# TAG / table-augmented & text-to-SQL: structured data questions done safely

Table-augmented generation (TAG) and text-to-SQL systems answer questions over structured data by generating queries — SQL or semantic-layer metric calls — executing them, and synthesising answers from results. The safe production form routes through a semantic layer or metrics store: certified metric definitions, governed joins and row-level permissions, so the model composes approved building blocks instead of inventing SQL against raw tables. The product promise is self-serve analytics; the product risk is confident, silent numeric wrongness.

**Version check (December 2026).** TAG from Biswal et al., Text2SQL Is Not Enough (arXiv 2408.14717, 2024): query synthesis, execution and answer generation unifying text-to-SQL and RAG over databases, including semantic reasoning beyond relational algebra.

Retrieval is no longer one technique with a vector database attached. By late 2026 the design space spans hybrid lexical-plus-dense search, graph and schema-constrained reasoning, cache-preloaded corpora, personal memory, table and API augmentation, and agentic search that plans its own retrieval — each fixing a different failure of naive chunk-and-embed RAG and each importing a different operational burden. The PM skill is matching the knowledge architecture to the question type, freshness, permission model and cost envelope, then proving the match with retrieval and answer evals rather than demos.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="TAG / table-augmented &amp; text-to-SQL: structured data questions done safely flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Question</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Synthesise</tspan><tspan x="240" dy="15">query</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Execute safely</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Explain result</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: TAG and text-to-SQL answer structured questions by synthesising and executing queries under safety controls. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Asking a language model to eyeball a spreadsheet and report totals is asking for plausible arithmetic. Asking it to write a query that a database executes is delegating arithmetic to a machine that cannot hallucinate sums — but the query itself can be wrong in ways that still return a clean-looking number: wrong join, wrong filter, wrong definition of "active user", duplicated rows from a many-to-many join. The number arrives with no visible uncertainty. That is why the craft is not query generation; it is constraining, previewing and validating queries so wrongness becomes visible before decisions do.

Separate four questions that demos blur together: is the right evidence in the corpus, can the retriever find it, does the generator use it faithfully, and is the user allowed to see it? Each has a different fix and a different metric. Architectures in this family differ in where they spend computation — at indexing time, at query time, or in a cache — and in what structure they impose on knowledge before the model ever sees it.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Question classes

Relational questions suit SQL; semantic questions need model judgment over rows; hybrid questions need both. Routing by class decides architecture.

### Schema grounding

Tables, columns, joins, metrics definitions and semantic layers presented to the model; ambiguous business terms resolved against governed definitions.

### Query synthesis

SQL or semantic-operator generation with validation, dry-run cost estimation and repair loops on errors.

### Execution safety

Read-only credentials, row-level security, query timeouts, result caps and PII controls. Generated SQL is untrusted code.

### Answer explanation

Show query logic, filters and caveats in user language; numbers without provenance do not survive finance review.

### Evaluation

Execution accuracy on golden questions, result correctness, safety tests for injection and runaway queries.

## 3. How it works, formally

Pipeline: schema/metric retrieval (relevant tables, certified metrics, definitions), query generation, static validation (parse, permission check, cost estimate, allowed-table enforcement), optional user preview of the interpreted question and query, execution with row/time limits, result validation (sanity ranges, row counts, null rates), and answer synthesis citing the query and definitions used. Semantic layers shrink the model's freedom productively: it selects metrics and dimensions; the layer generates correct joins and filters.

```
query correctness = queries returning the intended result / total queries
silent error rate = wrong answers presented confidently / total answers
analyst override rate = answers corrected by analysts / answers reviewed
cost guardrail: estimated scanned rows/bytes <= per-query budget
permission rule: generated query inherits asker's row-level access, always
```

Ambiguity handling is a UX decision: "revenue last quarter" needs definition (booked vs recognised), timezone, and comparison basis. Good products show their interpretation ("Recognised revenue, Q3, excluding refunds — change?") rather than guessing silently. Evaluation needs golden question sets with verified results, sliced by complexity: single-metric lookups, joins, time comparisons, cohort logic. Execution accuracy on benchmarks overstates production readiness if definitions and permissions are ungoverned.

The quantitative core can be written compactly:

$$
\text{Trustworthy answer} = P(\text{correct query}) \times P(\text{safe execution}) \times P(\text{faithful explanation})
$$

Each term fails differently: wrong joins, unsafe scans, explanations that overclaim. Golden-question execution accuracy plus safety suites measure the product of terms.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Operate the semantic layer as a governed product: metric definitions have owners, changes are versioned and announced, and deprecated metrics are removed rather than left to confuse generation. Log every generated query with its interpretation, result size and user corrections; correction patterns are the backlog for definition and prompt improvements. Audit permission inheritance with test users across roles, because a single over-privileged service account undoes the governance story. Review silent-error discoveries in a blameless forum with analysts — each one should become a golden-set case and, where possible, a validation rule.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a sales-analytics assistant. V1 generates raw SQL over warehouse tables: 71% query correctness on golden set, and the failures are silent — a many-to-many join inflates pipeline numbers 3× in one executive answer. V2 routes through the semantic layer (certified metrics: pipeline, bookings, churn), shows interpretation preview, enforces row-level permissions and scan budgets, and validates results against expected ranges. Hypothetical result: correctness 92%, silent error rate under 1%, analyst override rate 4% and falling as definitions improve, median latency 6s. The remaining errors are mostly ambiguous questions, now surfaced as clarifications instead of wrong numbers.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: 'Which retail customers grew revenue last quarter?' needs semantic classification of retail plus aggregation. Pure text-to-SQL fails the classification; TAG-style synthesis combines semantic filter with SQL aggregation and explains both steps. Golden-set execution accuracy rises from 61% to 83% on hybrid questions (teaching numbers) while safety controls cap scan cost.

## 5. Code and artefacts

```python
def answer_structured(question, user, db):
    plan = synthesise(question, schema=db.semantic_layer(user))
    sql = validate_readonly(plan.sql)          # no writes, no DDL
    if estimate_cost(sql) > user.query_budget:
        return ask_to_narrow(question)
    rows = db.execute(sql, row_security=user, timeout_s=30)
    return explain(question, plan, rows)       # logic + caveats shown
```

Read-only validation, cost estimation, row-level security and explanation as pipeline stages. Semantic layer definitions are product assets: governed metrics prevent every query inventing revenue.

## 6. Options, comparisons and trade-offs

| Approach | Flexibility | Correctness | Governance | Fits |
|---|---|---|---|---|
| Raw text-to-SQL | Highest | Lowest, silent errors | Weak | Exploration, analysts |
| Semantic-layer queries | Bounded by metrics | High | Strong | Business self-serve |
| Prebuilt dashboards | Fixed questions | Highest | Strong | Recurring reporting |
| RAG over reports | Narrative answers | Stale numbers | Medium | Documented analysis |
| Analyst in loop | Full | Highest | Strong | High-stakes decisions |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Silent numeric errors:** wrong join/filter returns a clean, wrong number with no uncertainty signal.
- **Definition drift:** "active user" computed three ways across answers; trust evaporates.
- **Permission leakage:** generated query runs with service-account access beyond the asker's rights.
- **Cost blowouts:** unfiltered scans over huge tables; no estimate or budget enforcement.
- **Ambiguity guessing:** silently choosing definitions/timezones users would have corrected if shown.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Invest in semantic layer and golden questions with data teams; gate launches on execution accuracy and safety suites. Position explanation UX as the trust feature for finance and operations buyers.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Execution accuracy on golden questions | Correctness | By question class |
| Unsafe query block rate | Safety | Injection and write attempts |
| Query cost and timeout rate | Operational safety | Budgets per user tier |
| Explanation audit pass rate | Trust | Finance-reviewed samples |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: monitor retrieval recall, faithfulness, freshness lag and permission tests continuously; review unanswered-question clusters with content owners monthly; and re-run architecture ablations when corpus, embedding model or question mix changes materially. Knowledge products rot from the corpus inward, so freshness and gap analytics deserve the same meeting time as answer quality.

Decision checklist for this topic:

- Verify execution accuracy on golden questions — correctness; enforce: by question class.
- Verify unsafe query block rate — safety; enforce: injection and write attempts.
- Verify query cost and timeout rate — operational safety; enforce: budgets per user tier.
- Verify explanation audit pass rate — trust; enforce: finance-reviewed samples.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Text-to-SQL or TAG-style hybrid?**

Model answer: Pure relational questions: text-to-SQL with semantic layer. Semantic classification or reasoning over rows: TAG-style synthesis combining model operators with database execution.

Follow-up to expect: Routing signal? Question class analysis on golden set.

**Q2. Generated SQL safety controls?**

Model answer: Read-only credentials, validation, row-level security, cost estimation, timeouts, result caps and audit. Treat generated SQL as untrusted code.

Follow-up to expect: Injection via question text? Parameterisation and schema-constrained generation.

### Rapid-fire follow-ups

**Q: How do you make text-to-SQL safe for executives?** A: Semantic layer with certified metrics, interpretation preview, permission inheritance, result validation, and query citation with every answer.

**Q: Raw SQL versus semantic layer?** A: Raw for analyst exploration; semantic layer for business users, where correctness and definition consistency outweigh flexibility.

**Q: How do you evaluate correctness?** A: Golden questions with verified results sliced by complexity; measure silent error rate and analyst overrides, not just execution success.

**Q: What about ambiguous questions?** A: Show the interpretation and offer one-tap correction; clarify proactively when definitions materially change the answer.

**Q: How do you control warehouse cost?** A: Pre-execution estimates, scan budgets, result caching, and query timeouts with graceful explanation.

## 10. Practice problems with solutions

**Problem 1.** 'Top products by margin' with governed margin definition. Requirement?

Solution: Semantic layer metric definition used in synthesis; no invented formula.

**Problem 2.** Query scans full warehouse. Controls?

Solution: Cost estimation, budget, ask-to-narrow UX, partition filters required.

**Problem 3.** Result correct, explanation invents reason. Term failed?

Solution: Faithful explanation; constrain explanation to query logic and rows.

## 11. Cheat sheet

- Delegate arithmetic to the database; constrain query generation with a semantic layer.
- Certified metrics end definition drift; permissions inherit from the asker.
- Preview interpretations; validate results; cite query and definitions.
- Silent wrong numbers are the enemy — measure silent error rate.
- Golden-question evals sliced by complexity before launch.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Question classes, Schema grounding, Query synthesis, Execution safety, Answer explanation, Evaluation); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Biswal et al., Text2SQL Is Not Enough: Unifying AI and Databases with TAG: [https://arxiv.org/abs/2408.14717](https://arxiv.org/abs/2408.14717)
- Yu et al., Spider: A Large-Scale Human-Labeled Dataset for Text-to-SQL: [https://arxiv.org/abs/1809.08887](https://arxiv.org/abs/1809.08887)
- Anthropic, Building Effective Agents: [https://www.anthropic.com/engineering/building-effective-agents](https://www.anthropic.com/engineering/building-effective-agents)
