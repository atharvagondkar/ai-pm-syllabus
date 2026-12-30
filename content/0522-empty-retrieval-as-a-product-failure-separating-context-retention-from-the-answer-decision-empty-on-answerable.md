---
title: 'Empty retrieval as a product failure: separating context retention from the answer decision — empty-on-answerable metrics, completeness vs noise and calibrated-score diligence'
group: Latest — Dec 2026 update
order: 522
---
# Empty retrieval as a product failure: separating context retention from the answer decision — empty-on-answerable metrics, completeness vs noise and calibrated-score diligence

> RAG product policy · AI PM

## Definition

**Empty retrieval** is the user-visible outcome where a retrieval-augmented product returns no context — and therefore no grounded answer, or a generic refusal — even though the knowledge base contains a document that answers the question. It is distinct from an **honest abstention**, where the corpus genuinely lacks the answer and the product says so, clarifies, or escalates. The seed failure behind this lesson is precise: in an enterprise IT support copilot, retrieval found the right document, a cross-encoder reranker ranked it first, and then a fixed relevance-score threshold deleted it because its raw score was negative — a negative raw cross-encoder score does not mean "irrelevant", it means "below that model's arbitrary zero point". The product lesson is that one threshold was doing two different jobs: deciding **what context to retain** for completeness, and deciding **whether the evidence is sufficient to answer**. Those are separate product decisions, with separate metrics, separate failure costs, and separate owners. Generic reranking trade-offs live in [Hybrid search & reranking as product trade-offs](0354-hybrid-search-reranking-as-product-trade-offs-bm25-vectors-cross-encoders.html) and threshold-abstention basics in the reranking deep dive; this lesson is the empty-on-answerable failure, its metric, and the two-decision policy that prevents it.

> Evidence note: triggered by the seed post (Nallakantham Jagadeesh, 2026-12-28, https://lnkd.in/p/dwGYV_x4) describing exactly this failure and the fix — retain Top-K by rank, then run a separate LLM context-sufficiency check. Score-semantics claims below rest on primary model documentation (Sentence Transformers, BAAI, Cohere), not on the seed post. Vendor calibration figures are vendor claims until re-validated on your corpus. Hypothetical numbers are labelled.

## Intuition

A reranker is a judge at a contest: it is good at ordering contestants, but the number it writes on the scorecard is in its own private units. Treating that number as a pass mark — "below zero, disqualified" — assumes the units mean something absolute. For widely used cross-encoders they do not: the raw score is an unbounded logit, roughly in the range −10 to +10 for MS MARCO models, and squashing it through a sigmoid only changes the scale, not the meaning. A document can be the best of fifty candidates, the only one that answers the question, and still score −0.4. Deleting it does not make the product safer; it converts a correct answer into a silent failure that looks, in every dashboard that only tracks "answers given", like nothing happened. The safety decision users actually care about — "do we have enough evidence to answer, or should we abstain, clarify, or hand off?" — deserves its own explicit gate, measured on its own labelled data, instead of being smuggled into a context filter.

## How it works / Formal framework

- **Two decisions, two gates.** Gate 1, *retention*: which chunks enter the context window. Default to Top-K by reranker rank (K set by token budget and completeness needs), because rank is the signal the reranker is actually trained to produce. Gate 2, *answering*: given the retained context, is the evidence sufficient to answer, or should the product abstain, ask a clarifying question, or escalate to a human? Gate 2 can use a calibrated score, an LLM sufficiency check, citation-coverage rules, or a risk-tiered combination — but it is evaluated as a classification decision with its own precision and recall, not as a side effect of filtering. Conflating the gates is the bug: a strict Gate 1 destroys completeness before Gate 2 ever sees the evidence.
- **Score semantics the PM must be able to state.** A cross-encoder emits a raw logit $z$; an optional sigmoid maps it to $(0,1)$ without changing the ranking, because the sigmoid is monotonic. The decision "raw score above 0" and "sigmoid score above 0.5" are the *same* decision. Neither is a probability of relevance unless someone calibrated it on labelled data resembling yours. Some vendor rerankers now claim calibrated probabilities (Cohere Rerank 5: "0.7 means a 70% chance the document is useful", with vendor-measured calibration error around 0.06); older or other vendor scores are normalised ranking scores with no probability meaning, and some vendors do not document the semantics at all. A threshold copied from a tutorial, a blog post, or a previous model version is therefore not a policy — it is an unlabelled assumption.
- **The metric that catches this failure: empty-on-answerable rate.** On a golden set of questions your corpus can answer, measure the fraction where the pipeline delivers zero retained chunks (or zero chunks containing the needed fact) to the generator. Pair it with **false-abstention rate** (answerable questions the product refused) and **abstention precision** on genuinely unanswerable questions (refusals that were correct). A product can have excellent Recall@K and MRR and still fail users if the filter stage deletes the recalled, top-ranked document — so the filter is its own stage in the evaluation funnel: embedding recall, chunking adequacy, ranking quality, *filtering retention*, context completeness, generation faithfulness.
- **Completeness vs noise is priced, not vibes.** Retaining more context raises the chance all needed facts are present (completeness) and raises token cost, latency, and the chance an irrelevant chunk misleads the generator (noise). The right K and the right abstention bar differ by surface: an internal IT copilot with a human fallback can fail open (show Top-K, answer with citations, offer escalation), while a regulated advice surface may fail closed (abstain unless evidence clears a validated bar). That risk-tier choice is a product decision to write down, not a default inherited from a score scale.
- **Calibrated-score diligence.** Before building policy on a vendor's "calibrated" claim, demand: calibration measured on whose judgements, in which domains, with what error (ECE or reliability bins), and does it hold per query type on *your* golden set? The validation is cheap: bucket your labelled query–document pairs by score (0.5–0.6, 0.6–0.7, …) and compare the observed useful-rate in each bucket with the claimed probability. If the 0.7 bucket is useful only 45% of the time on your corpus, your threshold policy must use 45%, whatever the vendor measured elsewhere. Re-validate on every model-version change; thresholds do not survive version boundaries.
- **Slice before you celebrate.** Empty-on-answerable and false abstention concentrate in slices: short keyword queries, new product areas, recently updated documents, minority languages, long-tail intents. Aggregate metrics hide the exact users the copilot was built for. Report the filter-stage metrics per query type and per corpus segment, with the same seriousness as overall answer quality.

$$ \sigma(z) = \frac{1}{1 + e^{-z}} \qquad \sigma(0) = 0.5 \qquad \text{raw threshold } 0 \;\equiv\; \text{sigmoid threshold } 0.5 $$

$$ \text{empty-on-answerable} = \frac{\#\{\text{answerable queries with zero retained evidence chunks}\}}{\#\{\text{answerable queries}\}} $$

$$ \text{expected cost of policy} = P(\text{false abstention}) \cdot C_{\text{unanswered}} + P(\text{answer on weak evidence}) \cdot C_{\text{wrong answer}} + \text{token and latency cost} $$

## Diagram

```text
User question
  |
  v
Retrieve candidates (recall ceiling set here)
  |
  v
Rerank by cross-encoder score (rank is the trustworthy signal)
  |
  +-- GATE 1: retention = Top-K by rank (completeness)
  |     [old bug: fixed score threshold here deleted rank-1 doc]
  |
  v
Retained context (K chunks, citations attached)
  |
  +-- GATE 2: evidence sufficient to answer?
  |     yes -> answer with citations
  |     no  -> abstain / clarify / escalate (measured, honest)
  |
  v
Log both gates separately: empty-on-answerable, false abstention
```

## Worked example

Hypothetical worked example (illustrative numbers only): an IT support copilot golden set has 1,000 answerable questions and 200 genuinely unanswerable ones. Retrieval plus reranking puts an answer-bearing chunk in the Top-5 for 920 of the 1,000 answerable questions (92% — the ranking stage is healthy). The team then applies a fixed raw-score threshold of 0 inherited from a tutorial. Because many correct-but-unusually-phrased tickets score slightly negative, the filter empties the context for 140 answerable questions and strips the answer chunk from 60 more: empty-on-answerable is 14%, and only 720 of 1,000 answerable questions (72%) reach the generator with evidence — a 20-point product-quality loss that Recall@K and MRR dashboards never show, because both were measured before the filter. Switching to Top-5 retention plus a separate sufficiency gate restores evidence delivery to 920; the sufficiency gate then correctly abstains on 170 of 200 unanswerable questions (85% abstention recall) while falsely abstaining on 30 answerable ones (3% false abstention). The trade the PM now owns explicitly: 30 avoidable refusals and some extra context tokens, versus 140 silent empty failures and the hallucination exposure of answering the 30 unanswerable questions the gate missed. Note the score-distribution point inside the example: a rank-1 chunk at raw score −0.4 has sigmoid score $\sigma(-0.4) \approx 0.40$; a "0.5 threshold" and a "0 threshold" delete it identically. The number changed costume, not meaning.

## Failure modes

- **Silent empty:** the filter deletes rank-1 evidence; users see a refusal or a generic answer, dashboards see a healthy reranker. The most dangerous failure because nothing alarms.
- **Threshold by folklore:** copying 0, 0.5, or 0.8 from a tutorial or another team's model; the scale, activation, and corpus differ, so the decision differs.
- **Probability cosplay:** treating a sigmoid output or a normalised vendor score as "70% relevant" without local calibration evidence.
- **One-gate design:** using context filtering as the abstention mechanism, so completeness and safety cannot be tuned or measured independently.
- **Aggregate-only reporting:** empty-on-answerable concentrated in new-product or short-query slices while the headline metric looks fine.
- **Version-change amnesia:** upgrading the reranker (or its activation) and keeping the old threshold, silently changing the product's refusal behaviour.
- **Abstention without a path:** refusing with no clarifying question, no escalation, and no logging of what evidence was missing — honest but useless.

## Decision table

| Decision | Fail-open (Top-K + sufficiency gate) | Fail-closed (validated score bar) | Watch-out |
|---|---|---|---|
| Retention | Top-K by rank, completeness first | Only chunks clearing a locally calibrated bar | Rank is trained signal; raw score is not a grade |
| Answer gate | Separate sufficiency check, abstain/clarify/escalate | Same bar doubles as answer gate | Measure abstention precision/recall separately |
| Best surface | Internal copilot, human fallback exists | Regulated advice, wrong answer very costly | Write the risk tier down per surface |
| Headline metric | Empty-on-answerable + false abstention | Wrong-answer rate on weak evidence | Both need answerable + unanswerable golden sets |
| Vendor claim | Validate calibration in local score buckets | Same, plus contractual model-change notice | Vendor ECE is measured on vendor judgements |
| On model upgrade | Re-derive gate on golden set before rollout | Re-derive bar; never carry threshold across versions | Activation change alone invalidates the number |

## Sources

- Seed trigger: Nallakantham Jagadeesh, 2026-12-28, https://lnkd.in/p/dwGYV_x4 — enterprise IT support copilot, fixed threshold deleted the top-ranked correct document, fix was Top-K retention plus LLM context-sufficiency check. Practitioner account, author claims unverified.
- Primary: Sentence Transformers CrossEncoder docs — activation is configurable; MS MARCO models return raw logits roughly in −10 to 10 unless a sigmoid activation is forced, and sigmoid does not affect ranking. https://www.sbert.net/docs/cross_encoder/pretrained_models.html and https://www.sbert.net/docs/package_reference/cross_encoder/model.html
- Primary: BAAI bge-reranker-v2-m3 model card — raw score can be negative (example −5.652); sigmoid mapping only with `normalize=True`; no probability claim. https://huggingface.co/BAAI/bge-reranker-v2-m3/blob/main/README.md
- Primary (vendor claim): Cohere Rerank 5 — calibrated relevance scores, "0.7 means 70% chance useful", vendor-measured ECE ≈ 0.06; validate locally before trusting. https://cohere.com/blog/rerank-5 and https://docs.cohere.com/docs/rerank
- Primary: Cohere reranking best practices — pre-v5 scores are query-dependent normalised ranking scores, not probabilities; borderline-pair recipe for a reference threshold. https://docs.cohere.com/docs/reranking-best-practices
- Creator corroboration, author claims unverified: Pouya Ataei, cross-encoders for ranking not thresholding, https://www.linkedin.com/posts/pouya-ataei-ph-d-bb1254ba_ive-spent-a-lot-of-time-lately-tweaking-activity-7412399003973074946-62DG ; Ashwin Sharan on validating calibrated scores on your own corpus, https://www.linkedin.com/posts/ashwin-sharan_rag-informationretrieval-llm-activity-7518914894662930432-PGzi
- Cross-site companions: engineering mechanism in the AI Engineering syllabus, https://atharvagondkar.github.io/ai-engineering-syllabus/0553-cross-encoder-score-semantics-and-threshold-calibration-raw-logits-sigmoid-vendor-calibrated-scores.html ; architecture in System Design, https://atharvagondkar.github.io/system-design-syllabus/0534-reranker-thresholding-as-versioned-config-score-monitoring-empty-rate-alerting-fail-open-vs-fail-closed.html
