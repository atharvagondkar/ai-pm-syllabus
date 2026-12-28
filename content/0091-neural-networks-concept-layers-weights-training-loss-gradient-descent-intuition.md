---
title: Neural Networks — Overview & Map
group: TRACK B — AI Product Management (core to frontier)
order: 91
---

# Neural Networks — Overview & Map

Neural networks split into forward pass/architectures and training/backpropagation/optimisation, each derived with worked numbers, code, diagnostics and PM economics. This hub synthesises what a network is, how loss and gradient descent turn data into weights, and how a PM should reason about capacity, compute, latency, and failure.

## The map

| Sub-topic | Dedicated page | One-line essence |
| --- | --- | --- |
| Forward Pass & Architectures | [Forward Pass & Architectures](0091a-neural-networks-forward-pass-and-architectures.html) | Layers, activations, residuals, FLOPs |
| Training, Backpropagation & Optimisation | [Training, Backpropagation & Optimisation](0091b-neural-network-training-backpropagation-optimisation.html) | Loss, AdamW, schedules, regularisation, diagnostics |

## Definition

A neural network is a parameterised function $f_{\theta}(x)$ built by composing affine transformations with elementwise non-linearities. The input $x$ may be a vector of transaction features, an image tensor, a sequence of token embeddings, or an audio spectrogram. Each layer computes a weighted sum of the previous layer's outputs, adds a bias, and applies an activation function such as ReLU, GELU, sigmoid, or tanh. The final layer maps the last hidden representation to the task output: a fraud probability, a class score, a price, an embedding, or next-token logits. The parameters $\theta$ — all weights and biases — are not hand-written rules. They are learned by minimising a loss function over training examples. Architecture defines the family of functions available and the inductive bias; training selects one function from that family using data, optimisation, and regularisation. That distinction matters commercially: buying a bigger architecture buys capacity and inference cost, not automatically realised quality.

## Intuition: from weighted votes to learned features

Think of one neuron as a soft, weighted vote. It asks: how much does each incoming signal count, and does the total cross a threshold? A single neuron can only draw one straight decision boundary, so it can separate "high amount and foreign country" from the rest only crudely. A layer of neurons draws many boundaries at once, each sensitive to a different pattern. The next layer combines those pattern detectors into higher-level concepts: velocity bursts plus device mismatch plus unusual merchant category becomes a coordinated account-takeover signature, even though no engineer explicitly coded that conjunction. Depth therefore buys compositional reuse. Early layers learn reusable primitives; later layers specialise them for the task. Width buys parallelism — more alternative patterns at the same level of abstraction. The activation function is what makes depth meaningful. Without non-linearity, stacking affine layers collapses algebraically into a single affine map, so a hundred-layer network would be no more expressive than logistic regression. With ReLU or GELU between layers, each layer can bend, fold, and partition the input space, letting the network approximate highly non-linear functions with far fewer units than a shallow model would need.

## Formal theory

For layer $l$ with input $a^{(l-1)}$, weight matrix $W^{(l)}$, bias $b^{(l)}$, and activation $\phi$, the forward pass is:

$$z^{(l)} = W^{(l)} a^{(l-1)} + b^{(l)}, \qquad a^{(l)} = \phi(z^{(l)})$$

For a binary classifier the output layer often produces a logit $s$, converted to a probability by the sigmoid $\hat{y} = \sigma(s) = 1/(1+e^{-s})$. Training minimises average loss plus a regularisation penalty:

$$\mathcal{L}(\theta) = \frac{1}{N}\sum_{i=1}^{N} \ell(f_{\theta}(x_i), y_i) + \lambda \|\theta\|_2^2$$

For binary labels, $\ell$ is usually cross-entropy, $\ell = -[y\log\hat{y} + (1-y)\log(1-\hat{y})]$, which penalises confident wrong predictions heavily and connects naturally to probability calibration. For regression, mean squared error or Huber loss is common; for ranking, pairwise or listwise losses encode relative order directly. The loss is a product decision disguised as mathematics: it states what kind of error hurts, how asymmetrically, and therefore what behaviour the model will optimise when trade-offs are unavoidable.

Gradient descent updates parameters opposite the loss gradient, $\theta \leftarrow \theta - \eta \nabla_{\theta}\mathcal{L}$, where $\eta$ is the learning rate. Backpropagation computes $\nabla_{\theta}\mathcal{L}$ efficiently by applying the chain rule backwards through the layers, reusing intermediate derivatives so the cost is roughly a small constant multiple of the forward pass rather than one pass per parameter. In practice training uses mini-batches: stochastic gradient descent estimates the gradient on a subset of examples, trading exactness for speed and a useful amount of noise. Modern optimisers such as AdamW adapt per-parameter step sizes using running averages of gradients and squared gradients, and decouple weight decay from the gradient update. Learning-rate schedules — warmup, cosine decay, step decay — control the exploration-to-refinement arc: large steps early to traverse the loss landscape, smaller steps late to settle into a good minimum.

Two classical results frame expectations. The universal approximation theorem says a sufficiently wide network with a non-linear activation can approximate any continuous function on a compact domain, but it says nothing about how much data, compute, or optimisation effort that approximation requires. Scaling laws show test performance improves with data, parameters, and compute with diminishing returns. Overfitting memorises training idiosyncrasies; underfitting reflects insufficient capacity or features. Regularisation — weight decay, dropout, early stopping, augmentation — prefers simpler solutions that transfer.

## Worked example (hypothetical)

Consider a hypothetical miniature fraud scorer with two inputs: normalised amount $x_1 = 0.8$ and velocity signal $x_2 = 0.5$. One hidden layer has two ReLU units. Unit 1 has weights $(0.6, -0.4)$ and bias $0.1$, so $z_1 = 0.6(0.8) - 0.4(0.5) + 0.1 = 0.48 - 0.20 + 0.10 = 0.38$, and $a_1 = \max(0, 0.38) = 0.38$. Unit 2 has weights $(-0.2, 0.9)$ and bias $-0.3$, so $z_2 = -0.2(0.8) + 0.9(0.5) - 0.3 = -0.16 + 0.45 - 0.30 = -0.01$, and $a_2 = \max(0, -0.01) = 0$. The output logit uses weights $(1.5, 2.0)$ and bias $-0.7$: $s = 1.5(0.38) + 2.0(0) - 0.7 = 0.57 - 0.70 = -0.13$. The probability is $\sigma(-0.13) = 1/(1+e^{0.13}) \approx 1/2.139 \approx 0.468$. If the true label is fraud, $y = 1$, cross-entropy loss is $-\log(0.468) \approx 0.759$. The gradient of loss with respect to the logit is $\hat{y} - y = 0.468 - 1 = -0.532$, so gradient descent will increase weights that raise the logit for this pattern. With learning rate $\eta = 0.1$, the output weight on unit 1 updates by $-\eta \times (-0.532) \times a_1 = 0.1 \times 0.532 \times 0.38 \approx 0.0202$, moving from $1.500$ to about $1.520$. Unit 2 receives no gradient through the ReLU because it was inactive — a tiny illustration of dead units. One example moves weights slightly; millions of examples, averaged in mini-batches, carve the decision surface. The PM lesson is that scores near $0.47$ are not "almost fraud" in any absolute sense until calibration on representative traffic proves that among transactions scored $0.47$, roughly 47 percent are truly fraudulent.

## Architecture families compared

| Family | Inductive bias | Typical use | Cost / risk note |
| --- | --- | --- | --- |
| MLP | None beyond tabular mixing | Tabular scoring, embeddings head | Needs good features; weak on raw sequences/images |
| CNN | Locality, translation sharing | Images, spectrograms, document scans | Efficient; limited long-range context |
| RNN / LSTM | Sequential state | Streaming signals, legacy speech | Hard to parallelise; vanishing gradients |
| Transformer | Attention over tokens | Language, multimodal, ranking sequences | Quadratic attention cost without optimisations |
| Gradient-boosted trees (baseline) | Axis-aligned splits | Tabular fintech risk | Often beats MLPs on small tabular data |

In fintech, networks are not automatically superior for tabular credit or fraud data with few labelled defaults; boosted trees may win on accuracy, interpretability, and cost. Networks earn their keep when raw structure — text, images, sequences, graphs — lets representation learning replace manual feature engineering, or when scale makes small gains worth large serving cost.

## Training economics and PM decisions

Three budgets interact. Data budget: labelled examples, label latency, and label quality usually bind harder than architecture; fraud labels arriving after chargeback windows mean the model trains on the past. Compute budget: training cost scales roughly with parameters times examples, and hyperparameter search multiplies any single-run estimate. Inference budget: latency, throughput, and cost per thousand predictions decide whether a model fits an authorisation path or only offline review. Demand learning curves, slice metrics, calibration plots, and cost-per-decision alongside headline AUC, and sequence work as baseline first, error analysis second, architecture escalation only where errors show representational limits.

## Failure modes

- **Vanishing or exploding gradients:** deep stacks multiply many derivatives; residuals, normalisation, careful initialisation, and gradient clipping mitigate.
- **Dead ReLUs and saturation:** units stuck inactive or sigmoids pinned at extremes stop learning; GELU, leaky variants, and sane learning rates help.
- **Overfitting and leakage:** memorising training data, or training on features unavailable at decision time, inflates offline metrics and collapses live.
- **Distribution shift:** new fraud tactics, product launches, or population change make yesterday's weights stale; monitoring and retraining cadence are part of the product.
- **Miscalibration:** ranking can be excellent while probabilities are wrong, breaking thresholding, expected-loss pricing, and review-capacity planning.
- **Shortcut learning:** the network exploits spurious correlations — a merchant descriptor format, a device artefact — that vanish or invert in production.
- **Adversarial and feedback effects:** attackers probe the model, and declined transactions never generate outcome labels, creating selective-label bias.

## How to choose and sequence

Architecture is inductive bias plus capacity plus inference cost; training recipe and data determine realised quality. Budget compute with tuning multiplier. Start from the decision and its error costs, establish a strong non-neural baseline, inspect errors by slice, then choose the smallest architecture whose bias matches the data structure. Validate calibration and latency under production-like load before celebrating offline gains, and plan monitoring, rollback, and retraining before launch rather than after the first incident.

## Interview follow-ups

**1. Why do neural networks need non-linear activations?** Without them, composed affine layers collapse to one affine function, so depth adds parameters without expressiveness. Non-linearity lets each layer partition the space differently, enabling compositional features.

**2. How does backpropagation differ from gradient descent?** Backpropagation is the algorithm that computes gradients efficiently via the chain rule; gradient descent is the optimisation rule that uses those gradients to update parameters. AdamW changes the update rule, not the gradient computation.

**3. When would you not use a neural network for fraud scoring?** With small, tabular, heavily regulated data, boosted trees or logistic regression may match quality with better interpretability, faster training, and easier adverse-action explanations. Networks win when raw sequences, text, or scale justify representation learning.

**4. What does the learning rate control, and what goes wrong at extremes?** It scales each update step. Too large diverges or oscillates; too small trains slowly and may settle in poor minima. Warmup plus decay schedules balance early progress against late refinement.

**5. AUC improved but business loss worsened — how?** Possibly miscalibration shifted effective thresholds, gains concentrated in low-value slices, latency hurt approval rates, or the operating point moved review queues beyond capacity. Inspect calibration, slice economics, and the chosen threshold, not ranking alone.

## Cheat sheet

- Neuron: weighted sum plus bias, then activation; layer: many neurons in parallel; depth: composition.
- Loss encodes error costs; cross-entropy for probabilities, MSE/Huber for regression, ranking losses for order.
- Backprop computes gradients; SGD/AdamW applies updates; learning-rate schedule shapes the journey.
- Capacity without data overfits; data without capacity underfits; regularisation trades fit for transfer.
- Always report calibration, slices, latency, and cost per decision beside headline accuracy.
- Baseline first, smallest sufficient architecture, monitor drift, plan rollback and retraining.

## Sources

- Goodfellow, Bengio & Courville, Deep Learning: [https://www.deeplearningbook.org/](https://www.deeplearningbook.org/)
- PyTorch documentation: [https://pytorch.org/docs/stable/](https://pytorch.org/docs/stable/)
- Nielsen, Neural Networks and Deep Learning: [http://neuralnetworksanddeeplearning.com/](http://neuralnetworksanddeeplearning.com/)
