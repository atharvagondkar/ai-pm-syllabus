---
title: AI harms taxonomy (bias/fairness, hallucination harm, privacy, security, misinformation, over-reliance, exclusion)
group: TRACK B — AI Product Management (core to frontier)
order: 212
---
# AI harms taxonomy (bias/fairness, hallucination harm, privacy, security, misinformation, over-reliance, exclusion)

> B10. Responsible AI, safety, security, privacy, governance [P0/L2]

## Definition
An AI harms taxonomy is a structured catalogue of ways AI systems can hurt people and organisations: bias and unfair discrimination, hallucination and misinformation, privacy violation, security compromise, over-reliance and deskilling, exclusion, manipulation, and environmental cost. The taxonomy turns vague concern into checkable categories for design review, testing and incident classification.

## Intuition
Teams cannot mitigate harms they have not named. A taxonomy forces the question "which of these could our feature cause, to whom, how badly, and how would we know?" before launch, when fixes are cheap. It also prevents the common failure of treating safety as only content moderation while the real harm is a wrongly denied loan or a leaked document.

## Diagram

```text
Harm classes: bias | hallucination | privacy | security | misuse
Priority = severity x likelihood x scale / detectability
```

## How it works / Formal theory
For each harm class, assess likelihood, severity, affected population and detectability. **Bias/fairness**: training data and proxy variables produce disparate outcomes in credit, hiring, fraud flags. **Hallucination harm**: fabricated facts acted upon — wrong fees, invented policy, false citations. **Privacy**: memorisation, retrieval leakage across tenants, inference of sensitive traits. **Security**: prompt injection, data exfiltration via tools, excessive agency. **Misinformation**: scaled generation of false content, impersonation, deepfakes. **Over-reliance**: automation bias, deskilling, loss of human judgement capacity. **Exclusion**: language, disability, connectivity or literacy barriers locking groups out. **Manipulation**: persuasive personalisation exploiting vulnerability. Frameworks to anchor: NIST AI Risk Management Framework (govern, map, measure, manage), ISO/IEC 42001, and regulator guidance such as MAS FEAT principles in Singapore finance. For each relevant harm, define a test (bias metrics by segment, hallucination rate on golden sets, red-team scenarios), a mitigation (data fixes, guardrails, human oversight, scope limits) and a residual-risk owner who signs off.

```
risk priority = severity × likelihood × scale ÷ detectability
low detectability raises priority: silent harms outrank loud ones
```

## Worked example (hypothetical)
Hypothetical: a lender reviews an AI pre-screening tool with the taxonomy. Bias: approval-rate gap across ethnic proxies in training data — test disparate impact, mitigate with feature review and threshold analysis. Hallucination: explanation letters citing wrong reasons — constrain to reason codes from the decision engine. Privacy: documents from one applicant surfacing in another's summary — tenant isolation tests. Exclusion: English-only interface in a multilingual market — language roadmap. Over-reliance: officers rubber-stamping — seeded-error checks. Each harm gets an owner, a metric and a launch gate; two launch blockers are found that a generic safety review would have missed.

## Comparisons & trade-offs
| Harm | Typical signal | Primary mitigation |
|---|---|---|
| Bias/discrimination | Outcome gaps by segment | Data/feature review, fairness metrics, appeal paths |
| Hallucination | Wrong facts in sampled outputs | Retrieval grounding, verification, scope limits |
| Privacy leakage | Cross-tenant or memorised data | Isolation, minimisation, redaction |
| Security | Injection, exfiltration in red team | Least privilege, tool controls, screening |
| Over-reliance | Acceptance of seeded errors | Calibration design, audit sampling |
| Exclusion | Completion gaps by group | Accessibility, language, channel parity |

## Failure modes & traps
- **Taxonomy as checklist theatre**: boxes ticked with no tests, metrics or owners behind them.
- **Average-user thinking**: harms concentrate on minorities, vulnerable users and edge cases; segment the analysis.
- **Only content harms**: focusing on offensive output while decision harms go unexamined.
- **No incident feedback**: real harms not classified back into the taxonomy, so the catalogue never learns.
- **Residual risk unowned**: risks noted, nobody accountable for accepting them.

## Interview follow-ups
**Q: How do you assess AI harms for a new feature?** A: Walk the taxonomy with product, risk and domain owners; score severity, likelihood, scale and detectability; assign tests, mitigations and residual-risk owners before launch.
**Q: Which harm worries you most in finance?** A: Silent decision harms — bias and wrong adverse outcomes — because they scale, hide in averages, and carry regulatory and redress consequences.
**Q: How do harms connect to evals?** A: Each material harm becomes an eval slice: fairness metrics, hallucination rate, leakage tests, seeded-error acceptance.
**Q: Who can stop a launch on harm grounds?** A: A named risk owner with pre-agreed thresholds; if nobody can say no, the taxonomy is decoration.

## Cheat sheet
- Classes: bias, hallucination, privacy, security, misinformation, over-reliance, exclusion, manipulation.
- Score severity × likelihood × scale ÷ detectability; silent harms rank high.
- Every material harm: test, mitigation, owner, launch gate.
- Anchor in NIST AI RMF / ISO 42001 / sector principles.
- Classify incidents back into the taxonomy to keep it alive.

## Metrics and rollout
Track harm indicators on the same dashboard as growth: fairness gaps, hallucination rates, leakage and injection test results, complaint themes, seeded-error acceptance. Roll out taxonomy review as a stage gate proportional to risk tier — lightweight for internal tools, deep for customer decisions. Review the taxonomy itself after incidents and regulatory updates. Publish internally which harms blocked or reshaped launches; that visibility is what makes the process real rather than ceremonial.

## From taxonomy to engineering backlog
Each material harm should generate concrete backlog items: an eval slice, a guardrail, a UX change, a monitoring alert, a policy decision. If a taxonomy review produces no backlog, it was theatre. Prioritise by risk score and assign owners with dates, tracking harm-mitigation work in the same system as feature work so trade-offs are visible. Revisit the taxonomy when capabilities change — agents with tool access add security and over-reliance harms that chatbots did not have; multimodal input adds privacy and exclusion considerations. The taxonomy is a living risk register, reviewed on capability change, incident and regulatory update.
