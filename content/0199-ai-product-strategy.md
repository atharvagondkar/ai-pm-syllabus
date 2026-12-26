---
title: AI product strategy
group: TRACK B — AI Product Management (core to frontier)
order: 199
---
# AI product strategy

> B9. AI strategy, economics and transformation [P0/L2]

## Definition
AI product strategy is the set of choices about where AI creates defensible customer and business value, which capabilities to build or buy, what autonomy and risk to accept, and how the product wins as models commoditise. It connects model capability to a customer problem, a distribution advantage and a cost structure — a strategy that is only "add AI" is a feature list, not a strategy.

## Intuition
Models are becoming utilities: capability that was a moat last year is an API call this year. Strategy therefore shifts from owning intelligence to owning the problem, the workflow, the data loop and the trust. The winning question is not "what can the model do?" but "where does our position let us turn generic capability into specific, compounding value?"

## Diagram

```text
Use cases scored: value/task x volume x win probability
  divided by build + inference + risk cost -> portfolio of bets
Plus explicit non-goals (what we will not build)
```

## How it works / Formal theory
A usable framework has five layers. **Problem selection**: pick jobs where AI changes the outcome materially — cost, speed, quality or access — not where it decorates. Score candidate use cases on value per task, volume, error tolerance and data advantage. **Capability stack**: decide what is proprietary (data, workflow, evaluation sets, integrations) versus rented (foundation models, generic tooling). **Autonomy posture**: copilot, supervised agent or autonomous, per risk class — this is a strategy choice with liability consequences, not a UX detail. **Economics**: inference cost per task versus willingness to pay; gross margin at scale; pricing model aligned to value. **Moat and distribution**: embedded workflow, proprietary feedback data, regulatory licences, brand trust, channel access. Sequence with capability overhang in mind: build for where models will be in 12–18 months, but ship value on today's models. Kill criteria matter: use cases that cannot reach quality, margin or adoption thresholds get stopped, and the strategy document says so in advance. Competitive analysis must assume rivals have the same models; differentiation claims that depend on model access alone expire quickly.

```
use-case score ≈ (value/task × volume × win probability) ÷ (build cost + inference cost + risk cost)
strategy = portfolio of scored bets + explicit non-goals
```

## Worked example (hypothetical)
Hypothetical: a payments firm evaluates three AI bets. (1) Generic chatbot for support: value moderate, no data advantage, rivals identical. (2) AI dispute-evidence assembly: proprietary transaction data, high analyst cost per case, error-tolerant with review — strong score. (3) Autonomous treasury agent: high value but regulatory and error risk extreme today. Strategy: fund (2) as flagship, run (1) as bought commodity with strict scope, park (3) as a research track with autonomy gates. Eighteen months later (hypothetical), dispute handling cost per case is down 45% and the eval dataset from analyst corrections is the asset competitors cannot copy.

## Comparisons & trade-offs
| Strategic posture | Wins when | Loses when |
|---|---|---|
| AI feature sprinkling | Quick demos, table stakes | No compounding advantage, cost creep |
| Workflow-embedded copilot | Deep process knowledge, trust | Slow enterprise sales cycles |
| Autonomous agent | Error-tolerant, high volume | Liability, regulation, rare catastrophic errors |
| Platform/API play | Distribution and developer trust | Commoditisation, support burden |
| Vertical specialist | Proprietary data, domain depth | Market size limits |

## Failure modes & traps
- **Model-first strategy**: starting from a model's capabilities and hunting for problems; produces demos, not businesses.
- **Moat delusion**: claiming proprietary AI when the model is rented and data is generic.
- **Margin blindness**: usage growth that loses money per task; inference economics ignored until scale.
- **Autonomy as marketing**: shipping agents beyond their reliability to win headlines, then paying in incidents.
- **No non-goals**: every team builds AI features; nothing reaches depth; evaluation and governance fragment.

## Interview follow-ups
**Q: How do you choose AI use cases?** A: Score value, volume, error tolerance, data advantage and defensibility; sequence quick wins that fund deeper bets; state non-goals explicitly.
**Q: Models keep improving. How does strategy adapt?** A: Build on rented capability with proprietary data/workflow/evals on top; design so model upgrades improve margin or quality automatically; re-score the portfolio each model generation.
**Q: Copilot or agent?** A: By error cost and reversibility per task, not by fashion; autonomy expands as measured reliability and controls earn it.
**Q: How do you know the strategy is working?** A: Unit economics per task, retention/expansion in target workflows, eval-quality leadership, and cost-to-serve trend — not feature count or demo applause.

## Cheat sheet
- Strategy = problem selection + capability stack + autonomy posture + economics + moat.
- Rent models; own data loops, workflow, evals and trust.
- Score use cases on value × volume ÷ (build + inference + risk).
- Assume rivals have your models; differentiate elsewhere.
- Explicit non-goals and kill criteria are part of the strategy.

## Metrics and rollout
Govern the portfolio quarterly: each bet reports value delivered, unit economics, quality against evals, risk incidents and a continue/pivot/stop recommendation. Tie funding to stage gates — problem validation, quality threshold, margin threshold, scale — so weak bets die cheaply. Communicate strategy as choices and trade-offs to the organisation, including what will not be built, because unaligned teams quietly rebuild the sprinkling pattern. Revisit assumptions when model capability or pricing shifts materially; a strategy that cannot be revised on evidence becomes dogma.

## Strategy communication and alignment
An AI strategy fails quietly when teams cannot repeat it. Communicate the chosen problem areas, the autonomy posture, the economics and the non-goals in one page that product, engineering, sales and risk all recognise. Sales alignment is critical: if the field sells autonomy the product does not safely have, delivery and trust pay for the gap. Review strategy against evidence quarterly — model capability, competitor moves, unit economics, regulatory change — and record what changed and why. Strategy is a set of bets under uncertainty; the discipline is updating bets on evidence while keeping the appreciating assets — data, workflow, trust — consistently funded.
