---
title: When AI is not the answer: rules, workflow redesign, or no-build recommendations
group: Latest — Dec 2026 update
order: 426
---
# When AI is not the answer: rules, workflow redesign, or no-build recommendations

## Definition

Recommending against AI is the disciplined judgement that a customer's problem is better solved by deterministic rules, workflow redesign, conventional software or nothing at all. Deterministic automation fits stable, well-specified rules; workflow redesign fits problems caused by process structure rather than information processing; no-build fits cases where value cannot cover cost and risk at achievable quality. For a forward deployed PM, the willingness to make this call — with evidence — is a credibility asset that protects customer trust, deployment margins and the product's reputation.

## Intuition

Vendors who sell AI for every problem train customers to discount their advice. The customer insisting on an agent for a rules-shaped problem is often really asking for the outcome — fewer errors, faster processing — and attaching it to the fashionable mechanism. An FDPM who demonstrates that forty lines of rules beat an agent on accuracy, cost and auditability earns the right to be believed when they later say a different problem genuinely needs a model. Saying no to the mechanism while saying yes to the outcome is the move.

## Diagram

```text
problem --> deterministic rules/workflow enough? --> build that
        |  no AI needed is a valid, trust-building answer
        v
AI only where judgement under uncertainty is the bottleneck
```

## How it works / Formal theory

Assess fit on five dimensions. Determinism: can the correct output be specified as rules over structured inputs? If yes, rules win on cost, latency and auditability. Error cost: what happens when the system is wrong, and can quality reach the required threshold? Data readiness: does usable, accessible data exist, or is the real project data remediation? Value density: volume times unit saving versus build and run cost. Process structure: is the bottleneck information processing, or queueing, approvals and incentives that software alone cannot fix?

```
AI_fit_score = value_density x P(quality >= required_threshold) x adoption_probability
               - (build_cost + run_cost + error_cost_at_expected_quality)
compare against rules_cost and redesign_cost on the same outcome metric
```

Prototype cheaply to settle arguments: run rules and model on the same labelled sample and compare accuracy and cost per case. Present the comparison, recommend the winner, and where AI loses today, define the trigger — data volume, rule complexity, model improvement — that would flip the decision.

## Worked example (hypothetical)

Hypothetical: a customer wants an agent to validate supplier invoices against purchase orders. Inspection shows 92% of invoices match structured PO data exactly; mismatches follow a handful of patterns — tax rounding, partial deliveries, currency conversion. A rules engine handles the structured majority at near-zero marginal cost with perfect auditability, while an agent adds cost and probabilistic errors to a deterministic task. You recommend rules for matching, reserving AI for the genuinely unstructured residue: reading emailed invoice attachments and extracting fields. Suppose rules cover 92% at $0.01 per invoice and extraction handles the rest at $0.20, versus $0.35 for agent-everything with lower accuracy. The customer gets the outcome cheaper, and trust rises.

Commercial framing helps the conversation land: position the recommendation as protecting the customer's budget for problems where AI genuinely differentiates, and offer to redirect the same investment there. Document the decision and flip trigger in the account plan so a future sponsor change does not reopen the debate from scratch. Internally, ensure sales compensation does not punish honest no-build calls, or the behaviour will not survive contact with quota pressure.

## Comparisons & trade-offs

| Situation | Right answer | Why |
| --- | --- | --- |
| Stable rules, structured data | Deterministic automation | Cheaper, exact, auditable |
| Bottleneck is queues/approvals | Workflow redesign | AI speeds the wrong step |
| Unstructured input, judgement needed | AI with eval gates | Rules cannot express the task |
| Low volume, low unit value | No-build / manual | Value cannot cover run cost |
| Data unusable or inaccessible | Data remediation first | Model cannot fix absent inputs |
| Error cost extreme, quality unproven | Human process + AI assist | Autonomy risk exceeds benefit |

## Failure modes & traps

- **Agent-washing:** dressing a rules problem in agent clothing to chase budget or fashion.
- **Automating a broken process:** faster execution of steps that should not exist.
- **Ignoring the residue:** rules for the structured majority, forgetting the unstructured tail still needs handling.
- **No-build without alternative:** refusing without offering the cheaper mechanism or a flip trigger.
- **Quality threshold denial:** promising autonomy where achievable accuracy cannot meet error-cost requirements.

## Interview follow-ups

**Q: Customer insists on an agent where rules suffice — handle it.** A: Prototype both on the same labelled sample, compare accuracy, cost per case and auditability, recommend rules for the structured majority and AI for the unstructured residue, with a stated flip trigger.

**Q: When is no-build the right recommendation?** A: When value density cannot cover build and run cost at realistic adoption, or data and process prerequisites are absent.

**Q: Does recommending against AI hurt the relationship?** A: It builds credibility that converts later; track trust and renewal after pushback.

**Q: How do you assess AI fit quickly?** A: Determinism, error cost, data readiness, value density and process structure, scored against rules and redesign alternatives.

## Cheat sheet

- Fit test: determinism, error cost, data readiness, value density, process structure.
- Rules win structured, stable tasks; AI wins unstructured judgement tasks.
- Compare mechanisms on the same labelled sample and outcome metric.
- Say no to the mechanism, yes to the outcome, with a flip trigger.
- Credibility from honest no-build calls compounds into expansion.
