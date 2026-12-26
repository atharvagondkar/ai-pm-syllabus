---
title: progressive disclosure of AI reasoning/actions
group: TRACK B — AI Product Management (core to frontier)
order: 187
---
# progressive disclosure of AI reasoning/actions

> B8. AI UX and human–AI interaction [P0/L2]

## Definition
Progressive disclosure of AI reasoning and actions means showing the user a short, decision-relevant summary by default — what the AI did, what it will do next, and how confident it is — with detail available on demand: sources, tool calls, intermediate steps, and full traces. It borrows Nielsen's progressive-disclosure principle and applies it to agent behaviour: surface the minimum needed to trust or intervene, hide the rest behind expandable layers.

## Intuition
A wall of chain-of-thought is not transparency; it is noise that hides the one step that mattered. Users need to answer three questions fast: What happened? Is it right? Can I stop or fix it? Layering lets a casual user stop at layer one while an auditor or power user drills to the raw trace. Disclosure is therefore a routing problem: right detail, right person, right moment.

## Diagram

```text
Answer first -> [Why? sources, steps, tool calls] on demand
Show by default only layers users act on; hide raw reasoning noise
```

## How it works / Formal theory
A practical three-layer model: **Layer 1 — outcome card**: result, key inputs, confidence or caveat, undo/approve controls. **Layer 2 — step summary**: human-readable list of actions taken ("Searched 3 policy docs; compared 12 transactions; drafted reply"), each with source links. **Layer 3 — full trace**: prompts, tool arguments, retrieved chunks, model and version, timestamps, token counts. Two rules govern it. First, summarise actions and evidence, not raw internal reasoning: chain-of-thought can be unfaithful to the actual computation and may leak system prompts or other users' data, so expose *what was done and on what evidence*, which is checkable. Second, disclose *before* commitment for consequential steps ("About to email 400 customers — preview") and *after* for routine ones. Streaming step indicators ("Reading invoice… checking totals…") reduce perceived latency and let users interrupt early when the agent heads down a wrong path. Log the same trace server-side for audit regardless of what the UI shows.

```
disclosure_value = P(user catches an error | shown) × cost_of_error − attention_cost
show a layer by default only when disclosure_value > 0 for the typical user
```

## Worked example (hypothetical)
Hypothetical: an AI copilot prepares a credit memo. Layer 1 shows: "Recommendation: approve $250k limit. Based on 3 years of statements; one flag — revenue concentration 62% in top customer." Layer 2 expands to the five checks performed with document links and extracted figures. Layer 3 shows retrieval chunks and calculations. In usability testing (hypothetical), analysts catch a mis-extracted revenue figure in 80% of seeded-error cases with the layered view versus 35% with a paragraph of reasoning, because the number sits next to its source. Attention cost stays low: median time on layer 1 is 20 seconds.

## Comparisons & trade-offs
| Approach | Error detection | Cognitive load | Risk |
|---|---|---|---|
| Answer only | Low | Minimal | Blind trust, no audit |
| Full chain-of-thought dump | Low–medium | Very high | Unfaithful reasoning, leakage |
| Layered action + evidence | High | Low by default | Build cost, summary fidelity |
| Sources/citations only | Medium | Low | Misses wrong tool actions |

## Failure modes & traps
- **Summary that sanitises**: the layer-1 summary omits the failed check or low-confidence step. Summaries must surface exceptions first.
- **Reasoning theatre**: fluent explanation generated after the answer, rationalising rather than reporting. Prefer action logs and citations, which are records, over prose, which is generation.
- **Leakage through traces**: tool arguments may contain PII or secrets; layer 3 needs the same access control as the underlying data.
- **Disclosure as liability shield**: burying a material caveat in layer 3 does not count as informing the user.
- **Inconsistent granularity**: some steps detailed, others "did some analysis" — users learn the gaps are where errors hide.

## Interview follow-ups
**Q: Should you show chain-of-thought to users?** A: Generally no. Show actions, evidence and uncertainty. CoT may not reflect the true computation, can leak instructions, and overwhelms. Offer traces to technical users under access control.
**Q: How do you decide what is in layer 1?** A: Whatever changes the user's decision: outcome, material caveats, irreversible next steps, and the controls to approve or undo. Test with seeded errors to see what users actually catch.
**Q: Does disclosure slow users down?** A: Layered disclosure speeds routine cases (glance and go) and slows only flagged ones, which is the desired allocation of attention.
**Q: What about real-time agent actions?** A: Stream step labels with a stop control; pre-announce consequential tool calls. Post-hoc traces alone are too late for intervention.

## Cheat sheet
- Three layers: outcome card → step summary with sources → full trace.
- Disclose actions and evidence, not raw chain-of-thought.
- Exceptions and caveats belong in layer 1, never buried.
- Pre-disclose before irreversible steps; stream progress with interrupt.
- Same trace logged server-side for audit; access-control layer 3.

## Metrics and rollout
Measure disclosure by behaviour, not satisfaction scores: expansion rate of layer 2, seeded-error catch rate in usability tests, override rate after viewing evidence, and time-to-decision for routine versus flagged items. If nobody expands layer 2 and errors slip through, the layer-1 summary is failing to signal uncertainty; if everybody expands it, layer 1 is too thin. Roll out with the summary and sources first, since those carry most of the error-detection value, and add full traces for internal and audit users. Keep a fidelity check in your eval suite: sample sessions and verify the step summary matches the actual tool log, because a summary layer that drifts from reality is worse than none — it manufactures confidence.
