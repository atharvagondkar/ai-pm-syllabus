---
title: LNO framework, pre-mortems and levels of product work
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 448
---
# LNO framework, pre-mortems and levels of product work

> A4. Execution and delivery [P0/L2]

## Definition

The LNO framework is a task-triage discipline associated with Shreyas Doshi's product-leadership teaching. It sorts product work into three buckets. Leverage tasks are those where extra effort produces disproportionate return: framing the problem correctly, choosing the metric, making the irreversible decision well. Neutral tasks need competent execution but gain little from excellence: a clear status update, a routine specification. Overhead tasks are necessary friction that should be minimised, automated, or delegated: formatting, chasing approvals, copying numbers between documents. The point is not to avoid neutral and overhead work, but to stop spending leverage-level energy on it while starving the decisions that actually determine outcomes.

Two companion tools complete the lesson. A pre-mortem is a structured exercise, run before launch, in which the team imagines the project has already failed and works backwards to name the causes while there is still time to act. Levels of product work describe the altitude at which a PM operates.

## Intuition

Most PMs do not fail because they work too little; they fail because effort is misallocated. A beautifully formatted roadmap deck (overhead) can consume the afternoon that should have gone to questioning whether the roadmap targets the right segment (leverage). LNO makes that misallocation visible. Once a week of work is labelled honestly, the pattern is usually embarrassing and therefore useful: leverage work is a small fraction of hours, yet it explains most of the variance in outcomes.

The pre-mortem exploits a related asymmetry. Before launch, optimism and hierarchy suppress bad news; people soften concerns to avoid seeming negative. By declaring failure as a premise — it is six months later and this flopped, tell the story — the exercise gives permission to name the awkward causes: the partner integration nobody owns, the metric nobody trusts, the sales team that was never briefed. Levels of work then ask whether the response sits at the right altitude: a team-level execution fix cannot rescue a company-level positioning error, and vice versa.

## How it works / Formal framework

Classify each task before starting it, using one question: if I do this twice as well, does the outcome meaningfully change? If yes, it is leverage; invest, think slowly, seek disconfirming input. If doing it competently is enough, it is neutral; timebox it and ship. If it merely keeps the machine running, it is overhead; batch it, template it, automate it, or decline it.

```text
For each task, ask:
  2x effort -> materially better outcome?   YES -> Leverage: invest deeply
                                             NO  -> Is competence enough?
                                                       YES -> Neutral: timebox
                                                       NO  -> Overhead: minimise,
                                                              automate, delegate

Weekly check: leverage hours / total hours should be rising,
              overhead hours should be falling or automated.
```

Run a pre-mortem in four steps. First, set the scene: a specific future date, a specific failure, stated plainly. Second, collect causes silently and individually, so senior voices do not anchor the room. Third, cluster the causes into themes such as demand, usability, reliability, incentives, and organisational ownership. Fourth, convert the top themes into mitigations, each with a named owner, a date, and an early-warning signal you will actually monitor. A pre-mortem without owners is theatre.

For levels of work, name the level of each decision explicitly. Execution level: sequencing, specifications, launch mechanics. Product level: segment, problem, differentiation, roadmap bets. Business level: pricing, channels, partnerships, build-versus-buy. Company level: portfolio, positioning, and where the firm will not compete. Seniority, in this framing, is largely the ability to notice when a discussion is stuck at the wrong level and to move it.

## Diagram

```text
        Effort invested
        ^
        |  Leverage: few tasks,
        |  deep thinking, slow decisions
        |
        |  Neutral: competent,
        |  timeboxed execution
        |
        |  Overhead: minimise,
        |  automate, delegate
        +---------------------------->
              Number of tasks

Pre-mortem:  imagine failure -> name causes -> cluster
             -> mitigation + owner + early-warning signal

Levels:  company > business > product > execution
         (diagnose at the level the problem lives)
```

## Worked example

Consider a hypothetical PM in the week before a feature launch. All numbers here are illustrative. She lists twenty tasks and labels them. Two are leverage: deciding the success metric and guardrail, and choosing which segment gets the feature first. Seven are neutral: writing the launch note, reviewing support macros, confirming experiment allocation. Eleven are overhead: reformatting slides, copying metrics into three trackers, chasing five approvals by chat.

Her calendar shows a hypothetical 30 hours of meetings and tasks, of which only 3 hours went to the two leverage items. She restructures: overhead is batched into two 45-minute blocks, one tracker is deleted after confirming nobody reads it, and she protects a two-hour block for the metric decision with the data analyst. Leverage time rises from 10 per cent to roughly 25 per cent of her week without working longer.

She then runs a 45-minute pre-mortem with engineering, design, support, and sales. The imagined failure: adoption is near zero after two months. Causes cluster into discoverability (nobody finds the feature), trust (users do not understand what the automation does), and ownership (no team owns the post-launch metric review). Each becomes a mitigation: an in-product entry point owned by design, an explanatory first-run state owned by the PM, and a weekly review with a named owner and an escalation threshold. The pre-mortem costs under an hour; discovering the same causes after launch would cost a quarter.

## Comparisons & trade-offs

| Tool | Question it answers | Best moment | Cost | Failure if overused |
|---|---|---|---|---|
| LNO triage | Where should effort go? | Weekly planning, daily triage | Minutes of honest labelling | Everything labelled leverage; no triage at all |
| Pre-mortem | How will this fail? | Before committing to launch | One focused session | Ritual pessimism with no owners or follow-through |
| Levels of work | At what altitude is this problem? | When discussion feels stuck | Naming the level explicitly | Endless strategy talk avoiding execution detail |
| Prioritisation scoring | Which item ranks first? | Comparing similar initiatives | Scoring and debate time | False precision; scores hide judgement |
| Post-mortem | Why did this fail? | After an incident or miss | Investigation time | Blame, or lessons nobody applies |

The trade-off inside LNO is real: overhead work neglected entirely creates organisational debt, because approvals, documentation, and status communication hold coalitions together. The framework asks for minimisation and efficiency, not contempt. Similarly, a pre-mortem trades a little launch momentum for early sight of failure; that trade is worth it for irreversible or expensive launches and wasteful for trivial, reversible ones.

## Failure modes & traps

The first trap is label inflation: declaring your favourite work leverage because you enjoy it. The test is outcome sensitivity, not enjoyment or difficulty. Hard overhead is still overhead.

Pre-mortems fail when the most senior person speaks first, when causes stay generic (communication could be better), or when mitigations have no owner or date. They also fail when run so late that nothing can change; a pre-mortem the day before launch is a eulogy. Levels thinking also fails as status language; misjudging the level either way is the error.

## Interview follow-ups

**1. How do you prioritise when everything is urgent?**
Describe classifying work by leverage, protecting time for the decision that changes outcomes, timeboxing neutral work, and communicating explicitly what will slip and why.

**2. Tell me about a launch you de-risked.**
Walk through a pre-mortem: the imagined failure, the causes surfaced, the mitigations with owners, and which early-warning signal you monitored after launch.

**3. When do you go deep into detail versus staying strategic?**
Explain diagnosing the level of the problem first. Detail is right when execution risk dominates; altitude is right when the segment, bet, or business model is in question.

**4. What work do you deliberately do less well?**
Name neutral and overhead categories, how you timebox or automate them, and how you keep stakeholders informed so quality there stays sufficient.

**5. How do you surface bad news early?**
Mention structured mechanisms such as pre-mortems, explicit kill criteria, and review cadences where the metric, not the messenger, carries the bad news.

## Mastery check

- Classify one real week of PM work as leverage, neutral, or overhead and compute the hour split.
- Run a pre-mortem on an upcoming launch and produce mitigations with owners, dates, and signals.
- Take one stuck discussion and state the level it is happening at versus the level it needs.
- Identify one overhead task to automate, template, or delete this week.
- Explain LNO in sixty seconds without using the words leverage, neutral, or overhead.

## Sources

- Shreyas Doshi, via Rakesh Kamath, LinkedIn post on product leadership and product thinking: https://www.linkedin.com/posts/rakesh-kamath_productleadership-productmanagement-productthinking-activity-7439691125671669760-9dTs
