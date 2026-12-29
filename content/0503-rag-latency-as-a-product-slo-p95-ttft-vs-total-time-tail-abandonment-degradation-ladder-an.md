---
title: 'RAG latency as a product SLO: p95 TTFT vs total time, tail abandonment, degradation ladder and the speed–quality–cost Pareto'
group: Latest — Dec 2026 update
order: 503
---
# RAG latency as a product SLO: p95 TTFT vs total time, tail abandonment, degradation ladder and the speed–quality–cost Pareto

> RAG latency · AI PM

## Definition

A latency SLO (service-level objective) is the promise a product makes about time: for example, "95% of chat questions show a first token within 1.5 seconds, and 99% complete within 8 seconds, at answer quality at or above our labelled floor." Three choices hide inside that sentence, and all three are product decisions, not engineering defaults. First, which clock: time-to-first-token (TTFT) for conversational surfaces, total time for a generated report, or time-to-valid-action for an agent whose output must parse and execute before it is worth anything. Second, which percentile: users do not experience the mean, they experience their own request, so p95 and p99 describe the product people remember. Third, what you trade when the promise is at risk: quality, cost, or completeness, in an order decided before the incident. The seed listicle's seven techniques name mechanisms; this lesson is the decision layer above them: where on the speed–quality–cost Pareto frontier your product sits, and what it does when it cannot stay there.

> Evidence note: seed post paraphrased 2026-12-29 (author unverified — do not attribute), creator posts and primary sources. Author claims unverified; hypothetical numbers labelled.

## Intuition

Every latency knob moves three dials at once. Rerank more candidates and quality rises while p95 latency and cost rise with it. Cache answers semantically and latency collapses — until a stale or cross-tenant answer destroys trust. Stream tokens and the product feels instant while total completion time is unchanged. A PM who asks engineering to "make it faster" without naming the clock, percentile, quality floor and cost ceiling has started an argument re-litigated at every incident. The Pareto framing ends it: plot each configuration in (p95 latency, cost per successful task, quality) space, discard dominated points, and choose the cheapest, fastest point clearing the quality floor — explicitly, per surface and segment.

## How it works / Formal framework

- **Pick the clock per surface.** Chat: p95 TTFT plus inter-token steadiness (a fast first token followed by bursty stalls feels broken). Report generation: total time to a complete, citable artefact. Agents and tool use: time-to-valid-action, because streaming partial JSON is unusable until it validates. Promising TTFT on an agent surface is measuring the wrong product.
- **Budget percentiles honestly.** End-to-end latency is a sum of stages (embed, retrieve, rerank, context build, queue, prefill, decode), but percentiles do not add: the p95 of a sum is not the sum of stage p95s. Summing stage p95s over-budgets when stages are independent and under-budgets when a common cause — peak load, cold caches — slows every stage together. Allocate an SLO across stages with headroom, then verify with distributed traces.
- **Measure abandonment, do not borrow it.** Creator posts assert thresholds such as "adoption drops when p95 exceeds two seconds" (author claim, unverified). Instrument completion against experienced latency on your own surface; that curve sets the SLO.
- **Write the degradation ladder as policy.** When load or an outage puts the SLO at risk, the product degrades in a pre-agreed order, for example: skip reranking, route to a smaller model, serve partial results with labelled coverage, complete asynchronously with a notification. Each rung states its quality effect and how the user is told. A ladder invented during an incident degrades whatever is easiest to switch off, which is rarely what users value least.
- **Name the never-cache classes.** Personalised, time-sensitive, eligibility, pricing and permission-scoped answers must not come from a semantic cache. Cache keys include tenant/ACL scope and corpus/embedding/prompt/model versions.
- **Price success, not calls.** Cost per successful task includes embedding, reranking, cache-miss regeneration, hedges, retries and evaluation overhead, divided by answers that clear the quality floor. A configuration that halves call cost while doubling wrong answers has raised the only cost that matters.

$$ \text{total} \approx \text{TTFT} + \text{TPOT} \times (\text{output tokens} - 1) \qquad \text{cost per success} = \frac{\text{all-in cost}}{\text{answers clearing quality floor}} $$

## Diagram

```text
Surface + segment
      |
      v
Pick clock (TTFT / total / time-to-valid-action) + percentile (p95/p99)
      |
      v
Pareto sweep: (p95 latency, $/successful task, quality) per config
      |                                   |
      v                                   v
Choose point clearing            Degradation ladder + never-cache
quality floor + cost ceiling     classes agreed before incidents
```

## Worked example

Hypothetical worked example (illustrative only). A support copilot reports mean latency of 1.9 seconds and the team celebrates, while p95 TTFT is 4.2 seconds and agents abandon the tool mid-shift. The PM reframes: chat surface, promise p95 TTFT at or under 1.5 seconds and p99 total at or under 8 seconds, quality floor set on a labelled set of resolved tickets, cost ceiling per resolved ticket. A Pareto sweep over rerank depth, model tier and cache threshold finds three non-dominated configurations; the chosen point skips reranking on confident retrievals, streams, and refuses semantic caching for account-specific answers. The degradation ladder sheds rerank depth first, then model tier, then offers labelled partial coverage. Hypothetical outcome after one quarter: p95 TTFT 1.4 seconds, abandonment down by a third, cost per resolved ticket flat. The numbers are illustrative; the promise, frontier and ladder as product policy are the transferable part.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| SLO + Pareto + ladder (this lesson) | Explicit promise, defensible trade-offs, calm incidents | Requires labelled quality set and honest instrumentation | Any RAG surface with real users and a quality bar |
| Mean-latency target | Simple to report | Hides the tail users remember; gaming by easy traffic | Internal dashboards only, never as the promise |
| Fastest possible at any cost | Impressive demos | Cost and quality regressions arrive silently | Short-lived experiments with a kill date |
| Copy a post's threshold ("under 100ms", "p95 under 2s") | Zero analysis | Unverified claims, wrong workload, wrong users | Never as evidence; at most as a hypothesis to test |

## Failure modes & traps

- Reporting mean latency to leadership while p99 drives abandonment and support tickets.
- Promising TTFT on an agent surface where only time-to-valid-action matters.
- Borrowing an unverified abandonment threshold from a creator post instead of measuring your own curve.
- Semantic-caching personalised or permission-scoped answers for a latency win that becomes a trust incident.
- A degradation ladder that exists only in an incident channel, so quality is shed in whatever order is technically convenient.
- Optimising cost per call while cost per successful task rises through wrong answers and retries.

## Interview follow-ups

**1. Engineering says average latency is fine. Your move?**
Ask for p50, p95 and p99 by surface, segment and stage from traces, plus abandonment against experienced latency. The average is a vanity metric; the tail is the product users remember and the SLO you should promise.

**2. TTFT or total time — which do you put in the SLO?**
The clock the user experiences: TTFT and stream steadiness for chat, total time for artefacts, time-to-valid-action for agents. State both where both matter, with percentiles, and alert on the promised clock.

**3. How do you choose between rerank depth, model tier and caching?**
Pareto sweep on a labelled set: each configuration plotted as p95 latency, cost per successful task and quality. Discard dominated points, choose the cheapest fastest point clearing the quality floor, and record what you deliberately did not optimise.

**4. What goes on the degradation ladder first?**
The rung with the smallest measured quality loss per millisecond saved — often rerank depth — then model tier, then labelled partial coverage, then async completion. Agree the order with product and support before an incident, including how users are told.

**5. When do you refuse a cache that would halve latency?**
When answers are personalised, time-sensitive or permission-scoped, or when cache keys cannot include tenant/ACL and version scope. A stale or cross-tenant answer is a correctness and trust failure priced in churn, not milliseconds.

## Mastery check

- Write an SLO naming clock, percentile, quality floor and cost ceiling for one RAG surface.
- Explain why stage p95s do not sum to an end-to-end p95, and how you would budget instead.
- Run a Pareto sweep design: configurations, labelled quality measure, cost-per-success accounting.
- Draft a degradation ladder and never-cache list, with user-visible labelling per rung.

## Sources

- Seed post, 2026-12-25, "7 RAG Latency Optimization Techniques" — https://lnkd.in/p/dkXaCXGP (author unverified — not shown in public fetch, do not attribute; techniques paraphrased, claims unverified)
- Drake Talley, "Stop Obsessing Over Average Latency in RAG Systems" — https://www.linkedin.com/posts/drake-talley_stop-obsessing-over-average-latency-in-activity-7459845292654452736-IHp9 (author adoption claim unverified)
- Dean & Barroso, "The Tail at Scale", Communications of the ACM 56(2), 2013 — https://www.rose-hulman.edu/class/cs/csse576/papers/The%20Tail%20at%20Scale%20_%20February%202013%20_%20Communications%20of%20the%20ACM.htm
