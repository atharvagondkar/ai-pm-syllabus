---
title: ML project lifecycle and failure modes
group: TRACK B — AI Product Management (core to frontier)
order: 97
---
# ML project lifecycle and failure modes

> B1. AI/ML foundations [P0/L2]

## Definition

The ML project lifecycle runs: problem framing → data acquisition and labelling → exploratory analysis → baseline model → iteration and error analysis → offline validation → productionisation (pipelines, serving, monitoring) → shadow/challenger rollout → live monitoring, retraining and eventual decommissioning. Unlike conventional software, the "code" is partly data and learned parameters, so versioning covers datasets, features, labels and models; testing covers statistical performance and slices, not just unit tests; and launch is the midpoint, not the end, because drift and feedback loops begin immediately.

## Intuition

Industry folklore says most ML projects fail to reach production, and the causes are rarely algorithmic. They fail because the problem was not worth solving, labels did not exist, data could not be accessed legally or technically, the model could not be integrated into the decision workflow, or nobody owned monitoring after the launch announcement. A PM's job is to sequence risk retirement: cheapest test of the riskiest assumption first — usually data/label feasibility and workflow fit, not model architecture.

## How it works

Stage gates with kill criteria. Framing gate: decision, target, economics, baseline — is the prize worth it? Data gate: labels exist or can be created, access approved, quality audited. Baseline gate: simple model beats current process offline by a margin exceeding the expected offline–online gap. Production gate: serving latency, fallback, monitoring, rollback, explainability and compliance sign-off. Live gate: challenger test on mature labels with guardrails. Operate: drift/performance monitoring, retraining cadence, incident runbooks, periodic re-justification against simpler alternatives.

MLOps essentials: experiment tracking, dataset/model registry, reproducible training pipelines, feature store, CI/CD for models (validation tests in the pipeline), observability for predictions. Team shape: PM, data scientist, ML engineer, data engineer, plus risk/compliance where regulated; missing data engineering is the most common staffing gap.

Failure-mode taxonomy: problem failure (no decision changes), data failure (labels absent/biased/late), modelling failure (leakage, overfit, wrong metric), engineering failure (skew, latency, pipeline fragility), adoption failure (users ignore/override scores, workflow mismatch), governance failure (fairness, privacy, audit gaps), decay failure (drift unmonitored). Each stage gate exists to catch its category cheaply.

## Diagram

```text
        [Problem + data audit]
            |
            v
        [Prototype + offline eval]
            |
            v
        [Productionise + monitor]
            |
            v
        [User impact measured]
            |
            v
        [Iterate or kill on evidence]
            ^
            +---- repeat (with updated evidence/state)
```

## Worked example (hypothetical)

Hypothetical: two projects, same company. Project A, "AI credit scoring v2": framing tied to approval-rate-at-fixed-loss; label audit finds bureau outcomes available; baseline beats champion offline by clear margin; productionisation includes reason codes and fairness slice tests; challenger rollout over eight weeks; live gain confirmed; monitoring and quarterly retraining owned by named team. Project B, "AI customer insights": no decision owner, target defined as "engagement score", labels improvised from clicks, demo impresses executives, integration into any workflow never specified, data access for production features denied late, project quietly shelved after two quarters. Difference was not modelling talent; it was gate discipline in the first month. Hypothetical cost of B: 4 people × 6 months ≈ 24 person-months; a two-week framing/data gate would have killed or reshaped it.

## Comparisons & trade-offs

| Stage | Key question | Kill signal |
|---|---|---|
| Framing | What decision changes, worth how much? | No owner or no economics |
| Data/labels | Can we learn and evaluate? | Labels absent, unusable, illegal to use |
| Baseline | Does signal beat current process? | No lift over rules/baseline |
| Productionisation | Can it serve safely? | Latency/skew/fallback unsolved |
| Live validation | Does it win on mature labels? | Challenger loses or guardrails breach |
| Operate | Is it still winning? | Drift/decay without response |

## Failure modes & traps

- Starting with model architecture before framing and label feasibility.
- Demo-driven development: impressive prototype, no path through data access, integration or governance.
- Understaffing data engineering and monitoring; overstaffing modelling.
- Launch-and-leave: no owner for drift, retraining, incidents.
- Sunk-cost continuation past a failed gate because executives saw a demo.
- No decommissioning plan; zombie models keep deciding long after their world changed.

## Interview follow-ups

**Q: Why do ML projects fail?** A: Mostly framing, data and adoption, not algorithms: no decision changes, labels missing or biased, integration into workflow ignored, governance discovered late, monitoring unowned. Stage gates with kill criteria retire those risks in cost order.

**Q: How do you sequence an ML roadmap?** A: Riskiest assumption first: prize size, label/data feasibility, baseline signal, then productionisation and live validation. Each gate has evidence required and a kill/pivot option agreed in advance.

**Q: What does production-ready mean for a model?** A: Serving within latency budget with fallback, feature parity verified, monitoring for drift/performance/freshness, rollback, audit logging, explainability where required, and a named owner with runbooks.

**Q: When do you kill an ML project?** A: When a gate fails and the fix costs more than the prize: no signal over baseline, labels unobtainable, live challenger loses, or decay makes it net-negative. Killing early is a success of the process.

Portfolio view: a PM running several ML initiatives should maintain a simple register — stage, gate evidence, owner, live metric, retraining cadence, decommissioning trigger — reviewed monthly. This prevents zombie models, duplicated data work and surprise governance reviews, and makes kill decisions routine rather than political. It also surfaces shared infrastructure investments (feature store, labelling operations, evaluation tooling) whose returns appear across projects. The register is boring, which is precisely why it works: ML programmes fail from neglected operations far more often than from missing algorithms.

## Cheat sheet

- Lifecycle: frame → data/labels → baseline → iterate → validate → productionise → challenger → monitor/retrain.
- Gate each stage; kill criteria agreed before sunk cost accumulates.
- Failure taxonomy: problem, data, modelling, engineering, adoption, governance, decay.
- Version data, features, labels and models — not just code.
- Launch is the midpoint; drift and feedback start immediately.
