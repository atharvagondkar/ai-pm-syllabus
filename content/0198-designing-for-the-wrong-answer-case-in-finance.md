---
title: designing for the wrong-answer case in finance
group: TRACK B — AI Product Management (core to frontier)
order: 198
---
# designing for the wrong-answer case in finance

> B8. AI UX and human–AI interaction [P0/L2]

## Definition
Designing for the wrong-answer case in finance means assuming the AI will sometimes be incorrect about amounts, rates, eligibility, dates or advice — and building the product so those errors are caught before money moves, are visible when they occur, and are remediable afterwards. It is the application of safety engineering to financial AI: error is a design input, not an embarrassment.

## Intuition
In most software, a wrong answer costs a retry. In finance, a wrong answer can cost money, credit standing, regulatory standing and trust that takes years to rebuild. A misstated fee, a hallucinated exchange rate, a wrongly denied claim — each is small in probability and large in consequence. The design question flips from "how accurate is the model?" to "what happens on the day it is wrong, at scale, to a vulnerable customer?"

## Diagram

```text
Wrong answer in finance -> user may act -> monetary loss
Design: verify figures, show sources, confirm before money moves
Drive down P(undetected) and loss size, not only P(wrong)
```

## How it works / Formal theory
Layer defences by error type. **Numeric errors**: never let the model generate amounts freehand where a system of record exists — retrieve balances, rates and fees from deterministic sources and let the model phrase, not compute; validate extracted numbers against source documents and arithmetic checks (totals equal sum of parts). **Eligibility and decision errors**: rules engines decide, models explain; adverse outcomes carry reasons, appeal paths and human review. **Advice errors**: constrain to education and general information unless licensed; suitability checks before personalised recommendations. **Stale-data errors**: timestamp every figure shown ("Rate as of 09:41 SGT") and expire quotes. Structural patterns: confirmation screens restating amount, recipient and fees before commitment; cooling-off and undo windows; transaction limits for AI-initiated actions; pre-commit simulation ("this will leave your balance at X"); post-error remediation playbooks — proactive correction notices, automatic refunds, fee waivers — designed before launch, not improvised during an incident. Quantify with expected loss and set error budgets per journey: a balance enquiry tolerates different accuracy than a payment instruction.

```
expected loss per journey = volume × P(wrong) × P(undetected) × avg loss
design target: drive P(undetected) and avg loss down, not only P(wrong)
```

Regulatory overlay: consumer-protection rules, fair-treatment obligations and complaint-handling requirements mean wrong answers create casework, redress and reporting duties; design the audit trail (what was shown, when, from which data) so any individual answer can be reconstructed.

## Worked example (hypothetical)
Hypothetical: an AI assistant answers "what will this international transfer cost?" Model-generated fees are wrong 3% of the time. Redesign: fee and FX rate retrieved from the pricing engine, model only formats; quote screen shows amount, fee, rate, recipient amount and expiry (60 seconds); confirmation restates recipient name and account; if the executed fee differs from the quoted fee, the difference is auto-refunded with a notification. Hypothetical outcome: wrong-quote complaints fall 90%, and residual errors cost the bank small refunds instead of ombudsman cases. Accuracy of the model barely changed; the system around it did.

## Comparisons & trade-offs
| Defence | Error caught | Cost | Limit |
|---|---|---|---|
| Retrieve, don't generate numbers | Hallucinated figures | Integration work | Source data can still be stale |
| Confirmation restatement | User/model mismatch | One tap friction | Habituation on frequent actions |
| Limits + undo windows | Large irreversible loss | Slower completion | Doesn't help wrong advice |
| Human review of adverse outcomes | Wrong denials | Ops cost, latency | Reviewer quality variance |
| Auto-remediation | Residual harm | Refund cost | Needs detection to trigger |

## Failure modes & traps
- **Fluent wrongness**: a confident, well-formatted wrong fee is believed; formatting must not outrun verification.
- **Confirmation that repeats the error**: restating the model's wrong number confirms nothing; confirmation must source from systems of record.
- **Silent correction**: fixing an error without telling affected customers; regulators expect proactive redress.
- **Vulnerable-customer blindness**: error impact concentrates on users least able to absorb or contest it; test journeys with that lens.
- **Advice creep**: educational content sliding into personalised recommendation without licensing or suitability process.
- **No reconstruction**: unable to show what a customer was told; every financial answer needs a stored artefact.

## Interview follow-ups
**Q: Model is 99% accurate on fee answers. Ship it?** A: At 1M answers monthly, 1% is 10,000 wrong fees. Ship only with retrieval-sourced numbers, quote expiry and auto-remediation; accuracy alone doesn't clear the bar.
**Q: Where do you put friction in a payment journey?** A: At commitment, restating amount, recipient and total cost from systems of record; friction proportional to value and irreversibility.
**Q: A wrong answer reached 5,000 customers. First moves?** A: Stop the source, identify affected customers from audit logs, proactive correction and redress, regulator notification assessment, then root-cause. Communication before customers discover it themselves.
**Q: How do error budgets work here?** A: Per journey, define tolerable wrong-answer rate and loss; breach triggers autonomy reduction or feature pause, pre-agreed with risk owners.

## Cheat sheet
- Retrieve numbers from systems of record; model phrases, never computes money.
- Confirmation restates amount/recipient/fees from source data, with quote expiry.
- Rules decide eligibility; models explain; adverse outcomes get reasons and appeal.
- Design remediation before launch: correction notices, auto-refunds, redress.
- Store every financial answer artefact for reconstruction and complaints.

## Metrics and rollout
Track wrong-answer rate by journey via sampled review and complaint coding, detection source (system, user, regulator), time-to-remediation, and redress cost per 10,000 interactions. Report these to risk governance alongside growth metrics so trade-offs are explicit. Roll out financial AI in widening circles: read-only information, then prepared actions with confirmation, then bounded autonomy with limits — each stage gated on measured error and remediation performance. Pre-write customer communication templates for the top failure scenarios; the worst day is the wrong day to draft them.
