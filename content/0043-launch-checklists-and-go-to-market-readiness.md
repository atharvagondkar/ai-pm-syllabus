---
title: launch checklists and go-to-market readiness
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 43
---
# launch checklists and go-to-market readiness

## Definition

A launch checklist is the verified set of conditions that must hold before a feature reaches customers: product readiness, engineering reliability, legal and compliance approval, support and operations preparation, marketing and sales enablement, analytics instrumentation, and rollback planning. Go-to-market readiness is the commercial half — who it is for, what problem it solves, pricing and packaging, announcement channels, and how success is measured in the first days and weeks.

## Intuition — why this decides outcomes

Launches fail at seams, not centres. The feature works, but support has never seen it, the help centre describes the old flow, pricing is not loaded in billing, or the announcement links to a page legal never approved. A checklist turns tribal memory into inspectable state and forces sequencing: long-lead items such as regulatory filings, partner contracts, and app review must start weeks before code freeze, not after it.

Launch is a cross-functional state change, not a deploy event. For AI products the readiness bar is higher: evaluation evidence, failure-mode disclosure, support macros for wrong answers, and a named owner for quality after launch. Most failed launches were technically shipped and organisationally unready.

## Core concepts, split apart

Bundled syllabus titles hide several distinct mechanisms. Each sub-concept below is treated on its own terms — what it is, when it dominates, and how it interacts with the others — because interviewers and executives probe exactly the seams between them.

### 1. Readiness dimensions

Product (scope frozen, known limitations documented), engineering (load, observability, rollback), data/AI (eval results, drift monitoring, fallback behaviour), legal/compliance (claims substantiated, disclosures approved), support (macros, escalation paths, staffing), sales/marketing (positioning, pricing, enablement), and finance (billing, revenue recognition, cost guardrails). A checklist that only covers engineering covers the easiest third.

### 2. Go/no-go governance

A real go/no-go has pre-agreed criteria, a chair who can say no, and a decision recorded with dissent noted. If the meeting cannot stop the launch, it is a status meeting wearing a costume. Criteria should include quality thresholds for AI behaviour, not only uptime.

### 3. Beta, GA, and staged market entry

Beta buys learning with forgiving users and explicit expectations; GA makes promises — SLA, support, roadmap. Confusing the two (charging GA prices for beta quality, or keeping beta labels to dodge accountability) destroys trust in both directions. Define exit criteria from beta before entering it.

### 4. Launch communications and claims discipline

Every external claim about AI capability needs evidence on file: benchmark, eval set, or customer proof, with the conditions stated. Overclaiming accuracy is a regulatory and reputational risk, especially in finance and health. Prepare the limitations statement before marketing writes the headline.

### 5. Hypercare and launch retrospectives

The first two weeks need heightened monitoring, daily triage, and pre-authorised fix/rollback decisions. Afterwards, compare launch predictions — adoption, quality, cost, support volume — against actuals; the deltas calibrate the next launch plan.

## Formal model and formulas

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

The governing relationship, in KaTeX form, is:

$$
\text{Readiness} = \min_{d \in \text{dimensions}} \text{score}_d, \qquad \text{Launch risk} \approx \sum_i P_i \times \text{impact}_i
$$

Readiness is a minimum, not an average: a brilliant product with untrained support still fails launch. The risk sum forces explicit probability and impact estimates for the top launch risks, each with a mitigation owner.

## Diagram

<svg viewBox="0 0 640 175" width="100%" height="auto" role="img" aria-label="Launch as a gated state change, not a deploy" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><rect x="20" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="84" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="84" dy="0">Freeze scope</tspan></text><line x1="152" y1="88" x2="172" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M172 88 l-7 -4 v8 z" fill="currentColor"/><rect x="177" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="241" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="241" dy="0">Verify readiness</tspan></text><line x1="309" y1="88" x2="329" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M329 88 l-7 -4 v8 z" fill="currentColor"/><rect x="334" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="398" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="398" dy="0">Go / no-go</tspan><tspan x="398" dy="15">decision</tspan></text><line x1="466" y1="88" x2="486" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M486 88 l-7 -4 v8 z" fill="currentColor"/><rect x="491" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="555" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="555" dy="0">Hypercare</tspan></text><text x="320" y="155" text-anchor="middle" fill="currentColor" font-size="12" opacity="0.75">Launch as a gated state change, not a deploy</text></svg>

*Figure: Launch as a gated state change, not a deploy. Read left to right; each box is a decision or state the PM can inspect, and each arrow is where evidence, delay, or risk enters.*

## Worked example

Hypothetical: launching instant refunds for merchants. At T-5 weeks compliance confirms refund-to-source rules per card scheme. At T-3 support macros and a merchant help article are drafted while finance reconciles refund ledger entries in staging. At T-1 a load test shows refund API p95 of 800ms at twice forecast peak, and rollback via flag is rehearsed in four minutes. Launch ramps to 5% of merchants; day-two data shows refund tickets down 18%, but one acquiring bank settles refunds a day late, so the help article is corrected before the 50% ramp. A permanent checklist item is born: settlement timing verified per acquiring bank.

## Worked example 2 — the numbers, end to end

Launching an AI document-checking feature to 500 enterprise clients: support modelling predicts 4% of clients raise a ticket in week one (20 tickets), each needing a specialist for 25 minutes — about 8.5 specialist-hours, within the two-person hypercare rota. Eval gate: extraction accuracy at least 97% on the golden set with no field below 94%; current 97.4% overall but address field at 93.1%, so go/no-go is conditional — launch with address field routed to human review, fix scheduled, limitation disclosed in release notes. That is a launch decision, not a launch delay.

## Comparisons and trade-offs

| Launch tier | Audience | Checklist depth | Main risk |
|---|---|---|---|
| Silent/dark | Not visible | Flags, metrics, rollback | Undetected load effects |
| Beta | Opt-in cohort | Support loop, feedback channel | Unrepresentative users |
| Limited GA | Segment or geography | Full ops for that segment | Segment edge cases |
| Full GA | Everyone | All workstreams, PR, sales | Blast radius, reputation |
| Relaunch | Existing users | Migration, grandfathering | Breaking learned behaviour |

Checklist completeness versus launch velocity: an exhaustive checklist that nobody reads is worse than a short one with owners and evidence links. Keep the list to items whose absence has actually hurt, and review it after every launch — add what bit, delete what never matters.

## Failure modes and traps

- Checklist theatre: boxes ticked without evidence; the first real test happens in production.

- Marketing date fixed before compliance review starts, turning review into rubber stamp or public slip.

- No support readiness, so contact rate spikes and agents improvise answers that outlive the bug.

- Analytics events unverified, leaving the team unable to tell whether launch worked.

- Success criteria invented after results arrive, guaranteeing a favourable story.

Traps: launch date announced externally before go/no-go, making no unsayable; support learning about the feature from customers; pricing and billing untested end-to-end so first invoices are wrong; AI quality evaluated only on happy-path examples; and no owner for week-two quality once the launch team disperses.

## PM metrics and signals

| Metric | Definition / healthy signal | How a PM uses it |
|---|---|---|
| Launch defect escape rate | Severity-weighted defects found by customers in first 14 days | Tests whether readiness gates catch real problems |
| Support contact rate | Tickets per 1,000 active users in launch window vs baseline | Detects undisclosed limitations and confusing UX |
| Adoption vs forecast | Actual activation against launch model at day 7/30 | Calibrates GTM assumptions for next launch |
| Time to first value | Median minutes from signup to first successful outcome | The launch metric users actually feel |

Score launches against pre-written criteria at fourteen and forty-five days: activation, guardrails, support contact rate, and ramp decisions taken. Feed every miss into the checklist; a checklist that never changes after launches is not learning.

## PM practice notes — operating cadence

Run a pre-mortem a week out: it is launch plus seven days and we rolled back — what happened? Answers become checklist items while they are still cheap. Keep a timestamped launch log of ramp steps, metric readings, and decisions; it anchors the retrospective and any later dispute about what was known when. Avoid stacking other teams' launches on the same surface in the same week, since attribution becomes impossible. Budget the fortnight after launch as part of the launch: hypercare staffing, daily reviews, and fast follow-up fixes are where early adopters decide whether the product deserves trust.

T-4 weeks: readiness review across all dimensions with evidence links. T-1 week: go/no-go against pre-agreed criteria. Launch week: daily hypercare triage. T+2 weeks: retrospective comparing predictions to actuals; update the checklist.

## Interview answers

Answer structure that scores: state the mechanism first, name the trade-off, quantify with a labelled hypothetical or a real metric, then close with the decision rule you would apply. The follow-ups below are practice-style, with model answers.

**Q1. Launch is Friday; compliance approval is pending. Call?** No-go for the regulated scope. Offer silent release of unregulated parts, a beta under existing permissions, or a slip, with trades stated plainly.

**Q2. How do you stop checklists bloating?** Tier them, prune items that never catch anything, add items only from real retrospectives.

**Q3. GTM essentials for a B2B feature?** ICP segment, pricing and packaging, sales enablement and objection handling, migration path, success metrics.

**Q4. Beta loved it, GA metrics disappoint. Why?** Selection bias, concierge beta support, novelty effects; compare cohorts and contact rates before concluding.

**Q5. Who owns go/no-go?** One named launch owner, usually the PM, with blocker owners holding veto on their gate.

**Hard follow-up. Sales has promised a launch date to a flagship client; evals show quality below the gate. What do you do?**

*Model answer.* Separate the promise from the exposure. Offer the client a controlled pilot with disclosed limitations, human review on low-confidence outputs, and a contractual quality-improvement plan — while holding GA. Bring sales the data and the alternative before the client hears a delay, and make the gate itself non-negotiable: shipping known-substandard AI into a flagship account converts a schedule problem into a reference-account loss.

## Practice problems with solutions

**Problem 1. Build the minimum go/no-go criteria for an AI feature in a regulated product.**

*Solution.* Quality eval threshold with slice minimums, rollback rehearsed, disclosures approved, support trained with macros, monitoring and alerting live, named quality owner, incident path tested.

**Problem 2. Launch adoption is 40% of forecast but quality metrics are strong. Diagnose.**

*Solution.* Distribution or activation problem, not product quality: check awareness, onboarding friction, eligibility gating, and whether the forecast's channel assumptions were ever validated.

**Problem 3. When is a beta label dishonest?**

*Solution.* When users pay full price, depend on it for critical work, or the label is used to excuse known defects with no exit criteria or timeline.



## Mastery checklist — can you do each of these without notes?

- Explain **Readiness dimensions** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Go/no-go governance** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Beta, GA, and staged market entry** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Launch communications and claims discipline** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Hypercare and launch retrospectives** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Work the numeric example above from scratch and state which assumption the answer is most sensitive to.
- Name the top three failure modes and the guardrail for each, without looking.
- Answer the hard follow-up aloud in under three minutes using mechanism, trade-off, quantification, decision rule.

## Decision checklist for the job

When this topic lands on your desk, work the list in order. First, name which sub-concept is actually in play — readiness dimensions, go/no-go governance, beta, ga, and staged market entry, launch communications and claims discipline, hypercare and launch retrospectives — because each has different mechanics, evidence, and owners, and treating them as one blob is the most common source of muddled decisions. Second, state the decision required, its owner, and its deadline in writing; analysis without a decision attached decays into commentary. Third, pull the governing metrics from the table above and check them by segment or slice, not only in aggregate, since averages routinely hide the cohort that is actually harmed or actually winning. Fourth, price at least two real options, including doing nothing, with cost, benefit, risk, and reversibility for each. Fifth, name the failure mode you are most exposed to from the list above and the guardrail that would catch it early. Finally, record the decision, the dissent, and the trigger that would reopen it, so the organisation learns instead of relitigating.

In interviews, the same checklist becomes your answer structure: mechanism first, sub-concepts distinguished, a quantified worked example, trade-offs named, metrics and guardrails stated, and a decision rule to close. Candidates who recite definitions sound junior; candidates who run this checklist on the interviewer's scenario sound like they have already done the job. Practise by taking one practice problem above per day and answering aloud in under three minutes, then checking your answer against the solution for missing metrics, missing slices, and missing reversibility thinking.

## Cheat sheet

- Workstreams: product, engineering, legal/compliance, support, GTM, analytics, rollback.

- Blockers are binary; percentage readiness never overrides a missing gate.

- Tier ceremony: silent, beta, limited GA, full GA.

- Verify analytics and rehearse rollback before T-0.

- Pre-write success criteria and the decision each outcome triggers.
- Formula to remember: $\text{Readiness} = \min_{d \in \text{dimensions}} \text{score}_d, \qquad \text{Launch risk} \approx \sum_i P_i \times \text{impact}_i$
- Decision rule: Readiness is the minimum across dimensions; if go/no-go cannot say no, it is theatre.

## Sources

- [Google SRE Book — launch coordination](https://sre.google/sre-book/table-of-contents/)
- [Product launch — Mind the Product](https://www.mindtheproduct.com/)
- [Atlassian — incident and launch playbooks](https://www.atlassian.com/incident-management)
