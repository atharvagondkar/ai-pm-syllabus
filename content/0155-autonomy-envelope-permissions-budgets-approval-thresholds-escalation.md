---
title: autonomy envelope (permissions, budgets, approval thresholds, escalation)
group: TRACK B — AI Product Management (core to frontier)
order: 155
---

# Autonomy envelope (permissions, budgets, approval thresholds, escalation)

## Definition
An autonomy envelope is the explicit boundary within which an agent may act without asking: which tools and data it may use, how much money, time and compute it may spend, which actions need approval above which thresholds, and what triggers escalation to a human. It is a product and policy artefact, versioned and auditable, not a vibe in a system prompt. Everything inside the envelope is the agent's discretion; everything outside requires permission or stops.

## Intuition
A company credit card with a limit, approved merchant categories and a manager who gets pinged above a threshold. The cardholder does not ask before every coffee, and cannot buy a car. The envelope is what lets you delegate at speed: trust is not binary, it is a shaped region, and good design makes the region as large as the evidence supports — no larger.

## Diagram

```text
Proposed action -> [tool allowed? scope? amount<=threshold?
                    budget + time left?] --all yes--> execute + log
                                      --any no---> approval / escalate
```

## How it works / Formal theory
An envelope has at least five dimensions. Permissions: tools, data scopes, and whether each is read or write. Budgets: tokens, tool calls, wall-clock time, and money the agent may commit. Thresholds: approval required above amount X, for recipients outside set Y, for actions affecting more than N records. Escalation triggers: low confidence, repeated failure, policy conflict, user distress, anything irreversible. Expiry: envelopes can be per-task, per-session or standing, and standing envelopes need review dates.

Enforcement must live in the runtime, not the prompt. A prompt saying "never spend over Rs 10,000" is a request; a tool layer that rejects calls above the limit is a control. The model may be manipulated by injected content; the envelope check cannot be.

```
allow(action) if:
  tool in permitted_tools AND scope within data_scope
  AND amount <= threshold[action_type]
  AND spent + cost <= budget AND elapsed <= time_limit
else: require approval or escalate, with reason logged
```

Envelope design is also a negotiation surface with customers: enterprise buyers ask exactly these questions — what can it do, what can it spend, who approves, what is logged. A clear envelope is a sales asset. Per-customer and per-role envelopes follow naturally: an intern's agent and a finance director's agent should not share one.

Widening the envelope should be evidence-based and incremental: one dimension at a time, with monitoring on the newly permitted region and a pre-agreed rollback trigger.

## Worked example
Hypothetical: a procurement agent's envelope: read catalogue and inventory; create purchase orders up to Rs 25,000 per order and Rs 2,00,000 per day from approved vendors; anything above, or any new vendor, needs manager approval; escalate on price variance over 10% from last purchase; task budget 15 minutes and a fixed token cap. In its first month it places 340 orders autonomously, escalates 41, and one escalation catches a vendor price error worth Rs 18,000. Finance then raises the per-order limit to Rs 40,000 for two proven categories only. The envelope grew where evidence was strong and stayed put elsewhere — the pattern to copy.

## Comparisons & trade-offs
| Design | Speed | Risk | Overhead | Fits |
|---|---|---|---|---|
| Wide envelope, post-hoc audit | Fast | Higher tail risk | Low | Low-value, reversible actions |
| Narrow envelope, many gates | Slow | Low | Reviewer cost | Regulated, irreversible actions |
| Tiered by amount/category | Balanced | Bounded | Policy design effort | Most real deployments |
| Prompt-only instructions | Fast | Uncontrolled | None | Never for real side effects |

## Failure modes & traps
- **Envelope in the prompt only:** injection or model error walks straight through it. Enforce in the tool layer.
- **One dimension forgotten:** spend capped but not time; tools capped but data scope wide open; per-action limit but no daily aggregate, so 500 small actions drain the budget.
- **Threshold gaming:** actions split to stay under limits — by the model optimising, or by users. Aggregate limits and anomaly detection answer this.
- **Escalation to nowhere:** triggers fire but no staffed queue receives them; the agent stalls or, worse, proceeds.
- **Static envelope:** never widened despite evidence (value left on the table) or never narrowed after incidents.
- **Invisible envelope:** users cannot see what the agent may do on their behalf, so trust and error reporting both suffer.

## Interview follow-ups
**Q: What belongs in an autonomy envelope?**
A: Permissions (tools, data, read/write), budgets (money, tokens, time, calls), approval thresholds, escalation triggers and expiry — enforced in the runtime and logged.

**Q: Why not just instruct the model in the prompt?**
A: Prompts are advisory and manipulable; envelope checks in the tool layer are deterministic. Defence in depth uses both, but only one is a control.

**Q: How do you widen an envelope safely?**
A: One dimension at a time, on approval-rate and incident evidence, with monitoring on the new region and a rollback trigger agreed before widening.

**Q: Per-action limit versus aggregate limit?**
A: You need both; per-action caps bound single mistakes, aggregates bound splitting, loops and slow drains.

**Q: How do enterprises evaluate your agent?**
A: Largely by its envelope: what it can access, spend and change, who approves, and what audit trail exists. A crisp envelope shortens security review.

## Cheat sheet
- Envelope = permissions + budgets + thresholds + escalation + expiry.
- Enforce in the runtime/tool layer, never only in the prompt.
- Cap per-action and aggregate spend, time, calls and tokens.
- Escalation triggers need a staffed destination and a deadline policy.
- Widen one dimension at a time on evidence; pre-agree rollback.
- Show users the envelope; visibility is part of trust.
