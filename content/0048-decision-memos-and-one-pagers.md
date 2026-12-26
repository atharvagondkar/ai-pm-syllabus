---
title: decision memos and one-pagers
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 48
---
# decision memos and one-pagers

## Definition

A decision memo is a short written document that frames a choice, presents options with evidence and trade-offs, recommends one, and records the decision and its rationale. A one-pager is the compressed form: problem, context, options, recommendation, risks, and asks on a single page. The genre descends from Amazon's six-page narrative memos and the older military staff paper; the shared principle is that writing forces thinking that slides let authors evade.

## Intuition — why this decides outcomes

Slides reward performance; memos reward reasoning. A presenter can gesture past a weak assumption, but a paragraph must commit to a number, a causal claim, and a consequence. Memos also decouple decision quality from meeting charisma and time zones: readers interrogate the argument asynchronously, arrive at the meeting already informed, and the document remains as the record of why the choice was made — invaluable when results arrive and memories conveniently revise themselves.

Decision memos are how product organisations think in writing. A good memo forces the author to separate problem, options, evidence, and recommendation — and gives reviewers something concrete to disagree with. For AI decisions, the memo is also where eval evidence, failure modes, and risk acceptance get recorded before launch, not reconstructed after an incident.

## Core concepts, split apart

Bundled syllabus titles hide several distinct mechanisms. Each sub-concept below is treated on its own terms — what it is, when it dominates, and how it interacts with the others — because interviewers and executives probe exactly the seams between them.

### 1. Anatomy of a decision memo

Context and problem, decision required, options considered (including do nothing), evidence and analysis, risks and mitigations, recommendation, and decision owner with date. One page for the decision, appendix for depth. If the recommendation cannot survive the first page, the analysis is not done.

### 2. Options that are real

Straw-man options insult reviewers and hide the actual trade-off. Each option needs cost, benefit, risk, and reversibility. Including the status quo forces honesty about the cost of inaction, which is often the strongest argument for change.

### 3. Evidence standards

Label evidence quality: measured (experiment, eval set), observed (customer data, support themes), asserted (opinion, vendor claim). AI vendor benchmarks are asserted evidence until replicated on your data; memos should say so explicitly.

### 4. Decision records and reversibility

Record the decision, dissent, and the conditions that would reopen it. Type-1 irreversible decisions deserve slow, wide review; type-2 reversible ones deserve speed. Most product decisions are type-2 and die from over-review.

### 5. One-pagers versus decks

Writing exposes weak reasoning that slides conceal; Amazon-style memos exist for this reason. Use decks to present, memos to decide. A PM who can write the one-pager can usually defend the decision in any room.

## Formal model and formulas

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

The governing relationship, in KaTeX form, is:

$$
\text{Decision quality} \approx \text{options considered} \times \text{evidence quality} \times \text{reversibility awareness}
$$

Not arithmetic but a checklist in equation form: a memo missing any factor is weak regardless of the others. Reviewers should probe whichever factor is thinnest.

## Diagram

<svg viewBox="0 0 640 175" width="100%" height="auto" role="img" aria-label="From opinion contest to written decision" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><rect x="20" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="84" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="84" dy="0">Problem framed</tspan></text><line x1="152" y1="88" x2="172" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M172 88 l-7 -4 v8 z" fill="currentColor"/><rect x="177" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="241" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="241" dy="0">Real options</tspan></text><line x1="309" y1="88" x2="329" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M329 88 l-7 -4 v8 z" fill="currentColor"/><rect x="334" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="398" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="398" dy="0">Evidence</tspan><tspan x="398" dy="15">labelled</tspan></text><line x1="466" y1="88" x2="486" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M486 88 l-7 -4 v8 z" fill="currentColor"/><rect x="491" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="555" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="555" dy="0">Decision</tspan><tspan x="555" dy="15">recorded</tspan></text><text x="320" y="155" text-anchor="middle" fill="currentColor" font-size="12" opacity="0.75">From opinion contest to written decision</text></svg>

*Figure: From opinion contest to written decision. Read left to right; each box is a decision or state the PM can inspect, and each arrow is where evidence, delay, or risk enters.*

## Worked example

Hypothetical memo: "Decision: build or buy identity verification for merchant onboarding, needed by 15 March to hold launch." Build: nine engineer-weeks, full control, ongoing maintenance, accuracy unproven. Buy: USD 0.40 per verification, live in three weeks, vendor lock-in, data-residency confirmed for target markets. Hybrid: buy now, build later if volume exceeds 200k verifications monthly, at which point unit economics flip. Evidence: pilot shows vendor pass rate 88% versus 81% for the internal prototype. Recommendation: hybrid, with contract exit clause. The decider approves in one reading; six months later the volume trigger is checked against the memo rather than re-argued from memory.

## Worked example 2 — the numbers, end to end

Memo: build versus buy document AI. Build: 2 engineers x 2 quarters, full control, eval accuracy projected 96% after tuning. Buy: USD 180k/year licence, 94.5% measured on our golden set of 2,000 documents, live in 3 weeks, data-residency confirmed. Hybrid: buy now, build later if volume triples. Analysis shows accuracy gap concentrated in one document type routed to human review either way, so effective straight-through rate differs by only 0.4 points. Recommendation: buy, revisit at volume trigger. The memo's value is that the accuracy headline stopped deciding the question once slice analysis landed.

## Comparisons and trade-offs

| Format | Strength | Weakness |
|---|---|---|
| One-pager | Fast to read, forces clarity | Thin evidence for big bets |
| Six-page narrative | Deep reasoning, shared context | Writing and reading cost |
| Slide deck | Visual, good for data shape | Hides weak logic, presenter-dependent |
| RFC (engineering) | Technical depth, async comments | Poor fit for commercial choices |
| Verbal decision | Speed | No record, memory revision, exclusion |

Memo depth versus decision speed. Match effort to irreversibility and blast radius: a pricing change affecting all customers earns a full memo; a reversible experiment earns three paragraphs. Over-memoing small decisions teaches the org to route around the process.

## Failure modes and traps

- Recommendation buried at the end, so skimming readers miss the actual ask.

- Strawman options engineered to make the favourite look inevitable; deciders notice and trust drops.

- Numbers without sources or confidence, presented with equal weight whether measured or guessed.

- Memo as advocacy only, omitting the strongest counter-argument the room will raise anyway.

- No decision owner or deadline, so the document circulates forever without deciding anything.

- Writing the memo after the decision to rationalise it, which corrupts the record.

Traps: memo written after the decision to rationalise it; options where only one is viable; evidence section quoting vendor numbers as facts; no decision owner or date, so the memo circulates forever; and risks listed without mitigations or acceptance owners, especially AI failure modes nobody owns.

## PM metrics and signals

| Metric | Definition / healthy signal | How a PM uses it |
|---|---|---|
| Decision cycle time | Memo circulated to decision recorded | Long cycles signal unclear ownership or weak options |
| Reopen rate | Share of decisions revisited within a quarter | High rates mean evidence or stakeholder coverage was thin |
| Outcome tracking | Decisions with predicted outcomes checked later | Calibrates author credibility over time |
| Memo-to-meeting ratio | Decisions made async versus in meetings | Healthy orgs decide most things in writing |

Keep a decision log and review outcomes against memo assumptions quarterly. Memos whose predictions were calibrated build author credibility; systematic optimism in options analysis is visible only in aggregate, which is why the log matters more than any single document.

## PM practice notes — operating cadence

Write the memo before the meeting, circulate at least a day ahead for consequential choices, and open the meeting with silent reading time if the culture allows — Amazon's practice exists because pre-reads often go unread. Keep a decision log linking memos, dates, owners, and review triggers; it becomes organisational memory that survives team churn. Reuse structure relentlessly: a familiar template lowers reader cost and makes missing sections obvious. Finally, match length to stakes and reversibility, and say so in the document — proportionality itself signals judgement.

Draft, circulate for async comment with a deadline, decide in a short meeting only if disagreement remains, record decision and reopen conditions in the same document. Quarterly: sample past memos and score predictions against outcomes.

## Interview answers

Answer structure that scores: state the mechanism first, name the trade-off, quantify with a labelled hypothetical or a real metric, then close with the decision rule you would apply. The follow-ups below are practice-style, with model answers.

**Q1. When is a memo overkill?** Reversible, low-cost decisions inside one team; a short message with the choice and rationale suffices.

**Q2. How do you handle a decider who will not read?** Lead with a five-line summary, walk the options verbally, and still file the memo as the record.

**Q3. What makes options comparable?** Same units and time horizon: cost, benefit, risk, and reversibility stated for each, including doing nothing.

**Q4. A stakeholder disagrees with your recommendation in the memo comments. Move?** Steelman their argument in the document, answer with evidence, and let the decider weigh visible dissent.

**Q5. How do you revisit a past decision?** Compare outcomes against the memo's stated assumptions; update the assumption, not just the conclusion.

**Hard follow-up. A senior stakeholder disagrees with your recommendation in the review meeting. How do you handle it?**

*Model answer.* I would first check whether the disagreement is about evidence, assumptions, or risk appetite — each has a different resolution. Evidence disputes get a quick test or data pull; assumption disputes get sensitivity analysis; risk-appetite disputes belong to the decision owner, with dissent recorded. What I would not do is re-litigate by volume or quietly implement the losing option.

## Practice problems with solutions

**Problem 1. Write the options section for build-versus-buy of a feature store.**

*Solution.* Build, buy, and defer, each with cost, time-to-value, risk, reversibility, and the trigger that would change the answer.

**Problem 2. Classify: changing the default model for all users; running a 1% experiment.**

*Solution.* Default change is high blast radius, needs full memo and eval gates. The experiment is type-2 reversible; three paragraphs and pre-registered metrics suffice.

**Problem 3. A memo's evidence is a vendor benchmark. What do you add before deciding?**

*Solution.* Replication on your own golden set, slice breakdown, total cost including integration and exit, and reference customers with similar scale and regulation.



## Mastery checklist — can you do each of these without notes?

- Explain **Anatomy of a decision memo** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Options that are real** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Evidence standards** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Decision records and reversibility** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **One-pagers versus decks** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Work the numeric example above from scratch and state which assumption the answer is most sensitive to.
- Name the top three failure modes and the guardrail for each, without looking.
- Answer the hard follow-up aloud in under three minutes using mechanism, trade-off, quantification, decision rule.

## Decision checklist for the job

When this topic lands on your desk, work the list in order. First, name which sub-concept is actually in play — anatomy of a decision memo, options that are real, evidence standards, decision records and reversibility, one-pagers versus decks — because each has different mechanics, evidence, and owners, and treating them as one blob is the most common source of muddled decisions. Second, state the decision required, its owner, and its deadline in writing; analysis without a decision attached decays into commentary. Third, pull the governing metrics from the table above and check them by segment or slice, not only in aggregate, since averages routinely hide the cohort that is actually harmed or actually winning. Fourth, price at least two real options, including doing nothing, with cost, benefit, risk, and reversibility for each. Fifth, name the failure mode you are most exposed to from the list above and the guardrail that would catch it early. Finally, record the decision, the dissent, and the trigger that would reopen it, so the organisation learns instead of relitigating.

In interviews, the same checklist becomes your answer structure: mechanism first, sub-concepts distinguished, a quantified worked example, trade-offs named, metrics and guardrails stated, and a decision rule to close. Candidates who recite definitions sound junior; candidates who run this checklist on the interviewer's scenario sound like they have already done the job. Practise by taking one practice problem above per day and answering aloud in under three minutes, then checking your answer against the solution for missing metrics, missing slices, and missing reversibility thinking.

## Cheat sheet

- Structure: decision, context, options, evidence, recommendation, risks.

- Recommendation early; a skimming reader must still get the ask.

- Quantify options in shared units; include do-nothing honestly.

- Name reversibility: one-way doors get more scrutiny.

- Record dissent and the decision; review assumptions later.
- Formula to remember: $\text{Decision quality} \approx \text{options considered} \times \text{evidence quality} \times \text{reversibility awareness}$
- Decision rule: Write to decide: real options, labelled evidence, named owner, recorded dissent.

## Sources

- [Amazon — company and working-backwards culture](https://en.wikipedia.org/wiki/Amazon_%28company%29)
- [Decision record — Architecture Decision Records](https://adr.github.io/)
- [SVPG — product management insights](https://www.svpg.com/)
