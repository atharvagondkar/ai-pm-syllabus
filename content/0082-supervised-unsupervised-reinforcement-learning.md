---
title: Supervised, Unsupervised & Reinforcement Learning — Overview & Map
group: TRACK B — AI Product Management (core to frontier)
order: 82
---

# Supervised, Unsupervised & Reinforcement Learning — Overview & Map

Three learning paradigms, three feedback types: labelled examples, unlabelled structure, rewards from actions. Each now has a dedicated deep-dive page with derivations, worked numbers, code, failure modes, PM decisions, interview answers and practice solutions. Start here for the map, then study each page to mastery.

## The map

| Sub-topic | Dedicated page | One-line essence |
| --- | --- | --- |
| Supervised Learning | [Supervised Learning](0082a-supervised-learning.html) | Labels define task; loss, calibration, cost threshold |
| Unsupervised & Self-Supervised | [Unsupervised & Self-Supervised](0082b-unsupervised-and-self-supervised-learning.html) | Clusters, PCA, contrastive/masked pretraining |
| Reinforcement Learning & Bandits | [Reinforcement Learning & Bandits](0082c-reinforcement-learning-and-bandits.html) | Rewards, explore–exploit, Bellman, RLHF |

## Definitions: what feedback defines each paradigm?

**Supervised learning** learns a mapping from inputs $x$ to a target $y$ using labelled examples $(x_i, y_i)$. The label is the definition of the task: "fraud within 30 days", "will churn next month", "merchant category is groceries". Change the label definition and you have changed the product, even if the model architecture is identical. Outputs are typically a class probability, a continuous value, or a ranking score.

**Unsupervised learning** finds structure in unlabelled inputs $x_i$ alone: groups (clustering), low-dimensional structure (PCA, embeddings), density, or anomalies. There is no ground-truth target, so "correct" is defined by a chosen objective — compact clusters, preserved variance, high likelihood — and ultimately by whether the structure is useful downstream. **Self-supervised learning** is its modern descendant: labels are manufactured from the data itself, for example predicting masked words, the next token, or whether two augmented views of an image match.

**Reinforcement learning (RL)** learns a policy for choosing actions $a$ in states $s$ to maximise cumulative reward $r$ over time. Feedback is evaluative, not instructive: the system is told how good an outcome was, not what the correct action would have been. Actions also change future states, so today's decision shapes tomorrow's data. **Multi-armed bandits** are the simpler special case — one-step decisions, no evolving state — and are usually the right first step in a product.

## Intuition: three kinds of teacher

Think of three teachers. The supervised teacher shows worked examples with answers: "these 10,000 transactions were fraud, these were not — learn the pattern." Learning is fast and measurable, but someone must pay for answers, and answers arrive late, noisily, or biased by past policy. The unsupervised teacher hands over a warehouse of unlabelled material and says "find the natural groupings": cheap and abundant, but the groupings found may reflect logging artefacts rather than anything a customer cares about. The RL teacher only scores outcomes: "that offer sequence earned ₹400, that one earned ₹0." It can optimise what you truly care about, including long-term effects, but it must explore — deliberately trying actions that may be worse — and exploration in a payments product has real cost and risk.


## Formal theory

### Supervised: empirical risk minimisation

Given data $\mathcal{D} = \{(x_i, y_i)\}_{i=1}^{n}$ drawn from a distribution $P(x, y)$, we choose parameters $\theta$ to minimise expected loss (risk), approximated by the empirical average plus regularisation:

$$
\hat{\theta} = \arg\min_{\theta} \frac{1}{n}\sum_{i=1}^{n} \mathcal{L}(f_\theta(x_i), y_i) + \lambda \Omega(\theta)
$$

For binary classification with predicted probability $p = f_\theta(x)$, cross-entropy $\mathcal{L} = -[y \log p + (1-y)\log(1-p)]$ rewards calibrated probabilities, not just correct rankings. Generalisation depends on the gap between training and future data: if $P$ shifts, or labels encode yesterday's policy, minimising this objective faithfully optimises the wrong thing.

### Unsupervised: structure objectives

Clustering (k-means) minimises within-cluster squared distance to centroids $\mu_k$:

$$
\min_{\{C_k\}, \mu_k} \sum_{k=1}^{K} \sum_{x_i \in C_k} \|x_i - \mu_k\|^2
$$

PCA finds directions $w$ of maximum variance, $\max_w w^\top \Sigma w$ subject to $\|w\| = 1$, where $\Sigma$ is the covariance matrix. Density models maximise likelihood $\sum_i \log p_\theta(x_i)$. Self-supervised contrastive learning pulls representations $z_i, z_i^{+}$ of two views of the same item together and pushes other items apart, as in the InfoNCE objective:

$$
\mathcal{L}_i = -\log \frac{\exp(\mathrm{sim}(z_i, z_i^{+})/\tau)}{\sum_{j} \exp(\mathrm{sim}(z_i, z_j)/\tau)}
$$


### Reinforcement learning: maximising return

An agent follows policy $\pi(a \mid s)$ in a Markov decision process. It maximises expected discounted return $G_t = \sum_{k=0}^{\infty} \gamma^k r_{t+k+1}$, where discount $\gamma \in [0, 1)$ weights near-term reward. The value of a state satisfies the Bellman equation:

$$
V^\pi(s) = \sum_a \pi(a \mid s) \sum_{s', r} P(s', r \mid s, a)\left[r + \gamma V^\pi(s')\right]
$$

Bandits drop the state transition: each arm $a$ has unknown mean reward $\mu_a$, and algorithms such as UCB pick $\arg\max_a \left[\hat{\mu}_a + c\sqrt{\frac{\ln t}{N_a(t)}}\right]$, explicitly balancing the estimated value against uncertainty $N_a(t)$. That exploration bonus is the formal heart of explore–exploit.

## Worked example (hypothetical): choosing feedback for a fintech offers product

*All numbers in this section are hypothetical and illustrative.*

A payments app wants to show one of 4 cashback offers to 100,000 users per day. Baseline conversion is 2.0% and each conversion contributes ₹150 margin, so baseline daily margin is $100{,}000 \times 0.02 \times 150 = ₹300{,}000$.

**Supervised framing.** Train a model predicting conversion probability per offer from historical logs. Problem: history only shows the offer each user was actually shown, chosen by an old rules engine that gave the best offer to already-engaged users. The model learns "engaged users convert", not "this offer causes conversion" — selection bias, because counterfactual labels do not exist.

**Unsupervised framing.** Cluster users by spending patterns into, say, 12 segments, then hand-assign offers per segment. Cheap and interpretable, but clusters describe similarity, not offer responsiveness; two users in one segment may respond oppositely to the same offer.

**Bandit framing.** Randomly explore offers for a small traffic slice, then exploit. Suppose true conversion rates are 2.0%, 2.2%, 1.8% and 2.6%. Always showing the best gives $100{,}000 \times 0.026 \times 150 = ₹390{,}000$ per day, a ₹90,000 daily gain over baseline. If exploration costs an average 0.3 percentage points of conversion on 5% of traffic for 14 days, the exploration cost is $100{,}000 \times 0.05 \times 0.003 \times 150 \times 14 = ₹31{,}500$ — repaid in under a day of the ₹90,000 gain once learned. The arithmetic shows why bandits suit this decision: feedback (conversion) is fast, actions are reversible, and exploration cost is bounded and quantifiable. Full RL would only be justified if today's offer materially changed long-term state — for example, training users to wait for cashback, eroding margin over months — which would need evidence, a longer reward horizon, and guardrails.

## Comparison

| Dimension | Supervised | Unsupervised / self-supervised | Bandits / RL |
| --- | --- | --- | --- |
| Feedback | Label per example | None, or manufactured from data | Reward per action |
| Objective | Minimise prediction loss | Compactness, variance, likelihood, representation quality | Maximise cumulative reward |
| Data cost | Labelling, delay, label bias | Cheap, abundant raw data | Exploration cost, safety risk |
| Evaluation | Held-out loss, calibration, AUC | Downstream task lift, stability | Online reward, regret, A/B vs policy |
| Typical product use | Fraud, churn, credit, categorisation | Segments, embeddings, search, pretraining | Offers, ranking tweaks, pricing, dialogue |
| Key risk | Label/policy bias, leakage, drift | Meaningless or unstable structure | Reward hacking, unsafe exploration |

## How to choose and sequence

Choose by feedback available: labels exist → supervised; structure discovery/representations → unsupervised/self-supervised; sequential decisions with rewards → bandits first, full RL only with evidence. Most products combine all three: self-supervised representations, supervised heads, bandit exploration.

A common production stack makes this concrete. A foundation model pretrained self-supervised on text or transactions produces embeddings. A supervised head on those embeddings predicts fraud or churn, trained on labelled outcomes with calibrated probabilities and a cost-based threshold. A bandit layer then decides, for borderline cases, which intervention to show — step-up authentication, a nudge, or nothing — learning from realised outcomes while respecting risk caps. Each layer is evaluated differently, and confusing their metrics (celebrating cluster purity when fraud loss is unchanged, or offline AUC when the bandit is losing money) is a classic PM error.

## Failure modes

- **Label bias and leakage (supervised).** Labels generated by past rules teach the model to imitate those rules; features recorded after the outcome (chargeback flags, agent notes) inflate offline scores and collapse in production.
- **Feedback loops.** A fraud model blocks a segment, so no labels are ever observed for it, so it stays blocked. Selective labels require exploration or reject inference, handled carefully.
- **Pretty but useless clusters (unsupervised).** Segments that are stable and well-separated yet predict nothing about behaviour or value; or clusters driven by missing-value patterns and app version rather than customers.
- **Reward hacking (RL/bandits).** Optimising clicks produces clickbait; optimising short-term conversion trains discount-seeking. The reward function is a product specification — misspecify it and optimisation succeeds at the wrong goal.
- **Unsafe or unlogged exploration.** Exploring on high-value or vulnerable users, or failing to log the probability with which each action was chosen, makes results unmeasurable and indefensible.
- **Offline–online mismatch.** Supervised models evaluated on logged data cannot tell you the value of a new policy; that needs counterfactual methods or an online experiment.

## Interview follow-ups

**1. When would you not use supervised learning even if labels exist?**
When labels are biased by past policy, arrive too late, or define a proxy rather than the real decision — for example, predicting clicks when the goal is long-term retention. Then consider bandits, causal methods, or redefining the label, and validate online.

**2. How do you evaluate unsupervised learning with no ground truth?**
By downstream utility and stability: does segmentation improve campaign lift, do embeddings improve retrieval or supervised AUC, are clusters stable across time windows and seeds? Internal metrics like silhouette score are diagnostics, not proof of value.

**3. Bandit or full RL for personalised offers?**
Bandit first: the decision is largely one-step, reward is fast, and exploration cost is bounded. Move to RL only with evidence that actions change future state materially, plus a reward design and safety constraints that justify the complexity.

**4. Why does self-supervised pretraining help supervised tasks?**
It learns reusable representations from abundant unlabelled data, so the supervised head needs fewer labels and generalises better. The gain must still be verified on the target task, especially where exact numeric detail matters.

**5. How do the three paradigms combine in one product?**
Self-supervised embeddings as features, a supervised calibrated predictor for the core risk or propensity, and a bandit for choosing among interventions — each with its own metric, guardrails and rollback.

## Cheat sheet

- Supervised = labelled examples, minimise loss; watch label definition, leakage, calibration, drift.
- Unsupervised = structure without labels; self-supervised = labels manufactured from data; prove value downstream.
- Bandits = one-step reward, explore–exploit; RL = sequential state and cumulative reward, Bellman optimality.
- Choose by feedback cost, delay, bias and reversibility — not by fashion.
- Combine: representations → supervised head → bandit policy, evaluated separately.

## Sources

- Hastie et al., Elements of Statistical Learning: [https://hastie.su.domains/ElemStatLearn/](https://hastie.su.domains/ElemStatLearn/)
- Sutton & Barto, Reinforcement Learning: [http://incompleteideas.net/book/the-book-2nd.html](http://incompleteideas.net/book/the-book-2nd.html)
- Chen et al., SimCLR (self-supervised contrastive learning): [https://arxiv.org/abs/2002.05709](https://arxiv.org/abs/2002.05709)
- Murphy, Probabilistic Machine Learning: [https://probml.github.io/pml-book/](https://probml.github.io/pml-book/)
