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

## How to choose and sequence

Choose by feedback available: labels exist → supervised; structure discovery/representations → unsupervised/self-supervised; sequential decisions with rewards → bandits first, full RL only with evidence. Most products combine all three: self-supervised representations, supervised heads, bandit exploration.

## Sources

- Hastie et al., Elements of Statistical Learning: [https://hastie.su.domains/ElemStatLearn/](https://hastie.su.domains/ElemStatLearn/)
- Sutton & Barto, Reinforcement Learning: [http://incompleteideas.net/book/the-book-2nd.html](http://incompleteideas.net/book/the-book-2nd.html)
