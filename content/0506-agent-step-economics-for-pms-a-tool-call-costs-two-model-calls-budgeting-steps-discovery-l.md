---
title: 'Agent step economics for PMs: a tool call costs two model calls — budgeting steps, discovery loops and retry snowballs before you price the feature'
group: Latest — Dec 2026 update
order: 506
---
# Agent step economics for PMs: a tool call costs two model calls — budgeting steps, discovery loops and retry snowballs before you price the feature

> Agent token cost · AI PM

## Definition

Agent step economics is the discipline of pricing an agent feature from its step graph rather than its token price. The unit is the tool step, and a tool step costs two model calls: a decide leg, in which the model reads the conversation so far and emits a tool call, and an interpret leg, in which it reads the tool result — with the whole transcript resent — and decides what to do next. Feature cost is therefore roughly steps per task, times two legs, times the transcript length at that step, plus retries. A PM who budgets "one request, a few thousand tokens" has priced the first leg of the first step and nothing else; the bill that arrives in production is the sum of every leg of every step of every retry.

> Evidence note: seed post by Olivier St-Amand, 2026-12-28 (verified by parent); its figures — up to 85% fewer tokens, a QA loop cut from 145K to 22K tokens, a single-pass redesign at −80% — are author-reported, unverified. Creator posts likewise; hypothetical numbers labelled. Teach the audit method, not the percentages.

## Intuition

Two failure shapes dominate agent bills, and both are product-spec failures before they are engineering failures. The first is the discovery loop: the agent spends its opening steps fetching what the product already knows — the user record, the order, permissions, configuration — paying two legs per fetch to learn facts sitting in your own database. The second is the retry snowball: a step fails, the failed attempt is appended to the transcript, and the retry resends a larger context than the attempt that just failed, so each retry costs more than the last for identical work. Neither shape shows up in a demo, where tasks succeed in three steps; both dominate the p95 task in production. The seed's audit claim — most tokens removable with zero feature or quality change (author-reported) — is plausible precisely because discovery loops and snowballs buy the user nothing.

## How it works / Formal framework

- **Draw the step graph before pricing.** For each task class, list the steps the agent takes at p50 and p95, mark each step judgment (classification, ambiguity, synthesis — the model earns its cost) or mechanical (fetch, format, validate, transform — code should do it), and price every step as two legs at the transcript length reached by then. The spec artefact is this table, not a token estimate.
- **Delete discovery loops by prefetch.** Context known in advance is fetched deterministically, in parallel, and injected before the first model call. This is a product decision: it needs freshness guarantees (how stale may the injected order status be?), privacy and ACL sign-off (whose data is injected, checked where?), and an over-fetch budget (injecting everything "just in case" trades leg cost for token waste on every call).
- **Write the retry policy into the spec.** Flat retries — retry from structured state plus the last error, not by replaying the transcript — with an attempt cap and an escalation path to a human, are a pricing and margin decision. So is the hard cost ceiling per task and what the user sees when it is hit: a labelled partial result, an asynchronous completion, or a refusal. Deciding this during a billing incident decides it badly.
- **Find the workflow break-even.** When steps are predictable, a workflow with judgment steps inside it beats an agent loop on cost, latency and debuggability; the agent earns its premium only where the path depends on findings. The step-count break-even — at how many predictable steps does the loop stop paying? — belongs in the product review, with the "less autonomy" case made explicitly to stakeholders.
- **Dashboard cost per successful task, not tokens.** Tokens can fall while the bill rises: removing cheap cache-read tokens, or shifting work to a larger model, does exactly that (one creator reports tokens −64% with cost +5%, author-reported). The numerator is all legs, retries and escalations; the denominator is tasks clearing the quality bar.

$$ \text{cost/task} \approx \sum_{\text{steps}} 2 \times \text{transcript tokens at step} \times \text{blended price} \;+\; \text{retry cost} \qquad \text{unit metric} = \frac{\text{all-in cost}}{\text{successful tasks}} $$

A useful review ritual follows from this: before approving an agent feature, ask engineering to show the step graph with legs priced, the prefetch set with its freshness and permission contracts, the retry policy with its cap and escalation path, and the ceiling-hit user experience — four artefacts, each one page. If any of them is missing, the feature's unit economics are unknown, whatever the token-price spreadsheet says. Equally, revisit the graph after launch with real traces: steps that turn out to be predictable in production are compilation candidates, discovery loops that survive the first audit usually hide in error paths and edge-case branches, and retry-cost share creeping upward is an early warning that a dependency or a prompt change is quietly taxing every task. Step economics is not a one-time estimate; it is the recurring product review that keeps the agent's autonomy priced against the value it actually adds, task class by task class, as traffic mix and model prices move underneath it.

## Diagram

```text
Task arrives
    |
    v
What does the product already know? --prefetch+inject--> first model call
    |                                                        (context present)
    v
Step graph priced leg by leg:  [decide leg] -> tool -> [interpret leg] -> ...
    |                                   each leg resends growing transcript
    v
Step mechanical? --yes--> deterministic code (0 legs)
    | no (judgment)
    v
Model step, admitted against per-task cost ceiling
    |
    +-- failure --> flat retry from structured state (cap, then escalate)
    +-- ceiling hit --> labelled partial result / async / human
```

## Worked example

Hypothetical numbers, labelled as such: a support agent averages 9 tool steps per task, of which 4 fetch account, order, permissions and policy data the product already holds, and 2 model calls merely reformat results. Priced leg by leg at an average 6K input tokens per leg, that is roughly 18 legs before retries; retries on a third of tasks replay transcripts up to 25K tokens, and the monthly bill is triple the launch estimate. The PM-led redesign prefetches the 4 known fetches, replaces the 2 formatting calls with code, caps flat retries at two attempts with human escalation, and writes a per-task cost ceiling into the spec. Hypothetical result: legs per task fall from 18 to about 7, cost per successful task falls by roughly 60%, and labelled success rate holds. The percentages are invented; the transferable part is that every cut was a spec decision — prefetch set, retry cap, ceiling — not a model swap.

## Comparisons & trade-offs

| Lever | What it removes | What it costs you |
|---|---|---|
| Prefetch + inject | Discovery steps (both legs each) | Freshness/ACL contracts; over-fetch waste |
| Deterministic code for mechanical steps | Whole model calls | Less adaptability if rules change |
| Flat retries from state | Snowball growth per attempt | State schema must not drop corrections/evidence |
| Prompt caching | Price of repeated prefix | Removes no legs; compaction can break it |
| Cheaper model routing | Per-leg price | Quality/escalation risk; legs survive |
| Combining calls (e.g. two languages, one call) | A decide+interpret pair | Coupled failure; harder per-part eval |

## Failure modes & traps

- Pricing from the demo: three clean steps in the demo, nine steps plus retries at p95 in production.
- Borrowing a creator's percentage (85%, −80% — author-reported) as your forecast instead of auditing your own step graph.
- Optimising token count while the bill rises through cache-read removal or model-mix shift.
- Prefetching personal data without ACL/freshness sign-off because "it saves calls".
- A retry cap with no escalation path, silently failing exactly the hard tasks users care about.
- Selling autonomy the workflow does not need, then paying loop prices for a recipe.

## Mastery check

- Price a feature leg by leg at p50/p95 steps and state the per-task ceiling and ceiling-hit behaviour.
- Classify ten steps as judgment vs mechanical and defend each classification.
- Explain how tokens can fall 64% while cost rises 5% (author-reported case) and what metric prevents it.
- State the prefetch set for one surface with its freshness and ACL contracts.

## Sources

- Olivier St-Amand, 2026-12-28 — https://lnkd.in/p/dQHnbNnY (85%/145K-to-22K/−80% author-reported, unverified)
- startify-company (handle-only) — https://www.linkedin.com/posts/startify-company_we-cut-tokens-by-64-the-bill-went-up-activity-7506607697463758848-5i7E (author-reported, unverified)
- Anthropic, Effective context engineering for AI agents — https://www.anthropic.com/research/effective-context-engineering-for-ai-agents
