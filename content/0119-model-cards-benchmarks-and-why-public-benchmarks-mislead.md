---
title: model cards, benchmarks (and why public benchmarks mislead
group: TRACK B — AI Product Management (core to frontier)
order: 119
---
# Model cards, benchmarks, and why public benchmarks mislead

## Definition

A model card is the provider's disclosure document for a model: intended uses, training data summary, evaluation results, limitations, and known biases. Public benchmarks are standardised test suites — MMLU for knowledge, HumanEval/SWE-bench for coding, GSM8K/MATH for maths, arena-style human preference rankings — used to compare models. They mislead when treated as predictions of your product's performance, because of contamination (test data in training), saturation (scores bunch near the ceiling), task mismatch (your users do not ask exam questions), and selective reporting. The PM skill is building a small, private, task-specific benchmark and treating public numbers as a screening filter only.

## Intuition

A car's advertised fuel economy is measured on a test cycle; your mileage in monsoon traffic with the air-conditioning on will differ. Public benchmarks are the test cycle: useful for eliminating clearly weak options, useless for promising a customer outcome. Model cards are the owner's manual — read the limitations section, not just the headline horsepower.

## How it works

Contamination happens when benchmark questions leak into web-scraped training data; the model may memorise answers, inflating scores without generalising. Saturation: when frontier models all score 88–92% on a suite, remaining differences are noise and the suite no longer discriminates. Task mismatch is the biggest trap: a model topping maths benchmarks may be mediocre at extracting fields from your messy invoices, following your tone constraints, or refusing appropriately in your regulated domain. Preference arenas measure what raters like — often verbosity and formatting — not correctness.

A usable private benchmark has representative tasks sampled from real or realistic traffic, edge and adversarial cases, a scoring rubric (exact match, field accuracy, or a calibrated judge rubric), and enough items that differences are statistically meaningful. Distinguishing 90% from 92% accuracy needs on the order of a thousand-plus paired items; 50 demo prompts can only detect gross differences.

```
standard error of accuracy p on n items  ~ sqrt(p(1-p)/n)
n=100, p=0.9   -> SE ~3 points    (90% vs 94% is within noise)
n=1000, p=0.9  -> SE ~0.95 points
```

Read model cards for training cutoff date, context and modality limits, languages supported, licence, deprecation policy, safety evaluations, and known failure modes. Note what is absent — no multilingual results usually means weak multilingual performance.

## Diagram

```text
        [Public benchmark scores]
            |
            v
        [Contamination/saturation check]
            |
            v
        [Private golden set eval]
            |
            v
        < Model card + limits read >
            |
            v
        [Select on your distribution]
```

## Worked example

Hypothetical: two models, A and B. Public scores favour A by 4 points on a knowledge benchmark. Your private set of 800 support-resolution tasks, scored by rubric, shows B resolving 87.5% versus A's 84.0%, with B also 30% cheaper and faster; the 3.5-point gap at n=800 has a standard error around 1.2 points per model, so it is likely real, especially paired on identical tasks. Slicing reveals A fails on refund-policy nuance — exactly your highest-cost category. Decision: B, with A kept as fallback. Hypothetical, but this inversion of public rankings is routine once task distribution enters.

Benchmark literacy also means reading methodology footnotes: prompting format (zero-shot versus few-shot), whether chain-of-thought was allowed, pass@k versus pass@1 for coding, and who funded the evaluation. Two models can swap ranks under different harnesses. Arena rankings deserve similar care — voter populations skew toward English-speaking, technically confident users, and style features such as markdown formatting and answer length influence votes independently of correctness. None of this makes public signals useless; it makes them priors to be updated with your own evidence, weighted by how closely the benchmark task resembles your users' actual work.

## Comparisons & trade-offs

| Signal | Strength | Weakness | Use for |
|---|---|---|---|
| Public benchmarks | Cheap screening, comparability | Contamination, saturation, mismatch | Eliminating weak candidates |
| Preference arenas | Human taste, fluency | Verbosity bias, not correctness | Chat feel, style |
| Model cards | Limits, licence, cutoff, safety | Self-reported, selective | Risk and compliance review |
| Private task benchmark | Predicts your product | Costs effort to build/maintain | Final selection, regression gate |

## Failure modes & traps

- Choosing a model by leaderboard rank and discovering your top failure category was never tested.
- Tiny eval sets where a 6-point "win" is sampling noise.
- Benchmark items copied from public suites, reintroducing contamination into your own test.
- Scoring only average quality while ignoring worst-slice performance (language, region, segment).
- Forgetting cost and latency; a 1-point quality gain at 3x price may lose.
- Letting the eval set go stale as products, policies, and user behaviour change.

## Interview follow-ups

**Q1. Why do public benchmarks mislead?** Contamination, saturation, task mismatch, and selective reporting; they measure exam performance, not my distribution.

**Q2. How do you build your own benchmark?** Sample real tasks, add edge/adversarial cases, define rubrics, size it for the differences I need to detect, and refresh it from production failures.

**Q3. What do you read in a model card?** Intended use, limitations, cutoff, languages, licence, safety evals, deprecation — and what is conspicuously missing.

**Q4. Two models within noise — how decide?** Cost per successful task, latency, vendor risk, and slice performance; or enlarge the eval set if the decision is expensive.

**Q5. How do you prevent your benchmark leaking into training?** Keep it private, rotate items, and never send eval data under terms allowing training use.

## Cheat sheet

- Public benchmarks: screening only. Private task benchmark: decision.
- SE ≈ √(p(1−p)/n); n=100 cannot resolve small gaps.
- Contamination, saturation, task mismatch, selective reporting.
- Slice results by category/language/segment; averages hide harm.
- Score quality, cost per success, and latency together.
