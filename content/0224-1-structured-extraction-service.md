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

<svg viewBox="0 0 650 180" width="100%" height="auto" role="img" aria-label="Flow diagram: Unstructured input to Schema + LLM to Validate + ground to Review or record" style="max-width:650px;display:block;margin:1rem auto;color:inherit"><rect x="10" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="80" y="90" text-anchor="middle" fill="currentColor" font-size="13">Unstructured input</text><line x1="150" y1="90" x2="170" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="170,90 160,84 160,96" fill="currentColor"/><rect x="170" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="240" y="90" text-anchor="middle" fill="currentColor" font-size="13">Schema + LLM</text><line x1="310" y1="90" x2="330" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="330,90 320,84 320,96" fill="currentColor"/><rect x="330" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="400" y="90" text-anchor="middle" fill="currentColor" font-size="13">Validate + ground</text><line x1="470" y1="90" x2="490" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="490,90 480,84 480,96" fill="currentColor"/><rect x="490" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="560" y="90" text-anchor="middle" fill="currentColor" font-size="13">Review or record</text><text x="325" y="160" text-anchor="middle" fill="currentColor" font-size="12">Feedback: measure outcomes at each stage; failures route back for correction, not silently forward.</text></svg>

*Figure: Unstructured input → Schema + LLM → Validate + ground → Review or record. Read the diagram as a control system, not a poster: each stage produces evidence the next stage depends on, and the feedback path — measurement, exception handling, correction — is where product quality is actually decided. When something breaks in production or in an interview case, locate the failing stage first; most root causes are stage-local (bad inputs, weak validation, missing feedback) rather than mysterious system-wide failures.*

## How it works

The pipeline has six stages. (1) Ingest and normalise: strip boilerplate, detect language, redact card numbers and other PII before the text reaches a model. (2) Prompt with schema: present the JSON schema, field definitions, allowed enum values (for disputes, align categories with scheme reason-code families such as fraud, processing error, consumer dispute), and a few labelled examples including hard negatives. (3) Constrained generation: use structured-output/JSON mode or function calling so the model emits parseable JSON; set temperature near 0 for determinism. (4) Validation: parse, check types, enums, ranges (amount cannot exceed transaction amount), cross-field rules (if goods_received is true, reason cannot be non-receipt), and evidence grounding — require a quoted span for key fields and verify the span exists in the source. (5) Confidence and routing: combine model self-consistency or field-level logprob proxies with rule checks; below threshold, route to human review rather than guessing. (6) Eval loop: a labelled golden set, per-field precision/recall, and regression tests on every prompt or model change.

```
Field accuracy      = correct fields / total fields judged
Exact-match rate    = records with every field correct / total records
Review rate         = records routed to humans / total records
Cost per record     = (input tokens x p_in + output tokens x p_out) / records
```

Schema design rules: prefer enums over free text where a taxonomy exists, include an explicit "unknown/other" value so the model is never forced to invent, keep fields atomic (one fact per field), and version the schema so consumers can migrate.

## Deep dive: operating anatomy

Three structural points separate expert handling of this topic from surface familiarity. Each one changes what you would build, measure or say in a review.

**1.** Schema design is product design: enum values must map to downstream reason codes and routing queues, nullable fields must distinguish 'absent' from 'unknown', and every field needs an owner who acts on it. Fields nobody consumes are cost and privacy risk with no payoff.

**2.** Grounding beats confidence theatre. Require an evidence span for money, identity and liability fields and verify the span verbatim in the source; a fluent value with no span is a hallucination until proven otherwise.

**3.** Route by field criticality, not record average. A wrong sentiment label is cosmetic; a wrong amount or goods-received flag changes money movement, so thresholds, dual review and audit sampling should be tiered by consequence.

A useful discipline is to state, for any proposal in this area, four things explicitly: who bears the risk if it goes wrong, what evidence would prove it is working, what the failure mode looks like for the worst-affected segment (not the average user), and what the exit or rollback path is. Proposals that cannot answer those four questions are not ready, however elegant the mechanism. In regulated financial contexts a fifth question applies: which rule, licence condition or supervisory expectation constrains the design, and who owns compliance with it. Naming the constraint early is faster than discovering it in review, and it signals the judgement senior stakeholders are actually assessing.

## Worked example

Hypothetical: 500 labelled dispute narratives form the golden set. Version 1 of the prompt scores 91% field accuracy but only 74% exact-match, dragged down by the amount field confusing transaction amount with disputed amount. Adding a field definition ("amount the cardholder asks to reverse, which may be less than the transaction total"), two contrastive examples, and a validation rule flagging amounts above the transaction total lifts exact-match to 86% and routes 9% of records to review. At an assumed 900 input and 220 output tokens per record and mid-tier model pricing, cost works out near a tenth of a cent per record — two orders of magnitude below manual keying — so the binding constraint is accuracy on the long tail, not unit cost.

## Worked numerical: decision arithmetic

A dispute-extraction service processes 40,000 cases/month. Manual handling costs ₹180/case; automated extraction costs ₹9/case in model and infra; 18% route to human review at ₹120 each; residual field errors cause rework on 1.5% of auto-accepted cases at ₹400 each.

| Item | Calculation |
|---|---|
| Manual baseline | 40,000 × ₹180 = ₹72,00,000 |
| Model + infra | 40,000 × ₹9 = ₹3,60,000 |
| Human review | 7,200 × ₹120 = ₹8,64,000 |
| Rework | 32,800 × 1.5% × ₹400 = ₹1,96,800 |
| New total | ₹14,20,800/month |

**Formula:** Net saving = manual − (model + review + rework). **Result:** ₹57,79,200/month saved (≈80% cost reduction), before quality benefits.

The saving is driven by review rate, not token price: halving model cost saves ₹1.8 lakh, while cutting review rate from 18% to 12% saves ₹2.88 lakh. Optimise routing and schema clarity before chasing cheaper models.

Sensitivity: if error rework triples to 4.5%, rework rises to ₹5,90,400 and saving falls to ₹53,85,600 — still strongly positive, but complaint and regulatory risk, not cost, becomes the binding constraint.

Note the method, because it transfers: state assumptions before arithmetic, keep units explicit, compute the decision-relevant quantity (net contribution, risk-adjusted return, conversion impact) rather than the vanity quantity, then stress the one assumption most likely to be wrong. In interviews, narrating that sequence earns more credit than the final number; in production, it is how pricing, threshold and roadmap decisions survive scrutiny from finance, risk and engineering partners who each distrust a different assumption.

## Comparisons & trade-offs

| Approach | Strengths | Weaknesses | Fits when |
|---|---|---|---|
| LLM + schema validation | Handles varied phrasing, fast to build | Non-deterministic, needs evals | Text is messy, taxonomy evolves |
| Regex/rules + templates | Deterministic, auditable, free | Brittle to new phrasings | Formats are fixed (e.g. structured emails) |
| Fine-tuned classifier/extractor | Cheap, fast, consistent at volume | Needs labelled data, retraining per change | High volume, stable schema |
| Human keying with AI pre-fill | Highest accuracy, handles ambiguity | Slowest, labour cost | Regulated fields, low volume |

## PM metrics & instrumentation

| Metric | Definition | Target / guardrail |
|---|---|---|
| Per-field precision/recall | Correct fields ÷ judged fields, by field | Critical fields ≥99% precision |
| Exact-match rate | Records with every field correct | Track by document type |
| Review rate | Records routed to humans ÷ total | Falling without precision loss |
| Cost per accepted record | All-in cost ÷ auto-accepted records | Vs manual unit cost |

Instrument these before launch, not after the first incident. Concretely: define each metric's numerator, denominator, segment cuts and data owner in the spec; log the events needed to compute them at decision time (including the inputs to any automated decision, so outcomes can be audited and replayed); and build the dashboard view that shows the headline metric beside its guardrails, because a metric improving while its guardrail deteriorates is usually a warning, not a win. Review cadence should match decision cadence — daily for fraud, liquidity and operational risk; weekly for funnel and quality metrics; monthly or quarterly for portfolio, conduct and capability measures. Finally, pre-commit thresholds: the value at which you would pause, roll back or escalate, agreed while calm, prevents motivated reasoning when numbers move against a launched feature.

Segmentation is non-negotiable. Averages conceal concentrated harm and concentrated value: cut every metric by the dimensions along which risk and behaviour actually vary — customer segment, channel, geography, ticket size, tenure, vulnerability indicators where lawful and appropriate. If a segment is too small to measure, that is itself a finding about launch scope.

## Decision & experiment design

Frame the next decision in this area as an explicit bet: hypothesis, primary metric, guardrails, minimum detectable effect, duration and the decision each outcome triggers. Where randomised experiments are feasible and ethical, use them with pre-registered success criteria; where they are not — pricing changes with fairness duties, risk controls, regulatory deadlines — use phased rollouts, holdout geographies or segments, champion/challenger comparisons and before/after analysis with matched cohorts, and say plainly what causal confidence the design can and cannot support. Beware the three standard self-deceptions: peeking at results until significance appears, attributing seasonal or mix shifts to your change, and declaring victory on a proxy metric whose link to the real outcome was never validated. A short decision memo recording assumptions, alternatives rejected and reversal triggers is worth more than a long post-hoc justification.

## Failure modes & traps

- Schema drift: quietly adding enum values breaks downstream consumers; version and changelog every change.
- Forced completion: without an "unknown" option the model hallucinates plausible values for absent fields.
- Evidence-free fields: extracted values with no source span cannot be audited when a customer disputes the categorisation.
- PII leakage: sending raw card numbers or full account details to the model and into logs.
- Evaluating only average accuracy while a rare but costly category (e.g. fraud vs friendly fraud) performs badly; report per-class metrics.
- Prompt changes shipped without re-running the golden set, so quality regressions surface as operations complaints weeks later.
- Treating model confidence as calibrated probability; it usually is not, so set review thresholds from measured error rates.

Two further traps apply across this whole domain. First, optimising the measured proxy while the real outcome rots: approval rate without fraud and complaint guardrails, alert volume without precision, application volume without conversion, engagement without primary-account behaviour. Every headline metric needs a named counter-metric owned by someone with authority to stop the line. Second, silent scope creep in automated decisions: a model, rule or process approved for one segment, ticket size or purpose gradually applied to others without revalidation. Periodic re-approval against current usage — not original intent — is the control.

## Interview answers

**Q: How do you know the extractor is good enough to automate routing?**
A: Per-field and per-class accuracy on a representative golden set, exact-match rate, and the review rate at the chosen threshold — plus a shadow period comparing automated routing against human decisions before it acts alone.

**Q: The model returns valid JSON but wrong values. What now?**
A: That is a semantic error, not a format error. Add evidence spans, cross-field rules, contrastive examples for the confused categories, and consider a verifier pass or human review for high-impact fields.

**Q: When would you fine-tune instead of prompting?**
A: When volume makes per-call cost or latency binding, the schema is stable, and labelled data exists. Prompting wins while the taxonomy is still changing weekly.

**Q: How do you handle a new dispute type not in the taxonomy?**
A: The "other" bucket rate is the signal. Cluster those cases, propose a schema version with the new category, backfill eval examples, and migrate consumers explicitly.

**Model-answer structure for this topic.** Open with the definition in one sentence, then the mechanism (who does what, where risk and money sit), then a number (the worked arithmetic above, with assumptions stated), then the trade-off and failure mode, and close with how you would measure success. That five-part spine — definition, mechanism, number, trade-off, metric — answers most follow-ups before they are asked and signals senior structure. If pushed on an area you do not know, say what you know, reason from first principles visibly, and state what you would verify; calibrated honesty outscores fluent invention, especially in regulated domains where interviewers test for it deliberately.

## Practice

**Exercise 1 (numerical).** Recompute the worked numerical above with the key assumption changed by ±30% (volume, rate or conversion, whichever drives the result). State whether the decision flips, and at what threshold value it would flip. *Method:* solve for the break-even value of that assumption algebraically before substituting numbers; break-even thinking is the transferable skill.

**Exercise 2 (judgement).** Your exact-match rate is 82% but critical-field precision is 99.2%. Ship or not?

*Worked solution:* Ship with tiered routing: auto-accept when critical fields pass grounding and confidence gates, review the rest. Exact-match punishes cosmetic fields equally; the launch gate should weight errors by downstream consequence, with audit sampling on auto-accepted records.

**Exercise 3 (design).** Draft a one-page spec for improving this area in a product you know: problem and segment, mechanism, primary metric and two guardrails from the table above, risks and compliance constraints, phased rollout with rollback trigger, and the decision memo you would write if results were ambiguous. Time-box to 45 minutes; review against the four questions in the deep-dive section (risk bearer, evidence, worst-affected segment, exit path).

## Cheat sheet

- Pipeline: redact → prompt with schema → constrained JSON → validate → confidence-route → eval.
- Always include "unknown/other"; require evidence spans for key fields.
- Metrics: per-field accuracy, exact-match, per-class precision/recall, review rate, cost/record.
- Temperature near 0; version the schema; regression-test every prompt/model change.
- Dispute categories should map to scheme reason-code families, not invented labels.
- Decision arithmetic: state assumptions, compute net/risk-adjusted value, stress the fragile assumption, know the break-even.
- Every headline metric needs a guardrail counter-metric with an owner empowered to pause or roll back.
- Segment before concluding: averages hide concentrated harm and value.
- Interview spine: definition → mechanism → number → trade-off/failure → metric.

## Sources

Primary and authoritative sources for verification and deeper reading (regulator, scheme, standards-body and employer publications; check for updates, as rules and guidance change):

- NIST — AI Risk Management Framework and digital-identity guidance: https://www.nist.gov/
- OWASP — LLM and application-security guidance: https://owasp.org/
- Reserve Bank of India — regulations, payment systems and consumer protection: https://www.rbi.org.in/
