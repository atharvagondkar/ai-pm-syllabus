---
title: Synthetic data products and risks
group: Latest — Dec 2026 update
order: 305
---
# Synthetic data products and risks

> L2. Context, memory & data products (2026)

## Definition

Synthetic data is artificially generated training, evaluation or test data — produced by models, simulators, or rule-based generators — used where real data is scarce, expensive, sensitive, or imbalanced. As a product, it may be sold as datasets, generated inside a platform for fine-tuning and evals, or used internally to bootstrap cold-start domains. The risks define the category: contamination (synthetic data leaking test answers or memorised real data), quality collapse when models train on their own output, hidden bias amplification, and legal exposure if generation reproduces copyrighted or personal data.

## Intuition

Synthetic data is a photocopier for patterns: excellent for multiplying the shape of what you already understand, useless for discovering what you do not. It fills gaps — rare fraud patterns, edge-case phrasings, under-represented languages — but every generated example carries the generator's assumptions. Treat it like a powerful amplifier with a quality gate, not like found ground truth. The scarcer and stranger the real phenomenon, the more validation each synthetic batch needs.

## Diagram

```text
real data (scarce / sensitive) --> generator + filters
        |                                |
        v                                v
   synthetic dataset --> validate vs real holdout --> train/eval
                              |  fails? discard / regenerate
```

## How it works / Formal theory

Generation methods: LLM prompting with seed examples and personas/scenarios; self-instruct style expansion; simulation (user simulators, environment rollouts for agents); programmatic generation from schemas and rules; privacy-preserving synthesis from real data via differential-privacy mechanisms. A responsible pipeline: define the target distribution and gaps from real data analysis; generate with diversity controls (temperature, scenario matrices, deduplication by embedding); filter with classifiers, rule checks, and human audit samples; validate by training/evaluating on held-out real data only; track provenance per example (generator, prompt, seed sources).

Key quantities:

```
value = quality_gain_on_real_holdout - generation_cost - validation_cost - risk_cost
collapse risk rises as synthetic_share -> 1 and real_data_anchor -> 0
```

Model collapse: training successive generations on synthetic output narrows distribution tails — rare but important cases vanish first. Mitigations: keep real data in the mix, cap synthetic proportion, preserve tail examples, and monitor diversity metrics (distinct n-grams, embedding spread, per-slice recall). Contamination checks: n-gram/embedding overlap against eval sets and known benchmarks; synthetic data derived from test sets invalidates measurement. For privacy claims, "synthetic" is not automatically anonymous: models memorise, so test membership inference and near-duplicate regeneration of real records before claiming safety.

Productisation adds packaging decisions: dataset cards documenting provenance, licence, known biases and intended uses; versioning so customers can reproduce training runs; quality tiers (raw generated, filtered, human-audited) at different prices; and refresh cadence as the underlying distribution drifts. Buyers increasingly ask for contamination warranties and indemnity — a PM should expect legal review of generator terms, since some model licences restrict using outputs to train competing models. The durable business is rarely the data alone; it is the validation harness, domain scenario design and trust that the data is what the label says.

## Worked example

Hypothetical: a fraud team has 800 confirmed examples of a new scam pattern but needs 50,000 training cases. They generate synthetic variants from scenario templates (channel × script × amount band), filter with rules (valid account formats, plausible amounts) and human-audit 500. A model trained on real+synthetic improves recall on a held-out real set from 71% to 82% at fixed false-positive rate (hypothetical). A second experiment training on synthetic only scores 96% on synthetic validation but 63% on real holdout — the generator's artefacts became the lesson. The PM ships the mixed recipe with a 30% synthetic cap, provenance tags, and monthly real-data revalidation.

## Comparisons & trade-offs

| Source | Scarcity solved | Realism | Privacy | Main risk |
|---|---|---|---|---|
| Real labelled data | No | Ground truth | Consent/retention burden | Cost, imbalance |
| LLM-generated | Yes, fast | Plausible, artefact-prone | Memorisation possible | Collapse, contamination |
| Simulation/rollouts | Yes for agents | As good as simulator | High | Simulator-reality gap |
| Rule/programmatic | Structured cases | Narrow but exact | High | Coverage gaps |
| DP synthesis from real | Sharing sensitive data | Statistical fidelity | Formal guarantee | Utility loss at strong privacy |

## Failure modes & traps

- **Model collapse:** recursive synthetic training erases tails and rare cases.
- **Contamination:** generated data containing eval/benchmark answers; inflated scores, false confidence.
- **Artefact learning:** model learns generator quirks instead of the real phenomenon.
- **Bias amplification:** stereotypes in prompts become "data" at scale.
- **False privacy:** near-duplicates of real personal records regenerated.
- **Licence breach:** generator terms forbidding training use of outputs.

## Interview follow-ups

**Q1. When is synthetic data the right call?** A: Cold start, rare/edge cases, privacy-constrained sharing, eval scenario coverage — always validated on real holdout.

**Q2. How do you quality-gate it?** A: Scenario-matrix generation, dedupe, rule/classifier filters, human audit sample, provenance tags, real-holdout gain as the acceptance test.

**Q3. What is model collapse and your defence?** A: Distribution narrowing from training on own output; keep real anchor data, cap synthetic share, monitor tail-slice recall and diversity.

**Q4. Customer asks if synthetic data is privacy-safe.** A: Not by assertion — test memorisation/membership inference, consider DP methods, document in a dataset card.

**Q5. Pricing a synthetic data product?** A: By validated quality tier and domain specificity, not raw row count; include provenance and contamination warranty.

## Cheat sheet

- Synthetic multiplies known patterns; it does not discover new truth.
- Validate only on held-out real data; synthetic validation lies.
- Cap synthetic share, keep real anchor, watch tail slices for collapse.
- Provenance, dedupe, contamination checks per batch.
- "Synthetic" ≠ anonymous; test memorisation before privacy claims.
