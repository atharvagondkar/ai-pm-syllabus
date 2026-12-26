---
title: Failure recovery UX: retries, rollback, escalation, graceful degradation
group: Latest — Dec 2026 update
order: 351
---
# Failure recovery UX: retries, rollback, escalation, graceful degradation

## Definition

Failure recovery UX is the designed behaviour of an agent when things go wrong: tool errors, timeouts, wrong results, policy blocks, exhausted budgets, and its own mistakes. It covers retry policy (how often, with what backoff, visible how), rollback and compensating actions (undoing or offsetting completed steps), escalation to humans with context handover, and graceful degradation (delivering partial value honestly instead of failing whole or fabricating completion). Users judge agents disproportionately by failure behaviour, because failure is when trust is tested.

## Intuition

Airlines are not loved for sunny-day flights; they are remembered for how a cancellation was handled — rebooked proactively with a meal voucher, or abandoned at a gate with a shrug. Agents fail constantly at small scale: APIs time out, documents are missing, instructions are ambiguous. A product that retries sensibly, says what happened in plain language, offers the partial result, and hands a human the full story feels competent. One that spins silently, repeats the same error, or cheerfully invents success feels dangerous — and gets its permissions revoked.

## Diagram

```text
failure --> retry (bounded) --> fallback / degrade --> escalate
                |                    |                     |
                +---- user sees status + undo path --------+
```

## How it works / Formal theory

Classify failures before designing responses. **Transient** (timeout, rate limit): retry with exponential backoff and jitter, bounded attempts, idempotency protection. **Permanent** (invalid input, missing permission): stop, explain, ask or escalate — retrying is waste. **Partial** (3 of 5 sources retrieved): deliver degraded result with gaps labelled. **Self-inflicted** (wrong booking made): compensating action — cancel, refund, correct — with user notification. Escalation packages context: goal, steps taken, evidence, error, and what decision is needed, so humans start where the agent stopped, not from zero.

```
recovery rate = tasks eventually succeeding after a failure / tasks with failures
retry budget: max attempts k, backoff b*2^i + jitter, total time cap
escalation quality = human resolution without re-asking user for known facts
repeat-contact rate = users returning about same issue within 7 days
honest-progress: every state shown to user maps to a real system state
```

Progress communication is part of recovery: honest states ("waiting on vendor", "retrying, attempt 2 of 3", "blocked on your approval") beat a spinner that implies progress. Error messages should name consequence and next step, not stack traces: "Payment didn't go through; no charge was made; retry or use another card?" PMs own the taxonomy, budgets, copy and escalation thresholds; engineering owns mechanisms. Recovery behaviour needs evals too — fault injection in testing, measuring recovery rate per failure class.

## Worked example

Hypothetical: a travel-booking agent. V1 failure behaviour: silent retries, generic "something went wrong", full restart on error. Metrics: recovery rate 31%, repeat-contact rate 18%, users abandoning after first failure 44%. V2: classified retries (3 attempts, backoff, idempotent booking calls), partial itineraries delivered with missing leg flagged, compensating cancellation when a hotel booking fails after flight success, escalation to human agents with full context package, plain-language status at each state. Hypothetical results: recovery rate 67%, repeat contacts 7%, post-failure abandonment 19%, and — counterintuitively — higher trust scores than a competitor with fewer failures but opaque handling. Failure volume barely changed; failure experience transformed the product.

## Comparisons & trade-offs

| Strategy | User experience | Cost | Risk | Fits |
|---|---|---|---|---|
| Silent infinite retry | Spinner, then surprise | Token/time burn | Duplicate side effects | Never |
| Bounded retry + status | Informed waiting | Modest | Low with idempotency | Transient failures |
| Graceful degradation | Partial value, gaps labelled | Low | User over-trusts partial | Multi-source tasks |
| Rollback/compensation | Mistakes undone visibly | Engineering effort | Compensation itself fails | Reversible actions |
| Human escalation | Accountable resolution | Staffing | Slow, context loss if unpackaged | High stakes, ambiguity |

## Failure modes & traps

- **Fabricated success:** agent reports completion it did not achieve — the trust-killing failure.
- **Retry storms:** unbounded retries hammering a struggling API and multiplying side effects.
- **Context-free escalation:** human receives "user is unhappy" and re-asks everything.
- **Blame-the-user errors:** "invalid request" for what was actually a system timeout.
- **Rollback without notice:** silently undoing actions users already relied on.

## Interview follow-ups

**Q: How do you design retry policy?** A: Classify transient versus permanent; bounded attempts with backoff/jitter and idempotency for transient; stop and explain for permanent; surface status honestly.

**Q: When degrade versus fail?** A: Degrade when partial value is real and gaps can be labelled clearly; fail when partial results would mislead decisions.

**Q: What goes in an escalation package?** A: Goal, steps and evidence, exact failure, user commitments made, and the specific decision needed — no re-asking known facts.

**Q: How do you test recovery?** A: Fault injection per failure class in evals; measure recovery rate, escalation quality and repeat-contact rate in production.

**Q: Rollback versus compensation?** A: Rollback restores prior state where possible; compensation offsets effects that cannot be undone (refund, correction message) — with user notification either way.

## Operating notes

Build a failure taxonomy dashboard: volume, recovery rate, escalation rate and repeat-contact rate per failure class, reviewed weekly with support. Every new failure class discovered in production gets a designed response — retry rule, degradation behaviour, copy, escalation path — rather than an improvised error string. Sample escalations and score whether humans could act without re-asking the user; that score is the escalation-package quality metric. Include fault-injection cases in release evals so recovery behaviour regresses visibly, and treat fabricated-success incidents as severity-one trust bugs regardless of their frequency.

## Cheat sheet

- Classify failures: transient, permanent, partial, self-inflicted — each gets a designed response.
- Bounded retries with backoff and idempotency; honest progress states.
- Degrade with labelled gaps; never fabricate completion.
- Escalate with a context package, not a shrug.
- Metrics: recovery rate, repeat-contact rate, post-failure abandonment.
