---
title: take-home structure and presentation
group: TRACK E — Interview and Career Execution
order: 267
---
# take-home structure and presentation

## Definition

A take-home assignment is a written or prototype exercise completed over several days — typically a product proposal, analysis, or strategy memo — followed by a presentation and discussion. It tests depth that live cases cannot: research quality, written clarity, analytical rigour, and how you respond when your own work is challenged. Structure and presentation determine whether good thinking is visible or buried.

## Intuition

Reviewers read take-homes quickly and comparatively. The first page decides whether the rest gets careful attention. A strong submission behaves like a decision document, not a school essay: recommendation up front, evidence in the middle, risks and alternatives honestly treated, and an appendix for depth. In the presentation, the same logic applies — you are defending a decision, not reading slides aloud.

## Diagram

```text
Take-home: recommendation -> problem/evidence -> options (incl. no-AI)
  -> solution + eval plan -> metrics/guardrails -> risks + rollout
```

## How it works

A dependable document structure for a product take-home:

```
1. Recommendation (half page): what to build/do, for whom, expected outcome
2. Problem & evidence: user pain, data, market context, sizing
3. Options considered: 2-3, including do-nothing or non-AI option
4. Proposed solution: scope, user flow, model role if any, eval plan
5. Metrics: primary, guardrails, launch criteria, kill criteria
6. Risks & mitigations: technical, regulatory, adoption, cost
7. Roadmap: phased plan, dependencies, first 30/60/90 days
Appendix: research notes, calculations, wireframes, eval examples
```

Respect the stated limits — page count, time guidance, format. If the brief says four hours, a forty-hour submission signals poor judgement about effort allocation, and reviewers know. Show your assumptions explicitly with labelled estimates; a sizing calculation with visible inputs beats a precise-looking number from nowhere. For AI proposals, include the model's job, error modes, evaluation approach with sample cases, human oversight, and unit cost at expected volume. Cite sources for market claims; distinguish fact, estimate, and opinion typographically or verbally.

For presentation: ten to twelve slides maximum for thirty minutes, one message per slide stated as a headline sentence, appendix slides for anticipated deep dives. Rehearse to time, prepare for the three hardest objections, and bring a printed or shared copy of assumptions. When challenged, distinguish what you would change with new information from what you would defend — both answers score; reflexive defence of everything does not.

## Worked example (hypothetical)

Hypothetical brief: "Propose an AI feature to reduce support costs for a retail bank, maximum six pages." Weak submission: six pages of chatbot market statistics ending with "build an AI assistant." Strong submission: page one recommends AI-drafted agent replies with human send-approval for the top five contact reasons, expected deflection of drafting time by 30% (labelled estimate from a 200-ticket sample you analysed), explicitly not customer-facing automation in phase one because advice-boundary risk. Evidence: contact-reason distribution, handle-time data, agent workflow pain. Options: customer-facing bot (rejected: trust and compliance), knowledge-search improvement (kept as phase two), agent copilot (chosen). Metrics: average handle time, first-contact resolution, agent edit rate of drafts, complaint rate as guardrail; launch gate: draft acceptance above 60% in shadow mode. Risks: hallucinated policy details mitigated by retrieval with citations and blocked topics. Roadmap in three phases with dependencies on knowledge-base cleanup. The recommendation is arguable — that is fine; it is specific, evidenced, and falsifiable.

## Comparisons & trade-offs

| Choice | Advantage | Cost |
| --- | --- | --- |
| Recommendation-first memo | Reviewer grasps decision fast | Less narrative build-up |
| Chronological research report | Shows work thoroughly | Decision buried; skimmed |
| Prototype included | Tangible, memorable | Hours spent; may distract from analysis |
| Deep appendix | Depth available on demand | Main text must still stand alone |
| Many options analysed | Shows breadth | Dilutes the recommendation |
| One option, deeply defended | Clarity, conviction | Looks narrow if alternatives unexamined |

The central trade-off is completeness versus readability. Everything you know cannot fit; the skill being tested is precisely what you choose to surface. Cut background the reviewer already knows, keep anything that changes the decision.

## Failure modes & traps

- **Ignoring constraints:** page limit, deadline, or the actual question asked.
- **No recommendation:** balanced analysis that never lands; PMs are paid to decide.
- **Invented precision:** market sizes and savings with no inputs shown.
- **AI without evals:** model feature with no quality measurement, error handling, or cost estimate.
- **Copy-paste research:** generic industry text unconnected to this firm's product.
- **Slide-reading** in presentation; no headline messages, no timing discipline.
- **Defending every line** under questioning instead of updating where the challenge is right.
- **Confidentiality slips:** using a current employer's non-public data in the submission.

## Interview follow-ups

**Q: "What would you cut if you had half the time?"**
Model answer: name the phase or feature you would drop and the metric consequence, showing you know where the value concentrates.

**Q: "Your key assumption is wrong. What breaks?"**
Model answer: identify the critical assumption — say, draft acceptance rate — the threshold below which the proposal fails, and how you would test it in two weeks.

**Q: "Why not the more ambitious option?"**
Model answer: error cost, trust, or dependency reasons with numbers, plus the trigger that would make the ambitious option right later.

**Q: "How would you measure success in 90 days?"**
Model answer: primary metric with baseline and target, guardrails, and the decision each outcome triggers — scale, iterate, or stop.

**Q: "What did you learn doing this exercise?"**
Model answer: one genuine insight about the firm's product or users from your research; it signals curiosity beyond the task.

## Cheat sheet

- Recommendation on page one; evidence, options, metrics, risks after.
- Show assumption inputs; label estimates; cite market claims.
- AI proposals need error modes, eval plan, oversight, unit cost.
- Respect page and time limits — effort judgement is being scored.
- Slides: headline sentences, 10–12 for 30 minutes, appendix for depth.
- Under challenge: update where right, defend where reasoned, never bluff.
