---
title: Context compaction, summarisation & context-rot management
group: Latest — Dec 2026 update
order: 347
---

# Context compaction, summarisation & context-rot management

Context compaction is the process of shrinking a long agent conversation or task history — by summarising, truncating, or extracting structured state — so work can continue within the model's context window. Context rot is the degradation that precedes it: as context fills with stale tool outputs, dead ends and repeated content, attention dilutes, instructions get buried, and quality falls even before hard limits hit. Managing both is a product decision about what the agent must never forget, what it may summarise, and what users should see of the process.

The centre of gravity in AI products has moved from the model call to the system around it: the loop, tools, state, verification, permissions and recovery that turn a stochastic model into a dependable colleague. Anthropic's engineering guidance makes the same point from production experience — start with the simplest composable pattern, curate the smallest set of high-signal tokens, and grade outcomes in the environment rather than the final message. A PM who specs only the prompt is speccing perhaps a fifth of the product; the rest is where reliability, cost and trust are won or lost.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Context compaction, summarisation &amp; context-rot management flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Monitor context</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Compact state</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Retrieve fresh</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Continue task</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Context compaction fights context rot: summarise state, drop debris, retrieve fresh evidence, preserve constraints. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

A long project accumulates a desk buried in printouts. Compaction is tidying: file the signed contract, bin the drafts, write a one-page status note. Done well, the agent works faster and clearer. Done carelessly, someone bins the contract and keeps the drafts — the agent then confidently violates a constraint agreed an hour ago. The risk is asymmetric: losing small talk costs nothing; losing an approval, a budget, a "never contact this client" instruction, or the exact error message being debugged costs the task.

Think of the system as a control loop with a stochastic controller. The model proposes, the harness disposes: tools execute under policy, state is checkpointed, verifiers check, budgets bound the blast radius, and recovery paths handle the inevitable bad step. Reliability comes from shortening the distance between an error and its detection, which is why verification placement, step size and reversibility matter more than raw model intelligence once you pass a capability threshold.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Context rot signals

Quality decay as context fills with stale tool output, repeated content and superseded decisions. Measure success versus context composition.

### Compaction design

Structured summaries: goal, decisions, constraints, evidence links, open items. Free-prose summaries lose exactly what matters.

### Trigger policy

Token thresholds, phase boundaries and quality signals decide when to compact; too late means rot already taxed reasoning.

### Fidelity testing

Resume-eval cases that probe constraint recall, decision consistency and evidence use after compaction.

### Retrieval refresh

After compaction, re-retrieve current evidence rather than trusting summarised facts that may have changed.

### Note-taking alternative

External structured notes the agent maintains continuously, reducing compaction loss.

## 3. How it works, formally

Strategies form a ladder. **Truncation:** drop oldest turns; simple, brutal. **Summarisation:** model-written digest of history, optionally structured into goals, decisions, constraints, state, open items. **Extraction:** move durable facts into typed state/memory outside the window, retrieved on demand. **Tool-output pruning:** replace bulky results (file dumps, search results) with references or digests once used. Triggers: token threshold (e.g. 70–80% of window), step count, or phase boundaries. Protected content classes must bypass compaction verbatim: system/policy instructions, user constraints and approvals, current plan, unresolved errors, identifiers and numbers that will be acted on.

```
effective context = protected content + structured state
                  + summary + recent turns (verbatim)
compaction loss risk rises with: summary compression ratio,
  share of constraints in compacted region, turns since compaction
metrics: post-compaction error rate, constraint-violation rate,
  task completion vs context length, tokens saved per task
```

User-visible summaries are a trust feature: "Here's what I'm carrying forward" lets users correct the record before errors compound. Eval design: run long tasks with and without compaction at several thresholds, scoring completion and constraint adherence; the optimal trigger is empirical, not aesthetic. Also plan for compaction of the compaction — summaries of summaries drift, so periodic re-grounding from structured state and source artefacts beats endless digest chains.

The quantitative core can be written compactly:

$$
\text{Compaction value} = \text{quality after} - \text{quality before} + \text{token savings} - \text{fidelity loss risk}
$$

Compaction should raise quality by removing distraction, not merely save tokens. If post-compaction quality falls, summary structure or trigger timing is wrong; measure with resume evals.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Tune compaction with production telemetry, not intuition. Plot task success and constraint violations against context length at compaction time to find where rot actually begins for your workload; different task types rot at different rates. Audit summaries by sampling: compare carried-forward summaries against the history they replaced, scoring omitted constraints and mutated numbers. Version the compaction prompt and protected-content rules like any harness component, and include long-task cases in regression evals so a compaction change cannot silently shorten the agent's effective memory. Offer users a visible memory summary on long tasks — corrections there are free labelled data.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a research agent running 3-hour investigations. Without compaction it hits the window at ~90 minutes and quality (citation accuracy) declines after ~60 minutes as tool outputs accumulate — context rot measured as a 9-point accuracy drop. V1 summarises everything at 80% fullness: tasks complete, but constraint violations ("exclude pre-2020 sources") appear in 6% of reports because constraints were summarised away. V2 protects constraints/approvals verbatim, extracts findings into structured state with source pointers, prunes tool outputs to digests, and shows users the carried-forward summary. Hypothetical result: completion 94% (from 78%), constraint violations 0.7%, token cost per task down 35%, and users correct the summary in 3% of tasks — catching errors no eval had enumerated.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: long research tasks degrade from 86% to 71% success as context passes 80k tokens. Structured compaction at phase boundaries to 12k tokens of state plus fresh retrieval restores success to 84% and cuts cost 45% (teaching numbers). Context management beat a model upgrade on both quality and economics.

## 5. Code and artefacts

```python
def compact(state, budget):
    summary = {
      "goal": state.goal,
      "decisions": state.decisions,          # with rationale
      "constraints": state.constraints,      # never summarise away
      "evidence": state.evidence_links,      # re-retrievable
      "open_items": state.open_items}
    assert token_count(summary) < budget
    return summary

# Eval: resume tasks after compaction; probe constraint recall.
```

Constraints and decisions preserved verbatim in structure; evidence kept as links for fresh retrieval. Fidelity evals are part of the compaction feature, not a later test phase.

## 6. Options, comparisons and trade-offs

| Strategy | Continuity | Cost saving | Risk | Fits |
|---|---|---|---|---|
| No compaction, bigger window | Full until limit | None, cost grows | Rot + hard stop | Short tasks |
| Truncation | Poor | High | Loses early constraints | Disposable chat |
| Free-text summary | Medium | High | Drift, lost specifics | General long tasks |
| Structured state + summary | High | High | Schema design effort | Production agents |
| Retrieval over history | High | Medium | Retrieval misses | Very long horizons |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Compacting the contract:** constraints, approvals and budgets summarised into vague prose, then violated.
- **Summary drift:** each compaction paraphrases the last; numbers and names mutate silently.
- **Invisible compaction:** users cannot see or correct what the agent now believes.
- **Premature compaction:** summarising at 30% fullness to save tokens, paying quality for pennies.
- **Losing error evidence:** the exact stack trace being debugged is digested into "an error occurred".

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Fund context infrastructure and resume evals; set compaction triggers and budgets per task class. Review quality-versus-context curves in product reviews.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Success vs context size curve | Rot visibility | Compaction triggers from the curve |
| Post-compaction resume success | Fidelity | Constraint-recall probes included |
| Tokens per successful task | Economics | Compaction should cut cost and raise quality |
| Summary omission incidents | Fidelity failures | Classified by omitted field type |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: weekly trace and failure review with error taxonomy counts, monthly autonomy-envelope and budget review, and eval-suite refresh as production distribution shifts. Promote autonomy only on accumulated evidence, demote automatically on threshold breaches, and keep a named owner for each harness component. Agent systems degrade silently; cadence is what converts degradation into detected, owned work.

Decision checklist for this topic:

- Verify success vs context size curve — rot visibility; enforce: compaction triggers from the curve.
- Verify post-compaction resume success — fidelity; enforce: constraint-recall probes included.
- Verify tokens per successful task — economics; enforce: compaction should cut cost and raise quality.
- Verify summary omission incidents — fidelity failures; enforce: classified by omitted field type.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Longer context window versus compaction?**

Model answer: Compaction plus retrieval usually wins on cost, latency and quality because distraction persists inside big windows. Long context suits bounded whole-document reasoning.

Follow-up to expect: Hybrid? Cache stable prefixes, compact dynamic history, retrieve fresh evidence.

**Q2. Compaction loses a user constraint. Systemic fix?**

Model answer: Structured state with verbatim constraints, fidelity evals probing recall, and constraint checks in verification before consequential actions.

Follow-up to expect: Detection? Resume-eval failures and incident taxonomy.

### Rapid-fire follow-ups

**Q: What must never be compacted?** A: Policy/system instructions, user constraints and approvals, budgets, current plan, unresolved errors, and exact identifiers/numbers awaiting action.

**Q: When do you trigger compaction?** A: Empirically — measure quality versus context length, trigger before rot bites (often 70–80% fullness or at phase boundaries), not only at the hard limit.

**Q: How do you evaluate compaction?** A: Long-task evals with/without, scoring completion, constraint adherence and post-compaction errors; compare thresholds and strategies.

**Q: Structured state versus summary?** A: State for facts that must be exact and queryable; summary for narrative continuity. Production systems use both.

**Q: Should users see summaries?** A: Yes for consequential work — inspection and correction convert silent drift into a trust feature.

## 10. Practice problems with solutions

**Problem 1.** Quality falls as context grows. First instrument?

Solution: Success versus context composition curve; identify distracting components.

**Problem 2.** Summary is fluent prose, resume fails. Redesign?

Solution: Structured fields: goal, decisions, constraints, evidence links, open items.

**Problem 3.** Compact at 95% window full. Problem?

Solution: Rot already degraded reasoning; trigger at phase boundaries earlier.

## 11. Cheat sheet

- Context rot degrades quality before the window fills; compaction trades detail for continuity.
- Protect constraints, approvals, budgets, plan and errors verbatim.
- Structured state + summary + recent verbatim turns beats summary alone.
- Trigger by measured quality decay, not just token count.
- Show users the carried-forward summary; let them correct it.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Context rot signals, Compaction design, Trigger policy, Fidelity testing, Retrieval refresh, Note-taking alternative); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Anthropic, Effective Context Engineering for AI Agents: [https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- Liu et al., Lost in the Middle: [https://arxiv.org/abs/2307.03172](https://arxiv.org/abs/2307.03172)
- Packer et al., MemGPT: [https://arxiv.org/abs/2310.08560](https://arxiv.org/abs/2310.08560)
