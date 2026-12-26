---
title: Synthetic data products and risks
group: Latest — Dec 2026 update
order: 305
---

# Synthetic data products and risks

Synthetic data is artificially generated training, evaluation or test data — produced by models, simulators, or rule-based generators — used where real data is scarce, expensive, sensitive, or imbalanced. As a product, it may be sold as datasets, generated inside a platform for fine-tuning and evals, or used internally to bootstrap cold-start domains. The risks define the category: contamination (synthetic data leaking test answers or memorised real data), quality collapse when models train on their own output, hidden bias amplification, and legal exposure if generation reproduces copyrighted or personal data.

Retrieval is no longer one technique with a vector database attached. By late 2026 the design space spans hybrid lexical-plus-dense search, graph and schema-constrained reasoning, cache-preloaded corpora, personal memory, table and API augmentation, and agentic search that plans its own retrieval — each fixing a different failure of naive chunk-and-embed RAG and each importing a different operational burden. The PM skill is matching the knowledge architecture to the question type, freshness, permission model and cost envelope, then proving the match with retrieval and answer evals rather than demos.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Synthetic data products and risks flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Seed + spec</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Generate</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Filter + verify</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Train / eval</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Synthetic data scales coverage where real data is scarce, private or dangerous — and imports the generator's biases. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Synthetic data is a photocopier for patterns: excellent for multiplying the shape of what you already understand, useless for discovering what you do not. It fills gaps — rare fraud patterns, edge-case phrasings, under-represented languages — but every generated example carries the generator's assumptions. Treat it like a powerful amplifier with a quality gate, not like found ground truth. The scarcer and stranger the real phenomenon, the more validation each synthetic batch needs.

Separate four questions that demos blur together: is the right evidence in the corpus, can the retriever find it, does the generator use it faithfully, and is the user allowed to see it? Each has a different fix and a different metric. Architectures in this family differ in where they spend computation — at indexing time, at query time, or in a cache — and in what structure they impose on knowledge before the model ever sees it.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Use cases

Cold start, edge-case coverage, privacy-preserving proxies, eval generation and distillation targets. Each use has different fidelity requirements.

### Generation design

Seed diversity, persona and scenario matrices, temperature and structured schemas decide coverage. Unplanned generation produces fluent sameness.

### Filtering and verification

Deduplication, classifier and rule filters, execution checks for code, human audit samples. Verification budget is where synthetic programmes succeed or fail.

### Model collapse risk

Training on model output recursively narrows distribution and amplifies errors. Mix real data, track provenance generations and monitor diversity metrics.

### Privacy and memorisation

Synthetic does not automatically mean safe: generators memorise. Membership-inference and near-duplicate checks against source data are required for privacy claims.

### Eval contamination

Synthetic eval cases from the same generator family as the product inflate scores. Separate generators, hold out real cases and label provenance.

## 3. How it works, formally

Generation methods: LLM prompting with seed examples and personas/scenarios; self-instruct style expansion; simulation (user simulators, environment rollouts for agents); programmatic generation from schemas and rules; privacy-preserving synthesis from real data via differential-privacy mechanisms. A responsible pipeline: define the target distribution and gaps from real data analysis; generate with diversity controls (temperature, scenario matrices, deduplication by embedding); filter with classifiers, rule checks, and human audit samples; validate by training/evaluating on held-out real data only; track provenance per example (generator, prompt, seed sources).

Key quantities:

```
value = quality_gain_on_real_holdout - generation_cost - validation_cost - risk_cost
collapse risk rises as synthetic_share -> 1 and real_data_anchor -> 0
```

Model collapse: training successive generations on synthetic output narrows distribution tails — rare but important cases vanish first. Mitigations: keep real data in the mix, cap synthetic proportion, preserve tail examples, and monitor diversity metrics (distinct n-grams, embedding spread, per-slice recall). Contamination checks: n-gram/embedding overlap against eval sets and known benchmarks; synthetic data derived from test sets invalidates measurement. For privacy claims, "synthetic" is not automatically anonymous: models memorise, so test membership inference and near-duplicate regeneration of real records before claiming safety.

Productisation adds packaging decisions: dataset cards documenting provenance, licence, known biases and intended uses; versioning so customers can reproduce training runs; quality tiers (raw generated, filtered, human-audited) at different prices; and refresh cadence as the underlying distribution drifts. Buyers increasingly ask for contamination warranties and indemnity — a PM should expect legal review of generator terms, since some model licences restrict using outputs to train competing models. The durable business is rarely the data alone; it is the validation harness, domain scenario design and trust that the data is what the label says.

The quantitative core can be written compactly:

$$
\text{Effective examples} = \text{generated} \times \text{pass rate} \times \text{diversity factor}
$$

A million generated examples with 40% verification pass and heavy duplication may be worth less than 50,000 diverse verified ones. Budget generation and verification together, and measure downstream quality per effective example, not per generated token.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a fraud team has 800 confirmed examples of a new scam pattern but needs 50,000 training cases. They generate synthetic variants from scenario templates (channel × script × amount band), filter with rules (valid account formats, plausible amounts) and human-audit 500. A model trained on real+synthetic improves recall on a held-out real set from 71% to 82% at fixed false-positive rate (hypothetical). A second experiment training on synthetic only scores 96% on synthetic validation but 63% on real holdout — the generator's artefacts became the lesson. The PM ships the mixed recipe with a 30% synthetic cap, provenance tags, and monthly real-data revalidation.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: generating 500,000 support dialogues costs 18,000 dollars; filters pass 46%, deduplication leaves 140,000 unique, human audit finds 91% label accuracy. Effective examples roughly $140{,}000\times0.91\approx127{,}000$ at about 14 cents each. A real-data programme at 2.50 dollars per labelled dialogue would cost over 300,000 dollars for the same count — but if the synthetic distribution misses angry-customer language, the cheap data teaches the wrong lesson. Coverage audit decides.

## 5. Code and artefacts

```python
def synthetic_batch(scenarios, generator, verifier):
    kept = []
    for s in scenarios:                    # coverage matrix, not vibes
        for cand in generator.sample(s, n=4):
            if verifier.check(cand, s).ok and not near_duplicate(cand, kept):
                kept.append(tag(cand, provenance='synthetic', seed=s.id))
    audit_sample(kept, rate=0.01)          # human label accuracy check
    return kept
```

Scenario matrix first, verification and deduplication second, provenance always. Tag synthetic examples through training and eval pipelines so their contribution can be measured and removed. Never let synthetic data silently enter golden eval sets.

## 6. Options, comparisons and trade-offs

| Source | Scarcity solved | Realism | Privacy | Main risk |
|---|---|---|---|---|
| Real labelled data | No | Ground truth | Consent/retention burden | Cost, imbalance |
| LLM-generated | Yes, fast | Plausible, artefact-prone | Memorisation possible | Collapse, contamination |
| Simulation/rollouts | Yes for agents | As good as simulator | High | Simulator-reality gap |
| Rule/programmatic | Structured cases | Narrow but exact | High | Coverage gaps |
| DP synthesis from real | Sharing sensitive data | Statistical fidelity | Formal guarantee | Utility loss at strong privacy |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Model collapse:** recursive synthetic training erases tails and rare cases.
- **Contamination:** generated data containing eval/benchmark answers; inflated scores, false confidence.
- **Artefact learning:** model learns generator quirks instead of the real phenomenon.
- **Bias amplification:** stereotypes in prompts become "data" at scale.
- **False privacy:** near-duplicates of real personal records regenerated.
- **Licence breach:** generator terms forbidding training use of outputs.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Approve synthetic programmes with coverage matrices, verification budgets, diversity metrics and real-data mixing ratios. Require privacy testing before any 'privacy-safe' claim and separate synthetic eval generation from product model families.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Downstream quality delta | Synthetic value | Against real-data-only baseline |
| Diversity and coverage metrics | Collapse risk | Monitor per scenario cell |
| Audit label accuracy | Verification quality | Human sample every batch |
| Near-duplicate rate vs source data | Privacy and memorisation | Gate privacy claims on this |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: monitor retrieval recall, faithfulness, freshness lag and permission tests continuously; review unanswered-question clusters with content owners monthly; and re-run architecture ablations when corpus, embedding model or question mix changes materially. Knowledge products rot from the corpus inward, so freshness and gap analytics deserve the same meeting time as answer quality.

Decision checklist for this topic:

- Verify downstream quality delta — synthetic value; enforce: against real-data-only baseline.
- Verify diversity and coverage metrics — collapse risk; enforce: monitor per scenario cell.
- Verify audit label accuracy — verification quality; enforce: human sample every batch.
- Verify near-duplicate rate vs source data — privacy and memorisation; enforce: gate privacy claims on this.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. When is synthetic data the right answer?**

Model answer: Scarce, private, dangerous or edge-case data with verifiable outputs: code with tests, structured extraction, rare scenarios. Weakest where fidelity to messy human distribution is the whole point.

Follow-up to expect: How much real data to mix? Enough to anchor distribution; tune ratio on held-out real slices.

**Q2. What is model collapse and how do you prevent it?**

Model answer: Recursive training on model outputs narrows diversity and compounds error. Prevent with real-data mixing, provenance tracking, diversity monitoring and fresh human data each cycle.

Follow-up to expect: Early warning? Falling diversity metrics and rising confidence on shrinking coverage.

### Rapid-fire follow-ups

**Q1. When is synthetic data the right call?** A: Cold start, rare/edge cases, privacy-constrained sharing, eval scenario coverage — always validated on real holdout.

**Q2. How do you quality-gate it?** A: Scenario-matrix generation, dedupe, rule/classifier filters, human audit sample, provenance tags, real-holdout gain as the acceptance test.

**Q3. What is model collapse and your defence?** A: Distribution narrowing from training on own output; keep real anchor data, cap synthetic share, monitor tail-slice recall and diversity.

**Q4. Customer asks if synthetic data is privacy-safe.** A: Not by assertion — test memorisation/membership inference, consider DP methods, document in a dataset card.

**Q5. Pricing a synthetic data product?** A: By validated quality tier and domain specificity, not raw row count; include provenance and contamination warranty.

## 10. Practice problems with solutions

**Problem 1.** Generated 200k, pass 50%, unique 60% of passed. Effective before accuracy?

Solution: $200{,}000\times0.5\times0.6=60{,}000$ unique verified examples.

**Problem 2.** Synthetic eval scores jump 8 points; real-case scores flat. Diagnosis?

Solution: Generator-family contamination or distribution mismatch. Rebuild evals from real cases.

**Problem 3.** Privacy claim for synthetic patient dialogues. Required checks?

Solution: Memorisation and near-duplicate analysis, membership-inference testing, governance review.

## 11. Cheat sheet

- Synthetic multiplies known patterns; it does not discover new truth.
- Validate only on held-out real data; synthetic validation lies.
- Cap synthetic share, keep real anchor, watch tail slices for collapse.
- Provenance, dedupe, contamination checks per batch.
- "Synthetic" ≠ anonymous; test memorisation before privacy claims.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Use cases, Generation design, Filtering and verification, Model collapse risk, Privacy and memorisation, Eval contamination); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Shumailov et al., The Curse of Recursion (model collapse): [https://arxiv.org/abs/2305.17493](https://arxiv.org/abs/2305.17493)
- Wang et al., Self-Instruct: [https://arxiv.org/abs/2212.10560](https://arxiv.org/abs/2212.10560)
- Anthropic, Demystifying Evals for AI Agents: [https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
