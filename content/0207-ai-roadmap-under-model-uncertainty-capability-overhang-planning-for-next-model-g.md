---
title: AI roadmap under model uncertainty (capability overhang, planning for next model generation)
group: TRACK B — AI Product Management (core to frontier)
order: 207
---
# AI roadmap under model uncertainty (capability overhang, planning for next model generation)

> B9. AI strategy, economics and transformation [P0/L2]

## Definition
An AI roadmap under model uncertainty plans product development when the underlying capability improves unpredictably: capability overhang means models can already do more than products exploit, and each model generation can obsolete features, unlock use cases or collapse costs. Roadmapping here means sequencing bets that gain from model progress instead of being stranded by it.

## Intuition
Traditional roadmaps assume stable technology and uncertain demand. AI inverts this: demand is visible, but capability jumps arrive on vendors' schedules. A feature that needs six months of prompt engineering to barely work may be free with the next model; a workflow designed around today's limits may cap tomorrow's value. The skill is building the parts that appreciate — data, workflow, evals, distribution — while renting the parts that depreciate.

## Diagram

```text
Roadmap: appreciating assets (data, evals, workflow) +
  options on next model generation - depreciating workarounds
```

## How it works / Formal theory
Classify roadmap items by model sensitivity. **Appreciating assets**: proprietary data loops, eval sets, workflow integration, user trust, distribution — invest steadily. **Depreciating work**: prompt hacks, workarounds for current model weaknesses, bespoke fine-tunes for commodity skills — minimise, time-box, expect deletion. **Options**: prototypes that become viable when capability crosses a threshold — maintain cheaply, with trigger metrics defined ("when eval accuracy on X exceeds 95% at cost Y, productise"). Plan in horizons: now (ship on current models), next (design for likely capability, e.g. longer context, better tool use, lower prices), later (options). Build abstraction so model swaps are configuration plus eval gates, not rewrites. Use capability evaluations of your own tasks — a private benchmark suite — to detect when thresholds cross, rather than relying on vendor announcements. Communicate uncertainty honestly: commit to outcomes and review points, not feature dates that depend on third-party releases.

```
roadmap value = appreciating assets + options on capability − depreciating workarounds
every model generation: re-score, delete workarounds, exercise options
```

## Worked example (hypothetical)
Hypothetical: a team building contract review spends Q1 on chunking hacks because context limits truncate contracts. Their roadmap instead invests in clause-level eval sets, reviewer workflow and correction capture, with a trigger: when a model handles 200k tokens at target cost with clause accuracy above 93% on their benchmark, switch to whole-document analysis. Two quarters later a model crosses the threshold; switching takes three weeks because evals and workflow already exist, and the chunking code is deleted. A rival who invested in chunking sophistication spends the same quarter maintaining it.

## Comparisons & trade-offs
| Investment | If models improve fast | If models plateau |
|---|---|---|
| Data loops + evals | Appreciates; quality jumps captured | Still differentiates |
| Workflow integration | Appreciates | Appreciates |
| Prompt workarounds | Deleted, sunk cost | Necessary, pays off |
| Fine-tuning commodity skills | Obsoleted by base models | Durable advantage |
| Waiting for next model | Vindicated | Competitors take market |

## Failure modes & traps
- **Building the workaround cathedral**: months engineering around limits the next release removes.
- **Roadmap hostage to vendor dates**: committing launches to unreleased model capabilities.
- **No private benchmark**: cannot tell whether a new model actually helps your tasks; marketing decides.
- **Over-abstraction**: generic layers for every hypothetical model, slowing delivery today.
- **Ignoring cost curves**: pricing and architecture frozen while inference costs fall 5–10× per generation.

## Interview follow-ups
**Q: How do you roadmap when models change quarterly?** A: Invest in appreciating assets, time-box workarounds, keep options with trigger metrics, and gate model swaps on private evals.
**Q: Build for today's model or tomorrow's?** A: Ship value today, design interfaces for tomorrow; never let current limits harden into architecture or UX.
**Q: How do you evaluate a new model release?** A: Run the private benchmark suite: quality by slice, cost, latency, failure modes; adopt where it wins, route where it doesn't.
**Q: What do you tell executives asking for dates?** A: Commit to outcomes, stage gates and review points; flag which items depend on external capability and what triggers them.

## Cheat sheet
- Invest in data, evals, workflow, trust — they appreciate with better models.
- Time-box prompt hacks and workarounds; expect to delete them.
- Options with trigger metrics beat speculative builds.
- Private benchmarks decide model adoption, not vendor claims.
- Commit to outcomes and gates, not vendor-dependent dates.

## Metrics and rollout
Maintain a capability dashboard: private benchmark scores per model generation, cost per task trend, workaround inventory with deletion dates, and options list with trigger status. Review the roadmap at each significant model release with a standard playbook: benchmark, re-score bets, delete obsoleted work, exercise triggered options. Report to leadership how much of the roadmap appreciated versus depreciated; that ratio is a health metric for strategy under uncertainty. Keep abstraction thin but real: routing, prompts and evals versioned so swaps are experiments, not projects.

## Communicating roadmap uncertainty
Stakeholders accept uncertainty they can see. Present the roadmap as committed outcomes, capability-dependent options with triggers, and explicit deletions expected when models improve. Show the private benchmark trend so executives watch the same evidence the team does. Protect the team from demo-driven pivots: every vendor keynote will suggest a new direction; the trigger framework decides which suggestions become work. Budget a fixed share of capacity for model-generation response — benchmarking, migration, workaround deletion — so each release is an opportunity with planned time, not an interruption.
