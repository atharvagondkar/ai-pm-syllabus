---
title: Inference economics
group: TRACK B — AI Product Management (core to frontier)
order: 203
---

# inference economics

> B9. AI strategy, economics and transformation [P0/L2]

## Definition
Inference economics is the cost structure of running AI models in production: cost per token, per request and per successful task, driven by model size, context length, output length, batching, caching, hardware utilisation and provider pricing. It determines gross margin, pricing viability and which product designs are affordable at scale.

## Intuition
Training is a headline; inference is the rent. Every user action that calls a model spends money, and AI features invert normal software economics: marginal cost is real, variable and sometimes larger than revenue per user. Products that ignore inference economics grow into losses; products that design for it — shorter contexts, smaller models, caching, asynchronous batching — turn cost into a competitive weapon.


## How it works / Formal theory
Cost drivers: **input tokens** (system prompt, history, retrieved chunks — often the hidden bulk), **output tokens** (usually priced several times input), **model tier**, **latency requirements** (real-time premium versus batch discounts, often ~50% for async), **caching** (prompt/prefix caching can cut repeated input cost sharply), and **utilisation** if self-hosting (GPU cost per hour divided by achieved throughput; idle capacity is pure loss). Unit economics:

```
cost per task = (input_tokens × p_in + output_tokens × p_out) × calls_per_task × retry_factor
gross margin = (price − inference − infra − support) ÷ price
```

Levers: route to smaller models, compress context, retrieve fewer and better chunks, cap output length, cache prefixes and common answers, batch offline work, use structured outputs to cut retries, and design UX that avoids speculative generation nobody reads. Measure cost per successful task, not per call: a cheap model needing three retries and a human fix may cost more than a frontier model succeeding once. Forecast with volume scenarios; usage-based features need per-user cost guardrails, rate limits and abuse controls because a single heavy user or bot can erase margin.

## Worked example (hypothetical)
Hypothetical: document Q&A feature, 100,000 questions monthly. Naive design: 8,000 input tokens (whole document) + 500 output, frontier pricing assumed USD 3/USD 15 per million tokens: cost per question = 0.008×3 + 0.0005×15 = USD 0.0315, monthly USD 3,150. Optimised: retrieval sends 1,500 tokens, prefix cache hits on system prompt, mid-tier model at USD 0.50/USD 1.50 per million: ≈ 0.0015×0.5 + 0.0005×1.5 = USD 0.0015, monthly USD 150 — a 21× reduction with equal measured answer quality (hypothetical). The product decision was context design, not model negotiation.

## Comparisons & trade-offs
| Lever | Saving potential | Quality risk | Effort |
|---|---|---|---|
| Model routing / smaller models | 5–20× | Medium, slice-dependent | Medium |
| Context compression, better retrieval | 2–5× | Low if done well | Medium |
| Prompt/prefix caching | Up to ~90% of cached input | None | Low |
| Batch/async processing | ~50% typical | None, latency only | Low |
| Output caps, structured formats | 20–50% | Low | Low |
| Self-hosting open weights | Varies | Ops and capability risk | High |

## Failure modes & traps
- **Free-tier inference bleed**: unlimited AI usage on flat pricing; heavy users and bots consume margin.
- **Context creep**: history and retrieval grow unbounded; cost per request doubles while quality flatlines or drops.
- **Retry multiplication**: malformed outputs and agent loops silently multiply calls per task.
- **Latency premium by default**: real-time frontier calls for work that could batch overnight.
- **Cost measured per call**, hiding failed tasks, human fixes and support cost.

## Deep dive: the mechanisms that decide quality

Most summaries of inference economics stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Token economics

Input, output, cached, and reasoning tokens price differently; context design is cost design. Every token in the prompt is a recurring purchase.

The practical test for token economics is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Latency-cost-quality triangle

Bigger models and longer reasoning buy quality with money and time. The product task is finding the operating point per use case, not maximising quality abstractly.

Operationally, latency-cost-quality triangle should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Optimisation levers

Retrieval instead of context stuffing, prompt caching, smaller models, output length control, batching, and cascade routing routinely cut cost by an order of magnitude at equal quality.

Operationally, optimisation levers should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Cost forecasting under growth

Unit cost times volume growth, with mix shift, determines whether the feature's economics survive success. Model the success case, not only the launch case.

Operationally, cost forecasting under growth should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

## Formalism and measurement

Token counts times prices, multiplied by retry behaviour — the equation every AI feature budget should be built from, with cache discounts applied to the cached share of input.

$$
\text{Cost per task} = \frac{T_{\text{in}} \cdot p_{\text{in}} + T_{\text{out}} \cdot p_{\text{out}}}{10^{6}} \times \text{retries}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: document Q and A at 100,000 questions monthly. Naive design sends 8,000 input tokens and generates 500 output at frontier prices of USD 3 and USD 15 per million: per question 0.008 x 3 + 0.0005 x 15 = USD 0.0315, monthly USD 3,150. Optimised design retrieves 1,500 tokens, caches the system prompt, and uses a mid-tier model at USD 0.50 and USD 1.50: about USD 0.0015 per question, USD 150 monthly — a 21x reduction at equal measured quality. The product decision was context and routing design, not procurement negotiation. Teams that cannot decompose cost this way cannot manage it.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Inference economics flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Tokens in and</tspan><tspan x="72" dy="15">out</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Model price</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Optimisations</tspan><tspan x="402" dy="15">applied</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Cost per</tspan><tspan x="567" dy="15">success</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is an inference cost model: token decomposition, optimisation levers, volume scenarios, and cost-per-success targets. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Cost per successful task | Inference spend divided by successful outcomes | Early warning before users or auditors find the problem. |
| Token mix | Input, output, cached, and reasoning token shares | Early warning before users or auditors find the problem. |
| Retry multiplier | Requests per completed task | Early warning before users or auditors find the problem. |

The failure to design against first is this: the feature succeeds, volume scales, and unit economics that were never modelled turn growth into losses. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects dominate AI strategy because the underlying capability curve keeps moving. A feature that is a differentiator today becomes table stakes when the next model generation ships it natively, so the durable question is always what accumulates: proprietary data with consent to use it, workflow position, distribution, trust, or regulatory permission. Cost curves cut both ways — falling inference prices expand the addressable use cases while compressing the margin of anyone selling raw model access. Organisationally, AI features shift where scarce judgement sits, which changes hiring, support load, and who can credibly sign off on quality. The strategic error to avoid is evaluating each AI initiative as a standalone feature with standalone ROI; the portfolio effect — shared eval infrastructure, shared data pipelines, shared trust with customers — is usually where the compounding advantage actually lives.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Inference bill doubled while users grew 20%. Investigate how?**

Answer: Decompose by tokens per task, model mix, retry rate, and feature mix. Cost growth usually hides in context growth or retries, not user count.

**Practice 2. Why is cost per success the right denominator?**

Answer: Cheap failures are not cheap. Dividing by successful tasks aligns engineering optimisation with user value and finance reality.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether cost per successful task is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit token economics — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: How do you estimate AI feature margin?** A: Tokens per task by component, calls and retries per task, model mix after routing, cache hit rate, then volume scenarios against price; include support and human-review cost.
**Q: Usage grows 10×. What breaks first?** A: Margin if pricing is flat, rate limits, and tail latency; pre-build routing, caching, budgets and usage tiers.
**Q: Self-host or API?** A: API until volume, data control or latency justify operating GPUs at high utilisation; self-hosting at low utilisation is usually dearer.
**Q: How do you cut cost without hurting quality?** A: Context discipline, caching, routing with eval gates, output caps — measured on golden sets before and after.

## Cheat sheet
- Cost/task = tokens × price × calls × retries; output tokens cost most.
- Input context is the hidden bulk; retrieve less, cache prefixes.
- Batch async work; reserve real-time frontier for interactive need.
- Optimise cost per successful task, including human fixes.
- Per-user budgets and abuse controls protect margin.

## Metrics and rollout
Instrument tokens, calls, cache hits, retries and cost per task, per feature and per customer segment, with alerts on cost-per-successful-task drift. Put inference cost into product reviews next to revenue so trade-offs are visible. Roll out cost optimisations behind eval gates: shadow, canary, then full, verifying quality slices hold. Revisit pricing when model prices fall — decide explicitly whether savings drop to margin, fund quality, or lower price to grow, rather than letting the default happen by accident.

## Cost governance in practice
Give every feature and major customer segment a visible inference budget with alerts at 50, 80 and 100 percent, and a named owner who can explain variance. Show engineers cost impact in development — token counts per test run, cost per eval — so efficiency is designed in rather than retrofitted. Finance partnership matters: forecast inference as a variable cost tied to usage drivers, with scenarios for model price changes in both directions. When costs spike, diagnose by component — context growth, retry loops, traffic mix, abuse — before reaching for quality cuts. The cheapest token is the one never sent; the most expensive is the one that produces a wrong answer requiring human repair.

## Sources

- Iansiti & Lakhani, *Competing in the Age of AI* (Harvard Business Review Press, 2020).
- NIST, AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- Anthropic, “Building Effective Agents”: https://www.anthropic.com/engineering/building-effective-agents
