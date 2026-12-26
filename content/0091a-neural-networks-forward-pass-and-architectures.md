---
title: Neural Networks: Forward Pass & Architectures — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 91.1
---

# Neural Networks: Forward Pass & Architectures — Complete Deep Dive

A neural network composes simple units — weighted sums plus nonlinear activations — into layers that learn hierarchical representations. This lesson covers the forward pass: neurons, layers, activations (ReLU, GELU, sigmoid, softmax), depth/width, parameter counting, architecture families (MLP, CNN, RNN, Transformer pointers), normalisation, residual connections, and output heads matched to tasks. Training mechanics (loss, backpropagation, optimisers) follow in lesson 0091b. For PMs, architecture literacy means estimating capacity, latency and data needs, recognising inductive biases (convolution = locality, attention = content-based routing), and asking vendors precise questions instead of accepting 'deep learning' as explanation.

This lesson is written to expert depth for an AI product manager: intuition first, then the formal core with derivations in KaTeX, a fully worked numerical example, runnable-style code, comparisons, failure modes, product decisions, interview questions with model answers, practice problems with solutions, and a cheat sheet. Read it actively — recompute every number, and for each formula ask what decision it changes, what assumption it hides, and what breaks when that assumption fails in production data.

## 1. Intuition and mental model

Each neuron asks a soft question: weighted evidence sum, thresholded nonlinearly. Layers ask questions about previous answers, building features from features — edges to textures to objects, tokens to phrases to meaning. Without nonlinearity, stacked layers collapse to one linear map; activation functions are what make depth powerful. Architecture is prior knowledge about structure: convolutions assume locality/translation invariance, recurrence assumes sequence order, attention assumes content-based interaction. Choosing architecture is choosing which patterns are easy to learn from limited data.

<svg viewBox="0 0 640 170" width="100%" height="auto" role="img" aria-label="Flow diagram: Inputs x to Layers: affine + nonlinearity to Representations to Output head" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="85" dy="0">Inputs x</tspan></text>
<line x1="152" y1="80" x2="171" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="175" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="240" dy="0">Layers: affine +</tspan><tspan x="240" dy="16">nonlinearity</tspan></text>
<line x1="307" y1="80" x2="326" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="330" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="395" dy="0">Representations</tspan></text>
<line x1="462" y1="80" x2="481" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="485" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="550" dy="0">Output head</tspan></text>
</svg>

*Figure 1: The working flow for neural network forward pass and architectures — Inputs x → Layers: affine + nonlinearity → Representations → Output head. Keep this chain in mind: most production failures are a break in one link, not a mysterious property of the model.*

## 2. Formal core and derivations

$$h^{(l)}=\phi\left(W^{(l)}h^{(l-1)}+b^{(l)}\right), \qquad h^{(0)}=x$$

Layer recursion: affine transform $W h+b$ then elementwise nonlinearity $\\phi$. $W$ shape (out×in); parameter count $\\sum_l (d_{l-1}d_l+d_l)$.

$$\text{ReLU}(z)=\max(0,z), \quad \sigma(z)=\frac{1}{1+e^{-z}}, \quad \text{GELU}(z)\approx z\Phi(z)$$

Activations: ReLU cheap, sparse, dead-neuron risk; sigmoid saturates (hidden layers avoid); GELU smooth, Transformer standard. Output activations: sigmoid binary, softmax multi-class, linear regression.

$$\hat{y}=W^{(L)}h^{(L-1)}+b^{(L)} \quad\text{(logits)}, \qquad p=\text{softmax}(\hat{y})$$

Output head produces logits; loss consumes logits directly (numerically stable cross-entropy). Probabilities for display/decision after softmax/sigmoid + calibration check.

$$h_{l+1}=h_l+F(h_l) \quad\text{(residual connection)}$$

Residual/skip connections let gradients flow and layers learn corrections; enabled very deep networks (ResNet, Transformers). LayerNorm stabilises activations across features.

$$\text{FLOPs}\approx 2\times\text{parameters}\times\text{tokens/examples}$$

Compute estimate: forward pass roughly 2 FLOPs per parameter per token; training ~3x forward (forward+backward). Latency/cost budgeting starts here.

### Derivation / step-by-step reasoning

1. Universal approximation: one hidden layer wide enough approximates any continuous function on compact set — existence, not learnability/efficiency. Depth gives parameter efficiency for compositional functions.
2. Linear collapse: composition of affine maps is affine; nonlinearity essential. Proof by substitution.
3. Parameter counting worked per layer; embedding tables often dominate (vocab×dim); attention projections $4d^2$ per layer approx.
4. Inductive bias analysis: CNN weight sharing → translation equivariance; RNN recurrence → sequential state; attention → pairwise content interaction, permutation equivariant without positional encoding.
5. Normalisation: BatchNorm (batch statistics, train/serve discrepancy) vs LayerNorm (per-example, Transformer standard) vs RMSNorm.

Notice what the derivation buys you as a PM. It tells you which quantities are estimated from data, which are chosen by you (thresholds, costs, hyperparameters, label definitions), and which are assumptions you are silently making about the world. In model reviews, separate those three buckets explicitly: arguments about data are settled with diagnostics, arguments about choices are settled with costs and strategy, and arguments about assumptions are settled with experiments or monitoring. Conflating them is how teams talk past each other for weeks.

## 3. Mechanism in depth

### Depth, width, capacity

Depth builds hierarchy, width builds feature diversity. Capacity vs data/regularisation determines generalisation (lesson 0084b). Overparameterised regime behaves differently — validate empirically.

**Product implication.** Ask parameter count, training data size, regularisation, validation curves — capacity claims need context.

**Watch out.** Bigger architecture as default; latency/cost/data hunger ignored.

### Activations and saturation

ReLU family avoids vanishing gradients for positive side; sigmoid/tanh saturate. Dead ReLUs (always negative) waste capacity; LeakyReLU/GELU mitigate. Activation choice interacts with initialisation.

**Product implication.** Training instability questions: activation, initialisation, normalisation, learning rate — the usual suspects.

**Watch out.** Sigmoid hidden layers in deep nets; vanishing gradients blamed on data.

### Architecture families and inductive bias

MLP tabular/embeddings; CNN images/audio locality; RNN/LSTM sequences (largely superseded); Transformer language/vision/multimodal; GNN relational data; diffusion generation. Match bias to data structure.

**Product implication.** Vendor architecture claim → what structure does it assume, does our data have it?

**Watch out.** Transformer for tiny tabular data; MLP for raw images.

### Residuals and normalisation

Skip connections + LayerNorm make deep training stable; pre-norm vs post-norm affects optimisation. These plumbing details decide whether depth helps or diverges.

**Product implication.** Deep model failing to train: check residuals/norm/init before data blame.

**Watch out.** Removing 'unnecessary' norm/residual in reimplementation; training collapses.

### Output heads and multi-task

Classification/regression/ranking/embedding heads share backbone representations. Multi-task learning shares statistical strength, risks negative transfer. Head/loss must match task framing (lesson 0083).

**Product implication.** Backbone reuse economics: one representation, many products; governance of shared updates.

**Watch out.** Single head forced to serve conflicting objectives without weighting discussion.

### Inference cost and latency

Parameters, sequence length, batch size, precision (fp16/int8), hardware determine latency/COGS. Attention quadratic in sequence length (vanilla). Distillation/pruning/quantisation compress.

**Product implication.** Cost per 1k inferences at production batch/latency SLA in every proposal.

**Watch out.** Accuracy-only comparison; serving cost discovered post-launch when traffic scales and unit economics turn negative despite strong offline metrics and satisfied early users in the pilot cohort.

## 4. Worked numerical example

MLP: input 20 features → hidden 64 → hidden 32 → output 1. Transformer layer d=512, sequence 1024.

1. MLP params: layer1 $20\\times64+64=1{,}344$; layer2 $64\\times32+32=2{,}080$; output $32\\times1+1=33$; total 3,457 parameters — tiny; tabular GBM likely competitive, NN needs justification.
2. Transformer layer approx: attention projections $4d^2=4\\times262{,}144=1{,}048{,}576$; MLP block $8d^2$ (4x expansion, two matrices) $=2{,}097{,}152$; total ≈3.1M params/layer before embeddings/norms. 12 layers ≈38M.
3. Forward FLOPs/token ≈$2\\times38M=76M$; sequence 1024 → 78 GFLOPs per forward pass approx (attention score term additional). Latency/cost budgeting from arithmetic, not vibes.
4. Activation check: hidden ReLU, output logit + sigmoid for binary; probabilities calibrated separately before money decisions.

**Interpretation.** Parameter/FLOP arithmetic demystifies architecture proposals and exposes cost drivers before procurement.

Redo this calculation with the numbers changed by roughly twenty percent in each direction. If your decision flips under small perturbations, the honest output is not a point answer but a sensitivity statement: here is the range over which the decision holds, and here is the measurement that would narrow it. That habit — reporting the stability of a conclusion, not just the conclusion — is what separates expert product judgment from dashboard reading.

## 5. Code

```python
import torch, torch.nn as nn
class MLP(nn.Module):
    def __init__(self, d_in=20, hidden=(64,32)):
        super().__init__()
        layers, d = [], d_in
        for h in hidden:
            layers += [nn.Linear(d,h), nn.ReLU(), nn.Dropout(0.1)]
            d = h
        layers += [nn.Linear(d,1)]          # logit output
        self.net = nn.Sequential(*layers)
    def forward(self, x):
        return self.net(x).squeeze(-1)      # logits; loss = BCEWithLogits
m = MLP()
print("params", sum(p.numel() for p in m.parameters()))  # 3457
print(m(torch.randn(4,20)).shape)           # torch.Size([4])
```

- Logits out, BCEWithLogitsLoss in training: numerically stable, avoids sigmoid saturation in loss.
- Dropout active train only; model.eval() at inference — forgetting causes nondeterministic serving.
- Count parameters/FLOPs in design review; compare latency at production batch/sequence lengths.

Treat the code as a specification, not a demo. Every line encodes a decision a PM should be able to defend: what data is allowed in, what is held out, what metric is computed, and what would be logged in production so the same calculation can be repeated after launch. If a prototype cannot be re-run on next month's data with the same semantics, it is not evidence yet — it is an anecdote with syntax.

## 6. Comparisons and trade-offs

| Architecture | Inductive bias | Data | Watch |
|---|---|---|---|
| MLP | None (generic) | Tabular, embeddings | Needs feature engineering/regularisation |
| CNN | Locality, translation | Images, audio, signals | Receptive field, augmentation |
| RNN/LSTM | Sequential state | Sequences (legacy) | Vanishing gradients, slow serial |
| Transformer | Content-based attention | Language, vision, multimodal | Quadratic attention, data hunger |
| GNN | Relational message passing | Graphs, fraud rings | Oversmoothing, scaling |
| Diffusion | Iterative denoising | Image/audio generation | Sampling cost/latency |

Architecture = inductive bias + capacity + cost. Match bias to data structure, size capacity to data, budget inference from FLOPs — then training recipe (next lesson) determines realised quality.

### Diagnostics checklist

Before trusting any result on neural network forward pass and architectures, run five diagnostics. First, slice performance by segment, time period and input source; aggregates conceal concentrated failure. Second, compare against the simplest credible baseline and state the improvement in business units, not only in metric points. Third, inspect the worst errors individually — twenty read failures teach more than a fourth decimal of aggregate score. Fourth, test sensitivity: perturb thresholds, costs, prevalence or horizon and report where the decision flips. Fifth, verify the production path end to end — feature freshness, latency, logging, fallback behaviour — because a correct model behind a broken pipeline is a broken product. Record all five in the launch review; absence of a diagnostic is itself a finding.

Record the comparison as a decision, not a preference: options considered, evidence for each, costs assumed, operating region or population where the choice holds, and the trigger that would reopen it. Future teams inherit the context that made the choice rational, and can tell whether changed conditions invalidate it or whether it still stands. This decision record — a short paragraph in the launch review — prevents both cargo-culting the choice into unsuitable settings and relitigating it from scratch every quarter. Where evidence is thin, say so explicitly and size the rollout to the uncertainty: shadow mode, canary, or limited segment first, with the measurement that will resolve the open question named in advance.

## 7. Failure modes and traps

**Linear collapse misunderstanding.** Deep stack without nonlinearity = linear model. Activations essential.

**Capacity/data mismatch.** Huge net, tiny data, no pretraining/regularisation. Validation curves expose.

**Train/serve mode bugs.** Dropout/BatchNorm eval mode forgotten. Determinism tests in serving.

**Latency surprise.** Quadratic attention/long sequences unbudgeted. FLOP arithmetic early.

**Head/loss mismatch.** Softmax for multi-label, MSE for probabilities. Framing review.

## 8. PM decisions, metrics and launch judgment

- Ask architecture inductive bias vs data structure fit.
- Require parameter/FLOP/latency/cost-per-inference arithmetic.
- Backbone reuse vs negative transfer in multi-task proposals.
- Serving determinism/mode tests in launch checklist.
- Baseline classical model before deep architecture approval on tabular data, with identical evaluation splits and serving constraints applied to both contenders.

Frame the launch decision before seeing results: primary metric, guardrails, minimum improvement worth shipping, evaluation population, and rollback trigger. Pre-committing prevents the most common self-deception in AI products — searching across metrics, segments and thresholds until something looks good, then narrating that as the plan. If the result misses the bar, the options are improve, narrow the scope, add a human in the loop, or kill; quietly moving the bar is not on the list.

In a launch or interview setting, present neural network forward pass and architectures as a decision package rather than a model description: the decision being changed, the population and period it applies to, the baseline policy it must beat, the primary metric in business units, guardrails by segment, operating constraints such as latency, capacity and review staffing, and the rollback trigger if realised performance diverges from the offline estimate. State the largest uncertainty explicitly and name the cheapest measurement that would reduce it, whether that is a labelled audit sample, a shadow deployment, a canary experiment or a slice analysis on recent data. This framing forces the technical material in this lesson — formulas, thresholds, curves and diagnostics — to connect to an accountable product choice, and it exposes missing evidence before users or revenue absorb the cost of discovering it.

Roll out in stages that generate evidence: shadow mode (score without acting, compare against current policy), canary (small traffic share, guardrails watched), then gradual ramp with pre-committed rollback triggers. At each stage, compare realised outcomes against the offline estimate and explain the gap before proceeding — the gap is where leakage, shift, workflow friction and user adaptation reveal themselves. Budget for the unglamorous assets that make this possible: decision logging with model version and inputs, label pipelines with maturity tracking, dashboards sliced by segment, and an owner for weekly quality review. Products fail less from weak algorithms than from missing feedback infrastructure, and that infrastructure is a PM deliverable as much as an engineering one.

## 9. Interview questions with model answers

**Q1. Why nonlinearity essential?**

Affine composition collapses to affine; nonlinearity enables hierarchical feature construction and universal approximation.

**Q2. CNN vs MLP for images?**

CNN weight sharing/locality: translation equivariance, far fewer parameters, better sample efficiency. MLP ignores spatial structure.

**Q3. Residual connections purpose?**

Gradient highway + correction learning; enables very deep training. Identity path preserves signal.

**Q4. Parameter count MLP 20-64-32-1?**

1344+2080+33=3,457.

**Q5. Logits vs probabilities in loss?**

Train on logits with stable cross-entropy; convert to probabilities for decisions, calibrate.

## 10. Practice problems with solutions

**Problem 1.** Layer 128→64 params with bias?

**Solution.** 128×64+64=8,256.

**Problem 2.** ReLU(-3), ReLU(2.5)?

**Solution.** 0 and 2.5.

**Problem 3.** Embedding vocab 50k, d=256 params?

**Solution.** 12.8M.

**Problem 4.** Softmax logits [2,1,0] approx probs?

**Solution.** e²=7.39,e=2.72,1 sum11.11 → [0.665,0.245,0.090].

**Problem 5.** Why LayerNorm in Transformers over BatchNorm?

**Solution.** Per-example normalisation independent of batch size/sequence, stable train/serve.

## 11. Cheat sheet

| Concept | Rule / formula |
|---|---|
| Layer | $h=\phi(Wh+b)$ |
| Activations | ReLU/GELU hidden; sigmoid/softmax/linear heads |
| Residual | $h+F(h)$ gradient highway |
| Params | Σ(d_in·d_out+d_out); embeddings vocab×d |
| FLOPs | ≈2·params·tokens forward |
| Bias | Architecture = structural prior |

## 12. Mastery check

You have mastered neural network forward pass and architectures when you can, without notes: state the mental model in two sentences; write and derive the core formulas; recompute the worked example and explain its sensitivity; read the code and name every leakage, evaluation and logging decision in it; choose between the compared approaches for a stated cost structure; diagnose each failure mode from observable symptoms; and defend a ship / no-ship decision with a primary metric, guardrails and a rollback trigger. If any item is shaky, redo the numbers rather than re-reading the prose — this material is learned by computing and deciding, not by highlighting.

Keep a short decision log for this topic in your product work: the framing chosen, alternatives rejected, evidence relied upon, costs and capacities assumed, guardrails set, and the date or trigger for revisiting the decision. Expert practice is not only reaching good answers once, but making reasoning inspectable so teams can update it when data, costs, regulation or user behaviour change. That habit compounds across models and launches, and it is often the visible difference between senior product judgment and enthusiastic model advocacy in reviews with engineering, risk and executive stakeholders.

## Sources

- Goodfellow, Bengio & Courville, Deep Learning: [https://www.deeplearningbook.org/](https://www.deeplearningbook.org/)
- He et al., Deep Residual Learning / ResNet (2016): [https://arxiv.org/abs/1512.03385](https://arxiv.org/abs/1512.03385)
- PyTorch nn documentation: [https://pytorch.org/docs/stable/nn.html](https://pytorch.org/docs/stable/nn.html)
- Vaswani et al., Attention Is All You Need (2017): [https://arxiv.org/abs/1706.03762](https://arxiv.org/abs/1706.03762)
