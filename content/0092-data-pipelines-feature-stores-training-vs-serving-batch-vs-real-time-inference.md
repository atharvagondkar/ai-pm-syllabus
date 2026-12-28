---
title: ML Systems: Pipelines, Feature Stores & Serving — Overview & Map
group: TRACK B — AI Product Management (core to frontier)
order: 92
---

# ML Systems: Pipelines, Feature Stores & Serving — Overview & Map

Production ML systems split into data pipelines/feature stores and training-vs-serving inference modes. Model quality behind broken pipelines or wrong inference mode is theoretical. This hub page synthesises the two halves: how data becomes trustworthy features, and how a trained model becomes a decision inside a product — in batch overnight, in near-real-time streaming, or synchronously inside a user request. The dedicated sub-pages cover each half in depth; this page gives the AI product manager the vocabulary, the arithmetic and the launch gates that connect them.

## Definition and intuition

An ML system is everything around the model: data ingestion, validation, feature computation, training, evaluation, deployment, serving, monitoring and feedback logging. The model itself — the learned weights — is often the smallest part. Sculley et al.'s "hidden technical debt" argument is that ML systems accumulate debt in data dependencies, pipeline glue and configuration far faster than in model code, and that debt, not algorithm choice, is what makes systems brittle.

The intuition is a factory with two clocks. The training clock ticks slowly: data accumulates, features are computed over history, a model is fitted and evaluated offline. The serving clock ticks at product speed: a payment must be scored in milliseconds, a credit limit refreshed nightly, a recommendation rendered before the page loads. Most production failures are clock mismatches — a feature computed one way in training and another way in serving, a label that arrives weeks after the prediction it should judge, a "real-time" model fed by a batch pipeline that silently stopped. Feature stores exist to make the two clocks read the same feature definitions; inference-mode choices exist to match decision latency to the value of freshness.

## The map

| Sub-topic | Dedicated page | One-line essence |
| --- | --- | --- |
| Data Pipelines & Feature Stores | [Data Pipelines & Feature Stores](0092a-data-pipelines-and-feature-stores.html) | Contracts, point-in-time joins, parity, freshness |
| Training vs Serving; Batch vs Real-Time | [Training vs Serving; Batch vs Real-Time](0092b-training-vs-serving-batch-vs-real-time-inference.html) | Latency budgets, unit cost, fallback, deployment |

## Formal theory: features, leakage and latency

**Features as functions of history.** A feature is a function $x_j = \phi_j(\text{events up to time } t)$ evaluated for an entity (customer, card, merchant) at decision time $t$. The defining correctness rule is point-in-time correctness: training examples must use only information available at the moment the decision would have been made. If a feature accidentally includes the future — for example "chargebacks in the 30 days after this transaction" when training a fraud model — the model learns from leakage and offline metrics flatter it. Formally, for a training row with decision time $t_i$ and label $y_i$ observed later, every feature must satisfy $\text{event\_time} \leq t_i$, and the join that builds training data must enforce that inequality, not rely on analyst discipline.

**Training–serving skew.** Skew is any distribution difference between training inputs $P_{train}(x)$ and serving inputs $P_{serve}(x)$ caused by implementation rather than genuine drift: different code paths computing "average transaction amount", a null handled as zero offline but as missing online, a timezone shift in a daily aggregate. The defence is a single feature definition materialised to both an offline store (for training) and an online store (for low-latency lookup), plus parity tests that replay serving-time feature values against offline recomputation and alert on divergence.

**Freshness and staleness.** Each feature has a freshness requirement: the maximum age of the underlying event it may reflect. If events arrive as a stream and the feature is materialised every $\Delta$ minutes, expected staleness is roughly $\Delta/2$ plus processing lag. The product question is the value decay of freshness: how much decision quality is lost per hour of staleness, which can be measured by backtesting the model with artificially aged features.

**Latency budgets.** End-to-end latency decomposes additively:

$$ L_{total} = L_{network} + L_{feature\_fetch} + L_{model} + L_{postprocess} + L_{logging} $$

Each term should be budgeted at p99, not the mean, because tail latency is what users and payment schemes experience. If authorisation allows 100 ms for the fraud check and feature fetch p99 is 60 ms, the model itself gets perhaps 20 ms — which immediately constrains model size, feature count and whether a large language model can sit in the path at all.

**Unit cost.** Serving cost per decision is approximately

$$ C_{decision} = C_{compute} + C_{feature\_reads} + C_{storage\_amortised} + C_{egress} $$

Batch inference amortises compute over large jobs and reads features sequentially; online inference pays for always-on capacity sized to peak traffic. The ratio is often 10–100x per prediction, which is why "real-time everything" is a budget decision disguised as an architecture preference.

## Worked example (hypothetical)

Consider a hypothetical payments company scoring 2 million card transactions per day for fraud. Option A is batch: transactions are scored every 15 minutes in a warehouse job costing a hypothetical \$0.0002 per transaction, or $2{,}000{,}000 \times \$0.0002 = \$400$ per day. But a stolen card can be drained within minutes, so batch scoring only supports after-the-fact alerts. Option B is real-time scoring inside authorisation at \$0.002 per transaction once always-on capacity, feature-store reads and redundancy are counted: $2{,}000{,}000 \times \$0.002 = \$4{,}000$ per day, an extra \$3,600 daily or about \$1.31 million per year.

Is it worth it? Suppose, hypothetically, real-time blocking prevents fraud losses of \$6,000 per day that batch alerts would miss, but false declines at the chosen threshold block 0.05% of genuine transactions: $2{,}000{,}000 \times 0.0005 = 1{,}000$ declined genuine purchases daily. If each false decline costs \$2 in lost margin and support contacts, that is \$2,000 per day. Net benefit: $\$6{,}000 - \$2{,}000 - \$3{,}600 = \$400$ per day — positive but thin, and sensitive to every assumption. If fresher velocity features improve detection so prevented losses rise to \$8,000, the case strengthens; if traffic doubles while fraud stays flat, unit economics flip. The PM lesson is that inference mode is justified by a freshness-value calculation like this, revisited as volumes and fraud patterns move — and that a hybrid (real-time rules plus a lightweight model in-path, heavy model in near-real-time rescoring) often dominates both pure options.

## Comparison: inference modes

| Dimension | Batch | Near-real-time / streaming | Online (synchronous) |
| --- | --- | --- | --- |
| Decision timing | Minutes to daily, scheduled | Seconds after event | Inside the user request |
| Latency budget | Hours acceptable | Seconds to minutes | Milliseconds, p99-bound |
| Unit cost | Lowest, amortised | Medium | Highest, peak-provisioned |
| Feature freshness | As of last run | Near-current aggregates | Current, via online store |
| Typical fintech use | Collections ranking, statements, limit reviews | Fraud rescoring, alerts, balance nudges | Authorisation scoring, checkout risk, login risk |
| Failure impact | Stale scores, delayed jobs | Lagging alerts, duplicate events | Blocked or unprotected transactions |
| Fallback design | Previous run's scores | Queue and replay | Cached score, rules, fail-open vs fail-closed |

## How to choose and sequence

Default batch, earn real-time with freshness value; gate launches on pipeline parity, p99 latency, fallback and decision logging. Concretely: start every new model in batch or shadow mode, where predictions are logged but not acted on, and measure both quality and the value of acting sooner. Promote to streaming or online only when the freshness-value arithmetic clears the added unit cost and operational burden. Before any launch, require four gates. First, data contracts: schema, nullability, freshness SLA and owner for every input, with validation that fails loudly. Second, point-in-time correctness proven by leakage tests and training–serving parity checks. Third, a latency budget verified at p99 under peak load, including feature fetch. Fourth, a fallback policy decided in advance — for payments, whether a model timeout fails open (approve, risk fraud) or fails closed (decline, risk customers) is a business and regulatory choice that must never be improvised during an incident. Log every decision with model version, feature values and threshold so outcomes can be joined back for evaluation and dispute handling.

## Failure modes

- **Label leakage:** a feature encodes the outcome, offline AUC looks superb, production performance collapses. Defence: point-in-time joins, leakage review of every feature's event-time semantics.
- **Training–serving skew:** offline and online feature code diverge after a "small" change. Defence: one definition in a feature store, parity replay tests in CI and production.
- **Silent pipeline failure:** a source table stops updating; the model scores on stale features and nobody notices because predictions still flow. Defence: freshness monitors on inputs and feature distributions, alerting on age, not just job success.
- **Feedback loops:** the model's decisions shape future training data — declined transactions never reveal whether they were fraud. Defence: log propensities and thresholds, use reject-inference or exploration where lawful, and evaluate on delayed labels honestly.
- **Tail-latency blowup:** p50 looks fine while p99 breaches the authorisation timeout at peak. Defence: load-test at peak multiples, budget every component, set timeouts with a designed fallback.
- **Schema and contract drift:** an upstream team renames a field or changes units (paise to rupees, cents to dollars). Defence: versioned data contracts with breaking-change process and validation at ingestion.
- **Cost creep:** online capacity provisioned for peak sits idle, or feature reads multiply per request. Defence: unit-cost dashboards per thousand decisions, reviewed like any other COGS line.

## Interview follow-ups

**1. What is a feature store, and when do you not need one?** It is the system that defines features once and materialises them to offline storage for training and an online store for serving, enforcing point-in-time correctness and parity. A single batch model with one team may not need one; multiple models sharing features, or any online model, usually justify it.

**2. How do you detect training–serving skew?** Replay: log feature values at serving time, recompute them offline for the same entity and timestamp, and compare distributions and per-row differences. Also monitor serving feature distributions against training distributions continuously.

**3. Batch or real-time for a churn model?** Batch, almost always: the intervention (an offer, a call) operates on a daily cadence, so minute-level freshness has near-zero value while online serving multiplies cost. Earn real-time only where the decision itself is synchronous or freshness decay is measured to be steep.

**4. Your fraud model times out during peak. Fail open or closed?** It depends on loss asymmetry and scheme rules: typically fail open with conservative rules and velocity caps for low-value transactions, fail closed or step up authentication for high-value or anomalous ones. The key is a pre-agreed, tiered policy, not a single global choice.

## Cheat sheet

- ML system = pipelines + features + model + serving + monitoring + decision logging; the model is the small part.
- Point-in-time correctness: features may use only events with $\text{event\_time} \leq t_{decision}$; leakage inflates offline metrics.
- Feature store: one definition, offline + online materialisation, parity and freshness guarantees.
- Default to batch; promote to streaming/online only when freshness value exceeds unit-cost increase.
- Budget latency at p99 across network, feature fetch, model, post-processing and logging.
- Decide fail-open vs fail-closed, and the fallback score, before launch — tiered by transaction value and risk.
- Monitor input freshness and feature distributions, not just job success and model AUC.
- Log model version, features, score and threshold for every decision; join outcomes back for honest evaluation.

## Sources

- Sculley et al., Hidden Technical Debt in ML Systems (2015): [https://papers.nips.cc/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html](https://papers.nips.cc/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html)
- Feast feature store documentation: [https://docs.feast.dev/](https://docs.feast.dev/)
- Google, Rules of Machine Learning: [https://developers.google.com/machine-learning/guides/rules-of-ml](https://developers.google.com/machine-learning/guides/rules-of-ml)
