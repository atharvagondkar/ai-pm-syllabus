---
title: Stakeholder mapping
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 67
---
# Stakeholder mapping

## Definition

Stakeholder mapping is identifying everyone who can affect or is affected by a product decision, and analysing their power, interest, stance, and information needs to plan engagement. The classic Mendelow matrix plots power against interest: manage closely (high/high), keep satisfied (high power, low interest), keep informed (low power, high interest), and monitor (low/low). Modern practice adds stance (supporter, neutral, blocker), decision rights, and relationship history.

## Intuition — why this decides outcomes

Products fail socially before they fail technically: a compliance lead surprised late, a sales leader whose compensation your pricing change hurts, an operations team inheriting support load nobody consulted them about. Mapping is cheap insurance — an hour identifying who can block, who must approve, who will be affected, and what each cares about, before positions harden in a meeting.

Stakeholder mapping is how PMs avoid being surprised by the person who can kill the launch. Power, interest, and stance change over time; mapping them explicitly turns political surprises into managed relationships — especially with risk, compliance, and finance in regulated AI products.

## Core concepts, split apart

Bundled syllabus titles hide several distinct mechanisms. Each sub-concept below is treated on its own terms — what it is, when it dominates, and how it interacts with the others — because interviewers and executives probe exactly the seams between them.

### 1. Power/interest grid

High power/high interest: manage closely. High power/low interest: keep satisfied. Low power/high interest: keep informed. Low/low: monitor. The grid's value is forcing the question per stakeholder before the crisis.

### 2. Stance and concerns

Beyond power and interest: supporter, neutral, sceptic, blocker — and the concern underneath. Sceptics often hold the best risk information; treating them as enemies wastes it.

### 3. Decision rights mapping

Who decides, who recommends, who must be consulted, who is informed (RACI/DACI). Many stakeholder conflicts are really unclear decision rights wearing personal clothing.

### 4. Engagement planning

Per key stakeholder: what they care about, what evidence persuades them, cadence, and channel. A risk officer persuaded by eval data and a sales leader persuaded by customer quotes need different artefacts.

### 5. Mapping dynamics

Reorganisations, new executives, and incidents reshuffle the map. Review quarterly and after any major change; yesterday's sponsor may be today's sceptic.

## Formal model and formulas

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

The governing relationship, in KaTeX form, is:

$$
\text{Engagement priority} \approx \text{power} \times \text{interest} \times \text{stance distance}
$$

Prioritise engagement where power is high and stance is far from support. A powerful sceptic engaged early becomes a co-designer; engaged late, a veto.

## Diagram

<svg viewBox="0 0 640 175" width="100%" height="auto" role="img" aria-label="From political surprise to managed relationships" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><rect x="20" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="84" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="84" dy="0">Identify</tspan><tspan x="84" dy="15">stakeholders</tspan></text><line x1="152" y1="88" x2="172" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M172 88 l-7 -4 v8 z" fill="currentColor"/><rect x="177" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="241" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="241" dy="0">Map power and</tspan><tspan x="241" dy="15">stance</tspan></text><line x1="309" y1="88" x2="329" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M329 88 l-7 -4 v8 z" fill="currentColor"/><rect x="334" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="398" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="398" dy="0">Plan engagement</tspan></text><line x1="466" y1="88" x2="486" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M486 88 l-7 -4 v8 z" fill="currentColor"/><rect x="491" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="555" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="555" dy="0">Review quarterly</tspan></text><text x="320" y="155" text-anchor="middle" fill="currentColor" font-size="12" opacity="0.75">From political surprise to managed relationships</text></svg>

*Figure: From political surprise to managed relationships. Read left to right; each box is a decision or state the PM can inspect, and each arrow is where evidence, delay, or risk enters.*

## Worked example

Hypothetical: launching merchant lending inside a payments platform. Map: risk/compliance (high power, high interest, cautious — manage closely, involve in underwriting design from week one); finance (high power, medium interest — capital and provisioning model needs their sign-off); sales (medium power, high interest — excited, but compensation design decides whether they sell it well); support (low power, high interest — inherits collections questions, needs training and scripts); a banking partner (high power, medium interest — licence and funding, keep satisfied with portfolio reporting). Early risk involvement changes the design toward lower initial limits; late involvement would have produced a veto at launch review instead.

## Worked example 2 — the numbers, end to end

Launching AI credit decisioning support: chief risk officer (high power, sceptical — concern: model explainability), head of retail banking (high power, supporter — cost reduction), compliance lead (high power, neutral — audit trail), data protection officer (medium power, concerned — training data consent), frontline team leads (low formal power, high interest — job impact fears). Engagement plan sequences risk and compliance co-design of eval gates before build, frontline involvement in workflow design, and retail banking sponsorship visible at launch. The map prevented a late-stage veto that a feature-first plan would have hit.

## Comparisons and trade-offs

| Tool | Strength | Weakness |
|---|---|---|
| Power/interest matrix | Fast prioritisation of attention | Static, two dimensions only |
| RACI | Decision rights clarity | Says nothing about stance or history |
| Stakeholder register | Living record, engagement plan | Rots without maintenance |
| Influence mapping | Shows informal networks | Sensitive to document |
| Pre-mortem with stakeholders | Surfaces hidden blockers | Needs psychological safety |

Engagement breadth versus speed: involving everyone slows decisions; involving too few creates vetoes. Map-based selectivity — deep engagement for high power/stance-distance, light-touch for others — balances both.

## Failure modes and traps

- Mapping only senior titles and missing veto holders: security, legal, compliance, operations leads.

- Treating the map as permanent while reorganisations and incentives shift power quarterly.

- Consulting everyone on everything, creating decision fatigue and implied vetoes.

- Surprising affected teams at launch, converting neutral parties into blockers.

- Confusing informed with consulted; people notice when input was theatre.

Traps: mapping only supporters; treating sceptics as blockers to route around; confusing title power with actual influence; and mapping once at kickoff while the organisation reshuffles around the project.

## PM metrics and signals

| Metric | Definition / healthy signal | How a PM uses it |
|---|---|---|
| Surprise vetoes | Late-stage blocks from unmapped stakeholders | Target zero; each is a mapping failure |
| Key stakeholder coverage | High-priority stakeholders with engagement plans | Completeness of the map in action |
| Decision cycle time | Time from proposal to stakeholder decision | Falls as engagement improves |
| Stance movement | Sceptics moved to neutral/supporter per quarter | Engagement effectiveness |

Mapping quality shows in outcomes: late-stage vetoes per launch, decisions reopened because an approver was absent, affected-team escalations after announcements, and cycle time for approvals. A healthy system trends toward zero surprise stakeholders. Track engagement honestly — which consulted parties actually influenced design — to avoid consultation theatre. In retrospectives, add one question permanently: who should have been involved earlier? The answers, accumulated, become your real stakeholder map, richer than any workshop artefact.

## PM practice notes — operating cadence

Keep the map in the initiative document where the team can see and challenge it; private political maps breed suspicion. Revisit stance after each significant interaction — support is perishable and blockers can become allies when their constraint is designed for. Invest disproportionately in relationships with veto holders before you need them: understand their metrics, pressures, and past incidents. When you must disappoint a stakeholder, do it early, privately, and with the trade explained; most people accept losing an argument they were genuinely part of.

Map at kickoff, review quarterly and after reorganisations; engagement cadence per priority tier; pre-wire major decisions with high-power stakeholders before formal forums.

## Interview answers

Answer structure that scores: state the mechanism first, name the trade-off, quantify with a labelled hypothetical or a real metric, then close with the decision rule you would apply. The follow-ups below are practice-style, with model answers.

**Q1. How do you identify stakeholders for a launch?** Trace decision, money, risk, and workload: who approves, who pays, who bears risk, whose daily work changes.

**Q2. A powerful stakeholder is disengaged. Approach?** Brief, predictable updates with clear decision points; make engagement cheap and surprises impossible.

**Q3. Blocker in compliance. Move?** Engage early, learn the constraint precisely, co-design within it; compliance as design partner beats compliance as final gate.

**Q4. RACI versus stakeholder map?** Map plans engagement; RACI fixes decision rights for a specific decision. Use both.

**Q5. How often do you update the map?** At initiative phase changes, reorganisations, and whenever a surprise stakeholder appears — then ask why they were missed.

**Hard follow-up. A powerful stakeholder keeps blocking your AI launch with new concerns each time. What do you do?**

*Model answer.* Treat serial concerns as a signal: the underlying concern — risk, territory, or trust — is unaddressed. I would meet privately, ask what would need to be true for them to support launch, co-design the gate criteria, and get explicit agreement on what done looks like. If concerns keep moving after that, escalate with the documented agreement and options.

## Practice problems with solutions

**Problem 1. Map stakeholders for an AI pricing change.**

*Solution.* Finance, sales, support, legal, key customers, regulator awareness. Power, stance, concern, engagement artefact per stakeholder.

**Problem 2. Sceptic versus blocker: how do you tell?**

*Solution.* Sceptics name testable concerns and engage with evidence; blockers move goalposts. Engage sceptics as co-designers; escalate blockers with documentation.

**Problem 3. When do you pre-wire a decision?**

*Solution.* When a high-power stakeholder could veto in the forum: align privately first so the meeting ratifies rather than ambushes.

## Scenario drill

Before a pricing change, map who hears about it from customers first — support, sales, account management — and brief them before announcement. Stakeholders who feel ambushed become blockers; stakeholders briefed early become the change's explainers.


## Mastery checklist — can you do each of these without notes?

- Explain **Power/interest grid** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Stance and concerns** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Decision rights mapping** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Engagement planning** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Mapping dynamics** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Work the numeric example above from scratch and state which assumption the answer is most sensitive to.
- Name the top three failure modes and the guardrail for each, without looking.
- Answer the hard follow-up aloud in under three minutes using mechanism, trade-off, quantification, decision rule.

## Decision checklist for the job

When this topic lands on your desk, work the list in order. First, name which sub-concept is actually in play — power/interest grid, stance and concerns, decision rights mapping, engagement planning, mapping dynamics — because each has different mechanics, evidence, and owners, and treating them as one blob is the most common source of muddled decisions. Second, state the decision required, its owner, and its deadline in writing; analysis without a decision attached decays into commentary. Third, pull the governing metrics from the table above and check them by segment or slice, not only in aggregate, since averages routinely hide the cohort that is actually harmed or actually winning. Fourth, price at least two real options, including doing nothing, with cost, benefit, risk, and reversibility for each. Fifth, name the failure mode you are most exposed to from the list above and the guardrail that would catch it early. Finally, record the decision, the dissent, and the trigger that would reopen it, so the organisation learns instead of relitigating.

In interviews, the same checklist becomes your answer structure: mechanism first, sub-concepts distinguished, a quantified worked example, trade-offs named, metrics and guardrails stated, and a decision rule to close. Candidates who recite definitions sound junior; candidates who run this checklist on the interviewer's scenario sound like they have already done the job. Practise by taking one practice problem above per day and answering aloud in under three minutes, then checking your answer against the solution for missing metrics, missing slices, and missing reversibility thinking.

## Cheat sheet

- Mendelow: manage closely, keep satisfied, keep informed, monitor.

- Trace decision, money, risk, and workload to find stakeholders.

- Veto holders often sit below executive level: security, legal, ops.

- Consult blockers early while design can still change.

- Zero surprise stakeholders is the quality metric.
- Formula to remember: $\text{Engagement priority} \approx \text{power} \times \text{interest} \times \text{stance distance}$
- Decision rule: Map power, stance, and concern; engage powerful sceptics earliest.

## Sources

- [Stakeholder analysis — Wikipedia](https://en.wikipedia.org/wiki/Stakeholder_analysis)
- [RACI matrix — Wikipedia](https://en.wikipedia.org/wiki/Responsibility_assignment_matrix)
- [SVPG — product leadership](https://www.svpg.com/)
