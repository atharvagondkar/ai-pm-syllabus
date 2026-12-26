---
title: Model selection and bake-offs
group: Latest — Dec 2026 update
order: 316
---
# Model selection and bake-offs

> L4. AI economics, strategy & governance (2026)

## Definition

Model selection is choosing among frontier proprietary models, open-weight models, and small or specialised models for a given product task; a bake-off is the structured evaluation that justifies the choice. The decision sits on a latency–cost–quality–reliability frontier, with additional axes PMs ignore at their peril: data residency and privacy terms, rate limits and capacity, licence constraints, tool-use competence, multilingual performance, and vendor viability. There is rarely one best model — there is a portfolio routed by task.

## Intuition

Leaderboards rank models; products need fitness for a workflow. A frontier model may reason beautifully and still be wrong for a high-volume classification step where a small fine-tuned model is faster, cheaper, more consistent and easier to govern. Conversely, saving money with a weak model on the one step that determines user trust is false economy. Bake-offs convert vendor claims into evidence on your tasks, your harness, your slices and your cost model.

## Diagram

```text
candidate models --> same golden set + same harness
        |
        v
quality | latency | cost/task | failure modes --> pick + fallback
```

## How it works / Formal theory

Process: define tasks and slices (including high-risk and multilingual), assemble a private benchmark with golden labels, run candidates under production-like harness (same prompts adapted fairly, same tools, same step limits), multiple runs for reliability, and score:

```
score = quality + reliability(Pass^k) - lambda1*cost_per_success - lambda2*latency_p95
        subject to: safety/policy floors, data terms, capacity, licence
```

Evaluate failure style, not only scores: abstention versus fabrication, tool-argument errors, format compliance. Include total cost: tokens, retries, human review triggered, integration and migration effort, eval maintenance. Test operational properties: rate limits under peak, latency variance, uptime/SLA, version-pinning and deprecation policy, data retention/training terms. Open-weight options add hosting, quantisation, fine-tuning control and data sovereignty, at the cost of operating GPUs and safety tooling yourself. Specialised small models (classifiers, extractors, rerankers, domain fine-tunes) often dominate narrow steps. Re-run bake-offs on a cadence and on major releases; model rankings decay quickly, and routing tables should be versioned like code.

Decision hygiene prevents bake-off theatre. Pre-register tasks, metrics, slice floors and the decision rule before seeing results, so the winner is not chosen by whichever metric flatters a favourite. Blind human review where feasible, since brand expectations bias scoring. Include a "do nothing" incumbent baseline and a simple-rules baseline; occasionally the best model is no model for a deterministic step. Document the decision with evidence, trade-offs accepted and revisit triggers — new release, price change, volume threshold, quality drift — so future teams inherit reasoning, not folklore. Procurement should negotiate version pinning, deprecation notice, data terms and exit assistance while leverage exists, which is before signature.

## Worked example

Hypothetical: a document-processing product bake-off across three models on 800 real documents. Frontier model: extraction accuracy 93%, $0.21/doc, p95 9s. Mid model: 91%, $0.06/doc, p95 4s. Small fine-tuned open model: 90% on standard forms, 71% on messy scans, $0.015/doc self-hosted. Chosen architecture: small model for standard forms (70% of volume), mid model for messy scans, frontier only for low-confidence escalations (6%). Blended accuracy 92.4%, blended cost about $0.045/doc versus $0.21 all-frontier (hypothetical), with per-slice floors monitored. The bake-off's product was not a winner; it was a routing table.

Migration readiness should be scored as part of selection. Portable prompts, standard tool schemas, exportable evals and logs, and an abstraction layer over provider APIs determine how painful the next switch will be. Estimate switching cost explicitly and include it in total cost of ownership; a marginally better model that traps prompts, fine-tunes and data in proprietary formats may be the expensive choice over two years. Dual-running finalists in shadow mode before committing exposes latency, rate-limit and failure-style differences that offline bake-offs miss, at modest cost.

## Comparisons & trade-offs

| Option | Quality ceiling | Cost/latency | Control/privacy | Operational burden |
|---|---|---|---|---|
| Frontier proprietary | Highest, broad | Highest | Vendor terms, retention questions | Low |
| Mid-tier proprietary | High for most tasks | Moderate | Vendor terms | Low |
| Open-weight self-hosted | High, tunable | Low at utilisation | Full data control | High: GPUs, safety, updates |
| Small specialised/fine-tuned | Narrow but excellent | Lowest, fastest | Full | Medium: training data, drift |
| Rules/deterministic | Exact within scope | Near zero | Full | Brittle outside scope |

## Failure modes & traps

- **Leaderboard selection:** public rank substituting for task fitness.
- **Unfair harness:** prompts tuned for one candidate, handicapping others — or vice versa.
- **Mean-only scoring:** high-risk or language slice failure hidden.
- **Ignoring terms:** training-use, retention, residency or licence surprises post-launch.
- **Capacity blindness:** rate limits and latency collapse at peak volume.
- **One-model dogma:** frontier everywhere (margin death) or small everywhere (trust death).

## Interview follow-ups

**Q1. How do you run a model bake-off?** A: Private benchmark, production harness, multiple runs, slice floors, cost per success, latency, failure style, terms and capacity checks; pre-registered decision rule.

**Q2. Frontier vs open-weight?** A: Frontier for ceiling and speed to market; open-weight for data control, customisation and unit cost at volume, if we can operate it.

**Q3. When small specialised models?** A: Narrow, high-volume, well-labelled steps — classification, extraction, reranking — with escalation paths.

**Q4. How often re-evaluate?** A: On major releases, price/volume shifts, quality drift; scheduled quarterly review of routing.

**Q5. Vendor deprecates your model version?** A: Version pinning and notice in contract, portable prompts/evals, tested fallback model, migration runbook.

## Cheat sheet

- Decide on your tasks, harness, slices — not leaderboards.
- Score quality + Pass^k reliability − cost per success − latency, with safety floors.
- Portfolio routing beats one-model dogma.
- Check data terms, licence, rate limits, deprecation policy before signing.
- Pre-register the decision rule; document trade-offs and revisit triggers.
