---
title: Search fundamentals
group: TRACK B — AI Product Management (core to frontier)
order: 130
---
# Search fundamentals
> The retrieval substrate under RAG: indexing, BM25, vector search, hybrid ranking, and evaluation.
## Thesis: what this is and why it decides products

RAG quality is search quality. Before embeddings and rerankers, the fundamentals decide outcomes: what is indexed, how text is analysed, lexical matching (BM25) for exact terms and identifiers, vector similarity for semantic match, hybrid fusion, filtering by metadata and permissions, and ranking evaluation with recall and precision at k. LLM generation cannot cite what retrieval never surfaced, and most 'hallucination' incidents in enterprise assistants trace to retrieval misses, stale indexes, or permission-blind search. PMs who understand search fundamentals can diagnose whether to fix ingestion, analysis, ranking, or generation — instead of reflexively changing the model.

## Core concepts, in the order you should reason about them

### 1. Indexing and analysis

Documents are parsed, chunked, and analysed (tokenisation, normalisation, stemming/lemmatisation, stopwords, synonyms) into inverted indexes for lexical search and vector indexes for semantic search. Analysis choices are language-specific: stemming, compound splitting, and script handling decide multilingual recall. Garbage analysis guarantees garbage retrieval regardless of model quality.

### 2. BM25 lexical retrieval

BM25 scores term frequency saturation and inverse document frequency with length normalisation — still formidable for exact terms, product codes, names, error strings, and rare vocabulary where embeddings blur distinctions. Finance corpora are identifier-rich: account types, scheme names, regulation numbers. Lexical search is not legacy; it is a precision instrument.

### 3. Vector (dense) retrieval

Embedding similarity captures paraphrase and conceptual match beyond shared words. Approximate nearest-neighbour indexes (HNSW, IVF) trade recall for latency at scale. Dense retrieval fails on exact identifiers, negation, numbers, and rare terms — complementary weaknesses to BM25, hence hybrid designs.

### 4. Hybrid search and fusion

Combine lexical and dense rankings via reciprocal rank fusion or weighted scores, then rerank with a cross-encoder. Hybrid consistently beats either alone on enterprise corpora. Fusion weights and reranker choice are tuned on labelled query sets, not vendor defaults.

### 5. Filtering, metadata, permissions

Metadata filters (date, source, document type, region, effective version) and permission filters apply before or during ranking — post-filtering top-k starves results and leaks through counts/snippets. Permission-aware retrieval is a security architecture decision with recall consequences to measure.

### 6. Query understanding

Spelling correction, synonym expansion, entity recognition, intent classification, query rewriting, and decomposition of multi-part questions. User queries are short, ambiguous, and jargon-laden; query-side processing is half the ranking system. Log zero-result and reformulated queries as product data.

### 7. Ranking evaluation

Recall@k (is the answer in the retrieved set), precision@k, MRR, nDCG with graded relevance, measured on labelled query–document sets representative of real traffic. Retrieval metrics gate generation quality: if recall@10 is 80%, answer accuracy ceilings near 80% no matter the model.

### 8. Freshness and index operations

Incremental indexing, deletion propagation, version supersession, index rebuilds on embedding-model change (full re-embed), and latency/cost budgets. Search is an operated system with SLOs: index lag, query latency p95, recall regression alerts.

## The mathematics that matters

$$
\mathrm{BM25}(q,d)=\sum_{t\in q}\mathrm{IDF}(t)\cdot\frac{f(t,d)(k_1+1)}{f(t,d)+k_1\left(1-b+b\frac{|d|}{\mathrm{avgdl}}\right)}, \qquad \mathrm{RRF}(d)=\sum_{\text{rankers}}\frac{1}{60+\mathrm{rank}(d)}
$$

BM25 rewards rare-term matches with saturation and length normalisation; reciprocal rank fusion merges lexical and dense rankings without score calibration. Together they explain hybrid search's robustness: exact-match precision plus semantic recall, fused by rank. Tune $k_1$, $b$, fusion, and reranking on labelled queries from your corpus.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Search fundamentals diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Ingest + analyse +</tspan><tspan x="98" dy="16">index</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Lexical + dense</tspan><tspan x="288" dy="16">retrieval</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Fuse + filter</tspan><tspan x="478" dy="16">permissions</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Rerank top</tspan><tspan x="668" dy="16">candidates</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Evaluate recall@k</tspan></text></svg><figcaption>Search fundamentals — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): hybrid rescue for policy search

Hypothetical: 1,400 labelled queries over banking policy corpus. Dense-only recall@10: 84% (misses exact scheme codes and regulation numbers). BM25-only: 81% (misses paraphrased customer language). Hybrid RRF: 92%. Hybrid + cross-encoder rerank to top-4 for context: answer accuracy downstream rises 86%→93%, tokens per query fall. Permission pre-filtering costs 1.5 points of recall on restricted segments — accepted, measured, and compensated by better metadata. Index lag SLO: policy updates searchable within 15 minutes; deletion propagation verified by canary documents. Search fundamentals, measured properly, delivered what two model upgrades had not.

## Code sketch

```python
# Hybrid retrieval sketch: lexical + dense, fused, permission-filtered
lex = bm25_index.search(query, k=50, filters=perm_filter(user))
vec = vector_index.search(embed(query), k=50, filters=perm_filter(user))
fused = reciprocal_rank_fusion([lex, vec])          # rank-based merge
top = reranker.rerank(query, fused[:30])[:4]        # cross-encoder precision
# Log: query, retrieved ids+scores, filters, latency -> recall eval mining
```

Permission filters inside both retrievers, fusion by rank, reranking for precision, logging for evaluation. The architecture is standard because it works; tuning to your corpus is the work.

## Trade-offs at a glance

| Method | Strength | Weakness |
|---|---|---|
| BM25 lexical | Exact terms, IDs, rare words | Paraphrase, synonyms |
| Dense vector | Semantic/paraphrase match | Identifiers, negation, numbers |
| Hybrid + rerank | Both, with precision | Complexity, latency, tuning |
| Metadata/permission filter | Correctness, security | Recall cost if metadata poor |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Recall@k on labelled queries | Retrieval ceiling for answers | Answer accuracy blamed on generation |
| nDCG / MRR | Ranking quality at top positions | Recall without rank quality |
| Zero-result and reformulation rate | Query understanding gaps | Ignoring failed searches |
| Index lag / deletion propagation | Freshness and compliance SLOs | Stale answers from fresh-looking UI |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Recall@k on labelled queries, nDCG / MRR, Zero-result and reformulation rate watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Dense-only retrieval on identifier-rich corpora.** Exact codes/names missed. Hybrid with BM25 is the enterprise default.
- **Post-filtering permissions.** Starved results, leakage via snippets/counts. Filter inside retrieval.
- **Unlabelled ranking changes.** Fusion/reranker tweaks by vibe. Labelled query sets gate changes.
- **Stale index, fresh UI.** Superseded policies answered confidently. Freshness SLOs and version filters.
- **English-tuned analysis for multilingual corpus.** Stemming/script handling breaks recall. Language-specific analysis and evals.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse dense-only retrieval on identifier-rich corpora in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Fund labelled query sets and recall@k measurement as RAG prerequisites.
- Default to hybrid retrieval + reranking for enterprise corpora; justify deviations with data.
- Specify permission filtering inside retrieval and freshness/deletion SLOs in the PRD.
- Log queries, retrieved IDs, and zero-results for continuous ranking improvement.
- Budget index operations: re-embedding on model change, lag alerts, recall regression gates.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Audit corpus: identifiers, languages, metadata quality, permissions.
2. Build labelled query set from real traffic and failure cases.
3. Implement hybrid retrieval with in-retrieval filtering; tune fusion.
4. Add reranking; measure recall@k and downstream answer accuracy.
5. Operate: freshness SLOs, deletion canaries, recall regression alerts.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Recall@k on labelled queries, nDCG / MRR, Zero-result and reformulation rate by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: Why hybrid search over pure vector search?** A: Complementary failures: BM25 nails exact terms/IDs, dense handles paraphrase. Fusion plus reranking beats either on enterprise corpora; measure recall@k on labelled queries.

**Q2: Recall@10 is 80%. Answer accuracy ceiling?** A: Near 80% for evidence-dependent answers; generation cannot cite what retrieval missed. Fix retrieval before model changes.

**Q3: Where do permission filters belong?** A: Inside retrieval, before ranking — post-filtering starves results and leaks via counts/snippets.

**Q4: What is BM25 in one minute?** A: Lexical scoring: rare terms weigh more (IDF), term frequency saturates, document length normalised. Formidable for exact-match precision.

## Practice problems (with solutions)

**P1.** Dense recall@10 84%, BM25 81%, overlap of misses small. Hybrid expectation? **Solution:** Substantially above both — complementary errors fuse well; measure, typical gains 6–10 points.

**P2.** Post-filtering top-10 by permissions leaves mean 3 results. Fix? **Solution:** Pre/in-retrieval filtering with permission-aware indexes; recall measured per segment.

**P3.** nDCG improves, recall@10 flat, answer accuracy up. Why? **Solution:** Better ranking puts evidence in top positions the model actually uses; rank quality matters beyond recall.

**P4.** Embedding model upgrade planned. Index implication? **Solution:** Full corpus re-embedding and index rebuild; dual-index migration with recall comparison before cutover.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Ingest + analyse + index → Lexical + dense retrieval → Fuse + filter permissions → Rerank top candidates → Evaluate recall@k — naming the metric watched at each stage (Recall@k on labelled queries, nDCG / MRR, Zero-result and reformulation rate), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for search fundamentals on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for search fundamentals from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about search fundamentals to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- RAG quality ceilings at retrieval recall@k.
- BM25 exactness + dense semantics + fusion + rerank = enterprise default.
- Permissions filter inside retrieval; freshness is an SLO.
- Labelled query sets gate every ranking change.
- Analysis is language-specific; identifiers need lexical search.

## Sources

- Robertson & Zaragoza, BM25 / probabilistic relevance framework — https://www.staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf
- Karpukhin et al., Dense Passage Retrieval (2020) — https://arxiv.org/abs/2004.04906
- Thakur et al., BEIR benchmark (2021) — https://arxiv.org/abs/2104.08663
- Elasticsearch hybrid search documentation — https://www.elastic.co/guide/en/elasticsearch/reference/current/knn-search.html
- Cormack et al., Reciprocal Rank Fusion (2009) — https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf
