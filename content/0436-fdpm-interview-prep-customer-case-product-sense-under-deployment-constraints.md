---
title: FDPM interview prep: customer case & product sense under deployment constraints
group: Latest — Dec 2026 update
order: 436
---
# FDPM interview prep: customer case & product sense under deployment constraints

## Definition

FDPM interview preparation for customer cases tests whether a candidate can take an ambiguous enterprise AI request and drive it to a scoped, measurable deployment plan under real constraints: messy data, legacy systems, organisational politics and commercial pressure. Interviewers probe structure, customer empathy, technical judgement and commercial sense in one conversation, with follow-up chains that tighten constraints. Product sense here differs from consumer product sense: the user, buyer, data owner and blocker are different people, and the best solution is the one that survives their combined reality.

## Intuition

A strong FDPM case answer sounds like a deployment plan, not a feature brainstorm. It starts by discovering whose problem this is and what outcome pays for the work, interrogates data and workflow reality, scopes a pilot with eval gates, chooses architecture by error cost, and ends with adoption, value measurement and expansion logic. Weak answers jump to agent design, assume clean data and enthusiastic users, and never mention who signs, who blocks or how success is proven. Follow-ups exist to find where the candidate's plan breaks — and whether they notice.

## Diagram

```text
interview case: customer context --> discovery questions
  --> scoped pilot + eval gates --> deployment constraints
  --> expansion path (answer under constraints, not greenfield)
```

## How it works / Formal theory

Use a deployment case structure. Clarify: sponsor, users, outcome metric, timeline, constraints, what has been tried. Discover: real workflow, exception rate, data readiness, systems to integrate, champions and blockers. Scope: one workflow slice, pilot cohort, ground truth, eval gates, kill criteria. Design: architecture by error cost — retrieval, tools, autonomy level, human approval — with cost per successful task. Deliver: phased rollout, training, champions, support. Prove: baseline, outcome measurement, net value, expansion path. State assumptions, quantify with labelled hypothetical numbers, and name risks with mitigations.

```
case_maths: volume x unit_time_saved x loaded_rate x adoption = gross_benefit
            minus platform, inference, review and deployment costs = net value
pilot_gate: quality threshold + adoption floor + guardrails, agreed before building
```

Prepare stories from real experience mapped to this structure: ambiguous entry, discovery insight, scoping decision, architecture trade-off, adoption obstacle, measured outcome, generalisation into product. Interviewers score structure, empathy, technical depth, commercial judgement and honesty about what did not work.

## Worked example (hypothetical)

Hypothetical case prompt: a regional bank wants AI to 'modernise loan processing' in one quarter. Clarifying questions surface the sponsor (head of lending), pain (nine-day cycle time, 30% rework), constraint (core banking system cannot change) and data (scanned documents, inconsistent labels). Your plan: two-week embedded discovery, intake-completeness agent as first use case because rework concentrates there, ground truth from 300 historical files, pilot in one region with gates on extraction accuracy and rework reduction, hybrid architecture with human approval on credit decisions. Quantified: suppose 20,000 applications monthly, rework reduction saves 25 minutes on 30% of files at $30/hour loaded — roughly $75,000 monthly gross benefit at full adoption, sensitivity-tested at half. Closing summary restates outcome, pilot, gates and risks in ninety seconds.

Follow-up chains reward candidates who update visibly. When an interviewer tightens a constraint — budget halved, timeline compressed, data access denied — restate what changes in scope, gates or sequencing rather than defending the original plan. That responsiveness mirrors real deployment work, where constraints arrive weekly. Conversely, hold firm where evidence supports it, such as refusing full autonomy without quality proof, and explain the gate that would change your mind.

Practise aloud with timed structure: two minutes clarifying, then discovery, scope, design, delivery and proof, closing with a ninety-second summary. Record mock performance against a rubric — structure, empathy, technical depth, commercial judgement, quantification — and drill the weakest dimension. Candidates who rehearse the closing summary separately sound decisive even when the middle of the case was exploratory.

## Comparisons & trade-offs

| Case phase | Interviewer probes | Strong signal |
| --- | --- | --- |
| Clarify | Sponsor, outcome, constraints | Asks who pays, who blocks, what success pays for |
| Discover | Workflow, data, politics | Exceptions, data readiness, champions/blockers |
| Scope | Pilot design | Ground truth, eval gates, kill criteria |
| Design | Architecture trade-offs | Error-cost reasoning, autonomy levels, unit cost |
| Deliver | Rollout and adoption | Champions, training, phased waves |
| Prove | Value measurement | Baseline, net value, expansion logic |

## Failure modes & traps

- **Solution-first answers:** agent design before problem, sponsor or data is understood.
- **Clean-data assumption:** no questions about data quality, access or labelling.
- **Single-user fiction:** ignoring buyer, data owner and blocker as distinct actors.
- **Unquantified value:** benefits asserted without volume, unit cost or adoption assumptions.
- **No kill criteria:** plans that cannot fail, therefore cannot prove anything.

## Interview follow-ups

**Q: Walk through a fuzzy enterprise AI ask end to end.** A: Clarify sponsor and outcome, discover workflow/data/politics, scope a gated pilot, design by error cost, plan adoption, prove net value against baseline, then expand.

**Q: Customer data is far worse than promised — now what?** A: Re-scope to data remediation or a narrower slice, reset gates and timeline with the sponsor, and price the additional work honestly.

**Q: Sponsor wants full autonomy immediately.** A: Propose autonomy ladder by action reversibility, with eval evidence required at each rung and approval gates meanwhile.

**Q: How do you close a case answer?** A: Ninety-second summary: outcome, pilot scope, gates, economics, top risks and next decision.

## Cheat sheet

- Structure: clarify, discover, scope, design, deliver, prove.
- Buyer, user, data owner and blocker are different people; map all four.
- Quantify with labelled assumptions; sensitivity-test adoption.
- Architecture by error cost; autonomy by reversibility.
- Prepare stories: ambiguity, insight, trade-off, obstacle, measured outcome.
