---
title: 1. Structured extraction service
group: TRACK C — AI Engineering (builder track: your technical stand-out)
order: 224
---
# 1. Structured extraction service

## Definition

A structured extraction service takes unstructured input — dispute narratives, invoices, emails, KYC documents — and returns validated, machine-readable fields conforming to a declared schema, typically JSON with typed fields, enums, and required/optional rules. In this builder project the service classifies and summarises payment disputes: given a cardholder's free-text complaint and transaction metadata, it outputs fields such as dispute reason category, amount in dispute, merchant name, whether goods were received, sentiment/urgency, and a short neutral summary. The defining property is that downstream systems can act on the output without a human re-reading the original text, because every field has been checked against the schema and, where possible, against source evidence.

## Intuition

Free text is where information goes to be trapped. Operations teams copy-paste from complaint letters into case systems, inconsistently and slowly. Extraction turns prose into rows: once a dispute is a row, it can be routed, counted, prioritised, and audited. The intuition to carry is that the LLM is only the middle of the pipeline — the product value sits in the schema design before it and the validation, confidence handling, and eval loop after it. A demo that prints plausible JSON is 20% of the service.

## Diagram

```text
Documents -> structured extraction (schema) -> validation rules
  -> low-confidence fields to human review -> clean records + metrics
```

## How it works / Formal theory

The pipeline has six stages. (1) Ingest and normalise: strip boilerplate, detect language, redact card numbers and other PII before the text reaches a model. (2) Prompt with schema: present the JSON schema, field definitions, allowed enum values (for disputes, align categories with scheme reason-code families such as fraud, processing error, consumer dispute), and a few labelled examples including hard negatives. (3) Constrained generation: use structured-output/JSON mode or function calling so the model emits parseable JSON; set temperature near 0 for determinism. (4) Validation: parse, check types, enums, ranges (amount cannot exceed transaction amount), cross-field rules (if goods_received is true, reason cannot be non-receipt), and evidence grounding — require a quoted span for key fields and verify the span exists in the source. (5) Confidence and routing: combine model self-consistency or field-level logprob proxies with rule checks; below threshold, route to human review rather than guessing. (6) Eval loop: a labelled golden set, per-field precision/recall, and regression tests on every prompt or model change.

```
Field accuracy      = correct fields / total fields judged
Exact-match rate    = records with every field correct / total records
Review rate         = records routed to humans / total records
Cost per record     = (input tokens x p_in + output tokens x p_out) / records
```

Schema design rules: prefer enums over free text where a taxonomy exists, include an explicit "unknown/other" value so the model is never forced to invent, keep fields atomic (one fact per field), and version the schema so consumers can migrate.

## Worked example

Hypothetical: 500 labelled dispute narratives form the golden set. Version 1 of the prompt scores 91% field accuracy but only 74% exact-match, dragged down by the amount field confusing transaction amount with disputed amount. Adding a field definition ("amount the cardholder asks to reverse, which may be less than the transaction total"), two contrastive examples, and a validation rule flagging amounts above the transaction total lifts exact-match to 86% and routes 9% of records to review. At an assumed 900 input and 220 output tokens per record and mid-tier model pricing, cost works out near a tenth of a cent per record — two orders of magnitude below manual keying — so the binding constraint is accuracy on the long tail, not unit cost.

## Comparisons & trade-offs

| Approach | Strengths | Weaknesses | Fits when |
|---|---|---|---|
| LLM + schema validation | Handles varied phrasing, fast to build | Non-deterministic, needs evals | Text is messy, taxonomy evolves |
| Regex/rules + templates | Deterministic, auditable, free | Brittle to new phrasings | Formats are fixed (e.g. structured emails) |
| Fine-tuned classifier/extractor | Cheap, fast, consistent at volume | Needs labelled data, retraining per change | High volume, stable schema |
| Human keying with AI pre-fill | Highest accuracy, handles ambiguity | Slowest, labour cost | Regulated fields, low volume |

## Failure modes & traps

- Schema drift: quietly adding enum values breaks downstream consumers; version and changelog every change.
- Forced completion: without an "unknown" option the model hallucinates plausible values for absent fields.
- Evidence-free fields: extracted values with no source span cannot be audited when a customer disputes the categorisation.
- PII leakage: sending raw card numbers or full account details to the model and into logs.
- Evaluating only average accuracy while a rare but costly category (e.g. fraud vs friendly fraud) performs badly; report per-class metrics.
- Prompt changes shipped without re-running the golden set, so quality regressions surface as operations complaints weeks later.
- Treating model confidence as calibrated probability; it usually is not, so set review thresholds from measured error rates.

## Interview follow-ups

**Q: How do you know the extractor is good enough to automate routing?**
A: Per-field and per-class accuracy on a representative golden set, exact-match rate, and the review rate at the chosen threshold — plus a shadow period comparing automated routing against human decisions before it acts alone.

**Q: The model returns valid JSON but wrong values. What now?**
A: That is a semantic error, not a format error. Add evidence spans, cross-field rules, contrastive examples for the confused categories, and consider a verifier pass or human review for high-impact fields.

**Q: When would you fine-tune instead of prompting?**
A: When volume makes per-call cost or latency binding, the schema is stable, and labelled data exists. Prompting wins while the taxonomy is still changing weekly.

**Q: How do you handle a new dispute type not in the taxonomy?**
A: The "other" bucket rate is the signal. Cluster those cases, propose a schema version with the new category, backfill eval examples, and migrate consumers explicitly.

## Cheat sheet

- Pipeline: redact → prompt with schema → constrained JSON → validate → confidence-route → eval.
- Always include "unknown/other"; require evidence spans for key fields.
- Metrics: per-field accuracy, exact-match, per-class precision/recall, review rate, cost/record.
- Temperature near 0; version the schema; regression-test every prompt/model change.
- Dispute categories should map to scheme reason-code families, not invented labels.
