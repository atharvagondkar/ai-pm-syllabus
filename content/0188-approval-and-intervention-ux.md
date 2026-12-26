---
title: approval and intervention UX
group: TRACK B — AI Product Management (core to frontier)
order: 188
---
# approval and intervention UX

> B8. AI UX and human–AI interaction [P0/L2]

## Definition
Approval and intervention UX is the set of controls by which a human authorises, edits, redirects, pauses or stops AI actions — before execution (approval gates), during execution (interrupt, steer), and after execution (reject, revert). It operationalises human-in-the-loop: the design question is not whether a human is involved, but where their judgement is applied so it catches real errors without becoming a rubber stamp.

## Intuition
Approval is a scarce resource: human attention. Spend it where error cost is high and human judgement actually outperforms the model. If you gate everything, reviewers stop reading and approve reflexively — the gate becomes decoration that adds latency and false assurance. If you gate nothing, the first visible failure destroys trust. The craft is allocating attention by risk.

## Diagram

```text
Agent proposes consequential action -> approval card (what/why/cost)
User: approve / edit / reject -> agent proceeds or replans; all logged
```

## How it works / Formal theory
Design four elements. **Trigger policy**: which actions need approval — by irreversibility, value threshold, novelty, low model confidence, or policy sensitivity. **Review payload**: what the approver sees — proposed action, diff against current state, evidence, confidence, and what happens if rejected; never just "Approve?" with no context. **Actions available**: approve, edit-then-approve, reject with reason, escalate, and bulk-approve for homogeneous low-risk batches with sampling. **Queue mechanics**: SLA timers, delegation, expiry (stale approvals auto-cancel), and separation of duties for high-value items (requester ≠ approver). Measure reviewer behaviour: approval rate, median review time, override rate. A 99.5% approval rate with 2-second reviews signals a broken gate — either the model is so good the gate should be sampled, or reviewers have given up. Intervention during execution needs a visible stop control and checkpointing so stopping leaves a consistent state, not half-written records.

```
gate an action when: P(error) × cost_of_error > review_cost + delay_cost
sample-review when error cost is low but drift detection still matters
```

## Worked example (hypothetical)
Hypothetical: an AI agent processes supplier invoice payments. Policy: auto-pay under $1,000 from known vendors with matching PO; approval required above $1,000, for new vendors, or when bank details changed. Of 5,000 monthly invoices, 4,200 auto-pay, 800 enter the queue. Reviewers see invoice image, extracted fields, PO match status and bank-detail diff. Median review is 45 seconds; rejection rate 6%, mostly duplicate invoices. The bank-detail-change rule catches the highest-value fraud pattern while the queue stays small enough that reviewers still read. If everything were gated, 5,000 reviews at 45 seconds is 62 hours monthly — and quality would collapse.

## Comparisons & trade-offs
| Pattern | Catches errors | Latency | Failure risk |
|---|---|---|---|
| Approve every action | In theory | High | Rubber-stamping |
| Risk-based gates | Where it matters | Low overall | Threshold gaming, missed classes |
| Post-hoc sampling review | Drift, not single errors | None | Harm already done |
| Edit-then-approve | Yes, and improves data | Medium | Reviewer becomes unpaid operator |
| Two-person rule | Fraud, collusion-resistant | Highest | Bottlenecks, diffusion of responsibility |

## Failure modes & traps
- **Context-free approval**: approver cannot verify, so they trust the AI — the gate adds accountability theatre, not safety. If a human cannot realistically check it, redesign the payload or drop the gate.
- **Alert fatigue**: too many low-value gates; the one critical approval gets clicked through.
- **Stale approvals**: approving a proposal whose underlying data changed hours ago; bind approval to a state version and expire it.
- **No reject path with feedback**: rejections without reasons teach the system nothing and frustrate reviewers.
- **Blame sink**: using approval to transfer liability to the reviewer for model behaviour they could not assess. Regulators and courts see through this.

## Interview follow-ups
**Q: How do you stop rubber-stamping?** A: Fewer, higher-value gates; rich review payloads; monitor approval rate and review time; seed known-bad items to test reviewer vigilance; rotate and cap queue load.
**Q: When is human approval the wrong control?** A: When volume or speed exceeds human capacity, or the human has no informational advantage. Then use constraints, simulations, sampling and post-hoc audit instead.
**Q: What metrics for an approval queue?** A: Queue age vs SLA, approval/override rates, seeded-error catch rate, downstream error rate of approved items, reviewer time per decision.
**Q: How do approvals interact with autonomy over time?** A: Earn autonomy: start gated, publish accuracy by action class, relax thresholds where sustained performance and low harm justify it, tighten automatically on incidents.

## Cheat sheet
- Gate by risk: irreversibility × value × novelty × low confidence.
- Payload = proposed action + diff + evidence + consequence of rejection.
- 99%+ approval with seconds-long reviews = broken gate; sample instead.
- Expire stale approvals; separate requester and approver for high value.
- Capture rejection reasons; they are training and policy data.

## Metrics and rollout
Run the queue as an operations product: track arrival rate, reviewer capacity, queue age percentiles, SLA breach rate, and decision quality measured by downstream outcomes of approved and rejected items. Staffing maths matters — if arrivals exceed reviewer throughput at quality-preserving review times, the answer is narrower gates or better models, not faster clicking. Roll out gates conservatively for a new action class, publish weekly accuracy and override data, and pre-commit to the thresholds at which gates relax or tighten, so autonomy changes are evidence-driven rather than vibes-driven. Include reviewer experience in the roadmap: keyboard shortcuts, batch handling and clear diffs are safety features, because a miserable queue produces careless approvals.
