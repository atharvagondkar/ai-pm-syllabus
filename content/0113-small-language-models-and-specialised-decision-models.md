---
title: small language models and specialised/decision models
group: TRACK B — AI Product Management (core to frontier)
order: 113
---
# small language models and specialised/decision models

# Small language models and specialised/decision models

## Definition

A small language model (SLM) is a transformer with roughly 0.5B–14B parameters, small enough to run cheaply on one GPU, a laptop, or sometimes a phone, yet trained to follow instructions. A specialised or decision model is narrower still: a classifier, extractor, reranker, embedding model, or fine-tuned SLM that makes one bounded decision — route this ticket, extract this amount, score this fraud risk — rather than open-ended conversation. The PM distinction matters: SLMs trade breadth for cost, latency, and deployability; decision models trade generality for measurability, because their output space is small enough to score with precision and recall.

## Intuition

You do not hire a senior consultant to sort the mail. Most production AI calls are mail-sorting: classify, extract, summarise a short note, decide whether to escalate. A frontier model can do these, but paying frontier prices and latency for them is like chartering a plane for a grocery run. Small models, especially fine-tuned on your own labelled examples, often match or beat a generalist on the narrow task because all their capacity points at one distribution.

## How it works

Capability in SLMs comes from three levers. First, distillation: train the small model on outputs of a large teacher, transferring behaviour cheaply. Second, fine-tuning (often LoRA) on task data, which teaches format and domain vocabulary. Third, quantisation to INT8/INT4, shrinking memory roughly 2x–4x versus FP16 with small quality loss. Serving cost scales with parameters and tokens: a 3B model generating 100 tokens is far cheaper and faster than a 200B model doing the same, and can run on-device, removing network latency and keeping data local.

Decision models add a threshold. A classifier outputs a probability; you choose an operating point balancing false positives against false negatives.

```
expected cost = P(false positive) x cost_FP + P(false negative) x cost_FN
route to human if confidence < threshold_t   (t set from cost ratio, not vibes)
```

A practical architecture is a cascade: SLM handles the confident majority, frontier model or human handles the uncertain tail. If the SLM resolves 80% of traffic at 1/20th the unit cost, blended cost falls by roughly three quarters even if escalations stay expensive. Routing quality itself must be evaluated: a confident-but-wrong SLM is worse than an uncertain one, so calibration (does 90% confidence mean 90% correct?) is a first-class metric.

Specialised models also include encoders for embeddings and cross-encoders for reranking, vision models for document fields, and classic gradient-boosted trees for tabular decisions like credit or fraud, where they often beat LLMs on structured features and are easier to explain to regulators.

## Diagram

```text
        [Task narrow + high volume?]
            |
            v
        [Small/specialised model]
            |
            v
        [Distil / fine-tune / rules]
            |
            v
        < Escalate hard cases up >
            |
            v
        [Cost per success measured]
```

## Worked example

Hypothetical: a payments firm triages 500,000 dispute emails/month. Frontier model: hypothetical $0.02/request = $10,000/month, 900 ms p50. A fine-tuned 3B SLM self-hosted costs a hypothetical $0.001/request = $500/month, 120 ms p50, with 93% routing accuracy versus 95% for the frontier model. Adding confidence-based escalation of the least-confident 12% to the frontier model lifts accuracy to 94.8% at blended cost $500 + 60,000 x $0.02 = $1,700/month — an 83% saving for 0.2 points of accuracy. Whether that trade is right depends on the cost of a misrouted dispute, which the PM must price explicitly.

## Comparisons & trade-offs

| Option | Strength | Weakness | Best for |
|---|---|---|---|
| Frontier LLM | Broad reasoning, zero-shot | Cost, latency, data leaves boundary | Ambiguous, high-value tasks |
| Fine-tuned SLM | Cheap, fast, on-device, consistent format | Narrow, needs training data, retraining | High-volume bounded tasks |
| Classic ML (trees/logistic) | Tabular accuracy, explainability | Feature engineering, no language understanding | Fraud, credit, churn scores |
| Cascade/router | Best cost-quality blend | Routing errors, two systems to eval | Mixed-difficulty traffic |

## Failure modes & traps

- Deploying an SLM zero-shot on a task needing world knowledge or multi-hop reasoning, then blaming "AI quality".
- Fine-tuning on unrepresentative labels (only easy cases got labelled) so production accuracy collapses on the hard tail.
- Treating confidence scores as calibrated without measuring them on held-out data.
- Forgetting retraining: a specialised model freezes yesterday's categories; new product lines silently misroute.
- Counting only inference savings while ignoring labelling, evaluation, and model-maintenance costs.
- Using an LLM where a deterministic rule or tree model would be auditable — a real problem in regulated decisions.

## Interview follow-ups

**Q1. When is a small model the right call?** Bounded task, high volume, latency or privacy constraints, and enough labelled data to fine-tune and evaluate. I would benchmark against the frontier model on my own task set, not public leaderboards.

**Q2. How do you set the escalation threshold?** From the cost ratio of errors versus escalation, validated on held-out data, then monitored as traffic mix shifts.

**Q3. SLM versus classic ML for fraud?** Tabular features with delayed labels favour gradient boosting with calibrated probabilities; language signals (dispute text) can feed an SLM whose score becomes one feature.

**Q4. What breaks first as you scale an SLM deployment?** Distribution shift and category drift; I would monitor confidence histograms and sample low-confidence and random traffic for labelling.

**Q5. How do you prove the cascade is better?** Compare end-to-end accuracy, cost per resolved request, and latency against frontier-only on the same eval set, including the router's mistakes.

## Cheat sheet

- SLM ≈ 0.5B–14B params; decision model = one bounded output, scored by precision/recall.
- Levers: distillation, LoRA fine-tune, INT4/INT8 quantisation.
- Cascade maths: resolve 80% at 1/20 cost → ~75% blended saving.
- Calibration matters more than raw accuracy for routing.
- Threshold from error costs: minimise P(FP)·cost_FP + P(FN)·cost_FN.
