---
title: working with data scientists/ML engineers (framing target variables, feasibility, timelines)
group: TRACK B — AI Product Management (core to frontier)
order: 96
---
# working with data scientists/ML engineers (framing target variables, feasibility, timelines)

> B1. AI/ML foundations [P0/L2]

## Definition

Working with data scientists and ML engineers means jointly converting a business problem into a learnable prediction task: defining the target variable (label), the prediction point and horizon, available features at decision time, evaluation metric tied to money, and constraints (latency, explainability, fairness, cost). Feasibility assessment asks whether signal exists in the data at the required quality, volume and freshness. Timelines in ML are probabilistic: data access, labelling, baseline, iteration and productionisation each carry uncertainty that ordinary software estimation does not.

## Intuition

The PM's highest-leverage contribution is problem framing, not model choice. "Predict churn" is not a task; "predict probability an account closes within 60 days, scored weekly, to trigger a retention offer costing ₹300, evaluated by incremental retained margin" is a task. Data scientists cannot rescue a target variable that does not match the decision, and ML engineers cannot productionise a model whose features do not exist at serving time. Conversely, PMs who dictate algorithms instead of framing outcomes waste the expertise they hired.

## How it works

A framing document that works: decision to be made and by whom/what system; prediction point (exact moment, what is known then); target variable definition with observation window and exclusions; action triggered by the score and its cost; success metric in business units plus model metric; baseline (current rules/process performance); data inventory (sources, volume, label availability and delay, known biases); constraints (latency, explainability, regulatory, fairness slices); rollout plan (shadow, challenger, guardrails); kill criteria if signal is absent.

Feasibility checks: label count and prevalence (500 positives may suffice for a simple model, not a deep one); label quality audit; feature availability at prediction time; a quick baseline model within days to test signal existence before committing quarters; leakage review of candidate features. Rules of thumb: if a simple logistic regression/GBM baseline shows no signal, fancier models rarely manufacture it — the gap is data or framing.

Timelines: stage-gate with uncertainty explicit — discovery/feasibility (1–3 weeks), baseline + offline evaluation (2–4 weeks), iteration (variable; timebox and decide on evidence), productionisation (pipelines, serving, monitoring: often as long as modelling), live validation (label-delay-bound). Commit to decision dates and evidence milestones rather than promising an AUC by a date. Estimation improves when the team tracks past forecast vs actual per stage.

Collaboration rituals: weekly model review with error analysis on real examples, shared dashboard of offline and live metrics, PM present in label-definition and threshold decisions, data scientists present in user/stakeholder conversations so the metric stays honest.

## Diagram

```text
        [Frame target variable]
            |
            v
        [Data + label feasibility]
            |
            v
        [Baseline + success metric]
            |
            v
        [Timeline + experiment plan]
            |
            v
        [Decision with DS/ML partners]
```

## Worked example (hypothetical)

Hypothetical: a PM asks for "an AI to reduce support costs". Reframed with the team: predict, at ticket creation, probability the ticket needs specialist escalation (target: escalated within 48h; prevalence 14%; 900,000 historical tickets with outcomes). Action: route predicted-escalations directly to specialists, skipping tier-1. Business metric: resolution time and cost per ticket; guardrail: misrouted simple tickets. Feasibility sprint: baseline GBM AUC 0.81 in ten days — signal exists. Timeline committed as milestones: offline evaluation week 4, shadow week 6, 10% live routing week 8, mature results week 11. Hypothetical live outcome: escalation resolution time down 31%, cost per ticket down 9%, misroute rate within guardrail. The framing — prediction point, target, action, economics — did the heavy lifting; the model was standard.

## Comparisons & trade-offs

| Framing choice | Weak version | Strong version |
|---|---|---|
| Target | "Predict churn" | P(close in 60d), scored weekly |
| Metric | AUC | Incremental margin at operating threshold |
| Data ask | "Use all data" | Label audit, prevalence, delay, biases |
| Timeline | "Model by March" | Stage gates with evidence milestones |
| PM role | Dictate algorithm | Own decision, economics, constraints |
| DS/MLE role | Order-taker | Own feasibility, method, production quality |

## Failure modes & traps

- Target variable that proxies the wrong thing (predicting clicks when the goal is retained revenue).
- Prediction point undefined, so features leak future information into training.
- No baseline: a model that cannot beat current rules is a research project, not a product.
- Promising launch dates before feasibility; ML timelines collapse when labels turn out unusable.
- Productionisation treated as an afterthought; pipelines, monitoring and fallback are half the work.
- PM absent from threshold/label decisions, present only to ask for status.

## Interview follow-ups

**Q: How do you frame an ML problem for a data science team?** A: Decision, prediction point, target definition with window, action and its cost, business metric plus model metric, baseline, data/label inventory, constraints, rollout and kill criteria. If those are crisp, modelling choices can be left to specialists.

**Q: How do you estimate ML timelines?** A: Stage-gated with explicit uncertainty: feasibility, baseline, iteration timebox, productionisation, live validation bounded by label delay. I commit to evidence milestones and decision dates, and update forecasts as each stage resolves uncertainty.

**Q: The model is not beating the baseline. What now?** A: Diagnose framing before algorithms: label quality, feature availability, signal existence. Options: improve data/labels, reframe the target, use the model for a narrower segment where it wins, or kill it and redeploy the team. Sunk cost is not a strategy.

**Q: How do you handle disagreement on target variable definition?** A: Tie it to the decision and money: simulate both definitions' operating economics on historical data, check label delay and bias implications, and decide with risk/business owners. Document the definition and version it.

## Cheat sheet

- Framing = decision + prediction point + target/window + action cost + metrics + baseline.
- Feasibility first: labels, prevalence, quality, feature availability, quick baseline.
- Timelines: stage gates and evidence milestones, not promised AUC dates.
- Productionisation ≈ half the work; budget pipelines, monitoring, fallback.
- PM owns economics and constraints; DS/MLE own method and model quality.
