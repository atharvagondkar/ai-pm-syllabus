---
title: Decision intelligence: framing the decision before the model
group: TRACK B — AI Product Management (core to frontier)
order: 441
---
# Decision intelligence: framing the decision before the model

> B9. AI strategy, economics and transformation [P0/L2]

## Definition

Decision intelligence is the discipline of framing a decision — its owner, alternatives, stakes, reversibility, error costs and sign-off process — before discussing data, models or AI at all. It asks: what decision will change because of this work, who is authorised to make it, what are the options, what does each kind of mistake cost, what evidence would be sufficient, and when must the decision be made? Only then does it ask whether AI or data analysis improves that decision enough to justify its cost and risk. It complements AI strategy and return-on-investment topics, which usually assume the decision is already framed; decision intelligence is the upstream craft that makes those calculations meaningful, and it governs the messy path from raw, imperfect data to an accountable choice.

## Intuition

Most failed analytics and AI projects do not fail on model quality; they fail because nobody agreed what decision the model served. A dashboard nobody acts on, a churn score with no retention play attached, an accuracy improvement in a region where the decision does not change — all are framing failures wearing technical clothes. Think of a courtroom: before evidence is gathered, the charge, the standard of proof and the decision-maker are fixed, because evidence without a decision rule is just material. The same holds here. If you cannot name the decision, the alternatives and the cost of being wrong in each direction, you are not ready to choose a model; you are ready to have a conversation that will save you months.

## How it works / Formal framework

Write a one-page decision brief before any model discussion. **Decision and owner:** the choice to be made, by whom, by when, and how often it recurs. **Alternatives:** the realistic options, including doing nothing and the current process. **Stakes and reversibility:** what is gained or lost, and whether the decision can be undone cheaply; irreversible, high-stakes decisions demand stronger evidence and explicit sign-off. **Error costs:** the cost of a false positive versus a false negative, which are rarely equal. **Evidence needed:** what would change the choice, and what threshold of confidence is sufficient. **Kill criteria:** conditions under which the project stops, agreed in advance.

The core arithmetic is expected value. For a binary decision with a model score, act only when:

```text
Expected value of acting = P(benefit) x benefit
                         - P(harm) x cost of false positive
                         - cost of action
Act if expected value > 0 AND > expected value of waiting
for better evidence (accounting for delay cost).
```

This makes the decision threshold a function of error costs, not of a default 0.5 probability cut-off. Investment gates follow naturally: fund data cleaning only if the decision's value at stake exceeds the cost; fund a model only if better predictions would actually flip decisions; fund automation only if volume × per-decision gain exceeds build, run and oversight costs. Messy data is handled inside the frame: ask which imperfections could change the decision, fix those, and tolerate the rest.

## Diagram

```text
 Decision + owner + deadline
            |
 Alternatives (incl. do nothing)
            |
 Error costs: false + vs false -
            |
 Evidence needed + threshold
            |
   Does AI/data flip choices
   often enough to pay for itself?
       |                 |
      yes                no
       |                 |
 Model / analysis    Simpler rule,
 with sign-off       process fix, or stop
```

## Worked example

Hypothetical example: a retailer considers an AI model to flag orders for manual fraud review. Framing first: the decision is review or release, owned by the payments lead, made per order. Alternatives are the current rules, reviewing everything above a value threshold, and the model. Error costs are asymmetric: hypothetically, a missed fraud costs USD 180 on average, while a false alarm costs USD 6 in review time plus occasional customer friction. With 10,000 orders weekly and a hypothetical 1% fraud rate, reviewing nothing loses about USD 18,000 weekly. A model flagging 400 orders and catching 80 of 100 frauds costs 400 × USD 6 = USD 2,400 in review plus USD 3,600 in missed fraud, totalling USD 6,000 — clearly worthwhile. But note what framing revealed: because false alarms are cheap relative to missed fraud, the threshold should favour recall over precision, the opposite of a naive accuracy-maximising setup. The model choice came last; the error-cost ratio did the real work.

## Comparisons & trade-offs

| Starting point | What gets optimised | Typical failure | When acceptable |
|---|---|---|---|
| Model first | Accuracy on a benchmark | No decision changes | Research exploration |
| Data first | Clean, complete datasets | Endless preparation | Regulated reporting |
| Decision first | Expected value of choices | Requires stakeholder honesty | Almost always |
| Vendor first | Feature adoption | Criteria set by seller | Commodity capability |
| Gut feel only | Speed | Unpriced error costs | Low stakes, reversible |

## Failure modes & traps

The classic trap is the orphan metric: improving a score nobody is empowered to act on. Second is symmetric-error thinking, treating false positives and false negatives as equal when their costs differ by orders of magnitude. Third is evidence theatre — analysis commissioned to justify a decision already made, which decision intelligence exposes by asking what evidence would flip the choice; if nothing would, stop analysing. Fourth is ignoring reversibility: demanding pilot-grade evidence for an irreversible commitment, or committee-grade evidence for a cheap, reversible test. Fifth is the missing owner, where a model is built for "the business" and therefore for nobody. Finally, beware precision about the wrong quantity: a beautifully calibrated probability is worthless if the action it informs cannot be taken in time.

## Interview follow-ups

1. **How do you start an AI project?** With a decision brief: decision, owner, alternatives, error costs, evidence threshold and kill criteria, before any model discussion.
2. **Accuracy rose but value did not. Why?** Probably the improvement sat where decisions do not flip, or error costs were asymmetric and the threshold was set for accuracy rather than expected value.
3. **How do you set a classification threshold?** From the error-cost ratio: act when $P(\text{benefit}) \times \text{benefit}$ exceeds the expected false-positive and action costs.
4. **When should you not build the model?** When better predictions would rarely change the decision, when a rule captures most value, or when data fixes cost more than the decision is worth.
5. **How does reversibility change your approach?** Reversible decisions get fast tests and light sign-off; irreversible ones get stronger evidence, explicit accountability and pre-agreed kill criteria.

## Mastery check

- Write a one-page decision brief for a real or hypothetical decision, including alternatives, error costs, evidence needed and kill criteria, with no mention of models until the final section.
- Explain in 60 seconds why framing precedes modelling, and give one example where higher accuracy reduced value.
- Derive an action threshold from stated error costs and defend it against a default 0.5 cut-off.

## Sources

- Cassie Kozyrkov, via Marton Gaspar creator-list post: https://www.linkedin.com/posts/martongaspar_a-10k-consultant-gives-you-a-slide-deck-activity-7475930749859262464-Cf7w
