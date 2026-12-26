---
title: neural networks concept (layers, weights, training, loss, gradient descent intuition)
group: TRACK B — AI Product Management (core to frontier)
order: 91
---
# neural networks concept (layers, weights, training, loss, gradient descent intuition)

> B1. AI/ML foundations [P0/L2]

## Definition

A neural network is a function composed of layers of simple units (neurons). Each unit computes a weighted sum of its inputs plus a bias, then applies a non-linear activation: a = φ(w·x + b), with φ commonly ReLU (max(0, z)) in hidden layers and sigmoid/softmax at the output. Weights w are parameters learned from data. Training minimises a loss function (cross-entropy for classification, squared error for regression) via gradient descent: compute gradients of loss w.r.t. every weight by backpropagation (the chain rule applied layer by layer), then step weights opposite the gradient, scaled by a learning rate, over many batches of examples (epochs).

## Intuition

Each layer re-represents the input in a more useful coordinate system: raw pixels → edges → textures → parts → objects; tokens → syntax → meaning. Non-linearity is the magic ingredient — without it, stacked layers collapse into one linear function. Gradient descent is walking downhill in a landscape with millions of dimensions, feeling the slope (gradient) at your feet: too small a learning rate and training crawls; too large and you bounce out of the valley. Modern deep learning works because architectures (convolutions, transformers), huge data, GPU parallelism and tricks (normalisation, residual connections, Adam optimiser) make this optimisation reliable at scale.

## How it works

Forward pass: inputs flow through layers producing predictions. Loss compares predictions to labels. Backward pass: backpropagation distributes blame — how much each weight contributed to the error. Update: w ← w − η·∂L/∂w, with η the learning rate; optimisers like Adam adapt per-parameter step sizes using gradient history. Mini-batches (32–1024 examples) balance gradient noise and hardware efficiency. Regularisation: weight decay, dropout (randomly zeroing units during training), early stopping on validation loss, data augmentation. Key architectures: MLPs for tabular/embeddings, CNNs for images, RNNs historically for sequences, transformers now dominant for language and increasingly vision/audio.

Scale intuition: a modest network has millions of parameters; LLMs have billions to trillions. Training cost ≈ 6 × parameters × tokens FLOPs is the standard rough estimate for transformers. Inference cost scales with parameters and sequence length, which is why model size is a unit-economics decision. Overparameterised networks can memorise training data yet still generalise well in practice (double descent), especially with regularisation and early stopping — measure validation performance rather than trusting classical intuition alone.

Failure physics: vanishing/exploding gradients in deep stacks (mitigated by residual connections and normalisation), dead ReLUs, loss plateaus, and sensitivity to learning-rate schedule (warmup then decay is standard).

## Diagram

```text
        [Input features]
            |
            v
        [Layers: weights + non-linearity]
            |
            v
        [Output prediction]
            |
            v
        [Loss vs true label]
            |
            v
        [Gradient descent updates weights]
```

## Worked example (hypothetical)

Hypothetical: a document-classification network for KYC uploads (passport / driving licence / utility bill / other). Input image → CNN layers → 4-way softmax. Training: 120,000 labelled images, cross-entropy loss falls from 1.38 (≈ ln 4, random guessing) to 0.12 over 15 epochs; validation accuracy 96.2%, with most errors between utility bill and "other". The PM reads this as: the model is good enough to auto-route with a confidence threshold — auto-accept above 0.95 softmax (hypothetical 88% of volume at 99.1% accuracy), human review below. Value = review cost avoided on 88% of volume minus error cost; the threshold, not raw accuracy, is the product lever. Note softmax confidence is not automatically calibrated; check reliability before trusting 0.95 to mean 95%.

## Comparisons & trade-offs

| Concept | What it controls | PM implication |
|---|---|---|
| Layers/depth | Representational power | More capacity, more data/compute needed |
| Weights/parameters | Model size, memory | Inference cost and latency |
| Activation (ReLU etc.) | Non-linearity | Without it, no deep learning |
| Loss function | What "wrong" means | Choose to match business cost asymmetry |
| Learning rate | Step size in optimisation | Training stability; schedule matters |
| Batch size | Gradient noise vs speed | Hardware efficiency, generalisation |
| Dropout/weight decay | Regularisation | Generalisation vs memorisation |

## Failure modes & traps

- Training loss falling while validation loss rises: overfitting; early-stop and regularise.
- Treating softmax outputs as calibrated probabilities without checking.
- Data leakage through augmentation or duplicates across splits inflating validation scores.
- Assuming bigger is better when labelled data is small; transfer learning from a pre-trained model usually wins.
- Ignoring inference cost/latency: a model too slow for the checkout flow is a failed product regardless of accuracy.
- Loss function mismatch: optimising plain accuracy when false negatives cost 50× false positives; weight the loss or tune the threshold.

## Interview follow-ups

**Q: Explain gradient descent simply.** A: We have millions of dials (weights) and one score of wrongness (loss). Calculus tells us how turning each dial affects wrongness; we nudge every dial a small step in the direction that reduces wrongness, repeat over the data many times. Learning rate is step size; backpropagation is the efficient bookkeeping.

**Q: Why do neural nets need so much data?** A: They learn representations instead of using hand-built features, so they must discover structure from examples. Pre-training/transfer learning changes the equation: start from a model that already learned general structure, fine-tune on your smaller dataset.

**Q: What would make you choose a neural net over XGBoost?** A: Unstructured inputs (text, image, audio), high-cardinality embeddings, or very large data where representation learning pays. For typical tabular business data, boosting is faster to build, tune and explain.

**Q: How do you know training is going well?** A: Training and validation loss curves: both falling, gap modest; validation metric improving on the business-relevant slice; no NaNs or plateaus. I ask for curves and slice metrics, not a single final number.

## Cheat sheet

- Neuron: a = φ(w·x + b); non-linearity makes depth meaningful.
- Training = forward, loss, backprop gradients, w ← w − η·gradient, repeat.
- Adam + warmup/decay schedules are the modern default optimiser recipe.
- Loss choice encodes cost asymmetry; thresholds finish the job.
- Parameters → inference cost; architecture → inductive bias; data → ceiling.
