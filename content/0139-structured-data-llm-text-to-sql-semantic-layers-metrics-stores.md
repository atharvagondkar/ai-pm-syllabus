---
title: structured data + LLM (text-to-SQL, semantic layers, metrics stores)
group: TRACK B — AI Product Management (core to frontier)
order: 139
---
# Structured data + LLM: text-to-SQL, semantic layers, metrics stores

## Definition

Text-to-SQL lets users ask questions in natural language that a model translates into SQL queries executed against databases. A semantic layer (or metrics store) sits between raw tables and consumers, defining business entities, dimensions, and metrics once — "active customer", "gross merchandise value", "fraud rate in basis points" — so every tool and model computes them identically. The combination matters: LLMs generating SQL directly against raw schemas invent joins, misread columns, and produce plausible numbers that disagree with finance. Semantic layers constrain generation to governed definitions.

## Intuition

Giving a model raw database access is like giving a new analyst the warehouse keys and no data dictionary: they will find tables, guess meanings, and produce a confident number that is wrong in a way nobody notices until the board meeting. A semantic layer is the data dictionary plus approved formulas: the analyst — human or model — asks for defined metrics and the system compiles the query correctly.

## How it works

A robust text-to-SQL system retrieves relevant schema (tables, columns, relationships, sample values), generates SQL, validates it (syntax, read-only, cost limits, permission checks), executes in a sandbox with timeouts and row limits, and presents results with the query visible for verification. Self-correction loops feed database errors back for repair, capped. Ambiguity handling is a product feature: "revenue" by order date or payment date, gross or net — the system should clarify or state its interpretation prominently.

Semantic layers define metrics as code: numerator, denominator, filters, dimensions, time grains, owners. The model then selects metrics and dimensions rather than inventing formulas, and the layer compiles SQL. This gives consistency across dashboards, notebooks, and AI answers, plus lineage and access control at metric level.

```
question -> intent + metric/dimension selection (semantic layer)
         -> compiled SQL -> validate (read-only, cost, permissions)
         -> execute (timeout, row cap) -> answer + show SQL + definitions used
metrics: execution accuracy, result accuracy vs gold queries, clarification rate
```

Evaluation needs gold question-answer pairs with verified results, sliced by complexity: single-table filters, joins, aggregations, time comparisons, nested logic. Execution accuracy (right result) matters more than exact SQL string match, since many queries are equivalent. Security is paramount: read-only credentials, row-level security inherited from the user, query cost caps, and no write or DDL paths — the model proposes, the database permissions dispose.

## Diagram

```text
        [Question in natural language]
            |
            v
        [Semantic layer: metrics defined]
            |
            v
        [Model selects metric/dimensions]
            |
            v
        [Governed SQL compiled]
            |
            v
        [Result + definition shown]
```

## Worked example

Hypothetical: a business team asks an assistant "fraud rate by channel last quarter". Raw text-to-SQL produces three different numbers across three phrasings, none matching finance, because "fraud rate" (confirmed fraud value ÷ total processed value, in basis points) and channel mapping live in analysts' heads. Defining the metric in the semantic layer with owner and formula, and routing the assistant through it, makes all phrasings return the governed number with definition and SQL shown. Hypothetical accuracy on 300 gold questions rises from 62% to 89%, with remaining errors mostly ambiguous questions now triggering clarification instead of guesses.

Adoption design determines whether governed metrics actually get used. If the semantic layer covers only a fraction of common questions, users route around it with spreadsheets and shadow definitions, and consistency is lost anyway. Prioritise metric coverage by question frequency from analyst request logs, publish definitions where users already look, and make the assistant transparent about which governed metric it used versus when it fell back to exploratory SQL. That transparency — governed answer versus exploratory estimate, clearly labelled — is what lets one system serve both board reporting and ad-hoc curiosity safely.

## Comparisons & trade-offs

| Approach | Strength | Weakness | Use when |
|---|---|---|---|
| Raw text-to-SQL | Flexible, fast to demo | Invented logic, inconsistent metrics | Exploration with expert users |
| Semantic layer + LLM | Governed, consistent, auditable | Modelling effort up front | Business metrics at scale |
| Prebuilt dashboards | Trusted, fast | Fixed questions only | Known recurring reporting |
| RAG over documents | Unstructured knowledge | Cannot compute over data | Policy/text questions |

## Failure modes & traps

- Plausible wrong numbers: SQL runs, chart renders, definition silently differs from finance.
- Model access with write credentials or no row-level security.
- Ambiguous questions answered confidently instead of clarified or interpretation stated.
- Schema retrieval missing the right table, so the model joins what it can see.
- No cost/timeout caps; one generated query scans a petabyte.
- Metric definitions without owners, drifting as business logic changes.

## Interview follow-ups

**Q1. Why a semantic layer?** One governed definition per metric, compiled consistently for dashboards and AI, instead of the model inventing formulas per question.

**Q2. How do you make text-to-SQL safe?** Read-only, row-level security as the user, validation, cost/timeout/row caps, visible SQL, and clarification on ambiguity.

**Q3. How do you evaluate it?** Gold question-result pairs, execution accuracy sliced by complexity, and clarification correctness.

**Q4. When is raw text-to-SQL acceptable?** Expert exploration with verification, never as the source of reported business numbers.

**Q5. Who owns metric definitions?** Named business owners with versioned definitions; changes propagate to every consumer including the assistant.

## Cheat sheet

- Semantic layer defines metrics once; model selects, layer compiles.
- Show SQL and definitions with every answer.
- Read-only, row-level security, cost caps — always.
- Evaluate execution accuracy against gold results, by complexity.
- Clarify ambiguity; never guess silently on reported numbers.
