---
title: Features, Feature Engineering & Leakage — Overview & Map
group: TRACK B — AI Product Management (core to frontier)
order: 85
---

# Features, Feature Engineering & Leakage — Overview & Map

Features encode hypotheses made computable; leakage encodes the future and destroys production performance. Split into feature engineering craft and leakage taxonomy/audit. This hub is the synthesis: what a feature is, how encodings and windows turn raw events into model-ready signals, why leakage is the single most common cause of "great offline, useless online" in applied ML — especially in fintech, where labels mature slowly and every record carries timestamps — and how an AI PM audits a feature set before believing any metric built on it. The dedicated pages go deeper on craft and on leakage types; read this first to see why they are one topic, not two: every powerful feature is a leakage suspect until its timestamp proof is written down.

## The map

| Sub-topic | Dedicated page | One-line essence |
| --- | --- | --- |
| Features & Feature Engineering | [Features & Feature Engineering](0085a-features-and-feature-engineering.html) | Encodings, windows, target encoding, parity |
| Data Leakage | [Data Leakage](0085b-data-leakage.html) | Target/temporal/preprocessing/duplicate/human leakage |

## Definition and intuition

A feature is a measurable property of an entity at prediction time, computed from data available at that moment, that a model uses to predict a label defined over a future window. Formally, for entity $i$ scored at time $t$, the feature vector is $x_i(t) = \phi(\text{events with timestamp} \le t)$ and the label is $y_i = g(\text{outcomes in } (t, t + H])$ for horizon $H$. Almost every leakage bug is a violation of that inequality: some event after $t$, or some statistic computed using outcomes after $t$, slipped into $\phi$.

Feature engineering is hypothesis made computable: "spending far above one's own baseline is risky" becomes 24-hour spend divided by 90-day median spend; "merchants seeing many first-time cards may be testing stolen cards" becomes a rolling distinct-card count. Representations must expose patterns to your model class — linear models cannot discover ratios, trees struggle with smooth ratios and cyclical time — but *validity* is model-independent: a feature was knowable at prediction time or it was not.

A feature is a claim about the world with a timestamp, an owner, and a freshness requirement. If nobody can say when it becomes known or who maintains it, it is not ready — however much it lifts offline AUC. In payments, "account balance" may mean ledger balance, available balance after holds, or last night's batch snapshot: three different features.

## Formal theory: encodings, windows, and point-in-time correctness

Raw fields rarely enter models directly. Categorical variables with $K$ levels become one-hot vectors when $K$ is small, learned embeddings when $K$ is large (merchant IDs, device models), or target encodings that replace a category $c$ with a smoothed label mean:

$$\hat{y}_c = \frac{n_c \bar{y}_c + m \bar{y}}{n_c + m}$$

Here $n_c$ is the category count, $\bar{y}_c$ its observed label rate, $\bar{y}$ the global rate, and $m$ a smoothing strength that shrinks rare categories toward the global mean. Target encoding is powerful and dangerous in equal measure: computed on the same rows it encodes, it leaks each row's own label into its feature. The correct computation is out-of-fold — encode each fold using statistics from the other folds — and, for time-ordered data, expanding-window using only the past.

Numeric transforms follow similar logic. Skewed money amounts usually enter as $\log(1 + \text{amount})$; cyclical time as $(\sin(2\pi h/24), \cos(2\pi h/24))$ so 23:00 and 00:00 are neighbours; missingness gets an explicit indicator, because "no bureau record" is itself a signal in credit, not a zero. Rolling-window aggregates — counts, sums, distinct counts, time since last event — must be computed *as of* the prediction timestamp, excluding the current event when the current event is what is being scored. That discipline is point-in-time correctness, and feature stores exist largely to enforce it: the same feature definition serves training (historical as-of joins) and serving (online lookup), eliminating training–serving skew, where the offline feature quietly differs from the online one.

Leakage taxonomy follows where the future sneaks in. *Target leakage*: a feature derived from the label itself, such as "chargeback reason code" when predicting chargebacks. *Temporal leakage*: aggregates computed over windows that extend past prediction time, or random train/test splits on time-ordered data letting the model learn from the future regime. *Preprocessing leakage*: scalers, imputers, vocabularies, or target encodings fitted on the full dataset before splitting. *Duplicate leakage*: near-identical rows — same customer, same transaction retried — straddling train and test, so the test measures memorisation. *Human/process leakage*: features created by a process that already knew the outcome, such as a collections agent's note flag used to predict default. Kapoor and Narayanan found leakage across many fields; no team is immune.

Formal check: every training row's features must be computable by production at that prediction time from data then available — as-known-then values, not corrected or backfilled as-known-now values.

## Worked example (hypothetical): target encoding and a leaking feature

All numbers are hypothetical. A fraud model encodes merchant category by its historical fraud rate. The global fraud rate is $\bar{y} = 0.002$ (20 basis points). A rare category has $n_c = 40$ transactions with 2 frauds, so $\bar{y}_c = 2/40 = 0.05$, a raw rate of 5%. With smoothing $m = 200$, the encoded value is $(40 \times 0.05 + 200 \times 0.002) / (40 + 200) = (2 + 0.4) / 240 = 0.01$, or 1% — pulled sensibly toward the global rate because 40 observations cannot support a 5% claim. A large category with $n_c = 50{,}000$ and $\bar{y}_c = 0.004$ encodes to $(50{,}000 \times 0.004 + 200 \times 0.002) / 50{,}200 = (200 + 0.4)/50{,}200 \approx 0.00399$, essentially its observed rate. Smoothing prices evidence quantity into the feature.

Now the leak. Suppose an engineer adds "days until account closure" — computable in the warehouse because closures are recorded — to a churn model. Offline AUC jumps from a hypothetical 0.78 to 0.97. That jump is the audit finding, not a breakthrough: at prediction time the closure date is unknown, so in production the feature is missing or stale and performance collapses below the honest model, because the model leaned on the leak and underweighted real signals. The quantified lesson: treat any single feature delivering an implausibly large lift as guilty until its timestamp proof is produced, and measure its production availability rate before celebrating. If the feature is present for 99% of training rows but 3% of live scoring requests, the offline metric describes a system that will never exist.

## Comparisons

| Feature approach | Strength | Risk | Use when |
| --- | --- | --- | --- |
| Raw numeric / log transform | Simple, robust | Skew, outliers dominate | Amounts, balances, counts |
| One-hot encoding | Exact, interpretable | Explodes at high cardinality | Small category sets |
| Target encoding (out-of-fold) | Compact, strong signal | Leakage if not out-of-fold; drift | Medium/high cardinality |
| Learned embeddings | Captures similarity | Needs data; opaque | Merchant/device/user IDs |
| Rolling-window aggregates | Behavioural, time-aware | Window boundary leaks; cost | Velocity, fraud, engagement |
| Ratios / differences vs baseline | Personalised anomaly signal | Unstable for new entities | Spend vs own history |
| Missingness indicators | "No record" as signal | Encodes pipeline outages | Credit, KYC, bureau data |
| Text/LLM-derived features | Unstructured signal | Cost, latency, prompt drift | Notes, tickets, documents |

Representation choice trades signal against leakage surface, serving cost, and maintainability; the strongest offline option often has the largest leakage surface.

## Failure modes

- **Future in the window:** a 30-day aggregate computed at month-end includes events after the scored transaction. Fix: as-of joins with explicit event-time cut-offs, tested with synthetic future events.
- **Preprocessing fitted before the split:** scaler or target encoding sees test labels. Fix: fit all preprocessing inside cross-validation folds, in a pipeline object.
- **Random split on time data:** tomorrow's regime trains today's model. Fix: time-based splits matching deployment; group splits when entities repeat.
- **Training–serving skew:** offline SQL and online code compute "the same" feature differently. Fix: one definition in a feature store; parity tests comparing offline and online values.
- **Backfilled truth:** training uses corrected/final values unavailable live. Fix: snapshot as-known-then values, or reconstruct from event logs with arrival timestamps.
- **Proxy leakage:** a feature not literally the label but generated by a process that knew it — agent notes, manual-review outcomes. Fix: ask who creates each field and what they knew.
- **Stale-feature collapse:** a batch feature silently stops updating; the model scores on week-old values. Fix: freshness SLAs, staleness monitoring, and fallback behaviour designed in advance.
- **Feedback-loop features:** yesterday's model decision becomes today's feature ("previously declined"), entrenching its own errors. Fix: log decision provenance; evaluate with the loop in mind.

## How to choose and sequence

Every feature needs hypothesis, timestamp proof, owner and freshness SLA. Audit dominant features and split sensitivity before celebrating performance. Sequence: (1) define label, horizon, and prediction time before any feature work; (2) inventory candidate features with source, event time, arrival time, and owner; (3) build the honest baseline with obviously-safe features and a deployment-mimicking split; (4) add powerful features one family at a time, checking lift plausibility and production availability; (5) run leakage audits — dominant-feature inspection, time-split sensitivity, shuffled-label sanity checks — before launch; (6) monitor freshness, missingness, and distribution drift per feature in production, with alerts tied to the SLA.

## Interview follow-ups

**1. Offline AUC is 0.97, production is near random. Diagnosis?** Suspect leakage first: inspect top features for future-derived fields, check split design (random vs time/group), preprocessing fitted pre-split, and training–serving parity. Rebuild evaluation with a time-based split and as-of features; the honest number is the one to plan around.

**2. How do you target-encode safely?** Out-of-fold computation so no row's label enters its own encoding, smoothing toward the global rate for rare categories, past-only expanding windows for time data, and a serving path that updates category statistics without using future labels.

**3. What is point-in-time correctness and why pay for a feature store?** Training features must equal what production could compute at prediction time. A feature store enforces one definition for offline as-of joins and online serving, cutting skew and leakage; the cost is justified when many models share features or errors are expensive, as in credit and fraud.

**4. A feature is missing for 40% of live requests but 2% of training rows. Ship?** No — that gap signals backfill or availability leakage. Investigate why, decide imputation/fallback explicitly, and re-evaluate offline with production-like missingness before shipping.

**5. How do you prioritise feature work as a PM?** By expected decision value per unit of leakage risk and maintenance: hypothesis strength, coverage, freshness cost, owner availability, and whether the signal is already captured. A mediocre feature with a clean timestamp proof beats a brilliant one nobody can maintain.

## Cheat sheet

- Feature: $x_i(t) = \phi(\text{events} \le t)$ predicting $y_i$ over $(t, t+H]$; leakage violates the inequality.
- Every feature: hypothesis, timestamp proof, owner, freshness SLA.
- Target encoding: smooth $\hat{y}_c = (n_c\bar{y}_c + m\bar{y})/(n_c + m)$, always out-of-fold / past-only.
- Log skewed amounts; sin/cos cyclical time; missingness indicators where absence signals.
- Leakage types: target, temporal, preprocessing, duplicate, human/process.
- Implausible lift from one feature = audit finding, not breakthrough.
- Point-in-time correctness + one definition = no training–serving skew.
- Monitor freshness, missingness, drift per feature; design stale fallbacks.

## Sources

- Kuhn & Johnson, Feature Engineering and Selection: [https://bookdown.org/max/FES/](https://bookdown.org/max/FES/)
- Kapoor & Narayanan, Leakage and Reproducibility Crisis (2023): [https://arxiv.org/abs/2207.07048](https://arxiv.org/abs/2207.07048)
- Micci-Barreca, A Preprocessing Scheme for High-Cardinality Categorical Attributes (2001): [https://doi.org/10.1145/507533.507538](https://doi.org/10.1145/507533.507538)
