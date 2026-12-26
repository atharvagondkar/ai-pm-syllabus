---
title: AI vs ML vs deep learning vs GenAI
group: TRACK B — AI Product Management (core to frontier)
order: 81
---
# AI vs ML vs deep learning vs GenAI

> B1. AI/ML foundations [P0/L2]

## Definition

Artificial intelligence (AI) is the broad field of systems that perform tasks associated with human intelligence: perception, language, reasoning, decision-making. Machine learning (ML) is the subset where behaviour is learned from data rather than hand-coded rules: a model fits parameters to examples to minimise a loss function. Deep learning (DL) is ML using multi-layer neural networks that learn hierarchical representations directly from raw inputs like pixels, audio or text. Generative AI (GenAI) is the subset — mostly deep learning — whose models produce new content (text, images, code, audio) by modelling the distribution of training data, exemplified by large language models (LLMs) and diffusion models. The nesting is: AI ⊃ ML ⊃ DL ⊃ (most of) GenAI, with exceptions at each boundary.

## Intuition

Think of it as decreasing hand-specification. A rules engine for fraud ("block if amount > limit and country changes") is AI in the old symbolic sense but not ML: a human wrote every rule. A gradient-boosted model scoring fraud probability from labelled transactions is ML but not deep learning. A neural network reading cheque images is deep learning but not generative: it classifies, it does not create. An LLM drafting a dispute letter is generative. The practical PM question is never "is it AI?" but "what is learned, from what data, with what failure modes, and how do we evaluate it?"

## How it works

Classical ML (logistic regression, random forests, XGBoost) works on tabular features a human engineered, trains in minutes on CPUs, and produces a score or class. Deep learning replaces feature engineering with representation learning: given enough data and compute, stacked layers learn edges → shapes → objects, or tokens → syntax → semantics. Training uses backpropagation and gradient descent; inference cost scales with model size. Foundation models push this further: one large model pre-trained on broad data (trillions of tokens for LLMs) is adapted to many tasks via prompting or fine-tuning, shifting product work from training models to evaluating and constraining them.

GenAI's defining property is open-ended output. A classifier's output space is fixed (fraud / not fraud), so accuracy, precision and recall fully describe quality. A generator's output space is effectively infinite, so quality is multi-dimensional — correctness, groundedness, tone, safety — and evaluation needs rubrics, human review and LLM-as-judge. Generators also hallucinate: they produce fluent output unanchored to fact, a failure mode classifiers do not have in the same way. Costs differ too: classical ML inference is fractions of a cent; LLM inference is priced per token and can dominate unit economics at scale.

## Diagram

```text
+-----------------+
| AI: broad field |
  +-----------------------+
  | ML: learned from data |
    +----------------------------+
    | Deep learning: neural nets |
      +--------------------------+
      | GenAI: generates content |
      +--------------------------+
```

## Worked example (hypothetical)

Hypothetical: a support-automation roadmap, four layers. (1) Rules: if the message contains an order ID and the word "refund", route to refunds queue — AI-era automation, brittle. (2) ML classifier: trained on 200,000 labelled tickets, predicts intent with 92% accuracy — measurable, cheap. (3) Deep learning: a transformer-based model reads ticket + account history to predict churn risk, learning language representations no one hand-engineered. (4) GenAI: an LLM drafts the reply using retrieved policy documents, a human agent approves; quality measured by edit rate and CSAT, cost hypothetical $0.01–0.03 per draft. A sane PM ships layer 2 first (bounded, evaluable), adds layer 4 where drafting time is the bottleneck, and keeps rules for hard constraints like "never promise a refund above policy limit".

## Comparisons & trade-offs

| Layer | Learns from | Output | Evaluation | Typical cost/latency |
|---|---|---|---|---|
| Rules / symbolic AI | Human-written logic | Deterministic action | Unit tests, coverage | ~Zero; brittle to change |
| Classical ML | Labelled tabular data | Score / class | Accuracy, AUC, precision/recall | Tiny; milliseconds |
| Deep learning | Large raw datasets | Class, embedding, score | Task metrics + slices | GPU training; cheap-ish inference |
| GenAI / LLM | Pre-trained on broad corpora | Open-ended content | Rubrics, judges, human review | Per-token; 100ms–seconds |

## Failure modes & traps

- Buying GenAI for a classification problem: an LLM call to decide "spam or not" is slower, pricier and less accurate than a small classifier.
- Assuming deep learning beats XGBoost on tabular data; on structured business data, gradient boosting frequently wins with far less data.
- Treating LLM fluency as correctness; generators optimise plausibility, not truth.
- Ignoring data requirements: ML needs labelled examples of the thing you predict; no labels, no supervised model, whatever the vendor claims.
- Conflating a demo with a system: GenAI demos hide evaluation, guardrails, latency and cost work, which is most of the product.

## Interview follow-ups

**Q: When would you use rules instead of ML?** A: When the logic is known, stable and must be auditable — regulatory limits, eligibility gates, safety constraints — or when labelled data does not exist yet. Rules also make a good baseline and a guardrail layer around models.

**Q: Why did deep learning win in vision and language but not everywhere?** A: Because raw, high-dimensional inputs (pixels, text) reward learned representations and those domains had huge datasets plus GPU compute. Tabular business data has meaningful hand-built features and smaller datasets, so classical ML stays competitive.

**Q: What changes for a PM when the model is generative?** A: Evaluation becomes the core skill: defining quality rubrics, building golden datasets, measuring groundedness and edit/acceptance rates, and designing UX for wrong answers. Cost and latency per request also become product variables, not engineering details.

**Q: Is an LLM "understanding" the user?** A: It models statistical patterns of language extremely well, which produces behaviour that often looks like understanding, but it has no grounded world model or accountability. For product decisions I treat it as a powerful, fallible generator that needs retrieval, constraints and evaluation — the philosophy does not change the roadmap.

## Cheat sheet

- AI ⊃ ML ⊃ deep learning; GenAI = models that generate content, mostly DL.
- Classifier: fixed output space, accuracy metrics. Generator: open output, rubric evaluation.
- Tabular data → try XGBoost before neural nets. Raw text/image/audio → DL.
- Hallucination is a GenAI-native failure mode; design for it.
- PM question: what is learned, from what data, evaluated how, at what unit cost?
