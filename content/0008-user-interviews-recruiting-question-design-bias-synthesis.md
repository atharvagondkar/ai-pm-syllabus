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

## Cheat sheet

- Ask about the last specific episode; behaviour and spend beat intentions.
- Recruit by recent behaviour; include churned and non-users; 5–8 per segment.
- No pitching mid-interview; compliments are not evidence.
- Synthesise within 24 hours, count patterns, triangulate with analytics.
