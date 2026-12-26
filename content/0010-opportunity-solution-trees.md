---
title: opportunity solution trees
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 10
---
# opportunity solution trees

> A1. Product fundamentals and discovery [P0/L2]

## Definition

An opportunity solution tree (OST), from Teresa Torres's *Continuous Discovery Habits* (2021), is a visual map connecting a desired outcome at the top to customer opportunities (needs, pains, desires) beneath it, then to candidate solutions under each opportunity, and finally to assumption tests under each solution. It is a decision-making artefact: it shows how a team's work ladders to a metric, keeps problem and solution spaces separate, and makes it obvious where evidence is thin.

An opportunity is phrased from the customer's perspective — "I can't tell whether my payment reached the supplier" — not as a feature. Sub-opportunities break a big pain into addressable parts. Solutions are deliberately plural: at least three per opportunity before committing.

## Intuition

A tree forces the question every roadmap review should ask: which branch is this feature on, and what happens to the trunk if it works? Without the map, teams collect orphan features — a dashboard here, an integration there — each locally justified, none moving the outcome. With it, killing a solution is painless because the opportunity remains and sibling solutions exist; you prune a leaf, not the whole plan.

## How it works / Formal theory

Build top-down, learn bottom-up:

1. **Outcome:** one measurable result the team owns, e.g. "increase weekly active merchants from 18,000 to 24,000 in two quarters" (hypothetical). Business outcomes sit above product outcomes; the tree starts at the level the team controls.
2. **Opportunities:** from interviews, support data and analytics, map the customer needs that, if met, would move the outcome. Structure them as a tree of needs and sub-needs; assess each on frequency, severity, segment size and strategic fit.
3. **Solutions:** generate multiple per opportunity — product changes, but also pricing, onboarding, content, process or partnership moves.
4. **Assumption tests:** for the leading solution, list desirability, usability, feasibility and viability assumptions, identify the riskiest, and design the smallest test that could falsify it.

```text
Outcome (metric the team owns)
 └─ Opportunity (customer need/pain)     <- evidence: interviews, data
     ├─ Sub-opportunity
     │    ├─ Solution A ── assumption tests
     │    ├─ Solution B ── assumption tests
     │    └─ Solution C ── assumption tests
     └─ Sub-opportunity ...
```

Torres's comparison discipline matters: compare solutions *within* an opportunity first, and compare opportunities against each other using structured criteria, rather than scoring every idea in one giant list. The tree is a living artefact updated weekly as interviews and tests land; stale trees are wall decoration.

## Diagram

```text
[Desired outcome]
  +-- [Opportunities (needs/pains)]
  +-- [Solutions per opportunity]
  +-- [Assumption tests]
  +-- [Evidence -> prune / pursue]
```

## Worked example

Hypothetical: outcome — raise 30-day retention of new small-business accounts from 44% to 52%. Opportunities from 14 interviews: "I don't know if my first payout worked" (mentioned by 11), "adding my accountant is scary" (8), "fees surprise me" (6). Under the first, sub-opportunities: no confirmation, unclear timing, failure without reason. Solutions: real-time payout status timeline; proactive SMS/WhatsApp on credit; a "first payout concierge" call; in-app expected-date calculator. Assumption test for the timeline: prototype test with 6 new users — can they state when money arrives and what to do if it does not? Five of six succeed; a fake-door notification test shows 63% opt-in (hypothetical). The team ships status plus notifications, defers the concierge call as unscalable, and retention of the exposed cohort reaches 50% — progress attributed to a branch, not a vague initiative.

## Comparisons & trade-offs

| Artefact | Shows | Strength | Weakness |
|---|---|---|---|
| Opportunity solution tree | Outcome → needs → solutions → tests | Keeps problem/solution separate, shows evidence gaps | Needs weekly upkeep and interview habit |
| Roadmap | Features over time | Stakeholder communication | Hides reasoning, becomes commitments |
| Backlog | Ordered work items | Delivery sequencing | No outcome or customer-need linkage |
| Impact map | Goal → actors → impacts → deliverables | Similar lineage, workshop-friendly | Less emphasis on assumption tests |
| OKRs | Objectives and key results | Alignment across teams | No customer-need layer beneath |

Trade-off: the tree adds discovery overhead. For well-understood, mandated work (regulatory change), a plan suffices; for outcome-seeking product work, the tree prevents expensive wandering.

## Failure modes & traps

- Solutions disguised as opportunities: "users need a dashboard" on the opportunity layer collapses the tree into a feature list.
- One solution per opportunity: no comparison, first idea wins by default.
- Outcome too vague ("improve engagement") or owned by nobody; every branch then justifies itself.
- Tree as one-off workshop output, never updated with interview or test evidence.
- Opportunity sprawl: 40 unranked needs; assess and focus on one target opportunity at a time.
- Skipping assumption tests and jumping from solution to build, which recreates the feature factory with better graphics.

## Interview follow-ups

**Q1: How do you choose which opportunity to target?** A: Score frequency, severity, segment reach and strategic fit from interview and behavioural evidence, then pick one and go deep rather than spreading across five.

**Q2: Stakeholder asks why their feature is not on the roadmap. Use the tree how?** A: Show which opportunity it addresses, what evidence supports that opportunity, and what sibling solutions tested better. The conversation shifts from opinion to evidence and trade-offs.

**Q3: How often do you update the tree?** A: Weekly, fed by continuous interviews and test results; it is the team's shared memory of what we believe and how strongly.

**Q4: What if the outcome is set by leadership and you disagree?** A: Clarify the business outcome behind it, propose the product outcome I can control, and negotiate with data on where leverage actually is.

**Q5: OST vs RICE — which prioritises?** A: The tree structures the decision space and evidence; scoring like RICE can rank solutions within a branch. Structure first, arithmetic second.

## Cheat sheet

- Outcome → opportunities (customer language) → solutions (plural) → assumption tests.
- Compare solutions within an opportunity; compare opportunities on evidence.
- Update weekly from interviews/tests; prune leaves, keep the branch.
- If an "opportunity" contains a feature noun, rewrite it.
