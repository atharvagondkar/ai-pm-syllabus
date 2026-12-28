---
title: Recommender Systems — Overview & Map
group: TRACK B — AI Product Management (core to frontier)
order: 107
---

# Recommender Systems — Overview & Map

Recommenders split into collaborative/content/hybrid foundations and ranking/cold-start/evaluation, because signal architecture and attention-allocation governance are distinct crafts.

## The map

| Sub-topic | Dedicated page | One-line essence |
| --- | --- | --- |
| Collaborative, Content-Based & Hybrid | [Collaborative, Content-Based & Hybrid](0107a-recommender-systems-collaborative-content-hybrid.html) | MF, content profiles, candidate cascade, feedback loops |
| Ranking, Cold Start & Evaluation | [Ranking, Cold Start & Evaluation](0107b-recommender-ranking-cold-start-evaluation.html) | Multi-objective ranking, exploration, online retention |

## Definition and intuition

A recommender system is a decision system that, for a user in a context, selects and orders a small set of items from a catalogue far too large to inspect, so as to maximise long-term value for the user and the platform subject to policy constraints. The catalogue may be videos, merchants, card offers, loans, insurance add-ons, savings nudges, or help articles. The scarce resource being allocated is attention: every slot shown is a slot denied to another item, and every bad recommendation taxes trust that later recommendations need.

Three intuitions organise the field. **Collaborative filtering** says people who agreed in the past will agree again: your taste is inferred from the behaviour of similar users, without anyone needing to describe why an item is good. **Content-based filtering** says you will like items resembling items you already liked: taste is a profile over item attributes such as category, merchant, price band, or risk level. **Ranking** says prediction is not the product: even perfect estimates of click probability must be combined with diversity, freshness, fairness, revenue, risk, and user control before a slate is shown.

For an AI PM, the central mistake is treating recommendation as a pure prediction problem with one metric. A model that predicts clicks accurately can still produce a worse product if it narrows choice, promotes unsuitable financial products, amplifies popularity bias, or trains users to distrust the surface. The product question is always: what behaviour, over what horizon, for which users, under what constraints, counts as success?

## Formal theory

Let $u$ denote a user, $i$ an item, $c$ the context (device, time, location, session intent), and $r_{ui}$ an observed interaction such as a click, purchase, rating, or dwell time. The system estimates a score for candidate items and chooses an ordered slate $S$ of size $K$.

In matrix factorisation, the classic collaborative model, each user and item receives a latent vector, and the predicted preference is their dot product plus bias terms:

$$\hat{r}_{ui} = \mu + b_u + b_i + p_u^{\top} q_i$$

Here $\mu$ is the global mean, $b_u$ captures that some users rate or click more than others, $b_i$ captures item popularity, and $p_u^{\top} q_i$ captures the match between latent user taste and latent item character. Training minimises squared error over observed interactions plus regularisation that keeps vectors small:

$$\min_{p,q,b} \sum_{(u,i)\in\mathcal{O}} (r_{ui}-\hat{r}_{ui})^2 + \lambda\left(\|p_u\|^2+\|q_i\|^2+b_u^2+b_i^2\right)$$

The regularisation term is not decoration. Interaction matrices are extremely sparse: a payments app may have millions of users and thousands of offers, yet each user touches a handful. Without shrinkage, the model memorises noise; with too much, it collapses to popularity.

Content-based scoring replaces latent taste with an explicit profile. If $x_i$ is an item attribute vector and $w_u$ is the user's learned preference over attributes, then:

$$\hat{r}_{ui} = w_u^{\top} x_i \quad \text{or} \quad \text{sim}(u,i)=\frac{w_u^{\top}x_i}{\|w_u\|\,\|x_i\|}$$

Hybrid systems combine signals, for example $\hat{r}_{ui}=\alpha\,\hat{r}^{CF}_{ui}+(1-\alpha)\,\hat{r}^{CB}_{ui}$, or use one signal for candidate generation and another for ranking. Modern production systems usually follow a cascade: cheap retrieval (nearest neighbours over embeddings, rules, popularity, geography) reduces millions of items to hundreds of candidates, a richer ranking model scores those candidates with user, item, and context features, and a re-ranking layer enforces diversity, deduplication, business rules, and policy.

Ranking is multi-objective. A useful abstraction is:

$$\text{score}(u,i,c)=w_1 P(\text{click})+w_2 P(\text{convert})+w_3 P(\text{retain})-w_4 P(\text{complaint})-w_5\,\text{risk}(u,i)$$

The weights $w$ are product decisions, not purely statistical ones. Raising $w_2$ in a lending marketplace may increase disbursals while quietly increasing defaults or mis-selling complaints. Evaluation therefore needs offline metrics such as precision@K, recall@K, and NDCG, plus online experiments measuring retention, complaints, refunds, and cohort value over weeks, not only click-through rate over hours.

Cold start is the regime where $p_u$ or $q_i$ is unknown or poorly estimated: a new user, a new merchant offer, or a new product category. Content features, onboarding preferences, contextual signals, popularity priors, and controlled exploration substitute until behavioural evidence accumulates. Exploration itself can be framed as a bandit problem: exploit the current best estimate, but occasionally explore uncertain items whose information value justifies a possibly weaker immediate outcome.

## Worked example (hypothetical)

Consider a hypothetical card app recommending merchant offers. Suppose the global mean interaction rate is $\mu=0.04$, a particular user clicks offers slightly more than average ($b_u=0.01$), and a grocery cashback offer is popular ($b_i=0.03$). The user's latent vector is $p_u=(0.8,-0.2)$ and the offer's is $q_i=(0.5,0.4)$, so $p_u^{\top}q_i=0.8\times0.5+(-0.2)\times0.4=0.40-0.08=0.32$ on a normalised scale; assume a calibration factor of $0.25$ maps this to probability units, giving $0.08$. The collaborative estimate is therefore $0.04+0.01+0.03+0.08=0.16$, a 16% predicted click probability.

A content model sees that the user spends heavily on groceries and fuel, and scores this grocery offer at $0.12$. With hybrid weight $\alpha=0.6$ on collaborative filtering, the combined estimate is $0.6\times0.16+0.4\times0.12=0.096+0.048=0.144$. If the expected margin per redemption is ₹120 and redemption given click is 25%, expected gross value per impression is $0.144\times0.25\times120=₹4.32$. A competing travel offer with click probability $0.06$, redemption given click $10\%$, and margin ₹600 yields $0.06\times0.10\times600=₹3.60$. The grocery offer wins on expected value despite lower margin, and it is also more relevant to this user's routine spending. If policy caps travel promotions for users with recent late fees, the travel offer might be excluded before ranking at all: constraints precede optimisation.

## Comparisons

| Approach | Signal used | Strength | Weakness | Best first use |
| --- | --- | --- | --- | --- |
| Popularity / rules | Aggregate counts, eligibility | Simple, robust, explainable | No personalisation, reinforces incumbents | New surface, cold start fallback |
| Content-based | Item attributes vs user profile | Works for new items, interpretable | Narrow, needs good metadata, filter bubbles | Catalogues with rich attributes |
| Collaborative / MF | Behaviour of similar users | Discovers taste without metadata | Cold start, sparsity, popularity bias | Dense interaction data |
| Embedding retrieval + ranker | Learned user/item/context features | Scales, captures non-linear interactions | Data-hungry, harder to debug | Large catalogues, mature logging |
| Bandit / exploration layer | Uncertainty plus reward | Learns about new items/users | Short-term cost, needs guardrails | Cold start, rapidly changing catalogue |

## How to choose and sequence

Objective weights explicit engagement/satisfaction/retention/diversity; exploration counteracts feedback loops; online long-term experiments decide.

In practice, sequence by evidence. Start with eligibility rules and popularity within segment, because a correct, safe baseline beats a clever model trained on broken logging. Add content-based personalisation when metadata is trustworthy. Add collaborative signals once interaction density supports them, and measure coverage: what fraction of users and items receive genuinely personalised scores rather than fallbacks? Introduce exploration deliberately, with a capped share of impressions and explicit exclusion of high-risk items such as credit products for vulnerable users. Only then invest in deep ranking models, and require them to beat the simpler system on retention and complaint-adjusted value, not merely offline NDCG.

## Failure modes

- **Feedback loops:** the system shows popular items, collects more data on them, and concludes they are best; niche but valuable items never gather evidence. Counter with exploration, position-bias correction, and exposure reporting by item cohort.
- **Popularity and position bias:** items shown first get clicked because they are first. Training naively on clicks teaches the model to reproduce its own layout.
- **Filter bubbles and narrowing:** content profiles overfit past behaviour, so a user who once bought baby products is recommended them for years, or a saver is never shown investing education.
- **Unsuitable financial promotion:** optimising conversion for loans, BNPL, or insurance without suitability, affordability, and disclosure constraints creates mis-selling and regulatory risk. Eligibility and risk must be hard filters, not soft ranking penalties.
- **Cold-start unfairness:** new merchants or creators receive no exposure, so the catalogue ossifies around incumbents; new users receive generic slates and churn before personalisation begins.
- **Metric gaming:** clickbait, dark patterns, and notification spam raise short-term engagement while destroying trust and retention. Guardrail metrics must be able to veto a launch.
- **Stale or leaking features:** using post-click information to predict clicks inflates offline scores and collapses in production; stale balances or eligibility data produce recommendations users cannot act on.

## Interview follow-ups

**1. How would you recommend offers to a brand-new user with no history?**
Use context and priors: location, device, acquisition channel, onboarding answers, segment-level popularity, and content features, then explore a small, diverse slate to learn quickly. Measure time-to-first-relevant-interaction and early retention, not just first-session clicks, and avoid high-risk products until suitability signals exist.

**2. Offline NDCG improved 4% but online retention fell. What happened?**
Possibly the model optimised clicks on familiar, popular items at the expense of diversity and discovery, or offline evaluation suffered position bias and leakage. Check slate diversity, exposure concentration, complaint and hide rates, and cohort retention by user tenure; then reweight the objective toward longer-horizon outcomes.

**3. Collaborative or content-based for a new fintech marketplace?**
Content-based plus rules first, because interaction data is sparse and metadata (category, ticket size, risk, eligibility) is meaningful and auditable. Add collaborative signals as density grows, and keep eligibility and suitability as hard constraints outside the model.

**4. How do you balance revenue against user value in ranking?**
Make the trade-off explicit in the objective weights, set guardrails on complaints, refunds, defaults, and retention, and review weight changes as product decisions with experiment evidence. If revenue rises only because unsuitable users convert, that is not a win.

**5. How much exploration is right?**
Enough that new items reach a minimum evidence threshold within a useful time, capped so expected short-term loss is budgeted. Tune by catalogue churn: fast-changing catalogues need more exploration; stable, high-stakes catalogues need less, and never explore with products that could harm the user.

## Cheat sheet

- Recommender = allocate scarce attention under constraints; prediction is an input, not the product.
- MF: $\hat{r}_{ui}=\mu+b_u+b_i+p_u^{\top}q_i$; regularise because interactions are sparse.
- Content-based generalises to new items; collaborative discovers taste; hybrids cover both failure modes.
- Production shape: retrieval → ranking → re-ranking with policy, diversity, and dedup.
- Cold start: priors, content, onboarding, context, capped exploration.
- Evaluate offline with precision/recall/NDCG, decide online with retention, complaints, and cohort value.
- In fintech, eligibility, affordability, and suitability are hard filters before any optimisation.

## Sources

- Covington et al., YouTube Recommendations (2016): [https://research.google/pubs/deep-neural-networks-for-youtube-recommendations/](https://research.google/pubs/deep-neural-networks-for-youtube-recommendations/)
- Aggarwal, Recommender Systems Textbook: [https://link.springer.com/book/10.1007/978-3-319-29659-3](https://link.springer.com/book/10.1007/978-3-319-29659-3)
