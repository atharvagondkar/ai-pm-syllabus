---
title: structured outputs and JSON mode
group: TRACK B — AI Product Management (core to frontier)
order: 116
---
# Structured outputs and JSON mode

## Definition

Structured outputs constrain a model's reply to a machine-readable schema — typically JSON conforming to a JSON Schema you supply — instead of free prose. JSON mode is the weaker guarantee: the reply will be valid JSON, but not necessarily with your fields, types, or enum values. True structured-output features use constrained decoding: at each step, tokens that would violate the schema grammar are masked out, so the output is syntactically valid by construction. For a PM, this is the difference between an AI feature that demos well and one that downstream code can depend on without a prayer and a regex.

## Intuition

Free-text output is a colleague emailing you a paragraph when your system needed a form filled in. Sometimes the paragraph contains the answer; sometimes it contains an apology, three answers, or the answer in a different order. A schema is the form: named fields, fixed choices, required entries. The model still decides what goes in each box — structured output guarantees the shape, never the truth.

## How it works

Three enforcement levels exist. Prompt-only ("reply in JSON") fails at some rate that grows with schema complexity and shrinks with model size. JSON mode guarantees parseable JSON. Schema-constrained decoding guarantees conformance to types, required fields, enums, and nesting, usually via grammar-guided sampling on the provider side. Even then, semantic errors survive: a valid `{"amount": 4500, "currency": "USD"}` can still be the wrong amount.

Design schemas like APIs. Use enums for closed sets (status, category) so the model cannot invent values; use nullable fields plus an explicit "unknown" path so the model is not forced to hallucinate a value; keep nesting shallow; name fields descriptively because field names are part of the prompt; and add a `confidence` or `evidence` field only if you will actually route on it. Validation remains mandatory: parse, validate against the schema in your code, check business rules (amount > 0, date not in the future), and define the retry or fallback path when validation fails.

```
pipeline: prompt + schema -> constrained decode -> parse -> schema validate
          -> business-rule checks -> accept | repair-retry (max 2) | fallback/human
measure:  schema-valid rate, field accuracy, retry rate, cost per accepted record
```

Retries are not free: each repair loop adds latency and tokens, and repeated sampling of the same prompt tends to reproduce the same semantic error. Better levers are clearer field descriptions, few-shot examples of edge cases, splitting one giant schema into two calls, or moving to a stronger model for that step. Schema changes are API changes: version them, and expect downstream consumers to break if you rename a field casually.

## Diagram

```text
        [Schema defined (JSON)]
            |
            v
        [Model constrained decoding]
            |
            v
        [Parse + validate fields]
            |
            v
        [Repair / retry on failure]
            |
            v
        [Typed output to product]
```

## Worked example

Hypothetical: an invoice-extraction feature processes 100,000 invoices/month. Prompt-only JSON from a small model: 91% parse-and-validate, so 9,000 records need retries or manual handling; at a hypothetical $0.40 manual cost each, that is $3,600/month plus delay. Schema-constrained decoding lifts validity to 99.9%, leaving field accuracy as the real metric: amount correct 97.2%, due date 95.8%, tax ID 99.1%. Routing only low-confidence or rule-violating records (4%) to human review costs $1,600 and catches most amount errors. The PM lesson: report validity and accuracy separately; conflating them hides where money should go.

## Comparisons & trade-offs

| Approach | Guarantee | Cost/latency | Risk |
|---|---|---|---|
| Prompt-only JSON | None | Lowest | Parse failures, invented fields |
| JSON mode | Valid JSON syntax | Low | Wrong fields/types/enums |
| Schema-constrained | Full schema conformance | Slightly higher, provider-dependent | Semantic errors remain; schema limits |
| Tool/function calling | Schema via tool arguments | Similar | Model may not call the tool |
| Post-hoc extraction model | Second model parses prose | Extra call | Two places to fail |

## Failure modes & traps

- Believing valid JSON means correct data; the most dangerous errors are well-formatted.
- Forcing required fields with no "unknown" option, manufacturing hallucinated values.
- Schemas with 60 fields and deep nesting that degrade accuracy and hit provider limits.
- Enum values that do not cover reality, so the model picks the least-wrong category silently.
- No validation layer because "the API guarantees it" — provider guarantees end at syntax.
- Infinite retry loops on validation failure, burning budget on unfixable inputs.

## Interview follow-ups

**Q1. JSON mode versus structured outputs?** JSON mode guarantees syntax; structured outputs guarantee my schema — fields, types, enums — via constrained decoding. I still validate semantics myself.

**Q2. How do you handle fields the model cannot know?** Nullable fields with an explicit unknown state, plus evidence spans, so absence is representable instead of hallucinated.

**Q3. What metrics do you track?** Schema-valid rate, per-field accuracy, retry rate, human-review rate, and cost per accepted record.

**Q4. When does schema design hurt quality?** Overly complex or ambiguous schemas; I simplify, split calls, and add examples for edge cases.

**Q5. How do you test a schema change?** Treat it as an API change: version it, run the golden set, compare field accuracy, and check downstream consumers.

## Cheat sheet

- Shape is not truth: constrained decoding fixes syntax, not semantics.
- Enums for closed sets; nullable + unknown to avoid forced hallucination.
- Always parse, validate, and business-check in your own code.
- Track validity, field accuracy, retry rate, cost/accepted record separately.
- Cap repair retries (e.g. 2), then fallback or human.
