---
title: confusion matrices in fraud/credit terms
group: TRACK B — AI Product Management (core to frontier)
order: 88
---
# confusion matrices in fraud/credit terms

> B1. AI/ML foundations [P0/L2]

## Definition

A confusion matrix cross-tabulates predicted vs actual outcomes. In fraud: true positive (TP) = fraud correctly blocked/flagged; false positive (FP) = good transaction blocked (false decline); false negative (FN) = fraud allowed through; true negative (TN) = good transaction approved. In credit: TP/FP/FN/TN map to predicting default vs repayment, where a false positive (predict default, would have repaid) is a wrongly declined applicant and a false negative is a loan that defaults. The matrix is the bridge between model metrics and P&L: attach a rupee value to each cell and threshold policy becomes arithmetic.

## Intuition

Stakeholders argue about "accuracy" because the four cells are hidden. Show the matrix with money attached and the argument becomes concrete: each false decline costs margin and possibly the customer; each missed fraud costs the transaction value plus chargeback fees and scheme penalties. In credit, the asymmetry is structural: a good loan earns a few percent spread, a defaulted loan can lose most of principal, so lenders rationally decline many would-be-good applicants — the matrix explains why approval rates look "too low" to growth teams.

## How it works

Build the matrix at the operating threshold on mature, representative data; report counts and rates (approval rate, false decline rate, fraud capture rate). Then value each cell:

```
Daily value = TP × (fraud loss avoided − review cost)
            − FP × (lost margin + support cost + churn risk)
            − FN × (fraud loss + chargeback fee)
            + TN × margin
```

In credit, expected profit per approved loan ≈ (1−PD) × margin − PD × LGD × exposure, where PD is probability of default and LGD loss given default. The approval cutoff sits where expected profit crosses zero after capital and operating costs. Segment matrices matter: aggregate performance can hide a segment (new users, a geography, a merchant category) where false declines are concentrated — both a revenue and a fairness problem. Also track the matrix over time; fraud attacks show up as FN spikes, a bad deploy as FP spikes.

Related rates: false positive rate = FP/(FP+TN); false discovery rate = FP/(TP+FP) = 1 − precision; specificity = TN/(TN+FP). In screening contexts (sanctions, AML), regulators care about both missed true matches and alert volumes that overwhelm investigators.

## Diagram

```text
[Confusion matrix]
  +-- [TP: fraud caught]
  +-- [FP: good user blocked]
  +-- [FN: fraud missed]
  +-- [TN: good user passes]
```

## Worked example (hypothetical)

Hypothetical fraud matrix, 1,000,000 transactions/day, 1,000 frauds (0.1%):

| | Actual fraud | Actual good |
|---|---|---|
| Flagged/blocked | TP 750 | FP 2,250 |
| Allowed | FN 250 | TN 996,750 |

Precision 25%, recall 75%, false decline rate 2,250/999,000 ≈ 0.23%. Values: average fraud loss ₹4,000, chargeback fee ₹500; false decline cost ₹180 (lost margin + support + churn expectation); review cost ignored for blocked. Daily cost = FN 250 × ₹4,500 + FP 2,250 × ₹180 = ₹1,125,000 + ₹405,000 = ₹1,530,000. A threshold change yielding TP 850, FP 6,000, FN 150: cost = 150×4,500 + 6,000×180 = 675,000 + 1,080,000 = ₹1,755,000 — worse despite catching more fraud. If flagged transactions instead get step-up verification costing ₹25 per FP, the second policy costs 675,000 + 150,000 = ₹825,000 — better. The matrix plus cell values, not recall alone, decides.

Credit mini-example (hypothetical): loan ₹100,000, margin if repaid ₹6,000, LGD 60% = ₹60,000 loss if default. Break-even PD: (1−p)×6,000 = p×60,000 → p ≈ 9.1%. Applicants above ~9% PD destroy value before costs — hence cutoffs that decline many people who would have repaid (FPs) are economically rational.

## Comparisons & trade-offs

| Cell | Fraud meaning | Credit meaning | Typical cost driver |
|---|---|---|---|
| TP | Fraud blocked | Defaulter declined | Review/ops cost |
| FP | False decline | Good applicant declined | Lost margin, churn, fairness |
| FN | Fraud allowed | Loan defaults | Loss + fees / LGD × exposure |
| TN | Good approved | Loan repays | Margin earned |

Actions per cell can be tiered — allow, step-up verify, manual review, block — which is really multiple thresholds, each with its own matrix.

## Failure modes & traps

- Reporting accuracy (99.75% here) while the business bleeds from the 0.25%.
- Valuing FP at zero because "we can apologise"; false declines churn customers silently.
- Ignoring that FN cost includes scheme fines and monitoring-programme risk, not just transaction loss.
- Aggregate matrix hiding segment-level harm or bias.
- Comparing matrices across periods with different fraud mix or label maturity.
- Treating declined credit applicants as known FPs — their true outcome is unobserved (reject inference problem).

## Interview follow-ups

**Q: Walk me through a fraud threshold decision.** A: Build the confusion matrix at candidate thresholds on mature data, attach cell values (fraud loss + fees, false-decline cost), compute total cost per day, check review capacity and segment effects, pick the minimum-cost operating point, and monitor the matrix live for attack or deploy anomalies.

**Q: Why do lenders decline applicants who would probably repay?** A: Asymmetric payoffs: margin on a good loan is small versus loss given default, so break-even PD is often under 10%. The FP cost is real but smaller than FN cost; pricing, collateral or smaller limits can shift the balance for marginal applicants.

**Q: How do you reduce false declines without letting fraud through?** A: Better features/signals to improve ranking, step-up verification instead of hard declines, allow-listing trusted behaviour, and segment-specific thresholds. Each converts FP cost into a cheaper action.

**Q: What do you monitor after launch?** A: The matrix itself by day and segment — approval rate, false decline rate, fraud bps, alert precision — with alerts on sudden cell movements, plus label-matured versions for truth.

## Cheat sheet

- Attach money to all four cells; threshold = minimum total cost.
- Fraud FN cost = loss + chargeback fee + scheme risk; FP cost = margin + churn.
- Credit break-even PD ≈ margin/(margin + LGD×exposure) form; asymmetry drives cutoffs.
- Tiered actions (allow/step-up/review/block) = multiple thresholds.
- Segment matrices reveal concentrated harm aggregates hide.
