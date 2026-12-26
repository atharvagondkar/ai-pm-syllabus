---
title: empty/error/loading states
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 28
---
# empty/error/loading states

> A2. Product sense, design and UX [P0/L2]

## Definition

Empty, error and loading states are the non-happy-path screens every product shows constantly: no data yet (empty), something failed (error), or work is in progress (loading). They are where trust is built or destroyed, especially in finance, because they answer the user's anxious questions: Did it work? Where is my money? What do I do now? A state is well designed when it explains what happened in plain language, preserves the user's work and context, and offers a clear next action.

There are distinct empty types — first-use (nothing created yet), no-results (search/filter found nothing), and cleared/completed (inbox zero) — each needing different copy and actions. Errors split into user errors (invalid input), system errors (server/network), and permission/business errors (limit exceeded, KYC pending).

## Intuition

These states are the product's bedside manner. A doctor who says "something's wrong, figure it out" loses the patient; one who says "this test failed because the sample was insufficient; here is the retest, it takes two minutes" keeps trust. A blank screen with a spinner is the shrug; a specific explanation with a recovery path is the professional.

## How it works / Formal theory

**Loading:** perceived performance rules — respond to input within ~100ms, show progress for waits beyond ~1 second, skeleton screens for content layouts, determinate progress bars when duration is known, honest status text for multi-step processes ("Verifying with your bank…"). Never block the whole screen for a partial update; never show a spinner with no timeout or escape. Optimistic UI (showing success before server confirmation) suits low-risk actions, never money movement without clear pending states.

**Empty:** first-use empties are onboarding — explain the value, show a sample or template, one primary action ("Create your first invoice"). No-results empties help broaden the search: show active filters, suggest corrections, offer to clear. Completed empties can celebrate briefly and suggest the next job.

**Error:** message anatomy — what happened, why (if known and safe), what it means for the user's money/data, and what to do next, with a reference ID for support. Preserve entered data; place errors inline at the field plus a summary for long forms; make retry safe (idempotent) and obvious.

```text
State design checklist:
Empty:  why empty + value of filling it + one clear action (+ sample)
Loading: feedback <100ms, progress >1s, skeleton for content,
         status text for steps, timeout with recovery
Error:  what + why + impact on money/data + next action + reference ID
        + preserved input + safe retry
```

Instrument states: how often each error occurs, retry success rate, empty-state conversion to first action. A frequent error state is a product bug with good manners.

## Diagram

```text
        [State: empty / loading / error]
            |
            v
        [Explain what + why]
            |
            v
        [Offer next action / retry]
            |
            v
        < Preserve user input >
            |
            v
        [Recover to success state]
```

## Worked example

Hypothetical: a payout dashboard shows new merchants a blank table and the word "No data." Activation stalls: merchants do not know whether payouts are broken or simply absent. Redesign: first-use empty explains "Your first payout will appear here after a customer pays you," with a sample payout row greyed as an example, a "Share payment link" action, and expected settlement timing. Separately, payout failures previously showed "Error 500"; now they show reason categories — "Beneficiary bank rejected: account closed" — with next action and reference ID, and a safe retry for transient failures. Loading a 400-row report gets a skeleton plus progress text instead of a frozen screen. First-payout activation rises 11 points, "where is my money" tickets fall 38% (hypothetical).

## Comparisons & trade-offs

| State | User question | Good response | Bad response |
|---|---|---|---|
| First-use empty | Is this broken or new? | Value explanation, sample, first action | Blank screen, "No data" |
| No-results empty | Did I search wrong? | Show filters, suggestions, clear action | Dead end |
| Loading | Is it working? How long? | Skeleton/progress, status text | Frozen screen, endless spinner |
| User error | What did I do wrong? | Inline, specific, preserved input | "Invalid input", cleared form |
| System error | Is my money safe? | Impact statement, retry, reference ID | "Error 500", no recourse |
| Permission/limit | Why blocked? | Reason, limit, path to raise/verify | Generic failure |

Trade-off: detailed error reasons help users and attackers; reveal enough to act, never security internals (e.g. do not confirm whether an account exists on password reset).

## Failure modes & traps

- Blank empties that read as bugs and kill first-use activation.
- Spinners without timeout, status or cancel; users force-quit and retry, creating duplicates in money flows.
- Error messages with codes only, cleared forms, and no reference ID for support.
- Optimistic success on payments that later fail silently — trust-destroying.
- Same generic error for every failure, so users cannot self-recover and support cannot triage.
- Designing states last, after happy-path launch, when they are most of what new users see.

## Interview follow-ups

**Q1: Why do empty states matter commercially?** A: They are the first screen most new users see; a guiding empty converts to first action, a blank one reads as broken and churns. Measure empty-to-action conversion.

**Q2: Design an error for a failed payment.** A: State what happened, whether money moved, reason category in plain language, next action (retry safely, fix details, contact bank), reference ID, and preserved context. Never leave money status ambiguous.

**Q3: Skeleton vs spinner?** A: Skeleton for content-shaped waits (lists, dashboards) to reduce perceived time; spinner/progress for actions and indeterminate short waits; status text for multi-step processes.

**Q4: How much error detail is safe?** A: Enough to act, not enough to exploit: no security internals, no account-existence leaks, but specific field-level guidance for input errors.

**Q5: How do you prioritise state improvements?** A: Instrument frequency and impact: most-seen errors and empties on activation paths first, weighted by support-ticket volume.

## Cheat sheet

- Empty = onboarding: why, value, sample, one action.
- Loading: feedback <100ms, progress >1s, skeleton for content, timeouts with recovery.
- Error = what + why + money/data impact + next action + reference ID + preserved input.
- Instrument states; frequent errors are bugs, not copy problems.
