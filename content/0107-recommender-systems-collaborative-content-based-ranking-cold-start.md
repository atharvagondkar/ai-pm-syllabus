---
title: recommender systems (collaborative/content-based, ranking, cold start)
group: TRACK B — AI Product Management (core to frontier)
order: 107
---
# recommender systems (collaborative/content-based, ranking, cold start)

> B2. Deep learning, NLP, vision, speech foundations [P1/L1–L2]

## Definition

Recommender systems select and order items for a user from a catalogue too large to browse. Collaborative filtering predicts from behaviour patterns: users who liked similar items, or matrix factorisation learning user/item embeddings whose dot product predicts affinity. Content-based filtering recommends items similar in attributes to what the user engaged with. Modern systems are hybrid multi-stage pipelines: candidate generation (retrieval from millions to hundreds via embeddings, rules, popularity), ranking (a model scoring candidates for predicted engagement/value), and re-ranking/business rules (diversity, freshness, policy, deduplication). Cold start is the problem of recommending for new users or new items with no interaction history.

## Intuition

Recommendations are predictions under feedback loops: what you show determines what gets clicked, which becomes training data justifying showing it more. Optimising clicks alone manufactures clickbait and filter bubbles; the PM must define the value being maximised — long-term retention, revenue, satisfaction, diversity of exposure — and encode it in ranking objectives and guardrail metrics. Position bias (top items get clicks because they are top) contaminates labels; exploration (occasionally showing uncertain items) is the price of learning, formalised by bandit algorithms.

## How it works

Candidate generation sources: collaborative embeddings (two-tower models: user tower and item tower trained contrastively), content similarity, popularity/trending, social graph, rules (new releases, editorial). Ranking model: gradient boosting or deep networks over user features, item features, context (time, device) and cross features, predicting multiple objectives (click, dwell, purchase, hide/report) combined into a value score with explicit weights — those weights are product policy. Training data: logged impressions with position-bias correction, negative sampling, and care about feedback loops (popularity amplification).

Cold start solutions: new user — onboarding preference picks, popularity/context defaults, rapid learning from first interactions, demographic/locale priors used carefully; new item — content features/embeddings, exploration budget guaranteeing initial impressions, creator/seller quality signals. Evaluation: offline recall@k/NDCG on held-out interactions (biased by logging policy), online A/B on retention/revenue/session quality, interleaving for sensitive ranking comparisons, and long-term holdouts to detect ecosystem effects.

Diversity and serendipity: maximal marginal relevance re-ranking, category caps, freshness boosts; measure catalogue coverage and concentration (what share of impressions goes to top 1% items).

## Diagram

```text
        [User + item signals]
            |
            v
        [Candidate generation]
            |
            v
        [Ranking model scores]
            |
            v
        [Cold-start fallback rules]
            |
            v
        [Feedback loop retrains]
```

## Worked example (hypothetical)

Hypothetical: a commerce home feed, 2,000,000 items, 800,000 daily users. Retrieval: two-tower embeddings plus popularity and recent-category rules produce 600 candidates; ranker predicts purchase probability and click probability, value score = 10×P(purchase) + 1×P(click) − 5×P(hide); re-ranking caps same-category items at 3 per screen. Cold start: new items get exploration impressions to matched audiences until 200 impressions or confidence threshold. A/B results (hypothetical): conversion +4.2%, hide rate −11%, catalogue coverage up from 18% to 27% of items receiving weekly impressions. Guardrail watch: seller concentration — top 100 sellers' impression share capped by policy to keep marketplace health. The weights in the value score were debated as product strategy, not left as model defaults.

## Comparisons & trade-offs

| Approach | Strength | Weakness |
|---|---|---|
| Collaborative filtering | Discovers taste beyond attributes | Cold start; popularity bias |
| Content-based | Works for new items; explainable | Filter bubble; attribute quality bound |
| Two-tower embeddings | Scalable retrieval, hybrid signals | Needs interaction data + infra |
| Popularity baseline | Strong cold-start default | No personalisation; rich-get-richer |
| Bandit exploration | Learns while serving | Short-term cost; complexity |

## Failure modes & traps

- Optimising CTR into clickbait; no long-term value or satisfaction objective.
- Feedback loops amplifying popularity until catalogue coverage collapses.
- Position bias treated as preference in training labels.
- Cold-start neglect: new users/items get generic or empty experiences and churn.
- Offline metrics improving while online retention falls (logging-policy bias).
- No diversity/policy layer: repetitive, unsafe or non-compliant items ranked purely by predicted engagement.

## Interview follow-ups

**Q: How do you design a recommender for a new product?** A: Start with popularity/content rules and good instrumentation, define the value objective and guardrails, add collaborative retrieval as interaction data grows, then a ranker with explicit multi-objective weights, exploration for cold start, and A/B evaluation on retention/revenue.

**Q: How do you handle cold start?** A: New users: onboarding signals, context/popularity defaults, fast adaptation. New items: content embeddings plus guaranteed exploration impressions to relevant audiences. Measure cold-start cohort retention separately.

**Q: Clicks up, retention down. Diagnosis?** A: Objective misspecification — ranker optimising clickbait; check hide/report rates, dwell quality, diversity and long-term holdouts; reweight value score toward downstream satisfaction and add quality signals.

**Q: How do you evaluate ranking changes?** A: Offline NDCG/recall for screening, interleaving for sensitivity, A/B for business outcomes with guardrails, long-term holdouts for ecosystem effects. Offline alone is biased by the logging policy.

Marketplace and media recommenders also carry ecosystem responsibilities: seller/creator fairness, exposure diversity, and policy enforcement for prohibited or low-quality items. Instrument impression share by supplier tier, new-creator survival, and user-level diversity, and treat breaches as guardrail incidents rather than ranking side-effects. Finally, give users controls — hide, see less, reset history, why-am-I-seeing-this — both because regulation increasingly expects explainability and because explicit negative feedback is high-quality training signal that implicit clicks cannot supply.

## Cheat sheet

- Pipeline: candidate generation → ranking (multi-objective value score) → re-ranking rules.
- Collaborative = behaviour patterns; content-based = attributes; hybrid wins.
- Cold start: onboarding/popularity for users, content + exploration for items.
- Value-score weights are product policy; clicks alone manufacture clickbait.
- Watch feedback loops, position bias, coverage and concentration.
