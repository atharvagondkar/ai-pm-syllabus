---
title: error recovery and graceful degradation
group: TRACK B — AI Product Management (core to frontier)
order: 190
---
# error recovery and graceful degradation

> B8. AI UX and human–AI interaction [P0/L2]

## Definition
Error recovery and graceful degradation describe how an AI feature behaves when the model, a tool, or the data fails: the user still completes their task by another route, understands what happened, and loses no work. Graceful degradation means capability steps down in planned tiers — full AI, reduced AI, deterministic fallback, human handoff — instead of falling off a cliff from magic to error page.

## Intuition
AI systems fail probabilistically and partially: timeouts, rate limits, malformed outputs, empty retrieval, a tool returning stale data. Traditional software fails binary; AI fails fuzzy. Users judge the product at the failure moment. A feature that says "I couldn't read that scan — type the total or upload a clearer photo" retains trust; one that spins and dies teaches users to avoid it.

## Diagram

```text
Full AI -> smaller/faster model -> rules/templates -> manual workflow
  -> human support with context attached (graceful degradation tiers)
```

## How it works / Formal theory
Map failure classes and assign each a recovery: **model errors** (wrong but fluent) → verification cues, citations, edit affordances; **output-format errors** → schema validation, automatic repair/retry with constrained decoding; **tool/API errors** → retry with backoff, cached or stale-labelled data, queue for later; **retrieval emptiness** → say so, widen search, offer manual path; **safety refusals** → explain boundary, redirect; **latency** → streaming, progress states, async completion with notification. Design degradation tiers explicitly:

```
Tier 0 full AI → Tier 1 smaller/faster model → Tier 2 deterministic rules/templates
→ Tier 3 manual workflow preserved → Tier 4 human support with context attached
```

Rules: never lose user input; preserve partial results and label them partial; make retry idempotent so recovery doesn't duplicate actions; carry context into human handoff so users don't repeat themselves; and instrument every fallback — fallback rate is a product metric, not just an ops metric. Circuit breakers stop hammering a failing provider and flip tiers automatically; feature flags let you degrade a misbehaving capability without a deploy.

## Worked example (hypothetical)
Hypothetical: an invoice-extraction feature processes 20,000 invoices monthly. Provider outage for 3 hours would previously have blocked month-end close. With tiers: requests queue with a visible "processing delayed, ETA 2 hours" state; a smaller on-prem model handles single-page invoices at 91% field accuracy (vs 97%), flagged for review; multi-page invoices route to manual entry with the image pre-attached. Result (hypothetical): close completes on time, 1,900 invoices auto-processed, 300 manually keyed, zero lost. The fallback rate spike also triggers a provider review — degradation data becomes vendor leverage.

## Comparisons & trade-offs
| Failure | Bad recovery | Graceful recovery |
|---|---|---|
| Model timeout | Spinner, then error | Stream partial, queue async, notify |
| Malformed JSON output | Crash / raw text shown | Schema repair, retry, template fallback |
| Empty retrieval | Hallucinated answer | "No matching policy found" + broaden/manual |
| Tool returns stale data | Silent use | Label age, offer refresh |
| Refusal | Dead-end apology | Boundary + nearest allowed help |

## Failure modes & traps
- **Silent degradation**: quietly switching to a weaker model or stale cache; users notice quality drop without explanation and lose trust. Label the tier when it affects output.
- **Retry storms**: naive retries multiply cost and can duplicate side effects without idempotency keys.
- **Fallback that hallucinates**: when retrieval fails, the model answers from memory — the worst failure, because it looks like success.
- **Losing the user's work**: form resets on error; always persist drafts.
- **Untested fallbacks**: degradation paths that only run during incidents are broken when needed; game-day them.

## Interview follow-ups
**Q: How do you prioritise which failures to design for?** A: By frequency × user cost from logs and evals: timeouts and empty retrieval usually beat exotic model errors. Every top failure class gets a named recovery and an owner.
**Q: When should the system retry vs ask the user?** A: Retry transient, idempotent failures automatically with backoff; ask when the fix needs user information (clearer image, missing field) or a consequential choice.
**Q: How do you measure recovery quality?** A: Task completion rate during incidents, fallback-tier distribution, time-to-complete vs baseline, repeat-contact rate after handoff.
**Q: What is the minimum viable degradation?** A: Preserve input, explain plainly, offer the pre-AI manual path. If the AI feature's failure blocks the underlying task entirely, the architecture is wrong.

## Cheat sheet
- Plan tiers: full AI → smaller model → rules/templates → manual → human with context.
- Never lose input; label partial/stale results; idempotent retries.
- Empty retrieval must say so — never answer from memory silently.
- Fallback rate is a product metric; alert and review it.
- Test degradation paths before incidents do it for you.

## Metrics and rollout
Define service-level objectives per tier: for example, 99.5% of requests complete at tier 0 or 1, 99.9% complete at any tier including manual, and zero requests lose user input. Alert on tier distribution shifts, not only on hard errors, because a silent slide into fallback is an incident in slow motion. Roll out degradation in reverse order of glamour: manual path preservation and input persistence first, then queueing and async completion, then model fallbacks. Run quarterly game days that kill the primary provider in staging and verify each tier, the user messaging, and the support macros. Post-incident reviews should report how many users were degraded, for how long, and what they were told — that is the user-facing truth of reliability.
