---
title: TAG / table-augmented & text-to-SQL: structured data questions done safely
group: Latest — Dec 2026 update
order: 359
---
# TAG / table-augmented & text-to-SQL: structured data questions done safely

## Definition

Table-augmented generation (TAG) and text-to-SQL systems answer questions over structured data by generating queries — SQL or semantic-layer metric calls — executing them, and synthesising answers from results. The safe production form routes through a semantic layer or metrics store: certified metric definitions, governed joins and row-level permissions, so the model composes approved building blocks instead of inventing SQL against raw tables. The product promise is self-serve analytics; the product risk is confident, silent numeric wrongness.

## Intuition

Asking a language model to eyeball a spreadsheet and report totals is asking for plausible arithmetic. Asking it to write a query that a database executes is delegating arithmetic to a machine that cannot hallucinate sums — but the query itself can be wrong in ways that still return a clean-looking number: wrong join, wrong filter, wrong definition of "active user", duplicated rows from a many-to-many join. The number arrives with no visible uncertainty. That is why the craft is not query generation; it is constraining, previewing and validating queries so wrongness becomes visible before decisions do.

## Diagram

```text
question --> text-to-SQL over governed semantic layer (TAG)
                  |  validate: tables, filters, row limits, ACLs
                  v
             execute read-only --> answer + query shown
```

## How it works / Formal theory

Pipeline: schema/metric retrieval (relevant tables, certified metrics, definitions), query generation, static validation (parse, permission check, cost estimate, allowed-table enforcement), optional user preview of the interpreted question and query, execution with row/time limits, result validation (sanity ranges, row counts, null rates), and answer synthesis citing the query and definitions used. Semantic layers shrink the model's freedom productively: it selects metrics and dimensions; the layer generates correct joins and filters.

```
query correctness = queries returning the intended result / total queries
silent error rate = wrong answers presented confidently / total answers
analyst override rate = answers corrected by analysts / answers reviewed
cost guardrail: estimated scanned rows/bytes <= per-query budget
permission rule: generated query inherits asker's row-level access, always
```

Ambiguity handling is a UX decision: "revenue last quarter" needs definition (booked vs recognised), timezone, and comparison basis. Good products show their interpretation ("Recognised revenue, Q3, excluding refunds — change?") rather than guessing silently. Evaluation needs golden question sets with verified results, sliced by complexity: single-metric lookups, joins, time comparisons, cohort logic. Execution accuracy on benchmarks overstates production readiness if definitions and permissions are ungoverned.

## Worked example

Hypothetical: a sales-analytics assistant. V1 generates raw SQL over warehouse tables: 71% query correctness on golden set, and the failures are silent — a many-to-many join inflates pipeline numbers 3× in one executive answer. V2 routes through the semantic layer (certified metrics: pipeline, bookings, churn), shows interpretation preview, enforces row-level permissions and scan budgets, and validates results against expected ranges. Hypothetical result: correctness 92%, silent error rate under 1%, analyst override rate 4% and falling as definitions improve, median latency 6s. The remaining errors are mostly ambiguous questions, now surfaced as clarifications instead of wrong numbers.

## Comparisons & trade-offs

| Approach | Flexibility | Correctness | Governance | Fits |
|---|---|---|---|---|
| Raw text-to-SQL | Highest | Lowest, silent errors | Weak | Exploration, analysts |
| Semantic-layer queries | Bounded by metrics | High | Strong | Business self-serve |
| Prebuilt dashboards | Fixed questions | Highest | Strong | Recurring reporting |
| RAG over reports | Narrative answers | Stale numbers | Medium | Documented analysis |
| Analyst in loop | Full | Highest | Strong | High-stakes decisions |

## Failure modes & traps

- **Silent numeric errors:** wrong join/filter returns a clean, wrong number with no uncertainty signal.
- **Definition drift:** "active user" computed three ways across answers; trust evaporates.
- **Permission leakage:** generated query runs with service-account access beyond the asker's rights.
- **Cost blowouts:** unfiltered scans over huge tables; no estimate or budget enforcement.
- **Ambiguity guessing:** silently choosing definitions/timezones users would have corrected if shown.

## Interview follow-ups

**Q: How do you make text-to-SQL safe for executives?** A: Semantic layer with certified metrics, interpretation preview, permission inheritance, result validation, and query citation with every answer.

**Q: Raw SQL versus semantic layer?** A: Raw for analyst exploration; semantic layer for business users, where correctness and definition consistency outweigh flexibility.

**Q: How do you evaluate correctness?** A: Golden questions with verified results sliced by complexity; measure silent error rate and analyst overrides, not just execution success.

**Q: What about ambiguous questions?** A: Show the interpretation and offer one-tap correction; clarify proactively when definitions materially change the answer.

**Q: How do you control warehouse cost?** A: Pre-execution estimates, scan budgets, result caching, and query timeouts with graceful explanation.

## Operating notes

Operate the semantic layer as a governed product: metric definitions have owners, changes are versioned and announced, and deprecated metrics are removed rather than left to confuse generation. Log every generated query with its interpretation, result size and user corrections; correction patterns are the backlog for definition and prompt improvements. Audit permission inheritance with test users across roles, because a single over-privileged service account undoes the governance story. Review silent-error discoveries in a blameless forum with analysts — each one should become a golden-set case and, where possible, a validation rule.

## Cheat sheet

- Delegate arithmetic to the database; constrain query generation with a semantic layer.
- Certified metrics end definition drift; permissions inherit from the asker.
- Preview interpretations; validate results; cite query and definitions.
- Silent wrong numbers are the enemy — measure silent error rate.
- Golden-question evals sliced by complexity before launch.
