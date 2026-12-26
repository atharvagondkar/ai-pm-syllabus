---
title: user interviews (recruiting, question design, bias, synthesis)
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 8
---
# user interviews (recruiting, question design, bias, synthesis)

> A1. Product fundamentals and discovery [P0/L2]

## Definition

A user interview is a structured conversation to understand a person's past behaviour, context, motivations and constraints around a job — not a pitch, demo or opinion poll. Rob Fitzpatrick's *The Mom Test* (2013) codifies the core rule: ask about specific past behaviour and facts, because people lie politely about future intentions. Teresa Torres's continuous discovery habit recommends weekly touchpoints with customers by the product triad. Interviews generate hypotheses and explain the "why" behind metrics; they do not, alone, prove demand or estimate market size.

A good session lasts 30–60 minutes, follows a discussion guide rather than a script, and produces evidence: stories, workarounds, costs, artefacts (screenshots, spreadsheets) and verbatim language you can reuse in positioning.

## Intuition

Ask "would you use an app that tracks expenses?" and everyone says yes; it costs nothing. Ask "show me how you tracked last month's expenses" and you see a crumpled notebook, a spouse's spreadsheet, and the real competitor. Interviews work when they excavate the last concrete episode, the way a good journalist asks "walk me through that day" instead of "how do you generally feel?"

## How it works / Formal theory

**Recruiting:** define the segment by recent behaviour ("paid a supplier in the last 30 days"), screen with 4–6 questions, mix sources (existing users, churned users, non-users who use alternatives), offer a fair incentive, and over-recruit by ~20% for no-shows. Five to eight interviews per segment typically surface the major themes; Nielsen's usability research shows ~5 users find most usability issues, and thematic saturation in qualitative work often arrives in a similar range for a homogeneous segment — but heterogeneous markets need more.

**Question design:** open with context, then story-based prompts: "Tell me about the last time…", "What happened next?", "What was hard about that?", "What did you try before?", "What did that cost you in time or money?" Follow the energy: specifics, emotions and workarounds. Avoid leading ("don't you hate…?"), hypothetical ("would you pay…?"), double-barrelled and jargon questions. End with "what should I have asked?" and a request to see artefacts.

**Bias control:** confirmation bias (hearing support for your idea), social desirability (politeness), recall bias (recent or dramatic events dominate), and interviewer effects. Countermeasures: write hypotheses and disconfirming questions in advance, ask for examples, separate observation from interpretation in notes, have a second team member observe, and record with consent.

**Synthesis:** debrief within 24 hours; extract opportunities, quotes and behavioural facts into an opportunity solution tree or affinity map; count how many participants showed each behaviour; triangulate with analytics and support data before deciding.

```text
Evidence strength: past behaviour + money/time spent  >  stated intent
                   >  opinions about your concept  >  compliments
Saturation check: last 2-3 interviews add no new themes => stop or switch segment
```

## Diagram

```text
        [Recruit by recent behaviour]
            |
            v
        [Ask past behaviour (Mom Test)]
            |
            v
        [Probe specifics + workarounds]
            |
            v
        [Synthesise themes + quotes]
            |
            v
        [Decision / next test]
```

## Worked example

Hypothetical: a team exploring merchant credit interviews 8 kirana-store owners who borrowed in the last 6 months. Instead of "would you take a digital loan?", they ask about the last borrowing episode. Six describe borrowing from a distributor at effectively 3–4% monthly, repaid in daily cash; four fear bank paperwork because a previous application took 5 weeks; seven keep a paper ledger the lender photographs. Synthesis: the pain is speed and certainty, not headline interest; trust comes from the distributor relationship. The riskiest assumption becomes "merchants will share ledger photos and accept digital repayment," testable with a concierge pilot — a far better output than eight polite yeses to a loan app.

## Comparisons & trade-offs

| Method | Best for | Weakness |
|---|---|---|
| User interviews | Why, context, jobs, language | Small n, recall and politeness bias |
| Surveys | How many, segment sizing | Shallow, stated preference |
| Usability tests | Can they complete the task? | Not demand or value |
| Analytics | What actually happened at scale | No motive or context |
| Diary studies | Behaviour over time in situ | Costly, participant burden |
| Sales/win-loss calls | Buying criteria, competition | Buyer lens only, survivorship |

Interviews trade statistical confidence for depth; pair them with quantitative checks before large builds.

## Failure modes & traps

- Pitching then asking "what do you think?": you collect compliments, not evidence. Keep concepts out until behaviour is mapped, or test concepts separately.
- Recruiting friends, colleagues or only happy power users; churned and competitor users teach more.
- Leading and hypothetical questions that manufacture validation.
- Interviewing without a decision in mind: findings nobody acts on. State the decision and hypotheses first.
- Synthesis by anecdote: the most vivid story wins over the pattern across eight transcripts. Count behaviours.
- One big research phase per year instead of continuous weekly contact; insights stale as the product moves.

## Interview follow-ups

**Q1: How many interviews are enough?** A: Per homogeneous segment, 5–8 usually reaches thematic saturation for discovery; I stop when new sessions stop changing decisions, and I validate prevalence with data or a survey.

**Q2: A user asks for a specific feature. What do you do?** A: Ask what happened the last time they needed it, what they did instead, and what it cost. Log the underlying opportunity, not just the requested solution.

**Q3: How do you avoid bias?** A: Pre-written hypotheses with disconfirming questions, past-behaviour prompts, a second observer, separating facts from interpretations, and triangulating with behavioural data.

**Q4: How do you recruit churned users?** A: Through support and account teams with a short, respectful ask, a meaningful incentive, and framing as learning, not win-back selling. Even 3–4 churn interviews beat speculation.

**Q5: What do you do with findings?** A: Same-week synthesis into opportunities on the tree, ranked by frequency and severity, linked to a test or a decision; raw quotes attached so stakeholders hear users directly.

## Visual diagram

<svg viewBox="0 0 720 170" width="100%" height="auto" role="img" aria-label="user interviews (recruiting, question design, bias, synthesis) diagram" style="max-width:720px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="77" y="76" text-anchor="middle" fill="currentColor" font-size="14">Recruit</text>
<text x="77" y="96" text-anchor="middle" fill="currentColor" font-size="14">right users</text>
<line x1="137" y1="81" x2="159" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="162" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="218" y="76" text-anchor="middle" fill="currentColor" font-size="14">Ask about</text>
<text x="218" y="96" text-anchor="middle" fill="currentColor" font-size="14">past behaviour</text>
<line x1="278" y1="81" x2="300" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="303" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="360" y="76" text-anchor="middle" fill="currentColor" font-size="14">Probe</text>
<text x="360" y="96" text-anchor="middle" fill="currentColor" font-size="14">workarounds</text>
<line x1="420" y1="81" x2="442" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="445" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="502" y="76" text-anchor="middle" fill="currentColor" font-size="14">Synthesise</text>
<text x="502" y="96" text-anchor="middle" fill="currentColor" font-size="14">patterns</text>
<line x1="561" y1="81" x2="583" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="586" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="643" y="76" text-anchor="middle" fill="currentColor" font-size="14">Decide</text>
<text x="643" y="96" text-anchor="middle" fill="currentColor" font-size="14">next test</text>
</svg>

*Figure: user interviews (recruiting, question design, bias, synthesis) — flow from left to right; each stage feeds evidence into the next.*

## Expert deep dive

User interviews fail in predictable ways: recruiting whoever is available (friends, existing happy customers), asking hypothetical future questions (would you use…?), leading with the solution, and synthesising by anecdote. The craft fixes each stage. **Recruiting:** define segment criteria behaviourally, screen for recent relevant experience, recruit beyond current customers to include churned and competitor users, compensate fairly, and in regulated contexts clear consent and recording rules. **Question design:** ask about specific past episodes — tell me about the last time a payment failed — then probe sequence, workaround, cost and emotion. The Mom Test principle: ask about their life, not your idea; compliments and future intentions are worthless data. **Bias control:** neutral wording, silence after answers, separating interviewer from solution owner where possible, noting disconfirming evidence deliberately. **Synthesis:** affinity-cluster observations across interviews, count pattern frequency without pretending qualitative counts are statistics, and convert patterns into opportunity statements and testable assumptions.

Cadence beats volume: Teresa Torres's continuous discovery habit — weekly touchpoints with customers by the product trio — catches drift early, whereas a 30-interview project once a year produces a report nobody acts on. For AI products, add interviews about trust calibration: when did they last distrust an automated decision, what evidence would change that, where must a human stay in control.

Interview evidence is strongest for understanding problems and language, weakest for sizing and pricing. Pair it with behavioural data before committing roadmap quarters.

## Second worked example (numerical)

How many interviews? For pattern discovery within one homogeneous segment, research (Nielsen) suggests ~5 users surface most usability issues, but problem discovery needs more diversity. Hypothetical planning: 3 segments × 6 interviews = 18 sessions; at 45 minutes plus 30 minutes synthesis each, $$18 \times 1.25\text{ h} = 22.5\text{ hours}$$ of trio time over two weeks. That budget framing — cost per pattern found — is how you defend discovery time to leadership: cheap relative to one engineer-quarter building the wrong thing (~₹15–25 lakh fully loaded, hypothetical).

## PM metrics and decisions

**Metrics and decisions:** interviews per segment per month, share of roadmap items backed by recent customer evidence, assumption tests generated per synthesis, time from insight to decision. Decision: stop interviewing a segment when new sessions stop changing decisions (saturation), not at an arbitrary count.

## Practice questions with solutions

**P1. A user says: I would definitely pay for that. How much is that worth?**

Solution: Almost nothing as stated. Ask what they pay for today, what they last bought to solve this, and what budget process would apply; past spending predicts future spending.

**P2. Your interviews all confirm your hypothesis. Suspicious?**

Solution: Yes — check recruiting bias, leading questions and whether disconfirming users (churned, non-adopters) were included; deliberately seek the strongest counter-evidence.

**P3. How do you synthesise 20 interviews without cherry-picking?**

Solution: Cluster raw observations first, count pattern recurrence, keep quotes attached to patterns, and record surprises and contradictions explicitly before writing opportunities.

## Advanced nuance and decision checklist

Advanced nuance: interview quality is a team skill — rotate interviewer/note-taker, debrief within 24 hours while memory is fresh, and store evidence in a searchable repository tagged by segment and opportunity so insights compound instead of dying in decks. Recruiting pipelines are infrastructure: maintain panels of users, churned users and non-users with consent, so weekly discovery does not stall on recruitment. In fintech, handle sensitive topics (debt, fraud loss, income) with care, privacy assurances and compliance-approved scripts. Checklist per study: segment criteria, screener, past-behaviour questions, bias check, synthesis method, decision the evidence will inform. If no decision is attached, do not run the interviews.

## Cheat sheet

- Ask about the last specific episode; behaviour and spend beat intentions.
- Recruit by recent behaviour; include churned and non-users; 5–8 per segment.
- No pitching mid-interview; compliments are not evidence.
- Synthesise within 24 hours, count patterns, triangulate with analytics.

## Sources

- [Product Talk — continuous discovery and interviewing (Torres)](https://www.producttalk.org/)
- [Nielsen Norman Group — user interview methods](https://www.nngroup.com/articles/user-interviews/)
- [The Mom Test — Rob Fitzpatrick on customer conversations](https://www.momtestbook.com/)
