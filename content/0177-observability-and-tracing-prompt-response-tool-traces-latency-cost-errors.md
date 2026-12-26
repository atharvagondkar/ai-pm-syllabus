---
title: Observability and tracing (prompt/response/tool traces, latency, cost, errors)
group: TRACK B — AI Product Management (core to frontier)
order: 177
---


# Observability and tracing (prompt/response/tool traces, latency, cost, errors)

## Definition
Observability for AI systems is the ability to reconstruct what happened in any interaction and understand system behaviour in aggregate: full traces of prompts, retrieved context, model responses, tool calls and results, with latency, token and cost accounting, error classification and quality signals attached. Tracing is the per-request record; observability is what the collection of traces lets you diagnose.

## Intuition
Running an AI product without traces is flying with the cockpit voice recorder thrown away. When a user reports "it told me the wrong fee", you need the exact prompt, the documents retrieved, the model version and the tool results from that moment — not a similar conversation you generate later and hope matches. Every serious AI incident review begins with the same question: show me the trace.


## How it works / Formal theory
A trace is a tree of spans: request, context assembly, retrieval, model call, tool calls, guardrail checks, response. Each span records inputs, outputs, timing, tokens, cost, model and prompt versions, and outcome. Attach identifiers that join the AI trace to product analytics and support tickets, so a complaint, a metric dip and a trace are one investigation, not three.

Aggregate views matter as much as individual traces: latency percentiles (p50/p95/p99) per stage, cost per task distribution, error rates by type, tool failure rates, quality scores from sampled judging joined to traces. Percentiles, not averages: mean latency hides the tail users actually complain about.

```
per-request cost = sum over model calls (input tokens x price_in
                   + output tokens x price_out) + tool/API costs
track: median and p95 cost per successful task, not per request
```

Privacy engineering is integral: traces contain user data and sometimes secrets pasted into prompts. Redact at capture, encrypt at rest, restrict access by role, set retention by data class, and honour deletion. Sampling strategy balances cost and completeness: full traces for errors, escalations and sampled successes; metrics for everything. Finally, traces feed the improvement loop — failure clustering, eval case mining, regression suites — which is where observability pays for itself.

A further consideration is versioning discipline: model, prompt template, retrieval index and tool schemas all change, and a trace without versions cannot be compared across time. Stamp every trace with the full configuration identity, so quality movements can be attributed to a change rather than debated from memory. The same stamp makes rollbacks verifiable: after reverting, traces should show the old configuration serving traffic.

## Worked example
Hypothetical: users report intermittent wrong account balances from an assistant. Aggregate metrics look normal. Trace inspection of complaint-linked requests shows a pattern: when a balance tool call times out, the model answers from an earlier cached figure in the conversation instead of admitting failure. The trace makes the mechanism undeniable — tool span error, followed by a confident answer citing the stale number. Fix: on tool failure, the harness injects an explicit "balance unavailable" result and the prompt forbids answering balances from history; a regression case is added. Without traces, the team would have debated model quality for weeks; with them, diagnosis took an afternoon.

## Comparisons & trade-offs
| Practice | Diagnoses | Cost | Blind spot |
|---|---|---|---|
| Full traces, sampled retention | Individual failures, mechanisms | Storage, privacy engineering | Aggregate trends need metrics layer |
| Metrics only | Trends, alerts | Low | Cannot explain any single failure |
| User reports only | Severe visible issues | Support burden | Silent failures, no mechanism |
| Quality judging joined to traces | Failure clusters at scale | Judge cost | Judge bias, sampling limits |

## Failure modes & traps
- **Logging outputs without inputs:** the answer is recorded, the prompt and retrieved context that caused it are not.
- **No version stamps:** model/prompt/index changes invisible in traces; regressions unattributable.
- **Averages instead of percentiles:** tail latency and cost explosions hidden.
- **Traces as privacy liability:** raw user data retained indefinitely, broadly accessible.
- **Unjoinable systems:** AI traces, analytics and tickets with no shared IDs.
- **Collecting without mining:** terabytes of traces, no failure clustering or eval-case pipeline.

## Deep dive: the mechanisms that decide quality

Most summaries of observability and tracing (prompt/response/tool traces, latency, cost, errors) stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Trace completeness

A trace should reconstruct one request end to end: prompt version, model, retrieved context, tool calls, outputs, latency, cost, and user outcome. If an incident cannot be replayed from traces, observability is decorative.

Operationally, trace completeness should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Latency and cost telemetry

Per-stage latency and per-request cost, segmented by feature and cohort, turn performance and unit economics into managed quantities instead of monthly surprises.

Judge latency and cost telemetry by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Error classification

Errors need taxonomy, not just counts: provider errors, tool failures, guardrail blocks, malformed outputs, timeouts. Each class has a different owner and fix.

The practical test for error classification is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Privacy in telemetry

Traces contain prompts and user data; retention, redaction, access control, and regional storage rules apply. Observability without privacy design creates a breach archive.

Operationally, privacy in telemetry should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

## Formalism and measurement

Aggregate spend and average latency hide the tails where users suffer and budgets bleed; per-success cost and stage-wise p95 expose both.

$$
\text{Cost per successful task} = \frac{\sum \text{request costs}}{\text{successful tasks}}, \qquad p95\ \text{latency by stage}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: a feature spends USD 30,000 monthly across 200,000 requests, an average of USD 0.15. Traces show the top 2% of requests — long-context retries — consume 31% of spend, and p95 latency is 14 seconds against a 2.1-second median, concentrated in one tool call. Capping context, fixing the retry policy, and timing out the slow tool cut spend by a quarter and p95 latency by half, with no model change. None of that was visible in averages. Observability's product value is precisely this: converting anecdotes about slowness and cost into located, priced, fixable causes.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Observability and tracing (prompt/response/tool traces, latency, cost, errors) flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Trace captured</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Latency and</tspan><tspan x="237" dy="15">cost</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Errors</tspan><tspan x="402" dy="15">classified</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Alerts fire</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is an observability specification: trace schema, retention and redaction rules, dashboards, and alert thresholds by error class. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Trace completeness rate | Requests reconstructable end to end from traces | Early warning before users or auditors find the problem. |
| Stage-wise p95 latency | Latency tails by pipeline stage | Early warning before users or auditors find the problem. |
| Cost concentration | Share of spend from top percentile of requests | Early warning before users or auditors find the problem. |

The failure to design against first is this: an incident cannot be reconstructed because traces lack prompt versions, tool calls, or retrieved context. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects are where evaluation programmes quietly succeed or fail. A metric that becomes a target invites optimisation against its blind spots, so every headline number needs a paired counter-metric that would move if the team were gaming the first. Sampling choices are equally consequential: an eval set drawn only from easy, recent, English-language, high-volume traffic will certify a system that fails exactly the users with the least recourse. Judge and rubric drift mean last quarter's score is not automatically comparable to this quarter's, so versioning the instrument is as important as versioning the model. And evaluation has an opportunity cost — every hour of labelling spent re-confirming a stable slice is an hour not spent probing a new failure class — which is why mature teams budget eval effort by decision value: what launch, rollback, or investment decision will this measurement actually change?

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. What belongs in every trace?**

Answer: Identifiers, timestamps, model and prompt versions, inputs or references, retrieved context, tool calls and results, outputs, latency and cost per stage, guardrail decisions, and outcome — under privacy controls.

**Practice 2. Alerts fire constantly and get ignored. Fix?**

Answer: Rebuild alerting around user-impacting thresholds with owners and runbooks; alert volume without actionability trains the team to ignore the one alert that matters.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether trace completeness rate is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit trace completeness — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: What must a trace contain?**
A: Inputs, retrieved context, model/prompt/index versions, tool calls and results, guardrail outcomes, latency, tokens, cost, and IDs joining to analytics and tickets.

**Q: Full logging versus sampling?**
A: Metrics for everything; full traces for errors, escalations and a success sample, with retention and redaction by data class. Cost and privacy both demand sampling design.

**Q: How does observability drive quality work?**
A: Failure clustering from traces prioritises fixes; mined failures become regression cases; quality judging joined to traces shows which slices degrade.

**Q: Latency p95 spiked. Where do you look?**
A: Stage-level percentiles: retrieval, model time-to-first-token, tool calls, guardrails. The span tree localises the regression.

**Q: Privacy controls on traces?**
A: Redaction at capture, encryption, role-based access, retention limits, deletion honouring — designed before launch, not after an audit.

## Cheat sheet
- Trace = span tree: context, retrieval, model, tools, checks, versions.
- Stamp configuration versions or lose attribution.
- Percentiles for latency and cost; cost per successful task.
- Join traces to analytics and tickets with shared IDs.
- Redact, restrict, retain deliberately — traces hold user data.
- Mine traces for failure clusters and regression cases.

## Sources

- OpenAI, “Working with evals” (developer documentation): https://platform.openai.com/docs/guides/evals
- Hamel Husain, “Your AI Product Needs Evals”: https://hamel.dev/blog/posts/evals/
- Zheng et al., “Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena” (2023): https://arxiv.org/abs/2303.16634
