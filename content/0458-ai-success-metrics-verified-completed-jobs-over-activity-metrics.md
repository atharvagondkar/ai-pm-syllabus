---
title: 'AI success metrics: verified completed jobs over activity metrics'
group: TRACK B — AI Product Management (core to frontier)
order: 458
---
# AI success metrics: verified completed jobs over activity metrics

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

AI success metrics answer one question: is the product creating value, or merely generating activity? Activity metrics count motion — prompts sent, tokens generated, sessions, suggestions shown, acceptance clicks. Verified completed jobs count outcomes: tasks that reached a correct, checkable end state that a user or system can confirm, such as a merged pull request passing tests, a resolved ticket that stays resolved, a booked appointment, or a reconciled invoice.

The discipline is to define the unit of value as a verified job, instrument verification wherever possible, and demote activity metrics to diagnostics. Activity still matters for debugging funnels and costs, but it must never be the headline: an agent that generates more messages, more edits and more retries can look busier while completing less.

## Intuition

Activity metrics are seductive because they are easy to log and almost always go up when you ship something engaging. They are also gameable by the product itself: verbose answers raise tokens, uncertain agents ask more clarifying questions, flaky tools trigger retries, and each looks like usage growth. Users, however, do not buy tokens or prompts; they buy finished work. When the metric rewards motion, teams optimise motion.

Verified jobs align incentives across product, engineering and business. Pricing can attach to completed outcomes. Quality work shows up as more jobs finishing without human rescue. Cost becomes cost per verified job, the number that decides whether the product is economically viable. The hard part is verification: defining a checkable end state, and resisting definitions so loose that the system can claim success the user would dispute.

## How it works / Formal framework

Start from the job the user hires the product to do, and write its completion criteria as a state check, ideally programmatic: tests pass, record created, payment settled, document approved. Where no programmatic check exists, use human confirmation or a calibrated judge, and audit a sample to estimate verification error. Then build the metric tree:

$$\text{Verified jobs} = \text{attempts} \times P(\text{complete}) \times P(\text{correct} \mid \text{complete})$$

Track each factor separately so growth in attempts cannot mask falling quality. Pair the headline with guardrails: human rescue rate (jobs needing intervention), rework rate (jobs reopened or reverted within a window), time-to-complete, cost per verified job, and severe-failure rate. Segment by job type and difficulty; an agent that completes only easy jobs while abandoning hard ones inflates the average.

Structure the full scorecard across goal (verified jobs, value per job), adoption (who attempts, repeat usage), latency and reliability (time-to-complete, failure and fallback rates), alignment (safety, policy, user control), and iteration health (regression rate after changes, eval pass trend). Review activity metrics only as explanations when a verified-job number moves.

## Diagram

```text
User intent
    |
    v
Attempt ----> activity (prompts, tokens, edits)
    |            [diagnostics only]
    v
End state reached?
    +-- no  --> abandon / fallback / human rescue
    +-- yes --> verification check
                  +-- fail --> rework, reopen, revert
                  +-- pass --> VERIFIED COMPLETED JOB
                               cost & time per job
                               guardrails: rescue rate,
                               rework rate, severe failures
```

## Worked example

Consider a hypothetical agentic coding product. All figures are illustrative. Activity metrics look strong: 40,000 prompts per week, up 25% quarter on quarter, and suggestion acceptance at 68%. The PM reframes success as verified jobs: a task counts only when its change merges with tests green and is not reverted within seven days. Instrumenting this shows 3,100 verified jobs per week from 5,200 attempted tasks — a 60% verified completion rate — while 18% of merged changes need substantial human rework and 4% are reverted.

Cost per verified job, including model spend and human review time, is a hypothetical $6.40, against a price point that assumed $3. The diagnosis changes priorities: instead of generating more suggestions, the team invests in test-running inside the agent loop and better task scoping, because failed verification, not low activity, is the bottleneck. A quarter later, prompts per week are flat, but verified jobs rise to 3,900 and cost per verified job falls to $4.90. By activity metrics nothing improved; by verified jobs the product got materially better and closer to viable economics.

## Comparisons & trade-offs

| Metric family | Example | Strength | Weakness |
|---|---|---|---|
| Activity | Prompts, tokens, sessions | Easy, immediate, sensitive | Rewards motion; gameable; no value proof |
| Acceptance | Thumbs-up, suggestion accepted | Fast user signal | Politeness and position bias; silent failures invisible |
| Completion | Task reached end state | Closer to value | End state may be wrong or low quality |
| Verified jobs | Merged + tests green + not reverted | Checkable value; pricing-ready | Verification cost; definition disputes |
| Business outcome | Revenue, retention, cost saved | Ultimate test | Slow, confounded, hard to attribute |

Trade-offs are real. Verification adds instrumentation and sometimes latency. Strict definitions undercount partially useful work, such as a draft that saved twenty minutes but needed edits; handle this with tiered credit (full, assisted, failed) rather than abandoning verification. And some jobs verify only after a delay — reverts, reopened tickets — so report provisional and matured numbers separately.

## Failure modes & traps

Trap one is vanity growth: celebrating prompt or token growth that actually signals confusion, retries or verbosity. Trap two is loose verification — counting a job complete when the agent says so, without a state check — which invites silent quality rot and, in agentic systems, self-reported success that never happened.

Further traps: averaging across difficulty so easy-job inflation hides hard-job failure; ignoring human rescue, so "autonomous" completion quietly depends on staff fixing outputs; measuring cost per attempt instead of per verified job, flattering unit economics; and setting targets on acceptance clicks, which teams can raise by making outputs shorter, safer and less useful. Finally, beware metric lock-in: as the product's job definition expands, yesterday's verified unit may stop representing value and must be versioned like any other spec.

## Interview follow-ups

**1. How would you measure success of an agentic coding product?**
Define the verified job (merged, tests green, not reverted in a window), then attempts, completion and correctness factors, rescue and rework guardrails, and cost per verified job.

**2. Usage is up 30%. Is the AI feature working?**
Not necessarily — check verified completion, rework and rescue rates; activity can rise from retries, verbosity or confusion.

**3. What if completion cannot be checked programmatically?**
Use human confirmation or a calibrated judge, audit samples to estimate verification error, and tier credit for assisted completion.

**4. How do you stop teams gaming the metric?**
Verification independent of the agent's self-report, difficulty segmentation, rework windows, and guardrails that move against gaming.

**5. Which activity metrics do you still keep?**
Funnel diagnostics: prompts per attempt, retries, latency, fallback — used to explain verified-job movement, never as the headline.

## Mastery check

- Define a verified job with a state check for one AI product.
- Build the metric tree: attempts, completion, correctness, guardrails, cost per job.
- Design tiered credit for assisted versus autonomous completion.
- Spot three ways activity metrics could rise while value falls.
- Specify provisional versus matured reporting where verification is delayed.

## Sources

- Amit Mutreja, LinkedIn post on measuring success of an agentic coding product (2026-12-07): https://www.linkedin.com/posts/activity-7535662899428663296-0SGP
- Anthropic, "Demystifying evals for AI agents": https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents
- METR, task-completion and time-horizon evaluations of AI agents — named without URL.
