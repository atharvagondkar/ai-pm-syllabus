---
title: Product sense cases
group: TRACK E — Interview and Career Execution
order: 265
---
# Product sense cases

## Definition

A product sense case is an interview exercise that tests how you identify user problems, segment users, generate and prioritise solutions, and define success — usually for a familiar product or a new feature area, in 30 to 45 minutes, with no data provided. For AI PM roles, the same exercise adds a second layer: where a model genuinely helps, what its errors cost, and how you would evaluate quality before and after launch.

## Intuition

Product sense is not taste; it is structured empathy plus trade-off discipline. Interviewers listen for whether you start from a specific user's painful moment or from features you happen to like, whether your segments differ in behaviour rather than demographics alone, and whether you can kill your own ideas with criteria. The AI layer separates candidates who sprinkle "add a chatbot" from those who ask what decision the model makes, what happens when it is wrong, and how anyone would know.

## Diagram

```text
Clarify -> goal + metric -> segments -> pain points (freq x severity)
  -> solutions -> prioritise -> metrics + risks -> recommendation
```

## How it works

A reliable structure, timed for a 40-minute round:

```
Clarify        3 min   product, platform, goal of the exercise, constraints
Goal & metric  4 min   company goal, north-star and guardrail metrics
Segments       6 min   3-4 behavioural segments, pick one with rationale
Pain points    8 min   journey walk-through, rank pains by frequency x severity
Solutions      10 min  3+ options incl. non-AI; AI only where it earns its place
Prioritise     5 min   impact/effort/confidence + error cost for AI options
Metrics & risk 4 min   success metric, guardrail, eval plan, rollout
```

Segment by behaviour and need, not age bands: for a payments app, "first-time senders anxious about errors", "frequent small-value senders", and "small merchants reconciling receipts" imply different pains and features. Rank pains explicitly — frequency multiplied by severity, discounted by how well current workarounds serve. When proposing AI solutions, state the model's job in one sentence ("extract payee details from a photo of an invoice"), its input, its output, the failure mode, and the human fallback. Prioritisation for AI features must include error cost: a wrong song recommendation and a wrong payment amount are not comparable risks, and saying so scores points.

Close with measurement: primary metric, guardrail, and for AI features an offline eval set plus online acceptance/edit rates before any claim of success.

## Worked example (hypothetical)

Hypothetical prompt: "Improve our banking app for small merchants." Clarify: goal is retention of merchants who also hold personal accounts; mobile only. Segments: market-stall sellers (cash-heavy, phone-only), online sellers (need reconciliation), service providers (invoice and chase payment). Pick online sellers: highest transaction volume, clearest pain. Journey pains: matching incoming payments to orders (daily, severe), chasing late payers, tax records. Solutions: (1) rule-based auto-matching on amount plus reference text; (2) model-based matching using payer name, timing, and history with a confidence score and one-tap confirm below threshold; (3) AI-drafted payment reminders. Prioritise (2) with (1) as fallback: hypothetical impact — reconciliation time from 40 to 10 minutes weekly for the segment; error cost contained because low-confidence matches require confirmation and every match is reversible. Metrics: weekly reconciled-transaction share, merchant retention at 90 days; guardrails: false-match rate under 0.5%, support contacts per merchant flat. Eval: 500 labelled historical transactions before launch, then acceptance rate of suggested matches.

## Comparisons & trade-offs

| Approach | Strength | Weakness |
| --- | --- | --- |
| Feature-first brainstorm | Fast, energetic | No user, no prioritisation logic |
| Segment-then-pain structure | Clear rationale, defensible cuts | Slower start; needs time discipline |
| AI for every pain | Sounds modern | Ignores error cost and simpler rules |
| Rules before models | Cheap, predictable, auditable | Caps out on messy real-world inputs |
| Model with confidence + fallback | Scales, contains errors | Needs eval set and UX for uncertainty |

The key trade-off to voice: depth on one segment versus breadth across many. Interviewers reward an explicit choice with a reason ("I will go deep on online sellers because volume and pain concentrate there; flag me if you want the stall-seller view") over shallow coverage of everything.

## Failure modes & traps

- **Solutioneering:** opening with features before naming a user or pain.
- **Demographic segments** ("millennials", "Gen Z") with no behavioural difference.
- **No prioritisation:** five solutions, all "important", no criteria or cut.
- **AI as magic:** no input, output, error mode, or eval; "the model will personalise it."
- **Vanity metrics:** downloads or clicks with no retention, revenue, or task-success link.
- **Ignoring the business model:** proposals that cost more per user than the segment is worth.
- **Forgetting trust in finance:** auto-actions on money with no confirmation, undo, or audit trail.
- **Running out of time** before metrics; protect the last four minutes.

## Interview follow-ups

**Q: "How would you validate this pain exists?"**
Model answer: triangulate — support-ticket themes, funnel drop-off at the reconciliation step, five merchant interviews, and a concierge test manually matching transactions for ten merchants to measure time saved.

**Q: "Your model is wrong 5% of the time. Acceptable?"**
Model answer: depends on error type and reversibility. False matches that misstate records are costly, so gate by confidence and confirm; measure false-match rate as a guardrail with a pre-agreed ceiling.

**Q: "Engineering says the model takes two quarters. What ships first?"**
Model answer: rule-based matching plus a clean manual-match UX; it captures the clearest cases, generates labelled data, and de-risks the model investment.

**Q: "How do you know this segment is worth it?"**
Model answer: size it — merchants in segment, transactions per month, retention delta needed to cover build and inference cost — with assumptions labelled.

**Q: "What would you measure in the first two weeks?"**
Model answer: suggestion acceptance rate, false-match reports, time-to-reconcile in a sampled diary study, and support contacts; retention is a 90-day read, not a launch metric.

## Cheat sheet

- Structure: clarify, goal/metric, segments, pains, solutions, prioritise, measure.
- Segments differ by behaviour and need; pick one and say why.
- Rank pains by frequency × severity, minus workaround quality.
- Every AI idea: job, input, output, error cost, fallback, eval.
- Include a non-AI option; rules often ship first and generate labels.
- Protect final minutes for primary metric, guardrail, and rollout.
