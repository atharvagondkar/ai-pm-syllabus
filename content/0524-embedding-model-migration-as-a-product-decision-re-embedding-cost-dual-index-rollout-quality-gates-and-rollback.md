---
title: 'Embedding model migration as a product decision: re-embedding cost, dual-index rollout, quality gates and rollback'
group: Latest — Dec 2026 update
order: 524
---
# Embedding model migration as a product decision: re-embedding cost, dual-index rollout, quality gates and rollback

> Retrieval quality · AI PM

## Definition

An **embedding model migration** is replacing the model that turns documents and queries into vectors in a live search or RAG system. It is not a configuration change. Vectors from two models live in **different vector spaces** — different coordinate bases, score distributions, and usually different dimensions — so a new-model query vector searched against old-model document vectors produces meaningless neighbours, even when both models emit, say, 1,536 dimensions. That single fact turns a model upgrade into a data migration: the whole corpus must be re-embedded into a second index (**dual-index**), live writes must land in both indexes (**dual-write**), quality must be proven slice by slice before users move, traffic must shift gradually with the query encoder and the index switching together, and the old index must stay warm and current until a dated rollback window closes. Embedding geometry is covered in the embeddings deep dive (0131) and vendor exit economics in vendor risk and lock-in (0210); this lesson is the product decision around the migration itself — when it is worth paying for, what the double-run really costs, what evidence gates each rollout step, and when you roll back or decommission.

> Evidence note: triggered by a seed post (Chandra Sekhar, 2026-12-29, https://lnkd.in/p/djW7Cy4v) claiming this was asked at Capgemini — that company attribution is an **author claim, unverified**, and the post carries handbook promotion. The mechanism below rests on primary vendor documentation (Azure AI Search, Pinecone, Weaviate, Qdrant, pgvector, Milvus, Voyage/MongoDB, Cohere, OpenAI), not on the seed. Hypothetical numbers are labelled.

## Intuition

Think of replacing every map in a city with a new projection while traffic keeps flowing. The old and new maps describe the same streets, but coordinates from one cannot be plotted on the other — a location read off the new map and searched on the old one lands somewhere arbitrary, not somewhere slightly wrong. So you print the whole new map set while the old one still guides traffic, you update both sets whenever a road changes, you drive test routes on the new maps and compare arrival quality neighbourhood by neighbourhood, then you move districts over one at a time, handing each district the new map and the new coordinate reader together. You keep the old maps updated — not archived, updated — until the last district has run clean for an agreed window, because a rollback to a stale map is not a rollback. Every product question in this lesson is a version of: is the new map enough better, in the neighbourhoods our users actually drive, to pay for printing and maintaining two map sets at once?

## How it works / Formal framework

- **Prove the lift on a sample before committing to the corpus.** A public leaderboard (MTEB) is a reason to test, not to migrate. Dual-encode a stratified 1–2% sample of the corpus plus a golden set of real queries — including exact-ID/SKU lookups, long-tail and non-English queries, and unanswerable questions — and measure recall@k, MRR or nDCG per slice against labelled relevance. The migration case is the slice-level delta, not the average: a model that wins overall but loses on code, legal, or a key language regresses those users at cutover.
- **Budget the double-run, not just the re-embedding.** One-off re-embedding is tokens × price (batch APIs usually discount it) and is often the smallest line. The real costs are: double index storage for the whole overlap window; dual-write serving and write amplification; the evaluation and shadow-traffic period; engineering attention for backfill, reconciliation and cutover; and the rollback window where both indexes must keep receiving writes and deletes. Price the window in weeks, with a decommission date agreed at the start — indefinite dual-index is how storage bills and confusion compound.
- **Quality gates are go/no-go per slice, pre-registered.** Before backfill starts, write down the gates: completeness parity (every document present in the new index at the same source revision, deletes and ACL changes included), golden-set recall@k/MRR with no key slice regressing beyond an agreed margin, shadow-traffic top-k overlap with divergence inspection, freshness lag, p95 latency, and cost per query. A gate that can be renegotiated after the numbers arrive is not a gate.
- **Thresholds do not transfer — recalibrate as a launch task.** Cosine thresholds are properties of (model, preprocessing, corpus, metric), not constants. A threshold tuned on the old model silently merges everything or misses most matches on the new one; the same applies to hybrid-fusion weights and semantic-cache thresholds. Budget labelled-pair calibration per model, prefer rank-based gates (top-k, margin over the k+1 result) where possible, and flush or version the semantic cache at cutover so old-space answers cannot leak into new-space traffic.
- **Cutover moves encoder + index together, pinned per user.** Gradual rollout (for example 5% → 50% → 100%, or tenant by tenant) only works if each request is pinned to one **generation** — model, dimension, chunking version, prefix/input-type contract, metric, normalisation — for its whole lifetime. Switching the index without the query encoder (or the reverse) is split-brain: results look plausible and are wrong. Per-user or per-tenant pinning also makes quality dashboards attributable during the canary.
- **Rollback is a product commitment with triggers and an expiry.** Rollback is only real while the old index keeps receiving writes and deletes, or a replayable change log exists. Pre-commit the triggers (slice recall drop, freshness lag, error/latency budget), the decision owner, and the date the old index is decommissioned. After that date there is no rollback, only a new migration — say so in the launch plan.
- **Know the exceptions before promising a timeline.** Two designed exceptions can avoid full re-embedding: **shared-space model families** (for example Voyage-4 large/base/lite/nano, documented as interchangeable in one space, enabling a large model for documents and a lite model for queries) and **Matryoshka truncation** (MRL-trained models whose vectors can be shortened to a supported dimension with graceful loss — still a new index/column, but no re-embedding if full vectors were retained). Both are vendor-designed compatibility, not general properties; verify the claim for your exact model pair, and note supported dimensions are a discrete menu, not any number you like. Adapter/rotation tricks that map one space into another exist but need a hard recall gate and a fallback to full re-embedding.
- **Communicate like a launch, because it is one.** Freeze windows for chunking or corpus changes during backfill (migrate one variable at a time or regressions cannot be attributed), customer-facing notes if result ordering will visibly change, support briefing on the canary cohorts, and a named owner for the go/no-go at each step. Source text retention is a product requirement, not an engineering detail: old vectors cannot be converted back to text, so without retained source chunks and preprocessing config, re-embedding is impossible and only re-ingestion remains.

$$ \text{re-embed cost} = \text{tokens} \times p_{\text{token}} \qquad \text{storage} = N \times d \times \text{bytes} \times (1 + \text{ANN overhead}) $$

$$ \text{double-run cost} = (\text{storage}_{\text{old}} + \text{storage}_{\text{new}} + \text{dual-write serving}) \times \text{window weeks} + \text{eval} + \text{eng time} $$

## Diagram

```text
Decision: sample dual-encode -> slice-level lift? --no--> stay / retest later
   | yes: gates + budget + decommission date pre-registered
   v
Dual-write (insert/update/delete/ACL) -> [Old index] serves live traffic
                                      -> [New index] backfill + catch-up
   | completeness parity + golden-set + shadow gates pass per slice
   v
Canary 5% -> 50% -> 100%  (query encoder + index pinned per user)
   | guardrails hold for rollback window        | trigger fires
   v                                             v
Decommission old index on agreed date      Roll back flag to old generation
Semantic cache flushed/versioned at cutover; thresholds recalibrated
```

## Worked example

Hypothetical (illustrative numbers only): a support-knowledge product holds $N = 20$M chunks averaging 200 tokens. A new model promises better recall at $d = 3{,}072$ vs the old $1{,}536$. Sample first: dual-encoding a stratified 1% sample (200k chunks) and scoring 800 golden queries shows recall@10 up 84% → 86% overall, but down 3 points on non-English slices — the average says migrate, the slice gate says not yet, or migrate with hybrid routing for that slice. Storage maths: old index raw vectors $20\text{M} \times 1536 \times 2$ bytes (FP16) $= 61$ GB, roughly 90 GB with ANN overhead; new index double that, about 180 GB indexed; the overlap window carries ~270 GB before replicas. Re-embedding tokens: $20\text{M} \times 200 = 4$B tokens; at a hypothetical \$0.02 per million tokens that is \$80 one-off — negligible, which is exactly why quoting re-embedding price as "the migration cost" misleads stakeholders. The double-run is the bill: if indexed storage plus dual-write serving runs a hypothetical \$1,900/month extra and the plan is 3 weeks backfill-and-shadow plus a 2-week rollback window, the overlap costs about \$2,400 plus evaluation labelling and roughly two engineer-weeks. Matryoshka check: if the new model truncated to $d = 1{,}024$ retains 85.7% recall vs 86% full on the golden set, new-index storage falls to one-third of full dimension and the slice loss may shrink — evaluate truncated sizes before paying for full dimension. Decision the PM writes down: migrate only if the non-English slice is fixed or routed, gates and rollback triggers are pre-registered, canary cohorts are pinned per tenant, thresholds and the semantic cache are recalibrated/flushed at cutover, and the old index decommissions on a named date two weeks after 100%.

## Failure modes

- **Leaderboard-led migration:** paying a double-run for an MTEB gain that does not survive contact with your corpus, languages, or exact-ID queries.
- **Average-only gates:** overall recall up, a key slice quietly regressing, discovered by the customers in that slice.
- **Threshold copy-paste:** carrying cosine, fusion, or semantic-cache thresholds across models; results degrade silently because nothing errors.
- **Split-brain cutover:** index switched, query encoder not (or per-request mixing), producing plausible-looking wrong neighbours.
- **Stale rollback:** old index kept but not dual-written, so "rollback" restores last month's corpus and resurrects deleted documents — a privacy incident, not a safety net.
- **Indefinite overlap:** no decommission date, dual-write becomes permanent architecture and every future change costs twice.
- **Bundled variables:** changing chunking, corpus, and model in one migration, making every regression unattributable.
- **Missing source text:** discovering at migration time that only vectors were retained, so the corpus must be re-ingested from scratch — if it still exists.

## Decision table

| Situation | Product call | Why |
|---|---|---|
| Sample lift real, all key slices pass | Migrate: dual-index, canary, dated decommission | Lift proven where users actually query |
| Average lift, one key slice regresses | Delay, route that slice, or pick another model | Cutover would knowingly regress those users |
| Shared-space family upgrade (vendor-documented) | Verify compatibility, may skip re-embedding | Designed exception, not a general property |
| MRL model, storage-bound | Evaluate truncated dimension on golden set | Often near-full recall at a fraction of storage |
| No retained source text/chunks | Re-ingestion project first; migration second | Vectors cannot be converted back to text |
| Vendor deprecates old model | Migration is forced: negotiate window, start sample now | Timeline is theirs; gates still yours |

## Sources

- Seed trigger: Chandra Sekhar, 2026-12-29, https://lnkd.in/p/djW7Cy4v — migrate OpenAI embeddings without disruption; Capgemini interview attribution is author-claimed and unverified; handbook promotion flagged. Earlier near-verbatim template post by the same author (copy-cluster A, promo-flagged): https://www.linkedin.com/posts/v-chandra-sekhar_ai-engineer-interview-question-where-most-activity-7464864159243874304-wpkD
- Primary: Azure AI Search, embedding model migration best practices — separate target index preferred, vector field dimensions immutable after creation, changing a vectorizer does not regenerate indexed vectors. https://docs.microsoft.com.mcas.ms/en-us/azure/search/vector-search-how-to-migrate-embedding-models
- Primary: Voyage AI embeddings — Voyage-4 shared embedding space and interchangeability, Matryoshka output dimensions. https://docs.voyageai.com/docs/embeddings ; MongoDB on shared spaces: https://www.mongodb.com/company/blog/technical/moe-shared-embedding-spaces-how-voyage-4-scales-smarter
- Primary: OpenAI embeddings API — text-embedding-3 dimensions shortening. https://platform.openai.com/docs/api-reference/embeddings ; Cohere Embed v4 Matryoshka dimensions and input_type contract: https://docs.cohere.com/changelog/embed-multimodal-v4
- Primary (store primitives, detail in the engineering companion): Pinecone https://docs.pinecone.io/guides/search/integrated-embedding ; Weaviate https://docs.weaviate.io/weaviate/tutorials/vectorizer-migration ; Qdrant https://qdrant.tech/documentation/tutorials-operations/embedding-model-migration/ ; pgvector https://github.com/pgvector/pgvector/
- Measured threshold non-portability (small synthetic set, labelled as such): https://www.aicassindra.com/blogs/llm/embedding_similarity_threshold_calibration.html
- Cross-site companions: engineering runbook, https://atharvagondkar.github.io/ai-engineering-syllabus/0555-embedding-migration-runbook-in-code-dual-write-backfill-reconciliation-alias-swap-and-rollback.html ; system-design treatment, https://atharvagondkar.github.io/system-design-syllabus/0301-embedding-pipeline-design-and-re-embedding-migrations.html ; interview question (reported-claimed provenance), https://atharvagondkar.github.io/ai-interview-questions/0063-embedding-model-migration.html
