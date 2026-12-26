---
title: decision memos and one-pagers
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 48
---
# decision memos and one-pagers

> A4. Execution and delivery [P0/L2]

## Definition
A decision memo is a short written document that frames a choice, presents options with evidence and trade-offs, recommends one, and records the decision and its rationale. A one-pager is the compressed form: problem, context, options, recommendation, risks, and asks on a single page. The genre descends from Amazon's six-page narrative memos and the older military staff paper; the shared principle is that writing forces thinking that slides let authors evade.

## Intuition
Slides reward performance; memos reward reasoning. A presenter can gesture past a weak assumption, but a paragraph must commit to a number, a causal claim, and a consequence. Memos also decouple decision quality from meeting charisma and time zones: readers interrogate the argument asynchronously, arrive at the meeting already informed, and the document remains as the record of why the choice was made — invaluable when results arrive and memories conveniently revise themselves.

## How it works / Formal theory
A workable structure for a one-to-two-page memo:

```
Title + decision owner + date + status (proposed/decided)
Decision required: one sentence, with deadline
Context: problem, why now, what happens if we do nothing
Options: 2-4, each with cost, benefit, risk, reversibility
Evidence: data, experiments, customer input, with confidence levels
Recommendation: chosen option and why it beats the runner-up
Risks and mitigations; what would change our mind
Appendix: detailed analysis, links, dissenting views
```

Key disciplines: state the recommendation early (busy readers may stop after page one, and that should be safe); quantify options in comparable units — revenue, cost, weeks, risk exposure; name reversibility, since one-way-door decisions deserve more scrutiny than two-way doors (Bezos's framing); include the do-nothing option honestly, because it is often the real competitor; and record dissent rather than laundering it away, so the decider sees the strongest counter-argument. Decision quality is judged ex ante: a good memo can still produce a bad outcome, and reviewing the memo separates luck from judgement.

## Diagram

```text
        [Decision + owner + date]
            |
            v
        [Context in 5 lines]
            |
            v
        [Options with trade-offs]
            |
            v
        [Recommendation + rationale]
            |
            v
        [Risks + reversal trigger]
```

## Worked example
Hypothetical memo: "Decision: build or buy identity verification for merchant onboarding, needed by 15 March to hold launch." Build: nine engineer-weeks, full control, ongoing maintenance, accuracy unproven. Buy: $0.40 per verification, live in three weeks, vendor lock-in, data-residency confirmed for target markets. Hybrid: buy now, build later if volume exceeds 200k verifications monthly, at which point unit economics flip. Evidence: pilot shows vendor pass rate 88% versus 81% for the internal prototype. Recommendation: hybrid, with contract exit clause. The decider approves in one reading; six months later the volume trigger is checked against the memo rather than re-argued from memory.

## Comparisons & trade-offs
| Format | Strength | Weakness |
|---|---|---|
| One-pager | Fast to read, forces clarity | Thin evidence for big bets |
| Six-page narrative | Deep reasoning, shared context | Writing and reading cost |
| Slide deck | Visual, good for data shape | Hides weak logic, presenter-dependent |
| RFC (engineering) | Technical depth, async comments | Poor fit for commercial choices |
| Verbal decision | Speed | No record, memory revision, exclusion |

## Failure modes & traps
- Recommendation buried at the end, so skimming readers miss the actual ask.
- Strawman options engineered to make the favourite look inevitable; deciders notice and trust drops.
- Numbers without sources or confidence, presented with equal weight whether measured or guessed.
- Memo as advocacy only, omitting the strongest counter-argument the room will raise anyway.
- No decision owner or deadline, so the document circulates forever without deciding anything.
- Writing the memo after the decision to rationalise it, which corrupts the record.

## Interview follow-ups
**Q1. When is a memo overkill?** Reversible, low-cost decisions inside one team; a short message with the choice and rationale suffices.
**Q2. How do you handle a decider who will not read?** Lead with a five-line summary, walk the options verbally, and still file the memo as the record.
**Q3. What makes options comparable?** Same units and time horizon: cost, benefit, risk, and reversibility stated for each, including doing nothing.
**Q4. A stakeholder disagrees with your recommendation in the memo comments. Move?** Steelman their argument in the document, answer with evidence, and let the decider weigh visible dissent.
**Q5. How do you revisit a past decision?** Compare outcomes against the memo's stated assumptions; update the assumption, not just the conclusion.

## Signals & measurement
Keep a decision log and review outcomes against memo assumptions quarterly. Memos whose predictions were calibrated build author credibility; systematic optimism in options analysis is visible only in aggregate, which is why the log matters more than any single document.

## PM practice notes
Write the memo before the meeting, circulate at least a day ahead for consequential choices, and open the meeting with silent reading time if the culture allows — Amazon's practice exists because pre-reads often go unread. Keep a decision log linking memos, dates, owners, and review triggers; it becomes organisational memory that survives team churn. Reuse structure relentlessly: a familiar template lowers reader cost and makes missing sections obvious. Finally, match length to stakes and reversibility, and say so in the document — proportionality itself signals judgement.

## Cheat sheet
- Structure: decision, context, options, evidence, recommendation, risks.
- Recommendation early; a skimming reader must still get the ask.
- Quantify options in shared units; include do-nothing honestly.
- Name reversibility: one-way doors get more scrutiny.
- Record dissent and the decision; review assumptions later.
