---
title: undo and reversibility
group: TRACK B — AI Product Management (core to frontier)
order: 186
---
# undo and reversibility

> B8. AI UX and human–AI interaction [P0/L2]

## Definition
Undo and reversibility mean an AI action can be inspected, cancelled before it commits, or compensated after it commits, restoring the user to a state equivalent to before the action — or explicitly stating what cannot be restored. In product terms it is a property of the action, not a button: a draft email is fully reversible, a sent payment is only compensable via refund, and a disclosed secret is irreversible. Good AI UX classifies every tool call into these three classes before deciding how much autonomy to grant.

## Intuition
Users forgive a wrong suggestion; they do not forgive a wrong irreversible action taken on their behalf. Reversibility converts model error from a catastrophe into a nuisance, which is what makes higher autonomy acceptable. Think of it as insurance priced in friction: the cheaper and more complete the undo, the less confirmation you need up front. Conversely, where undo is impossible, friction must move earlier — previews, confirmations, cooling-off periods.

## Diagram

```text
AI action -> visible change log -> Undo / revert to prior state
Irreversible action -> confirm first, or stage it (draft -> send)
```

## How it works / Formal theory
Classify actions on two axes: reversibility (full / compensable / irreversible) and blast radius (one record, one account, many customers, external parties). Then set the control proportionally.

```
expected harm ≈ P(error) × cost_if_wrong × (1 − recovery_rate)
autonomy allowed when expected harm < friction cost of confirming every action
```

Implementation patterns: (1) **Draft-first** — AI writes to a staging state (draft, proposed change-set, dry-run diff) and commit is a separate step. (2) **Soft delete / versioning** — records carry versions and tombstones so restore is a pointer move, not a reconstruction. (3) **Compensating transactions** (saga pattern) — each step has a paired inverse: payment → refund, booking → cancellation, message → correction notice. (4) **Undo window** — delayed commit, e.g. "send in 30 seconds, tap to cancel", Gmail-style. (5) **Idempotency keys** so a retried action does not double-commit while the user is undoing. Every AI action should log actor, inputs, before-state and after-state so undo is computed from data, not guessed by the model. Never let the model itself perform undo by free-form generation; undo must be a deterministic inverse operation.

## Worked example (hypothetical)
Hypothetical: an AI assistant re-categorises 10,000 expense transactions for a finance team. Error rate on ambiguous merchants is 4%, so 400 records are wrong. With versioned records and a bulk "revert this run" action, recovery takes one click and 2 minutes; expected harm is near zero, so no per-item confirmation is needed. Contrast auto-paying those expenses: the same 4% error on an average $80 item is $3,200 misdirected, recovery via refund succeeds only 70% of the time and takes days. Same model, same accuracy — reversibility, not accuracy, decides that categorisation can be autonomous and payment cannot.

## Comparisons & trade-offs
| Mechanism | Recovery completeness | Friction | Best for |
|---|---|---|---|
| Draft / preview then commit | Full | Medium, every time | External messages, documents |
| Undo window (delayed commit) | Full within window | Low | Sends, deletes |
| Versioning / soft delete | Full | None until needed | Records, configs, prompts |
| Compensating transaction | Partial, slow | None up front | Payments, bookings |
| Confirmation dialog | Prevents, does not recover | High, habituates | Irreversible, high-value acts |

## Failure modes & traps
- **Fake undo**: a button that hides the item in UI but the downstream system already consumed it (webhook fired, email sent). Test undo end-to-end, not visually.
- **Undo that the model improvises**: asking the LLM to "reverse what you did" creates a second stochastic action. Inverses must be code.
- **Partial cascade**: reverting the parent record but not notifications, ledger entries or third-party syncs it triggered.
- **Expired undo**: window shorter than the time users need to notice the error; error discovery is often hours later, so keep version history beyond the toast.
- **Confirmation fatigue**: confirming everything trains users to click through, destroying protection exactly where it matters.

## Interview follow-ups
**Q: Which AI actions would you never make autonomous?** A: Irreversible ones with external blast radius — sending money, deleting data permanently, messaging customers, changing access permissions. Those get draft-first plus explicit approval regardless of model accuracy.
**Q: How do you measure reversibility quality?** A: Undo success rate, time-to-restore, percentage of AI actions with a tested inverse, and residual loss after recovery. Target: 100% of autonomous actions have a deterministic inverse or compensating path.
**Q: Undo window or confirmation dialog?** A: Undo window for frequent low-stakes actions because it preserves flow and catches errors users notice immediately; confirmation for rare high-stakes ones where prevention beats recovery.
**Q: What if a third party already acted on the AI's output?** A: Then you are in compensation and communication territory: correction notice, refund, audit record of who saw what. Design so externalisation is the last, gated step.

## Cheat sheet
- Three classes: fully reversible, compensable, irreversible — classify every tool call.
- Autonomy budget rises with recovery rate; expected harm = P(error) × cost × (1 − recovery).
- Patterns: draft-first, undo window, versioning/soft-delete, saga compensation, idempotency keys.
- Undo is deterministic code with before/after state logged; never model-improvised.
- Gate the externalising step; keep history longer than error-discovery time.

## Metrics and rollout
Instrument every autonomous action with its reversibility class and track undo rate, undo success rate, median time from action to undo, and residual loss after recovery, sliced by action type. A rising undo rate on one class usually signals a quality or targeting problem, not user indecision; a near-zero undo rate alongside complaints signals users cannot find or do not trust the undo. Roll out autonomy in the order of reversibility: drafts first, then versioned record changes, then compensable external actions with approval, and irreversible actions last or never. In design reviews, require each proposed tool to name its inverse operation and its failure state before it ships; "we will add undo later" should block launch for anything beyond drafts, because retrofitting before-state capture after data has mutated is often impossible.
