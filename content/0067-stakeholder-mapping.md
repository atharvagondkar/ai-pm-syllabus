---
title: Stakeholder mapping
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 67
---
# Stakeholder mapping

> A6. Stakeholders, leadership and communication [P0/L2]

## Definition
Stakeholder mapping is identifying everyone who can affect or is affected by a product decision, and analysing their power, interest, stance, and information needs to plan engagement. The classic Mendelow matrix plots power against interest: manage closely (high/high), keep satisfied (high power, low interest), keep informed (low power, high interest), and monitor (low/low). Modern practice adds stance (supporter, neutral, blocker), decision rights, and relationship history.

## Intuition
Products fail socially before they fail technically: a compliance lead surprised late, a sales leader whose compensation your pricing change hurts, an operations team inheriting support load nobody consulted them about. Mapping is cheap insurance — an hour identifying who can block, who must approve, who will be affected, and what each cares about, before positions harden in a meeting.

## How it works / Formal theory
Build the map per initiative, not once for the company:

```
1. List: deciders, approvers, implementers, affected teams, external
   parties (regulators, partners, key customers)
2. Score each: power (can they stop or fund it?), interest (how much
   does it affect their goals?), stance, and what they optimise for
3. Engagement plan: who gets pre-reads, who is consulted before options
   narrow, who decides, who is informed after
4. RACI for the decision itself: Responsible, Accountable (one name),
   Consulted, Informed
```

Power is contextual: a security reviewer has veto power over launch regardless of seniority; a top customer has power through revenue concentration. Interest shifts over time — a finance stakeholder ignores a feature until pricing touches revenue recognition. Update the map at phase changes. Engagement sequencing matters: consult blockers early while their input can shape design, brief high-power low-interest stakeholders briefly and predictably, and never let an affected team learn of impact from a launch announcement.

## Diagram

```text
[Stakeholders listed]
  +-- [Power x interest plotted]
  +-- [Engage / consult / inform]
  +-- [Allies + blockers strategy]
  +-- [Re-map as project shifts]
```

## Worked example
Hypothetical: launching merchant lending inside a payments platform. Map: risk/compliance (high power, high interest, cautious — manage closely, involve in underwriting design from week one); finance (high power, medium interest — capital and provisioning model needs their sign-off); sales (medium power, high interest — excited, but compensation design decides whether they sell it well); support (low power, high interest — inherits collections questions, needs training and scripts); a banking partner (high power, medium interest — licence and funding, keep satisfied with portfolio reporting). Early risk involvement changes the design toward lower initial limits; late involvement would have produced a veto at launch review instead.

## Comparisons & trade-offs
| Tool | Strength | Weakness |
|---|---|---|
| Power/interest matrix | Fast prioritisation of attention | Static, two dimensions only |
| RACI | Decision rights clarity | Says nothing about stance or history |
| Stakeholder register | Living record, engagement plan | Rots without maintenance |
| Influence mapping | Shows informal networks | Sensitive to document |
| Pre-mortem with stakeholders | Surfaces hidden blockers | Needs psychological safety |

## Failure modes & traps
- Mapping only senior titles and missing veto holders: security, legal, compliance, operations leads.
- Treating the map as permanent while reorganisations and incentives shift power quarterly.
- Consulting everyone on everything, creating decision fatigue and implied vetoes.
- Surprising affected teams at launch, converting neutral parties into blockers.
- Confusing informed with consulted; people notice when input was theatre.

## Interview follow-ups
**Q1. How do you identify stakeholders for a launch?** Trace decision, money, risk, and workload: who approves, who pays, who bears risk, whose daily work changes.
**Q2. A powerful stakeholder is disengaged. Approach?** Brief, predictable updates with clear decision points; make engagement cheap and surprises impossible.
**Q3. Blocker in compliance. Move?** Engage early, learn the constraint precisely, co-design within it; compliance as design partner beats compliance as final gate.
**Q4. RACI versus stakeholder map?** Map plans engagement; RACI fixes decision rights for a specific decision. Use both.
**Q5. How often do you update the map?** At initiative phase changes, reorganisations, and whenever a surprise stakeholder appears — then ask why they were missed.

## Signals & measurement
Mapping quality shows in outcomes: late-stage vetoes per launch, decisions reopened because an approver was absent, affected-team escalations after announcements, and cycle time for approvals. A healthy system trends toward zero surprise stakeholders. Track engagement honestly — which consulted parties actually influenced design — to avoid consultation theatre. In retrospectives, add one question permanently: who should have been involved earlier? The answers, accumulated, become your real stakeholder map, richer than any workshop artefact.

## PM practice notes
Keep the map in the initiative document where the team can see and challenge it; private political maps breed suspicion. Revisit stance after each significant interaction — support is perishable and blockers can become allies when their constraint is designed for. Invest disproportionately in relationships with veto holders before you need them: understand their metrics, pressures, and past incidents. When you must disappoint a stakeholder, do it early, privately, and with the trade explained; most people accept losing an argument they were genuinely part of.

## Scenario drill
Before a pricing change, map who hears about it from customers first — support, sales, account management — and brief them before announcement. Stakeholders who feel ambushed become blockers; stakeholders briefed early become the change's explainers.

## Cheat sheet
- Mendelow: manage closely, keep satisfied, keep informed, monitor.
- Trace decision, money, risk, and workload to find stakeholders.
- Veto holders often sit below executive level: security, legal, ops.
- Consult blockers early while design can still change.
- Zero surprise stakeholders is the quality metric.
