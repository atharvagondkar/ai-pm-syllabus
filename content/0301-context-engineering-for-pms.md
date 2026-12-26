---
title: Context engineering for PMs
group: Latest — Dec 2026 update
order: 301
---

# Context engineering for PMs

Context engineering is deciding what information enters a model's context window for each call — system instructions, retrieved documents, tool results, conversation history, user state, examples — in what order, with what freshness and authority, and what gets compacted or dropped. It replaces naive "prompt engineering" for real products: the prompt is one line item in a budget. PMs own the policy questions: which sources are authoritative, how stale data may be, whose data may appear, and how quality degrades as context fills (context rot).

The centre of gravity in AI products has moved from the model call to the system around it: the loop, tools, state, verification, permissions and recovery that turn a stochastic model into a dependable colleague. Anthropic's engineering guidance makes the same point from production experience — start with the simplest composable pattern, curate the smallest set of high-signal tokens, and grade outcomes in the environment rather than the final message. A PM who specs only the prompt is speccing perhaps a fifth of the product; the rest is where reliability, cost and trust are won or lost.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Context engineering for PMs flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Curate context</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Compress /</tspan><tspan x="240" dy="15">retrieve</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Model reasons</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Observe +</tspan><tspan x="550" dy="15">refine</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Context engineering curates the smallest set of high-signal tokens for each model call. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

The context window is a desk, not a warehouse. Piling every document on it does not make the model smarter; relevant items get buried, contradictory versions compete, and attention dilutes — empirically, models use information at the start and end of long contexts better than the middle. A good PM treats context like a newsroom front page: few items, ranked, dated, sourced, with the most authoritative version unmistakable.

Think of the system as a control loop with a stochastic controller. The model proposes, the harness disposes: tools execute under policy, state is checkpointed, verifiers check, budgets bound the blast radius, and recovery paths handle the inevitable bad step. Reliability comes from shortening the distance between an error and its detection, which is why verification placement, step size and reversibility matter more than raw model intelligence once you pass a capability threshold.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Attention budget

Context is finite and quality degrades as irrelevant tokens accumulate — context rot. Every token competes; curation beats capacity.

### Compaction and summarisation

Compress history into structured state with decisions, open threads and evidence links. Lossy summaries must preserve what future steps need, tested by task success after compaction.

### Just-in-time retrieval

Fetch evidence when needed rather than preloading everything. Retrieval quality and citation discipline become part of context design.

### Structured note-taking

External notes the agent writes and re-reads across long tasks, separating working memory from transcript bulk.

### Subagent isolation

Delegate exploration to subagents with clean contexts; return condensed findings. Protects the lead context from search debris.

### Tool and instruction design

Tool descriptions, system instructions and examples are context too. Audit their token share; bloated tool schemas crowd out evidence.

## 3. How it works, formally

A context budget allocates tokens across components:

```
total = system + instructions + retrieved + history + tool_results + reserve_for_output
```

Design levers: (1) Selection — retrieval, filtering by permission and recency, deduplication. (2) Ordering — instructions first, key evidence near the question, freshest last where appropriate. (3) Authority labelling — tag sources (policy doc v12, user statement, tool output, web page) so the model weights them correctly and treats tool/web content as data, not instruction. (4) Freshness — timestamps and TTLs; a price from yesterday must not answer today's question. (5) Compaction — summarise history into structured state (goals, decisions, open items) rather than raw transcript; summarisation loses detail, so keep pointers to source. (6) Examples — few-shot cases chosen for similarity to the current task. Context rot: as irrelevant tokens grow, accuracy on the relevant fact falls and cost/latency rise; measure quality against context size, not just model choice. Caching stable prefixes (system + policy) cuts cost; volatile content goes after the cache boundary.

The quantitative core can be written compactly:

$$
\text{Effective context} = \text{high-signal tokens} - \lambda \times \text{distracting tokens}
$$

Anthropic frames context engineering as finding the smallest set of high-signal tokens that maximises the desired outcome. The distraction term is real: lost-in-the-middle effects and instruction dilution mean adding tokens can reduce quality even inside nominal window limits. Measure quality against context composition, not just length.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a support agent stuffs 40 retrieved articles (60k tokens) into every call; answer accuracy on a golden set is 71%, cost a hypothetical USD 0.11/call. The PM re-ranks to top 5 chunks with dates and source tags, compacts history to a 300-token state summary, and moves policy text into a cached prefix. Context falls to about 9k tokens, accuracy rises to 83%, cost falls to USD 0.03 (hypothetical). The gain came from removing context, not adding it: duplicate and superseded refund policies had been contradicting each other mid-window. A freshness rule — policy chunks older than the latest version date are excluded — removed a whole class of wrong answers.

Testing context policy deserves its own eval discipline. Hold the model constant and vary one context decision at a time — top-k, ordering, authority labels, compaction style — measuring accuracy, cost and latency on the golden set. Ablations routinely show that a cheaper context recipe beats a model upgrade, and they give PMs evidence for roadmap trade-offs. Production monitoring should track context composition per request (tokens by component, source ages, cache hit rate) so quality regressions can be traced to a retrieval or freshness change. Treat context recipes as versioned product artefacts with owners and changelogs, reviewed like pricing or policy changes, because their blast radius is comparable.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: a support agent loads 60,000 tokens: 18,000 of tool schemas, 25,000 of transcript, 17,000 of retrieved docs. Curated version: relevant tools only (4,000), compacted state (3,000), reranked evidence (6,000) = 13,000 tokens. In evals (teaching numbers) task success rises from 71% to 82% and cost per task falls by more than half. The win came from removal, which is why context audits belong in every quality review.

## 5. Code and artefacts

```python
def build_context(task, state, tools, retriever):
    ctx = [system_instructions(task.kind)]
    ctx += select_tools(tools, task)          # only relevant schemas
    ctx.append(compact(state))                # decisions, open items
    evidence = retriever.search(task.query, k=8)
    ctx += rerank(evidence, task)[:5]         # high-signal only
    assert token_count(ctx) < task.context_budget
    return ctx
```

The assertion is the point: context budget as an enforced contract with composition logged per call. When quality regresses, diff the context composition before touching the model. Version context-building code like product code, because it is.

## 6. Options, comparisons and trade-offs

| Strategy | Quality effect | Cost/latency | Risk | When it wins |
|---|---|---|---|---|
| Stuff everything | Rot, contradictions | Highest | Stale/unauthorised data leaks in | Tiny corpora, prototypes |
| Top-k retrieval + rerank | Focused evidence | Moderate | Missed chunk = wrong answer | Most RAG products |
| Structured state + summaries | Coherent long tasks | Low | Summary loses nuance | Agents, long conversations |
| Tool-on-demand fetching | Fresh, minimal | Extra round trips | Tool errors mid-task | Volatile data: prices, status |
| Cached stable prefix | Same quality | Much cheaper | Stale if policy changes silently | High-volume, stable instructions |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Context rot:** more tokens, worse answers; teams blame the model instead of the pile.
- **Authority inversion:** a web page or tool result overrides system policy because it arrived last and loudest.
- **Stale-as-current:** undated chunks answering time-sensitive questions.
- **Permission bleed:** retrieval ignoring ACLs puts another customer's data in context.
- **Compaction amnesia:** summaries dropping constraints ("never offer refunds over ₹X") mid-task.
- **Cache poisoning by change:** policy updated but cached prefix serves the old version.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Fund context infrastructure — compaction, retrieval, tool curation, context observability — as core platform work. Require context composition and token share in quality reviews, and set per-task context budgets tied to cost and quality gates.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Task success vs context size | Whether curation works | Investigate success drops as context grows |
| Token share by component | Where budget goes | Tool schemas and transcript usually dominate |
| Compaction fidelity | State preservation | Eval tasks that resume after compaction |
| Cost per successful task | Economics | Curation should cut cost and raise quality together |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: weekly trace and failure review with error taxonomy counts, monthly autonomy-envelope and budget review, and eval-suite refresh as production distribution shifts. Promote autonomy only on accumulated evidence, demote automatically on threshold breaches, and keep a named owner for each harness component. Agent systems degrade silently; cadence is what converts degradation into detected, owned work.

Decision checklist for this topic:

- Verify task success vs context size — whether curation works; enforce: investigate success drops as context grows.
- Verify token share by component — where budget goes; enforce: tool schemas and transcript usually dominate.
- Verify compaction fidelity — state preservation; enforce: eval tasks that resume after compaction.
- Verify cost per successful task — economics; enforce: curation should cut cost and raise quality together.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Bigger context window: problem solved?**

Model answer: No: cost, latency, distraction and lost-in-the-middle effects persist, and retrieval and permissioning still decide what may enter. Windows relax constraints; curation creates quality.

Follow-up to expect: When is long context right? Small stable corpora, whole-document reasoning, cache-friendly repeated prefixes.

**Q2. How do you debug a quality regression after adding tools?**

Model answer: Diff context composition: new schemas may crowd evidence or confuse selection. Measure tool-selection accuracy and token share, then curate or retrieve tools per task.

Follow-up to expect: Fix options? Namespacing, fewer tools, better descriptions, dynamic tool loading.

### Rapid-fire follow-ups

**Q1. Answer quality dropped after adding more documents. Why?** A: Context rot and contradictions; I would rerank, dedupe, date-filter, shrink to top-k, and evaluate accuracy versus context size.

**Q2. How do you handle conflicting sources?** A: Authority hierarchy with labels and version dates; authoritative source wins, conflict surfaced to user when material.

**Q3. Long agent task, context filling up?** A: Structured state compaction — goal, decisions, constraints, artefacts — with source pointers; keep constraints verbatim.

**Q4. Cost optimisation?** A: Cache stable prefix, retrieve less but better, route simple calls to small models, fetch volatile data via tools only when needed.

**Q5. Security angle?** A: Permission-aware retrieval, treat retrieved/tool content as untrusted data, never let it outrank system instructions.

## 10. Practice problems with solutions

**Problem 1.** Context grows 3x, quality flat, cost 3x. Diagnosis?

Solution: Distraction offsetting evidence gains. Curate, rerank, compact; measure composition.

**Problem 2.** Compaction summary drops a user constraint. Mitigation?

Solution: Structured state with explicit constraints section and resume-eval cases that test constraint recall.

**Problem 3.** Tool schemas are 40% of tokens. Levers?

Solution: Per-task tool selection, schema slimming, namespaced tool search.

## 11. Cheat sheet

- Context is a budget: system + retrieved + history + tools + output reserve.
- Rank, date, label authority; dedupe; exclude superseded versions.
- Fresh data via tools; stable policy in cached prefix.
- Compact history into structured state, keep constraints verbatim.
- Measure accuracy vs context size — rot is real and measurable.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Attention budget, Compaction and summarisation, Just-in-time retrieval, Structured note-taking, Subagent isolation, Tool and instruction design); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Anthropic, Effective Context Engineering for AI Agents: [https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- Liu et al., Lost in the Middle: [https://arxiv.org/abs/2307.03172](https://arxiv.org/abs/2307.03172)
- Packer et al., MemGPT: [https://arxiv.org/abs/2310.08560](https://arxiv.org/abs/2310.08560)
