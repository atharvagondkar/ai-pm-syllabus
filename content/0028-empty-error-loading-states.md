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

## Visual diagram

<svg viewBox="0 0 720 170" width="100%" height="auto" role="img" aria-label="empty/error/loading states diagram" style="max-width:720px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="77" y="76" text-anchor="middle" fill="currentColor" font-size="14">Empty</text>
<text x="77" y="96" text-anchor="middle" fill="currentColor" font-size="14">first-run/no data</text>
<line x1="137" y1="81" x2="159" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="162" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="218" y="76" text-anchor="middle" fill="currentColor" font-size="14">Loading</text>
<text x="218" y="96" text-anchor="middle" fill="currentColor" font-size="14">skeleton/progress</text>
<line x1="278" y1="81" x2="300" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="303" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="360" y="76" text-anchor="middle" fill="currentColor" font-size="14">Error</text>
<text x="360" y="96" text-anchor="middle" fill="currentColor" font-size="14">what+recovery</text>
<line x1="420" y1="81" x2="442" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="445" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="502" y="76" text-anchor="middle" fill="currentColor" font-size="14">Partial</text>
<text x="502" y="96" text-anchor="middle" fill="currentColor" font-size="14">degraded data</text>
<line x1="561" y1="81" x2="583" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="586" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="643" y="76" text-anchor="middle" fill="currentColor" font-size="14">Success</text>
<text x="643" y="96" text-anchor="middle" fill="currentColor" font-size="14">confirmation</text>
</svg>

*Figure: empty/error/loading states — flow from left to right; each stage feeds evidence into the next.*

## Expert deep dive

State design is where product quality is actually judged, because users remember failures. **Empty states** split into first-run (teach and prompt the first action), no-results (help reformulate), and cleared (celebrate or confirm) — each needs different copy and actions; a blank screen with 'No data' wastes the highest-intent moment. **Loading states**: skeletons for predictable layouts, progress indication beyond ~1 second, honest messaging beyond ~10 seconds, and never a spinner that hides whether money moved. **Error states** must answer three questions: what happened, what it means for the user's money/data, and what to do next — with error codes for support, retry where safe, and idempotency so retrying a payment cannot double-charge.

The full state matrix per screen — default, loading, empty, partial, error, offline, permission-denied, success — belongs in specs and Figma, not discovered in QA. Finance adds ambiguous states: payment pending with bank, refund initiated but not credited, KYC under review. Each needs expected timeline, what the user should and should not do (do not pay again), and proactive notification when resolved.

AI features add generating/streaming, low-confidence, refused and tool-failure states; design them as first-class, with graceful degradation to search, templates or human help.

## Second worked example (numerical)

Error-state economics (hypothetical): payment failure rate 6% on 500,000 monthly attempts = 30,000 failures. Current generic error → 55% abandon, 20% call support (6,000 calls × ₹180 = ₹10.8 lakh/month). Clear error taxonomy (insufficient funds, bank timeout — do not retry yet, wrong details) with specific recovery could cut support calls 40% (save ₹4.3 lakh/month) and recover 15% more retries (4,500 transactions × ₹45 contribution = ₹2 lakh/month). $$\text{State design ROI} = \text{deflection} + \text{recovered conversion}$$ — states are revenue work.

## PM metrics and decisions

**Metrics and decisions:** error rate by type, recovery/retry success, support contacts per error type, empty-state first-action conversion, loading abandonment. Decision: enumerate the state matrix in every spec; instrument errors as product analytics, not just engineering logs.

## Practice questions with solutions

**P1. Designs show only the happy path. Your move?**

Solution: Require the state matrix — empty, loading, error, partial, offline, success — in Figma and acceptance criteria before build.

**P2. Write an error message for a bank timeout during payment.**

Solution: State what happened, that money status is being confirmed and not to pay again, expected resolution time, and how they will be notified; include a reference ID.

**P3. Empty dashboard for a new merchant — design it.**

Solution: Teach the first value action (create payment link / complete KYC), show progress, sample data clearly labelled if used, no dead-end 'no data'.

## Advanced nuance and decision checklist

Advanced nuance: state design includes timing — how long pending is normal before escalation, when to notify proactively, when a loading state should become an error with recovery. Skeleton screens should match layout to avoid content jump; spinners without context increase perceived wait and abandonment. Error taxonomy shared between product, engineering and support means users, agents and dashboards use the same words. Checklist: state matrix per screen in spec, error messages with cause/money-status/next-step/reference, retry safety via idempotency, pending-state timelines and notifications, error analytics reviewed weekly. States are where trust is won or lost daily.

## Worked decision scenario

Scenario: payment pending state redesigned to show bank processing stage, expected resolution time, explicit do-not-pay-again guidance and proactive notification. Duplicate payments and support calls fall measurably. The state was always happening; designing it honestly converted anxiety into trust. Enumerate states, then design the anxious ones first.

## Cheat sheet

- Empty = onboarding: why, value, sample, one action.
- Loading: feedback <100ms, progress >1s, skeleton for content, timeouts with recovery.
- Error = what + why + money/data impact + next action + reference ID + preserved input.
- Instrument states; frequent errors are bugs, not copy problems.

## Sources

- [Nielsen Norman Group — empty states and error messages](https://www.nngroup.com/)
- [Material Design — states and communication](https://m3.material.io/)
- [GOV.UK — error message guidance](https://www.gov.uk/service-manual/design)
