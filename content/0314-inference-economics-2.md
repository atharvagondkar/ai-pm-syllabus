---
title: Inference economics
group: Latest — Dec 2026 update
order: 314
---

# Inference economics

Inference economics is the unit-cost discipline of running models in production: cost per successful task (not per token), shaped by token pricing, prompt and semantic caching, model routing and cascades, batch versus realtime processing, context size, retries, and utilisation of provisioned capacity. For PMs it connects product design to gross margin: every feature choice — longer context, bigger model, more agent steps — is a cost decision multiplied by volume.

Model commoditisation moved value from owning intelligence to owning distribution, workflow, proprietary feedback, trust and unit economics. Inference is now a cost of goods sold that moves with token prices, cache hit rates, reasoning budgets and utilisation, so pricing, packaging and build-buy-partner choices must be made with arithmetic, not adjectives. The PM who can do cost-per-successful-task maths live, state the sensitivity that would flip the decision, and tie it to willingness to pay will beat the PM with a longer feature list.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Inference economics flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Tokens +</tspan><tspan x="85" dy="15">reasoning</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Cache + routing</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Cost per</tspan><tspan x="395" dy="15">success</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Price + margin</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Inference economics converts tokens, latency and reliability into cost per successful outcome — the AI COGS line. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Tokens are the raw material, but customers buy outcomes. A cheap model that fails and retries three times, escalates to a human, or churns the user is expensive; a pricier model that resolves in one pass can be cheaper per success. Likewise, sending 60k tokens of context to answer a question needing 4k is burning margin for worse quality. The PM's job is to engineer cost per successful outcome down without quietly taxing quality, latency or trust.

Anchor on cost per successful outcome, not cost per token or per seat. Tokens are an input whose price falls; outcomes are what customers renew for. Every strategic choice here — model tier, caching, reasoning budget, build versus buy, pricing meter — should be traceable to its effect on successful outcomes per dollar and on the moat that remains when a competitor rents the same model next quarter.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Token economics

Input, output, cached and reasoning tokens price differently. Output and reasoning usually dominate; context curation and caching are margin levers.

### Latency-throughput trade-off

Batching raises throughput and latency; streaming hides latency without reducing cost. Serving choices are product choices with p95 consequences.

### Caching

Prompt and prefix caching cut repeated-context cost dramatically when prompts are structured for cache hits. Cache hit rate belongs on the PM dashboard.

### Model routing and tiering

Small models for easy tasks, frontier for hard ones, with routing accuracy measured. Tiering is often the largest single margin lever.

### Utilisation and capacity

Self-hosting economics hinge on utilisation, GPU supply and operational burden versus API price curves. Peak provisioning destroys averages.

### Cost per successful task

The only denominator that matters: total inference plus tool, verification and human rescue cost divided by valid successes.

## 3. How it works, formally

Core accounting:

```
cost_per_success = (input_tokens x p_in + output_tokens x p_out + tool/infra cost
                    + retry + escalation cost) / successful_tasks
```

Levers. (1) Model routing/cascades: classify difficulty; small model handles routine, escalate low-confidence or complex cases to frontier models. (2) Caching: prompt/prefix caching for stable system+policy text; semantic caching for near-duplicate queries (with correctness and permission care). (3) Context discipline: retrieve top-k, compact history, cap tool outputs. (4) Output discipline: structured, concise responses; stop sequences; smaller max tokens. (5) Batch versus realtime: asynchronous workloads (summaries, enrichment, evals) at batch discounts versus interactive latency needs. (6) Self-hosting economics: GPU utilisation, quantisation, speculative decoding versus API pricing at volume. (7) Retry and step budgets for agents: loop detection, max steps, verification only where value warrants.

Watch second-order effects: routing classifiers err, caches serve stale or cross-permission answers, batch delays break freshness, and cost cuts that lower success raise cost per success. Always report cost alongside quality and latency per slice; a cheaper system that fails high-value tasks is a margin illusion. Forecast with volume scenarios and price-decline assumptions, and negotiate committed-use discounts only against predictable baseload.

Capacity planning adds a fixed-cost dimension when self-hosting or reserving throughput: provisioned capacity paid at low utilisation can exceed API costs, while under-provisioning creates latency queues at peak. Model peak-to-average ratios, autoscaling lag and cold starts explicitly. Also account for non-model costs that scale with inference: vector search, tool API fees, logging/trace storage, human review of low-confidence outputs, and support contacts from failures. A complete unit-cost model includes these, or the "cheap" architecture wins on token price and loses on total cost. Review the model quarterly as prices, traffic mix and model quality shift; last quarter's routing thresholds are rarely still optimal.

The quantitative core can be written compactly:

$$
\text{Cost/success} = \frac{\sum \text{tokens}_i \times \text{price}_i + \text{tools} + \text{verification} + \text{rescue}}{\text{successful tasks}}
$$

Retries, reasoning budgets, cache misses and human rescue hide inside the numerator. A cheaper model with lower success can raise cost per success; a pricier model with fewer retries can lower it. Always compare tiers on this formula at equal quality gates.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a support agent handles 1M tasks/month on a frontier model at USD 0.24/task, 78% success: cost per success ≈ USD 0.31, monthly spend USD 240k. Redesign: router sends 65% routine tasks to a small model (USD 0.03/task, 76% success on that slice), 35% stay frontier; prefix caching cuts input cost 30% on frontier calls; context trimmed from 18k to 7k tokens. New blended cost ≈ 0.65×0.03 + 0.35×0.24×0.7 ≈ USD 0.078/task; success 77.5%; cost per success ≈ USD 0.10 (hypothetical). Monthly saving ≈ USD 162k at near-equal quality. The PM protects the win with slice gates: refund and complaint tasks bypass the small model regardless of router confidence.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: frontier-only serving costs 0.90 dollars per attempt at 88% success: cost per success about 1.02 dollars. Routing 70% of easy tasks to a small model at 0.08 dollars and 86% success on that slice, frontier for the rest: blended attempt cost $0.7\times0.08+0.3\times0.90=0.326$ dollars, blended success $0.7\times0.86+0.3\times0.88=86.6\%$, cost per success about 0.38 dollars. Quality fell 1.4 points; margin transformed. Whether that trade ships is a pricing and positioning decision made with these numbers visible.

## 5. Code and artefacts

```python
def cost_per_success(attempts):
    total = sum(a.input_tokens * a.in_price
                + a.cached_tokens * a.cache_price
                + a.output_tokens * a.out_price
                + a.tool_cost + a.rescue_cost for a in attempts)
    successes = sum(a.success for a in attempts)
    return total / max(successes, 1)

# Track by model tier, task class, tenant and cache hit rate.
```

Instrument token classes separately; blended token counts hide reasoning and cache effects. Review routing accuracy and cache hit rate monthly — both decay as prompts and traffic drift.

## 6. Options, comparisons and trade-offs

| Lever | Saving potential | Quality risk | Latency effect | Watch out |
|---|---|---|---|---|
| Routing/cascade | High | Misrouted hard cases | Lower average | Classifier errors, slice floors |
| Prefix caching | Medium-high | Stale policy if unmanaged | Lower | Cache invalidation |
| Semantic caching | Medium | Wrong/stale/cross-user answers | Much lower | Permission and freshness |
| Context trimming | Medium | Missing evidence | Lower | Retrieval quality first |
| Batch processing | High for async | None if freshness allows | Hours | SLA mismatch |
| Self-hosting | High at steady volume | Ops burden | Tunable | Utilisation, GPU scarcity |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Cost per token vanity:** cheap tokens, expensive failures; measure per success.
- **Router overreach:** hard/high-risk tasks sent to small models to hit savings targets.
- **Cache correctness bugs:** stale prices, another user's answer, outdated policy.
- **Retry storms:** agents looping on errors, multiplying cost per incident.
- **Context bloat:** stuffing documents because window allows it.
- **Committed-spend trap:** discounts locking in volume before product-market fit.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Own the COGS dashboard with finance: cost per success by feature and segment, routing and cache levers, reasoning budgets per task tier. Price and package from this maths, and renegotiate model contracts with usage evidence.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Cost per successful task | True COGS | By feature, tier and segment |
| Cache hit rate | Margin lever | Prompt structure reviews when it falls |
| Routing accuracy and slice quality | Tiering safety | Small-model slice gated like a launch |
| Reasoning tokens per success | Hidden spend | Budget by task difficulty |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: review cost per successful task, segment margins and routing or cache levers monthly with finance; re-run model bake-offs quarterly or on major releases; and revisit build-buy-partner records when their named triggers fire. Strategy in this market decays quarterly, so decisions need expiry dates and evidence refresh, not annual planning theatre.

Decision checklist for this topic:

- Verify cost per successful task — true cogs; enforce: by feature, tier and segment.
- Verify cache hit rate — margin lever; enforce: prompt structure reviews when it falls.
- Verify routing accuracy and slice quality — tiering safety; enforce: small-model slice gated like a launch.
- Verify reasoning tokens per success — hidden spend; enforce: budget by task difficulty.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Cheaper model, same benchmark score. Switch?**

Model answer: Only after golden-set slices, reliability, latency and cost per success under your traffic. Benchmark parity routinely hides slice and retry differences that reverse the economics.

Follow-up to expect: What breaks first? High-risk slices and long-tail tasks; gate them explicitly.

**Q2. Self-host or API?**

Model answer: Compare at realistic utilisation including operations, capacity risk and model-refresh cadence. APIs win until sustained volume, data constraints or customisation prove otherwise with numbers.

Follow-up to expect: Hidden costs? On-call, GPU procurement, idle peak capacity, slower model upgrades.

### Rapid-fire follow-ups

**Q1. Inference bill doubled. Diagnosis?** A: Decompose volume, tokens/task, model mix, retries, cache hit rate, success rate; find which term moved.

**Q2. Cut cost 50% without hurting quality?** A: Routing with slice floors, prefix caching, context/output discipline, batch for async; verify with eval gates per slice.

**Q3. API or self-host?** A: Compare at realistic utilisation including ops and peak capacity; API for spiky/uncertain, self-host for steady high volume with team to run it.

**Q4. Semantic cache risks?** A: Stale, wrong-context and cross-permission answers; scope by user/permissions, TTLs, similarity thresholds, audit hits.

**Q5. Metric on the exec dashboard?** A: Cost per successful task by slice, with quality and latency guardrails beside it.

## 10. Practice problems with solutions

**Problem 1.** Attempt cost 0.50, success 80%. Cost per success?

Solution: $0.50/0.80=0.625$ before tools and rescue.

**Problem 2.** Cache hit rate falls 70% to 40% after prompt change. Action?

Solution: Restore cache-friendly prefix structure; quantify margin impact per task.

**Problem 3.** Reasoning budget doubles, success up 1 point. Ship?

Solution: Only where task value prices the point above doubled reasoning cost; tier by difficulty.

## 11. Cheat sheet

- Optimise cost per successful task, never cost per token alone.
- Route by difficulty with high-risk slice floors; cascade on low confidence.
- Cache stable prefixes; trim context; discipline outputs.
- Batch async work; reserve realtime for interactive value.
- Include retries, escalation, tools and review in unit cost.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Token economics, Latency-throughput trade-off, Caching, Model routing and tiering, Utilisation and capacity, Cost per successful task); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Kwon et al., Efficient Memory Management for LLM Serving with PagedAttention (vLLM): [https://arxiv.org/abs/2309.06180](https://arxiv.org/abs/2309.06180)
- Anthropic, Prompt Caching documentation: [https://platform.claude.com/docs/en/build-with-claude/prompt-caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- Hoffmann et al., Training Compute-Optimal Large Language Models: [https://arxiv.org/abs/2203.15556](https://arxiv.org/abs/2203.15556)
