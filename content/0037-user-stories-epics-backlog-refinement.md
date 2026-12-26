---
title: user stories, epics, backlog refinement
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 37
---
# user stories, epics, backlog refinement

> A4. Execution and delivery [P0/L2]

## Definition

A user story is a small, valuable slice of functionality expressed from the user's perspective — conventionally "As a [role], I want [capability], so that [benefit]" — plus acceptance criteria that define done. Stories originate in Extreme Programming (Kent Beck) and Mike Cohn's *User Stories Applied*; Ron Jeffries's 3 Cs summarise them: Card (the written placeholder), Conversation (the discussion it prompts), Confirmation (acceptance criteria/tests). An epic is a large body of work spanning multiple stories, too big for one sprint, decomposed as understanding grows. Backlog refinement (grooming) is the ongoing activity of clarifying, sizing and ordering upcoming items so sprints start with ready work.

Stories are not miniature requirements documents; they are promises to have a conversation, sized so value can be delivered and verified within days.

## Intuition

An epic is "build the house"; stories are "lay the foundation", "frame the walls" — each inspectable when done. A story that says "build the house so that we can live in it" gives no checkpoint for months. Refinement is the weekly walk-through where the builder and owner look at the next rooms, check measurements and materials, and surface the missing door before the wall is up.

## How it works / Formal theory

Good stories follow INVEST (Bill Wake): Independent, Negotiable, Valuable, Estimable, Small, Testable. Slice vertically through the stack (UI, logic, data) so each story delivers observable user value, rather than horizontally ("build the database", "build the API", "build the UI") which delivers nothing testable until the end. Slicing patterns: by workflow step, by user role, by business rule, by data variation, happy path first then edge cases.

```text
Story: As a merchant, I want to retry a failed payout with one click,
  so that I do not re-enter beneficiary details.
Acceptance criteria:
  Given a payout failed for a transient bank error
  When I click Retry and confirm amount and beneficiary
  Then a new payout is created with a new reference,
       linked to the original, and status updates are shown.
  Given the failure was account-closed, Then Retry is disabled
       with the reason shown.
```

Refinement rhythm: one or two sessions per sprint, triad plus engineers who will build the work; look 2–3 sprints ahead; outcomes are clarified acceptance criteria, sizes (story points or T-shirt), dependencies flagged, and items split until sprint-sized. Definition of Ready (problem clear, criteria testable, design linked, dependencies known) and Definition of Done (tested, instrumented, documented, releasable) bookend the flow. Backlog health: top items small and clear, bottom items large and vague — a healthy cone, not uniform detail.

Epics carry outcome, metric and scope boundaries; when an epic's stories are done, the outcome is reviewed, not merely the ticket count.

## Diagram

```text
[Epic: outcome-sized chunk]
  +-- [Stories: user value slices]
  +-- [Acceptance criteria each]
  +-- [Refined, estimable backlog]
  +-- [Sprint-ready top items]
```

## Worked example

Hypothetical: epic "Reduce payout failure recovery time" with target metric — median time from failure to successful retry under 1 hour. Stories sliced: (1) show plain-language failure reason on payout detail; (2) one-click retry for transient failures with confirmation; (3) disable retry with guidance for account-closed failures; (4) notify merchant on failure via WhatsApp/email with deep link; (5) bulk retry for up to 50 payouts. Refinement surfaces dependencies: reason codes from the banking partner are inconsistent (spike added), retry must be idempotent to prevent double payout (acceptance criteria and test cases), notifications need template approval (lead time flagged). Stories estimated 2–5 points each; the epic ships across three sprints, median recovery falls from 26 hours to 40 minutes, support tickets on failures drop 31% (hypothetical).

## Comparisons & trade-offs

| Item | Size | Purpose | Done means |
|---|---|---|---|
| Epic | Weeks–quarter | Outcome-level body of work | Metric reviewed, stories complete |
| Feature | 1–4 sprints | Coherent capability | Released, measured |
| User story | Days, within sprint | Valuable vertical slice | Acceptance criteria pass |
| Task | Hours–days | Technical step | Completed, no user value alone |
| Spike | Time-boxed | Answer a question | Decision/knowledge produced |
| Bug | Varies | Restore expected behaviour | Fixed, regression-tested |

Trade-off: slicing finer improves flow and feedback but adds coordination overhead; slice to the smallest unit that still delivers verifiable value.

## Failure modes & traps

- Horizontal slicing: database story, API story, UI story — nothing usable or testable for weeks.
- Stories as disguised tasks with no user or benefit ("As a system, I want a table…").
- Acceptance criteria missing or untestable ("works well"), so done is negotiated at review.
- Refinement as PM monologue reading tickets aloud; engineers must interrogate and shape.
- Over-refining the whole backlog months ahead; detail decays as learning arrives.
- Epics that never die: scope grows, outcome never reviewed, ticket count celebrated.
- No Definition of Done, so instrumentation, docs and support readiness are perpetually "later".

## Interview follow-ups

**Q1: What makes a good user story?** A: INVEST — independent, negotiable, valuable, estimable, small, testable — sliced vertically, with Given/When/Then acceptance criteria including error paths.

**Q2: Epic vs story vs task?** A: Epic is an outcome-sized body of work over weeks; story is a sprint-sized valuable slice; task is a technical step. Spikes buy knowledge, time-boxed.

**Q3: How do you run refinement?** A: Triad plus builders, 2–3 sprints of lookahead, clarify criteria, split oversized items, flag dependencies, size roughly, and stop when items meet Definition of Ready.

**Q4: A story keeps growing in sprint. Response?** A: Split by workflow step or rule, ship the valuable core, re-refine the remainder; investigate why sizing missed — unknown dependency or unclear criteria — and fix the process.

**Q5: How do stories connect to outcomes?** A: Each epic carries a metric; stories trace to it; review checks metric movement, not just story completion. Orphan stories get questioned.

## Visual diagram

<svg viewBox="0 0 720 170" width="100%" height="auto" role="img" aria-label="user stories, epics, backlog refinement diagram" style="max-width:720px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="77" y="76" text-anchor="middle" fill="currentColor" font-size="14">Epic</text>
<text x="77" y="96" text-anchor="middle" fill="currentColor" font-size="14">outcome slice</text>
<line x1="137" y1="81" x2="159" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="162" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="218" y="76" text-anchor="middle" fill="currentColor" font-size="14">Story</text>
<text x="218" y="96" text-anchor="middle" fill="currentColor" font-size="14">user value</text>
<line x1="278" y1="81" x2="300" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="303" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="360" y="76" text-anchor="middle" fill="currentColor" font-size="14">Acceptance</text>
<text x="360" y="96" text-anchor="middle" fill="currentColor" font-size="14">criteria</text>
<line x1="420" y1="81" x2="442" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="445" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="502" y="76" text-anchor="middle" fill="currentColor" font-size="14">Refine</text>
<text x="502" y="96" text-anchor="middle" fill="currentColor" font-size="14">ready backlog</text>
<line x1="561" y1="81" x2="583" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="586" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="643" y="76" text-anchor="middle" fill="currentColor" font-size="14">Slice</text>
<text x="643" y="96" text-anchor="middle" fill="currentColor" font-size="14">vertically</text>
</svg>

*Figure: user stories, epics, backlog refinement — flow from left to right; each stage feeds evidence into the next.*

## Expert deep dive

User stories (As a [user], I want [capability], so that [outcome]) keep work anchored to user value; epics are larger outcomes decomposed into stories; backlog refinement is the ongoing process of clarifying, estimating and slicing upcoming work so sprints start with ready items. The format is less important than the conversation it triggers and the acceptance criteria that make done testable. INVEST criteria — Independent, Negotiable, Valuable, Estimable, Small, Testable — remain a useful quality check.

Slicing is the expert skill: vertical slices that deliver thin end-to-end value (one payment method fully working) beat horizontal layers (database, then API, then UI) that deliver nothing testable for weeks. Slicing techniques: by workflow step, by user segment, by happy path first then edge cases, by data subset, by platform. Each slice should be releasable or at least demoable to users for feedback.

Refinement anti-patterns: refining the entire backlog in detail (waste — detail decays), PM writing stories alone as task tickets, estimates demanded before clarification, and stories with no outcome (refactor X) disguised as user value — technical work is legitimate, label it honestly with its own justification.

## Second worked example (numerical)

Slicing arithmetic (hypothetical): an epic estimated 13 weeks as one lump has feedback at week 13. Sliced into 5 vertical stories of ~2–3 weeks each, first user feedback arrives week 3, and if slice 1 invalidates the approach, avoided waste is ~10 weeks. Expected saving at 30% invalidation probability: $$0.3 \times 10 = 3\text{ weeks}$$ per epic, plus earlier revenue/learning from shipped slices. Small batches are risk management, not process decoration.

## PM metrics and decisions

**Metrics and decisions:** story cycle time, ready-backlog depth, sprint spillover rate, acceptance-criteria defect rate. Decision: refine 1–2 sprints ahead in detail, epics beyond that stay coarse; slice vertically by default.

## Practice questions with solutions

**P1. Story: As a system, I want a database migration. Fix it.**

Solution: Label technical work honestly with its enabling outcome and risk reduction; do not dress it as user value.

**P2. Epic too big to estimate. Approach?**

Solution: Slice by workflow/segment/happy-path into independently valuable stories; estimate slices, keep the epic as outcome container.

**P3. Refinement meetings run 3 hours. Fix?**

Solution: Refine only near-term items, pre-read async, timebox, and move clarification into trio discovery before the meeting.

## Advanced nuance and decision checklist

Advanced nuance: backlog health is visible in its age distribution — items older than two quarters without refinement are usually dead; prune ruthlessly so the backlog remains a decision tool, not an archive of wishes. Story quality shows in sprint spillover and clarification interruptions; track both. Epics should carry outcome metrics so decomposition stays tied to value. Checklist: INVEST quality, vertical slices, acceptance criteria testable, refinement 1–2 sprints ahead, backlog pruned quarterly, technical work labelled honestly. Small, valuable, testable slices are the unit of learning.

## Worked decision scenario

Scenario: epic for merchant onboarding sliced by segment — proprietors first with PAN-based KYC, then companies with director verification — each slice releasable and measurable. Feedback from slice one improves slice two. Vertical slicing turned a quarter-long epic into compounding releases.

Deeper cut — backlog refinement economics: refinement time is an investment with diminishing returns; detail beyond two sprints decays as learning arrives. Track ready-item quality by mid-sprint clarification interruptions and spillover causes. Stories that repeatedly spill are usually too big or carry hidden dependencies — slice or spike them. Acceptance criteria written as examples (given/when/then) reduce interpretation gaps for complex rules, especially money movement and eligibility logic. Keep technical enablers visible with their own value story so they are not squeezed out by feature pressure until the system forces a rewrite.

## Cheat sheet

- Story = role + capability + benefit + testable acceptance criteria; 3 Cs: Card, Conversation, Confirmation.
- INVEST and vertical slicing; happy path first, edge cases as own stories.
- Refinement looks 2–3 sprints ahead; Ready and Done definitions bookend flow.
- Epics carry outcomes and get metric reviews, not ticket-count celebrations.

## Sources

- [Scrum Guide — Product Backlog and refinement](https://scrumguides.org/scrum-guide.html)
- [Atlassian — user stories and epics](https://www.atlassian.com/agile/project-management/user-stories)
- [SVPG — backlog and discovery practices](https://www.svpg.com/)
