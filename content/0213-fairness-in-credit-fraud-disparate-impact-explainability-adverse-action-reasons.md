---
title: fairness in credit/fraud (disparate impact, explainability, adverse-action reasons, appeal paths)
group: TRACK B — AI Product Management (core to frontier)
order: 213
---
# fairness in credit/fraud (disparate impact, explainability, adverse-action reasons, appeal paths)

> B10. Responsible AI, safety, security, privacy, governance [P0/L2]

## Definition
Fairness in credit and fraud AI means decision systems do not unjustifiably disadvantage protected or vulnerable groups, that adverse decisions come with accurate reasons, and that affected people can appeal to a human. It covers disparate impact measurement, proxy discrimination, explainability duties such as adverse-action reasons, and the design of recourse.

## Intuition
A model can be accurate on average and unfair in distribution: approving credit at different rates for equally creditworthy groups, or flagging fraud in ways that freeze one community's accounts more often. Because historical data encodes historical inequity, "the data says so" is not a defence — legally, ethically or commercially, since excluded customers are also lost revenue.

## Diagram

```text
Decisions by group -> approval/pricing/error rates compared
Adverse impact ratio < 0.8 -> investigate (screen, not verdict)
+ explainability, adverse-action reasons, appeal path
```

## How it works / Formal theory
Measure outcomes by group: approval rates, pricing, limits, fraud-flag and false-positive rates, error rates. Key metrics: **demographic parity difference** and the **four-fifths (80%) rule** from US employment law used only as a screening heuristic (it is not itself the legal test for credit decisions) — selection rate for a group below 80% of the highest group's rate signals adverse impact; **equal opportunity** (equal true-positive rates) and **equalised odds** for error balance. No single metric suffices; fairness criteria can be mathematically incompatible when base rates differ, so the choice must be explicit and justified. Hunt proxies: postcode, name, device, language and transaction patterns can reconstruct protected attributes even when those attributes are excluded. Mitigations: representative data, feature review, reweighting, threshold analysis, constrained optimisation, and human review for borderline adverse cases. Explainability: adverse-action reasons must be specific and accurate — the actual top factors (e.g. "high utilisation", "recent missed payments"), generated from the decision logic, not plausible text from an LLM. US ECOA/Regulation B, EU AI Act high-risk duties for credit scoring, and Singapore MAS FEAT principles all push in this direction. Appeal paths need real power to overturn, with outcomes fed back into monitoring.

```
adverse impact ratio = selection rate (group) ÷ selection rate (reference group)
ratio < 0.8 → investigate; it is a screen, not a verdict
```

## Worked example (hypothetical)
Hypothetical: a lender's model approves 62% of majority-group applicants and 44% of a minority group: ratio 0.71, below the 0.8 screen. Investigation finds postcode and thin-file penalties acting as proxies, plus training labels from historically stricter manual underwriting. Fixes: remove postcode, add alternative data (rent, utilities) with consent, reweight training data, human review for near-threshold declines. Hypothetical result: approval gap narrows to ratio 0.86, default rate unchanged, and 9% more customers approved — fairness work that also grew the book. Adverse-action letters now cite the top three real factors with appeal instructions.

## Comparisons & trade-offs
| Approach | Strength | Limit |
|---|---|---|
| Exclude protected attributes | Simple, necessary | Proxies reconstruct them |
| Outcome monitoring by group | Detects real impact | Needs lawful group data, care |
| Fairness-constrained training | Direct optimisation | Metric choice is a value judgement |
| Human review of declines | Catches model blind spots | Cost, reviewer bias |
| Alternative data | Includes thin-file customers | New proxies, consent needs |

## Failure modes & traps
- **Fairness through blindness**: removing the attribute while proxies carry the signal.
- **Explanation theatre**: fluent LLM reasons that do not reflect the actual decision factors — a compliance failure.
- **Average accuracy defence**: strong overall performance hiding segment harm.
- **Appeal path in name only**: no human power to overturn, no feedback into the model.
- **Fraud-side blindness**: fairness checked for credit approvals but not for fraud freezes and false positives.

## Interview follow-ups
**Q: How do you test a credit model for fairness?** A: Outcome and error rates by group, adverse-impact ratio as a screen, proxy analysis, and stability over time; investigate gaps to root cause in data, features or labels.
**Q: Fairness metrics conflict. What do you do?** A: Make the trade-off explicit with risk and compliance, choose criteria fitting the decision's harm, document the reasoning.
**Q: How do you generate adverse-action reasons?** A: From the decision model's actual top factors via reason codes, validated for accuracy; never free-generated text.
**Q: Does fairness cost accuracy?** A: Sometimes marginally, often not — removing proxies and adding alternative data can improve both; measure rather than assume.

## Cheat sheet
- Monitor approvals, pricing, errors and fraud flags by group.
- Four-fifths rule is a screen; investigate below 0.8.
- Proxies reconstruct protected attributes — hunt them.
- Reasons must be the real top factors; appeals must be able to overturn.
- ECOA, EU AI Act and MAS FEAT set the direction of travel.

## Metrics and rollout
Put fairness metrics into model monitoring with alert thresholds and review cadence, segmented by product and channel. Roll out changes with champion–challenger testing that reports fairness alongside accuracy and profit. Train frontline staff on reasons and appeals so customers hear consistent explanations. Report fairness outcomes to governance committees with the same seriousness as credit losses; what gets reported gets managed.

## Governance and customer recourse
Fairness work needs governance: named owner, monitoring cadence, thresholds that trigger investigation, and reporting to risk committees. Customer-facing recourse completes the system — clear decline reasons, a human appeal channel with response-time commitments, and guidance on what would change the outcome. Track appeal overturn rates by segment; a high overturn rate signals model or data problems, and differential overturn rates signal fairness problems in the appeal process itself. Engage compliance and legal early on group-data collection for monitoring, which is itself regulated. Fairness is maintained continuously, not certified once at launch.
