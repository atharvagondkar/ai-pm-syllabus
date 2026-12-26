---
title: launch checklists and go-to-market readiness
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 43
---
# launch checklists and go-to-market readiness

> A4. Execution and delivery [P0/L2]

## Definition
A launch checklist is the verified set of conditions that must hold before a feature reaches customers: product readiness, engineering reliability, legal and compliance approval, support and operations preparation, marketing and sales enablement, analytics instrumentation, and rollback planning. Go-to-market readiness is the commercial half — who it is for, what problem it solves, pricing and packaging, announcement channels, and how success is measured in the first days and weeks.

## Intuition
Launches fail at seams, not centres. The feature works, but support has never seen it, the help centre describes the old flow, pricing is not loaded in billing, or the announcement links to a page legal never approved. A checklist turns tribal memory into inspectable state and forces sequencing: long-lead items such as regulatory filings, partner contracts, and app review must start weeks before code freeze, not after it.

## How it works / Formal theory
Organise by workstream, each item with an owner, a due date relative to launch, and an evidence link; done means the artefact exists. A practical cadence:

```
T-6 to T-4 weeks: positioning, pricing decision, compliance review started,
                  partner approvals, beta cohort recruited
T-3 to T-2 weeks: support training and macros, help content, sales deck,
                  incident rota, analytics events verified in staging
T-1 week:         load test at 2x expected peak, rollback rehearsed,
                  flag ramp plan, comms approved, change freeze
T-0:              phased rollout, on-call bridge, dashboard watch
T+1 to T+14 days: daily metrics vs forecast, ticket themes, ramp go/no-go,
                  launch retrospective
```

Readiness scoring must respect blockers: compliance, rollback, and payment integrity are binary gates, so 92% ready with a gate missing is a no-go, not a near-pass. Tier the ceremony — silent release, beta, limited GA, full GA — because applying full-GA process to every flag flip teaches teams to bypass the list. Write success criteria before launch: activation target, guardrail metrics, support contact-rate ceiling, and the decision each outcome triggers.

## Diagram

```text
        [Product ready + instrumented]
            |
            v
        [Pricing / legal / support ready]
            |
            v
        [Sales + ops enablement]
            |
            v
        [Launch comms + rollout plan]
            |
            v
        [Post-launch metrics review]
```

## Worked example
Hypothetical: launching instant refunds for merchants. At T-5 weeks compliance confirms refund-to-source rules per card scheme. At T-3 support macros and a merchant help article are drafted while finance reconciles refund ledger entries in staging. At T-1 a load test shows refund API p95 of 800ms at twice forecast peak, and rollback via flag is rehearsed in four minutes. Launch ramps to 5% of merchants; day-two data shows refund tickets down 18%, but one acquiring bank settles refunds a day late, so the help article is corrected before the 50% ramp. A permanent checklist item is born: settlement timing verified per acquiring bank.

## Comparisons & trade-offs
| Launch tier | Audience | Checklist depth | Main risk |
|---|---|---|---|
| Silent/dark | Not visible | Flags, metrics, rollback | Undetected load effects |
| Beta | Opt-in cohort | Support loop, feedback channel | Unrepresentative users |
| Limited GA | Segment or geography | Full ops for that segment | Segment edge cases |
| Full GA | Everyone | All workstreams, PR, sales | Blast radius, reputation |
| Relaunch | Existing users | Migration, grandfathering | Breaking learned behaviour |

## Failure modes & traps
- Checklist theatre: boxes ticked without evidence; the first real test happens in production.
- Marketing date fixed before compliance review starts, turning review into rubber stamp or public slip.
- No support readiness, so contact rate spikes and agents improvise answers that outlive the bug.
- Analytics events unverified, leaving the team unable to tell whether launch worked.
- Success criteria invented after results arrive, guaranteeing a favourable story.

## Interview follow-ups
**Q1. Launch is Friday; compliance approval is pending. Call?** No-go for the regulated scope. Offer silent release of unregulated parts, a beta under existing permissions, or a slip, with trades stated plainly.
**Q2. How do you stop checklists bloating?** Tier them, prune items that never catch anything, add items only from real retrospectives.
**Q3. GTM essentials for a B2B feature?** ICP segment, pricing and packaging, sales enablement and objection handling, migration path, success metrics.
**Q4. Beta loved it, GA metrics disappoint. Why?** Selection bias, concierge beta support, novelty effects; compare cohorts and contact rates before concluding.
**Q5. Who owns go/no-go?** One named launch owner, usually the PM, with blocker owners holding veto on their gate.

## Signals & measurement
Score launches against pre-written criteria at fourteen and forty-five days: activation, guardrails, support contact rate, and ramp decisions taken. Feed every miss into the checklist; a checklist that never changes after launches is not learning.

## PM practice notes
Run a pre-mortem a week out: it is launch plus seven days and we rolled back — what happened? Answers become checklist items while they are still cheap. Keep a timestamped launch log of ramp steps, metric readings, and decisions; it anchors the retrospective and any later dispute about what was known when. Avoid stacking other teams' launches on the same surface in the same week, since attribution becomes impossible. Budget the fortnight after launch as part of the launch: hypercare staffing, daily reviews, and fast follow-up fixes are where early adopters decide whether the product deserves trust.

## Cheat sheet
- Workstreams: product, engineering, legal/compliance, support, GTM, analytics, rollback.
- Blockers are binary; percentage readiness never overrides a missing gate.
- Tier ceremony: silent, beta, limited GA, full GA.
- Verify analytics and rehearse rollback before T-0.
- Pre-write success criteria and the decision each outcome triggers.
