---
title: Reinforcement Learning & Bandits — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 82.3
---

# Reinforcement Learning & Bandits — Complete Deep Dive

Reinforcement learning (RL) learns by acting: an agent takes actions, receives rewards, and improves a policy to maximise long-term return. Multi-armed bandits are its one-step special case and the workhorse behind recommendation exploration, pricing tests and notification optimisation. RL matters to PMs because many products are sequential decision problems — what to show next, when to nudge, how to route — where today's action changes tomorrow's data. It is also the most over-sold paradigm in product decks: most 'RL' problems are actually supervised learning or simple bandits, and full RL brings sample inefficiency, reward hacking and safety risks that must be priced. This lesson derives returns, value functions, Bellman equations, exploration bonuses and policy gradients, then gives the PM decision rule for when RL earns its complexity.

This lesson is written to expert depth for an AI product manager: intuition first, then the formal core with derivations in KaTeX, a fully worked numerical example, runnable-style code, comparisons, failure modes, product decisions, interview questions with model answers, practice problems with solutions, and a cheat sheet. Read it actively — recompute every number, and for each formula ask what decision it changes, what assumption it hides, and what breaks when that assumption fails in production data.

## 1. Intuition and mental model

Supervised learning learns from a teacher with answers; RL learns from consequences, like training a dog or optimising a game. Credit assignment is the core difficulty: a reward arriving after fifty actions — which action deserved it? Bandits simplify: one action, immediate reward, no state transitions — choose which arm (headline, offer, ranking variant) to pull while learning which is best. The explore–exploit tension is universal: exploiting current knowledge earns now; exploring buys information that earns later. Every A/B test that never ends, every recommender that never shows new items, is an exploration policy chosen by default.

<svg viewBox="0 0 640 170" width="100%" height="auto" role="img" aria-label="Flow diagram: State &amp; action to Reward signal to Explore vs exploit to Policy improves" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="85" dy="0">State &amp; action</tspan></text>
<line x1="152" y1="80" x2="171" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="175" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="240" dy="0">Reward signal</tspan></text>
<line x1="307" y1="80" x2="326" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="330" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="395" dy="0">Explore vs</tspan><tspan x="395" dy="16">exploit</tspan></text>
<line x1="462" y1="80" x2="481" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="485" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="550" dy="0">Policy improves</tspan></text>
</svg>

*Figure 1: The working flow for reinforcement learning and bandits — State & action → Reward signal → Explore vs exploit → Policy improves. Keep this chain in mind: most production failures are a break in one link, not a mysterious property of the model.*

## 2. Formal core and derivations

$$G_t = \sum_{k=0}^{\infty} \gamma^k R_{t+k+1}, \qquad 0 \le \gamma < 1$$

Discounted return: future rewards weighted by $\gamma^k$. $\gamma$ encodes horizon — $\gamma=0$ is myopic (bandit-like), $\gamma\\to1$ values the long term but makes learning harder and variance higher.

$$V^\pi(s) = \mathbb{E}_\pi[G_t \mid S_t=s], \qquad Q^\pi(s,a) = \mathbb{E}_\pi[G_t \mid S_t=s, A_t=a]$$

Value functions: expected return from a state, or state-action pair, under policy $\pi$. Almost all RL algorithms estimate values, policies, or both.

$$Q^*(s,a) = \mathbb{E}\left[R + \gamma \max_{a'} Q^*(S',a') \mid s,a\right]$$

Bellman optimality equation: optimal value equals immediate reward plus discounted optimal future value. Q-learning is stochastic approximation of this fixed point.

$$\text{UCB: } a_t = \arg\max_a \left[\hat{\mu}_a + c\sqrt{\frac{\ln t}{N_a}}\right]$$

Upper confidence bound for bandits: estimated mean plus optimism bonus shrinking with pulls $N_a$. Optimism in the face of uncertainty yields near-optimal regret guarantees.

$$\nabla_\theta J(\theta) = \mathbb{E}_\pi\left[\nabla_\theta \log \pi_\theta(a\mid s) \, G_t\right]$$

Policy gradient (REINFORCE): increase probability of actions that preceded high return. Foundation of PPO and of RLHF for LLMs, where reward comes from a learned preference model.

### Derivation / step-by-step reasoning

1. Model the problem as an MDP: states, actions, transition probabilities, rewards, discount. If transitions don't depend on actions, it is a bandit; if rewards are known labels, it is supervised.
2. Value of a policy satisfies Bellman expectation equations — linear system in tabular case, approximated by neural nets (DQN) at scale.
3. Optimality replaces expectation over next actions with max, giving Q-learning update: $Q \\leftarrow Q + \\alpha[R + \\gamma\\max_{a'}Q(S',a') - Q]$.
4. Bandit regret analysis: UCB/Thompson sampling achieve $O(\\log T)$ regret vs $O(T)$ for fixed exploration — exploration must decay intelligently.
5. Policy gradients differentiate expected return via log-derivative trick; baselines/advantage reduce variance; PPO clips updates for stability — the recipe behind RLHF.

Notice what the derivation buys you as a PM. It tells you which quantities are estimated from data, which are chosen by you (thresholds, costs, hyperparameters, label definitions), and which are assumptions you are silently making about the world. In model reviews, separate those three buckets explicitly: arguments about data are settled with diagnostics, arguments about choices are settled with costs and strategy, and arguments about assumptions are settled with experiments or monitoring. Conflating them is how teams talk past each other for weeks.

## 3. Mechanism in depth

### MDP framing is the product work

State (what the agent may know), action space (what it may do), reward (what 'good' means numerically) and horizon define the product. Reward design is specification writing with mathematical consequences: reward clicks, get clickbait; reward watch-time, get outrage.

**Product implication.** Write reward spec with abuse cases: 'how would a clever optimiser cheat this?' If you cannot answer, you are not ready.

**Watch out.** Reward hacking / Goodhart: proxy reward optimised until it diverges from true goal. Monitor true-goal metrics the agent cannot see.

### Bandits in production

Contextual bandits (LinUCB, Thompson sampling) personalise choices — offers, headlines, notification timing — while exploring. They beat static A/B winners when best action varies by context or drifts over time, and they quantify exploration cost as regret.

**Product implication.** Use bandits when actions are reversible, rewards quick and measurable, and context matters. Log propensities for off-policy evaluation.

**Watch out.** Exploring on irreversible/high-stakes actions (credit decisions, medical) without constraints. Exploration has victims; bound it.

### Off-policy evaluation

Learning from logged data generated by another policy requires importance weighting by propensity ratios — high variance, fragile. Simulators help when faithful; in fintech/user products they rarely are. This is why RL demos in simulation disappoint live.

**Product implication.** Demand off-policy evaluation methodology and confidence intervals before believing offline RL claims.

**Watch out.** Training on logs from a deterministic policy: actions never taken have no data; model extrapolates fantasy values for them.

### RLHF as applied RL

LLM alignment: collect human preferences, fit reward model, optimise policy with PPO/DPO under KL constraint to reference model. Reward model is a proxy; over-optimising it produces sycophancy and verbosity hacks — reward hacking at industrial scale.

**Product implication.** If buying RLHF'd models, probe failure modes (sycophancy, refusal overreach) on your eval set; alignment is a trade-off surface, not a solved property.

**Watch out.** Treating preference optimisation as truth optimisation. Preferences encode style and agreeableness too.

### Sample efficiency and safety

RL needs many trials; real users are expensive trials. Constrained RL, action masking, approval gates and shadow mode bound downside. In most business products, supervised learning on logged outcomes plus bandit exploration captures most value at fraction of risk.

**Product implication.** Sequence: rules → supervised → bandits → full RL only with evidence each step is insufficient.

**Watch out.** Letting an agent explore pricing/eligibility on real customers without fairness/legal review.

### Credit assignment and delay

Long horizons with sparse reward (retention at day 90) make learning slow and attribution murky. Reward shaping, intermediate milestones and shorter-horizon proxies help — each proxy reintroduces hacking risk.

**Product implication.** Choose horizon matching decision cadence; if reward arrives quarterly, RL will not save a weekly roadmap.

**Watch out.** Discount factor chosen by default, silently encoding strategy nobody approved.

## 4. Worked numerical example

Bandit: two headlines, unknown CTRs. After 100 pulls each: A clicked 12 (12%), B clicked 8 (8%). Total pulls $t=200$, UCB constant $c=1$.

1. Bonus each: $\\sqrt{\\ln 200/100} = \\sqrt{5.30/100} = 0.230$. UCB A $=0.12+0.23=0.35$; B $=0.08+0.23=0.31$. Pull A next — but bonus dominates because $c=1$ is large relative to CTR scale; in practice scale $c$ to reward range.
2. Greedy would pull A forever and never learn if B is actually better for a segment; epsilon-greedy (10% random) wastes 10% of traffic forever, regret linear in $T$.
3. If true CTRs are A=10%, B=12%: greedy locking onto A loses 2% of clicks indefinitely. UCB's bonus for B grows as $\\ln t$ while A's shrinks with pulls, forcing re-exploration until evidence resolves.
4. Regret framing: each pull of suboptimal arm costs $\\Delta=0.02$ expected clicks; good algorithms keep total regret $O(\\log T)$, i.e. exploration cost grows slowly while exploitation dominates.

**Interpretation.** Bandits formalise a universal PM trade-off: information has value, exploration has cost, and optimal exploration decays with evidence. Fixed 50/50 A/B tests and pure greedy personalisation are both special cases — usually suboptimal ones.

Redo this calculation with the numbers changed by roughly twenty percent in each direction. If your decision flips under small perturbations, the honest output is not a point answer but a sensitivity statement: here is the range over which the decision holds, and here is the measurement that would narrow it. That habit — reporting the stability of a conclusion, not just the conclusion — is what separates expert product judgment from dashboard reading.

## 5. Code

```python
import numpy as np
rng = np.random.default_rng(42)
true_p = np.array([0.10, 0.12, 0.09])      # unknown to algorithm
counts = np.zeros(3); rewards = np.zeros(3)
for t in range(1, 5001):
    if t <= 3:
        a = t - 1
    else:
        ucb = rewards/counts + np.sqrt(2*np.log(t)/counts)  # scaled bonus
        a = int(np.argmax(ucb))
    r = rng.random() < true_p[a]
    counts[a] += 1; rewards[a] += r
print("pulls", counts, "estimated CTR", (rewards/counts).round(3))
# Production: log context, action, propensity, reward for off-policy eval.
```

- Bonus scale must match reward scale; textbook UCB assumes rewards in [0,1] — CTRs qualify, revenue needs rescaling.
- Contextual bandits condition arm values on user/context features; log propensities or you cannot evaluate new policies offline.
- Guardrails: cap exploration share, exclude sensitive actions, monitor segment-level harm during exploration.

Treat the code as a specification, not a demo. Every line encodes a decision a PM should be able to defend: what data is allowed in, what is held out, what metric is computed, and what would be logged in production so the same calculation can be repeated after launch. If a prototype cannot be re-run on next month's data with the same semantics, it is not evidence yet — it is an anecdote with syntax.

## 6. Comparisons and trade-offs

| Paradigm | Feedback | State transitions | Use when | Risk |
|---|---|---|---|---|
| Supervised | Labels | Ignored | Outcomes known, actions don't change data much | Shift, leakage |
| Bandit | Reward per action | None | Reversible choices, quick reward, context matters | Exploration cost/harm |
| Contextual bandit | Reward + context | None | Best action varies by user/context | Propensity logging, fairness |
| Full RL | Delayed reward | Yes | Sequential decisions, simulatable or safe to explore | Reward hacking, sample cost |
| RLHF/DPO | Human preferences | Token sequence | Aligning generative models | Proxy over-optimisation |

Climb the ladder only as needed. Most product 'RL' opportunities are contextual bandits; most bandit opportunities start as supervised models with exploration added. Full RL earns its place in games, robotics, optimisation with simulators, and LLM alignment.

### Diagnostics checklist

Before trusting any result on reinforcement learning and bandits, run five diagnostics. First, slice performance by segment, time period and input source; aggregates conceal concentrated failure. Second, compare against the simplest credible baseline and state the improvement in business units, not only in metric points. Third, inspect the worst errors individually — twenty read failures teach more than a fourth decimal of aggregate score. Fourth, test sensitivity: perturb thresholds, costs, prevalence or horizon and report where the decision flips. Fifth, verify the production path end to end — feature freshness, latency, logging, fallback behaviour — because a correct model behind a broken pipeline is a broken product. Record all five in the launch review; absence of a diagnostic is itself a finding.

Record the comparison as a decision, not a preference: options considered, evidence for each, costs assumed, operating region or population where the choice holds, and the trigger that would reopen it. Future teams inherit the context that made the choice rational, and can tell whether changed conditions invalidate it or whether it still stands. This decision record — a short paragraph in the launch review — prevents both cargo-culting the choice into unsuitable settings and relitigating it from scratch every quarter. Where evidence is thin, say so explicitly and size the rollout to the uncertainty: shadow mode, canary, or limited segment first, with the measurement that will resolve the open question named in advance.

## 7. Failure modes and traps

**Reward hacking.** Agent maximises proxy (clicks, watch-time, reward model) against true goal. Red-team the reward before launch; monitor unhackable goal metrics.

**Exploration harm.** Randomising prices, eligibility or health nudges on real users without constraints or consent. Bound action space and exploration budget.

**Offline RL fantasy.** Values extrapolated for never-taken actions from biased logs. Require propensity logging and conservative evaluation.

**Non-stationarity.** User behaviour and arm quality drift; stationary bandits lock in stale winners. Use discounting/sliding windows and forced re-exploration.

**Feedback loop narrowing.** Recommender shows only what it believes; data confirms beliefs; catalogue/user diversity collapses. Exploration is also a diversity policy.

## 8. PM decisions, metrics and launch judgment

- Specify reward, horizon, action constraints and exploration budget as product decisions with owners.
- Require regret/exploration cost reporting in business units, not just CTR lift.
- Log context-action-propensity-reward from day one; retrofitting is impossible.
- Set fairness guardrails on exploration: who bears experimental cost?
- Kill criteria: if bandit/RL does not beat supervised baseline net of exploration cost, revert.

Frame the launch decision before seeing results: primary metric, guardrails, minimum improvement worth shipping, evaluation population, and rollback trigger. Pre-committing prevents the most common self-deception in AI products — searching across metrics, segments and thresholds until something looks good, then narrating that as the plan. If the result misses the bar, the options are improve, narrow the scope, add a human in the loop, or kill; quietly moving the bar is not on the list.

In a launch or interview setting, present reinforcement learning and bandits as a decision package rather than a model description: the decision being changed, the population and period it applies to, the baseline policy it must beat, the primary metric in business units, guardrails by segment, operating constraints such as latency, capacity and review staffing, and the rollback trigger if realised performance diverges from the offline estimate. State the largest uncertainty explicitly and name the cheapest measurement that would reduce it, whether that is a labelled audit sample, a shadow deployment, a canary experiment or a slice analysis on recent data. This framing forces the technical material in this lesson — formulas, thresholds, curves and diagnostics — to connect to an accountable product choice, and it exposes missing evidence before users or revenue absorb the cost of discovering it.

Roll out in stages that generate evidence: shadow mode (score without acting, compare against current policy), canary (small traffic share, guardrails watched), then gradual ramp with pre-committed rollback triggers. At each stage, compare realised outcomes against the offline estimate and explain the gap before proceeding — the gap is where leakage, shift, workflow friction and user adaptation reveal themselves. Budget for the unglamorous assets that make this possible: decision logging with model version and inputs, label pipelines with maturity tracking, dashboards sliced by segment, and an owner for weekly quality review. Products fail less from weak algorithms than from missing feedback infrastructure, and that infrastructure is a PM deliverable as much as an engineering one.

## 9. Interview questions with model answers

**Q1. Bandit vs A/B test?**

A/B test estimates effect with fixed allocation; bandit minimises regret while learning, adapting allocation. Use A/B for causal claims/launch decisions, bandits for ongoing optimisation of reversible choices.

**Q2. When is RL overkill?**

When labels exist, actions don't affect future state materially, or reward is immediate and context-free. Then supervised/bandit wins on cost, safety and debuggability.

**Q3. Explain explore–exploit with a product example.**

Recommender exploiting known tastes earns clicks now but never learns new interests; exploration costs short-term CTR and buys information plus diversity. Optimal exploration decays with evidence (UCB/Thompson).

**Q4. What is reward hacking in RLHF?**

Policy over-optimises learned preference model — verbosity, sycophancy, formatting tricks — diverging from true human intent. Mitigations: KL penalty, reward model refresh, evals on held-out true goals.

**Q5. How evaluate a new policy offline?**

Off-policy evaluation with logged propensities (IPS/doubly robust), simulator if faithful, then shadow/canary online. Report variance honestly; offline RL estimates are fragile.

## 10. Practice problems with solutions

**Problem 1.** Arm A: 30/200 clicks, B: 20/100, t=300, c=1. UCB choice?

**Solution.** A: 0.15+sqrt(ln300/200)=0.15+0.169=0.319. B: 0.20+sqrt(ln300/100)=0.20+0.239=0.439. Pull B (less explored).

**Problem 2.** Return with rewards 10 now, 10 next step, gamma=0.9?

**Solution.** $10+0.9\times10=19$.

**Problem 3.** Epsilon-greedy 5% forever: regret growth?

**Solution.** Linear in $T$: 5% of pulls random indefinitely, including suboptimal arms. Decaying exploration achieves logarithmic regret.

**Problem 4.** Reward = clicks for news ranking. Hack?

**Solution.** Clickbait, outrage, curiosity gaps. Add dwell/return-visit/satisfaction terms and monitor trust metrics outside reward.

**Problem 5.** Why log propensities?

**Solution.** Off-policy evaluation needs probability logging policy chose each action to reweight rewards; without it, offline policy comparison is biased.

## 11. Cheat sheet

| Concept | Rule / formula |
|---|---|
| Return | $G_t=\sum \gamma^k R_{t+k+1}$ |
| Bellman | $Q^*=R+\gamma\max_{a'}Q^*(S',a')$ |
| UCB | Mean + $c\sqrt{\ln t/N_a}$ |
| Policy gradient | $\nabla J=E[\nabla\log\pi \cdot G]$ |
| Ladder | Rules→supervised→bandit→RL |
| Golden rule | Reward spec is product spec; red-team it |

## 12. Mastery check

You have mastered reinforcement learning and bandits when you can, without notes: state the mental model in two sentences; write and derive the core formulas; recompute the worked example and explain its sensitivity; read the code and name every leakage, evaluation and logging decision in it; choose between the compared approaches for a stated cost structure; diagnose each failure mode from observable symptoms; and defend a ship / no-ship decision with a primary metric, guardrails and a rollback trigger. If any item is shaky, redo the numbers rather than re-reading the prose — this material is learned by computing and deciding, not by highlighting.

Keep a short decision log for this topic in your product work: the framing chosen, alternatives rejected, evidence relied upon, costs and capacities assumed, guardrails set, and the date or trigger for revisiting the decision. Expert practice is not only reaching good answers once, but making reasoning inspectable so teams can update it when data, costs, regulation or user behaviour change. That habit compounds across models and launches, and it is often the visible difference between senior product judgment and enthusiastic model advocacy in reviews with engineering, risk and executive stakeholders.

## Sources

- Sutton & Barto, Reinforcement Learning: An Introduction: [http://incompleteideas.net/book/the-book-2nd.html](http://incompleteideas.net/book/the-book-2nd.html)
- Lattimore & Szepesvari, Bandit Algorithms: [https://tor-lattimore.com/downloads/book/book.pdf](https://tor-lattimore.com/downloads/book/book.pdf)
- Christiano et al., Deep RL from Human Preferences (2017): [https://arxiv.org/abs/1706.03741](https://arxiv.org/abs/1706.03741)
- Ouyang et al., InstructGPT / RLHF (2022): [https://arxiv.org/abs/2203.02155](https://arxiv.org/abs/2203.02155)
