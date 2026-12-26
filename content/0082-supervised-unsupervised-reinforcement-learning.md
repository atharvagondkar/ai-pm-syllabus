---
title: supervised/unsupervised/reinforcement learning
group: TRACK B — AI Product Management (core to frontier)
order: 82
---
# supervised/unsupervised/reinforcement learning

> B1. AI/ML foundations [P0/L2]

## Definition

Supervised learning trains a model on labelled examples — inputs paired with correct outputs — to predict the label for new inputs: classification (discrete label) or regression (continuous value). Unsupervised learning finds structure in unlabelled data: clustering, dimensionality reduction, anomaly detection, association. Reinforcement learning (RL) trains an agent that takes actions in an environment and learns a policy maximising cumulative reward, from trial-and-error feedback rather than labelled correct answers. Two important hybrids: self-supervised learning (labels derived from the data itself, e.g. predicting masked words — how LLMs pre-train) and semi-supervised learning (small labelled set plus large unlabelled set).

## Intuition

Supervised learning is learning with an answer key; unsupervised is being handed a pile of photos and asked to sort them into piles that make sense; RL is learning to play a game by score. The PM-relevant question is which feedback signal your product actually has. If you have historical outcomes (fraud confirmed, loan defaulted, ticket category), supervised is available. If you have data but no outcomes, unsupervised can explore but cannot directly optimise a business metric. If your system takes sequential actions with delayed consequences (pricing, recommendations, dialogue), RL is the natural frame — and the hardest to make safe.

## How it works

Supervised: split labelled data into train/validation/test, choose a model class, minimise a loss (cross-entropy for classification, squared error for regression). Quality is bounded by label quality and by whether future data resembles past data. Most production ML in fintech — fraud scoring, credit risk, churn, document classification — is supervised.

Unsupervised: k-means or Gaussian mixtures for clustering, PCA or autoencoders for dimensionality reduction, isolation forests for anomalies, embeddings plus nearest neighbours for similarity. There is no ground truth, so evaluation is indirect: do clusters differ on a downstream metric? Do flagged anomalies, when reviewed, turn out to be real problems at an acceptable rate? Unsupervised methods shine for exploration, segmentation hypotheses and cold-start problems where labels do not yet exist.

RL: formalised as a Markov decision process — states, actions, transition dynamics, reward function, discount factor γ. The agent learns a policy π(a|s) maximising expected discounted return. Product uses: recommendation ranking, ad bidding, dynamic pricing, RLHF for aligning LLMs (reward model trained on human preferences, then policy optimised against it). RL's product risks are distinctive: reward hacking (optimising the proxy, not the intent), unsafe exploration on real users, and offline evaluation difficulty — you cannot know a new policy's value without either simulation or live traffic.

## Diagram

```text
[Learning paradigm]
  +-- [Supervised: labelled pairs]
  +-- [Unsupervised: structure]
  +-- [Reinforcement: reward signal]
  +-- [Match to data + feedback]
```

## Worked example (hypothetical)

Hypothetical: a lending PM wants better collections. Supervised: train a model on 500,000 past loans labelled repaid/defaulted to score new applicants — direct, evaluable with AUC and approval-rate trade-offs. Unsupervised: cluster existing defaulters by behaviour (salary-day misses vs maxed-out revolving credit) to design different reminder strategies; clusters are hypotheses until an A/B test shows different response rates. RL framing: choose reminder timing/channel/message sequentially to maximise recovered amount minus contact cost, learning from outcomes. A pragmatic roadmap ships the supervised score first, uses clusters to design experiments, and only considers RL/bandits (its simpler cousin, multi-armed bandits, which learn which option is best without state transitions) once logging, guardrails and evaluation are mature. Hypothetical bandit result: exploring four reminder templates lifts recovery rate from 18% to 21% on the contacted segment.

## Comparisons & trade-offs

| Paradigm | Feedback signal | Evaluation | Product risk |
|---|---|---|---|
| Supervised | Labelled outcomes | Held-out accuracy/AUC | Label delay, drift, biased history |
| Unsupervised | None; structure only | Downstream usefulness | Plausible-looking nonsense clusters |
| Self-supervised | Data predicts itself | Downstream task transfer | Expensive pre-training; opaque |
| Bandits | Reward per option | Live regret / uplift | Exploration cost on real users |
| RL | Cumulative reward | Simulation + live A/B | Reward hacking, unsafe exploration |

## Failure modes & traps

- Reaching for RL when a supervised model plus rules would do; RL multiplies evaluation and safety work.
- Treating clusters as customer segments with meaning before validating against behaviour or revenue.
- Supervised learning on biased historical labels: a model trained on past human approval decisions learns past policy, including its discrimination.
- Reward misspecification: optimising click-through teaches clickbait; optimising session length teaches addiction patterns. The reward function is a product decision.
- Forgetting label delay: fraud labels arrive weeks later, so "recent accuracy" is measured on immature data.

## Interview follow-ups

**Q: How do you choose between supervised and unsupervised for a new problem?** A: Ask whether reliable outcome labels exist or can be created. If yes, supervised gives a directly optimisable, evaluable model. If not, unsupervised or self-supervised methods can bootstrap structure, but I would budget for creating labels, because evaluation needs ground truth eventually.

**Q: Where does RL actually appear in products you would build?** A: Ranking and recommendation policies, bidding, pricing, and LLM alignment via RLHF. In most PM contexts, contextual bandits capture much of the value with far less risk, so I would start there and justify full RL only when sequential state truly matters.

**Q: What is self-supervised learning and why does it matter commercially?** A: Labels are manufactured from the data — predict the next token, reconstruct the masked patch — so models train on internet-scale unlabelled data. That is why foundation models exist and why a PM can now buy language capability instead of labelling a corpus.

**Q: Your clustering found five neat segments. Now what?** A: Validate: do segments differ in behaviour, value or response to treatment? Run an experiment where segment-specific treatment must beat the generic one. Until then, segments are a story, not a strategy.

## Cheat sheet

- Supervised = answer key; unsupervised = structure; RL = reward over sequences.
- Self-supervised (next-token prediction) is the engine behind LLMs.
- Bandits are the pragmatic middle ground for learn-while-serving.
- Reward function design is product management, with hacking risk attached.
- No labels → no supervised model; budget for label creation and delay.
