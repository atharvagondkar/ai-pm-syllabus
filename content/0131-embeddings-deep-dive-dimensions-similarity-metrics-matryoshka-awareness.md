---
title: Embeddings deep dive
group: TRACK B — AI Product Management (core to frontier)
order: 131
---
# Embeddings deep dive
> Dimensions, similarity metrics, Matryoshka truncation, quantisation, and embedding-model selection.
## Thesis: what this is and why it decides products

Embeddings map text (and images, audio, code) to vectors where semantic similarity becomes geometry. Retrieval, clustering, classification, deduplication, and recommendation all inherit embedding quality. Deep-dive literacy for PMs: dimensionality trades quality against storage/latency, similarity metrics must match training, Matryoshka models allow truncation to smaller dimensions with graceful degradation, quantisation compresses vectors for scale, and domain/language fit dominates leaderboard scores. Embedding-model changes force full re-indexing — a migration to plan, not a config flip. Choose embeddings like infrastructure: evaluated on your retrieval tasks, costed at your corpus scale, versioned with your index.

## Core concepts, in the order you should reason about them

### 1. What embeddings encode — and miss

Trained contrastively so related texts sit close: paraphrase, topic, intent. Weak on exact identifiers, numbers, negation, word order subtleties, and rare domain terms unless trained for them. Asymmetric tasks (query vs document) need models trained for that asymmetry; symmetric similarity models underperform in search.

### 2. Dimensionality trade-offs

Higher dimensions (1024–3072) capture finer distinctions at storage, memory, and latency cost; lower (256–768) are cheaper and often sufficient. Quality gains diminish; measure recall@k versus dimension on your corpus. Vector storage at scale: millions of chunks times dimensions times bytes is a budget line.

### 3. Similarity metrics

Cosine similarity (angle), dot product (angle plus magnitude), Euclidean distance. Use the metric the model was trained/normalised for; mismatched metrics silently degrade ranking. Normalised vectors make cosine and dot product equivalent — verify normalisation rather than assuming.

### 4. Matryoshka representation learning

Models trained so prefix dimensions form usable smaller embeddings: truncate 1024→256 with modest quality loss, enabling tiered storage (small vectors for first-pass retrieval, full vectors for reranking) and graceful cost scaling. Evaluate truncation loss on your tasks; marketing curves are priors.

### 5. Quantisation and index compression

Scalar (int8) and binary quantisation shrink vectors 4–32x with recall cost recoverable by oversampling and rescoring with full vectors. ANN indexes (HNSW graph, IVF clusters) trade recall for latency via parameters (ef, nprobe). Tune recall/latency/cost jointly on production-scale data, not toy corpora.

### 6. Domain and language fit

General embeddings underperform on specialised vocabulary (payments, medicine, law) and lower-resource languages. Domain fine-tuning with in-domain query–document pairs, or domain-specific models, often beats larger general models. Multilingual alignment quality varies sharply by language pair — evaluate per language.

### 7. Embedding evaluation

Retrieval recall@k/nDCG on labelled queries, clustering purity, classification probes, deduplication precision — task-shaped evals, not only MTEB leaderboard position. Include hard negatives: near-duplicate policies differing by one clause are where embeddings earn or lose trust.

### 8. Versioning and re-indexing

Embedding model or dimension change invalidates the index: full re-embed, dual-index migration, recall comparison, cutover plan. Budget this into vendor/model decisions; embedding lock-in is real because re-indexing large corpora costs time and money.

## The mathematics that matters

$$
\cos(\mathbf{a},\mathbf{b})=\frac{\mathbf{a}\cdot\mathbf{b}}{\|\mathbf{a}\|\,\|\mathbf{b}\|}, \qquad \text{storage}=N_{\text{chunks}}\times d\times \text{bytes}, \qquad \text{recall@k}=\frac{|\text{relevant}\cap\text{top-}k|}{|\text{relevant}|}
$$

Cosine similarity on normalised vectors is the common retrieval geometry. Storage arithmetic at corpus scale drives dimension/quantisation choices: 10M chunks at 1024 dims float32 is ~41GB before index overhead; int8 quantisation cuts to ~10GB. Recall@k on labelled queries is the quality currency every compression decision spends.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Embeddings deep dive diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Evaluate on your</tspan><tspan x="98" dy="16">retrieval tasks</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Choose dimension +</tspan><tspan x="288" dy="16">metric</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Quantise / truncate</tspan><tspan x="478" dy="16">(Matryoshka)</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Tune ANN recall vs</tspan><tspan x="668" dy="16">latency</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Version + re-index</tspan><tspan x="858" dy="16">plan</tspan></text></svg><figcaption>Embeddings deep dive — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): dimension and quantisation decision at scale

Hypothetical: 8M chunks, labelled query set recall@10: 3072-dim float32 = 93.1%, storage ~98GB; 1024-dim = 92.4%, ~33GB; Matryoshka-truncated 256-dim = 90.8%, ~8GB; 1024-dim int8 quantised with oversample+rescore = 92.2%, ~8GB. Serving latency and memory cost follow storage. Decision: 1024-dim int8 with rescoring for primary index (near-full recall, quarter storage), 256-dim truncated vectors for a fast first-pass in a latency-critical surface. Re-indexing cost on model change estimated and budgeted. The leaderboard's largest model was neither chosen nor needed; measured recall per gigabyte decided.

## Code sketch

```python
import numpy as np
def cosine(a, b):
    return a @ b / (np.linalg.norm(a) * np.linalg.norm(b))
# Matryoshka truncation: prefix dimensions, renormalise, evaluate recall
full = embed(texts)                    # (n, 1024), trained for truncation
small = full[:, :256]; small /= np.linalg.norm(small, axis=1, keepdims=True)
print("recall@10 full vs truncated:", recall_at_k(full), recall_at_k(small))
# Storage: n_chunks * dims * bytes -- compute before choosing dimensions.
```

Truncation plus renormalisation, evaluated by recall — the pattern for every compression decision.

## Trade-offs at a glance

| Choice | Gain | Cost |
|---|---|---|
| Higher dimensions | Finer distinctions | Storage, latency, memory |
| Matryoshka truncation | Tiered cost/quality | Modest recall loss |
| Int8/binary quantisation | 4–32x smaller index | Recall loss, rescoring complexity |
| Domain fine-tuning | In-domain recall | Labelled pairs, maintenance |
| ANN tuning (ef/nprobe) | Latency at scale | Recall trade-off |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Recall@k / nDCG on labelled queries | Embedding quality for your tasks | MTEB position as selection proof |
| Recall per GB / per ms | Compression efficiency | Quality without cost context |
| Per-language recall | Multilingual fit | Aggregate hiding weak languages |
| Hard-negative discrimination | Near-duplicate clause separation | Easy-query-only evals |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Recall@k / nDCG on labelled queries, Recall per GB / per ms, Per-language recall watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Leaderboard embedding selection.** Domain/language mismatch. Evaluate on your labelled queries including hard negatives.
- **Metric mismatch.** Cosine vs dot on unnormalised vectors degrades ranking silently. Match training; verify normalisation.
- **Dimension maximalism.** Storage/latency blowout for decimal recall. Measure recall vs dimension; truncate/quantise.
- **Unplanned re-indexing.** Model change invalidates index; migration unbudgeted. Version and dual-index plan.
- **Identifier blindness.** Embeddings blur exact codes/numbers. Hybrid lexical retrieval complements.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse leaderboard embedding selection in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Require recall@k on labelled in-domain queries, per language, for embedding selection.
- Cost storage/latency at corpus scale for dimension/quantisation options.
- Budget re-indexing migration in embedding vendor/model decisions.
- Include hard-negative near-duplicates in evaluation sets.
- Pair embeddings with lexical search for identifier-rich corpora.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Build labelled query set with hard negatives, per language.
2. Benchmark candidate embeddings: recall, dimension, quantisation, latency.
3. Choose tiered configuration (first-pass vs rescore) by recall per cost.
4. Tune ANN parameters at production scale.
5. Version index; plan dual-index migration for future changes.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Recall@k / nDCG on labelled queries, Recall per GB / per ms, Per-language recall by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: Cosine vs dot product vs Euclidean?** A: Use the training metric; on normalised vectors cosine equals dot product. Mismatch silently degrades ranking.

**Q2: What is Matryoshka embedding?** A: Trained so prefix dimensions are usable smaller embeddings; truncate for tiered storage/latency with graceful recall loss, evaluated on your tasks.

**Q3: Why not the largest embedding model?** A: Diminishing recall gains versus storage/latency at scale; quantised/truncated configurations often match recall per gigabyte far better.

**Q4: Embedding model change implications?** A: Full re-embed and index rebuild; dual-index migration with recall comparison and cutover plan.

## Practice problems (with solutions)

**P1.** 10M chunks, 1536 dims, float32. Storage? **Solution:** $10M\times1536\times4\approx61$GB before index overhead; int8 ~15GB.

**P2.** Truncation 1024→128 loses 6 recall points; 1024→256 loses 1.2. Choice? **Solution:** 256 as first-pass tier; 128 too lossy unless rescoring recovers it — measure.

**P3.** Recall high overall, poor on near-duplicate policies. Diagnosis? **Solution:** Hard-negative discrimination weakness; domain fine-tuning with contrastive near-duplicates, reranking.

**P4.** Vectors unnormalised, index uses dot product, model trained for cosine. Effect? **Solution:** Magnitude contaminates ranking; normalise or switch metric, then re-evaluate recall.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Evaluate on your retrieval tasks → Choose dimension + metric → Quantise / truncate (Matryoshka) → Tune ANN recall vs latency → Version + re-index plan — naming the metric watched at each stage (Recall@k / nDCG on labelled queries, Recall per GB / per ms, Per-language recall), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for embeddings deep dive on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for embeddings deep dive from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about embeddings deep dive to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Embeddings: semantic geometry, weak on identifiers/negation.
- Metric must match training; verify normalisation.
- Dimension/quantisation/Matryoshka = recall-per-cost decisions.
- Evaluate in-domain, per language, with hard negatives.
- Model change = re-indexing migration; budget it.

## Sources

- Reimers & Gurevych, Sentence-BERT (2019) — https://arxiv.org/abs/1908.10084
- Kusupati et al., Matryoshka Representation Learning (2022) — https://arxiv.org/abs/2205.13147
- Muennighoff et al., MTEB (2022) — https://arxiv.org/abs/2210.07316
- Karpukhin et al., Dense Passage Retrieval (2020) — https://arxiv.org/abs/2004.04906
- Hugging Face sentence-transformers documentation — https://www.sbert.net/
