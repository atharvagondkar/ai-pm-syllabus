---
title: AI vs ML vs Deep Learning vs GenAI — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 81
---

# AI vs ML vs Deep Learning vs GenAI — Complete Deep Dive

Artificial intelligence is the umbrella: any system that perceives, reasons, decides or acts in ways we would call intelligent if a human did them. Machine learning is the subset that improves behaviour from data rather than from hand-written rules. Deep learning is the subset of ML built on multi-layer neural networks that learn their own representations. Generative AI is defined not by architecture but by output: systems that produce new content — text, images, audio, code, actions — by modelling a distribution and sampling or decoding from it. These four labels answer four different questions, and confusing them is the root of most bad vendor claims, bad roadmaps and bad interview answers. A fraud rule engine is AI but not ML. A gradient-boosted credit model is ML but not deep learning. A BERT classifier is deep learning but not generative. A diffusion image model is both deep and generative. An LLM agent is generative, deep, ML and AI at once. Precision here is not pedantry: each layer implies different data needs, failure modes, evaluation methods, costs and regulatory exposure.

This lesson is written to expert depth for an AI product manager: intuition first, then the formal core with derivations in KaTeX, a fully worked numerical example, runnable-style code, comparisons, failure modes, product decisions, interview questions with model answers, practice problems with solutions, and a cheat sheet. Read it actively — recompute every number, and for each formula ask what decision it changes, what assumption it hides, and what breaks when that assumption fails in production data.

## 1. Intuition and mental model

Think of nested dolls with one cross-cutting label. AI contains ML; ML contains deep learning. GenAI cuts across: mostly deep today, but a Markov chain generating text is generative without being deep, and a deep classifier is deep without being generative. The second mental model is *where the knowledge lives*: in rules a human wrote (classical AI), in parameters fit to labelled examples (supervised ML), in representations learned from raw structure (deep learning), or in a distribution over content itself (GenAI). The third model is *what can go wrong*: rules fail brittlely at the edges, ML fails when the future stops resembling the training data, deep models fail opaquely and hungrily, and generative models fail fluently — producing plausible output that is wrong, which is a categorically different trust problem.

<svg viewBox="0 0 640 170" width="100%" height="auto" role="img" aria-label="Flow diagram: Rules &amp; search to Learn from data to Deep representations to Generate content" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="85" dy="0">Rules &amp; search</tspan></text>
<line x1="152" y1="80" x2="171" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="175" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="240" dy="0">Learn from data</tspan></text>
<line x1="307" y1="80" x2="326" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="330" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="395" dy="0">Deep</tspan><tspan x="395" dy="16">representations</tspan></text>
<line x1="462" y1="80" x2="481" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="485" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="550" dy="0">Generate content</tspan></text>
</svg>

*Figure 1: The working flow for the AI/ML/deep learning/GenAI taxonomy — Rules & search → Learn from data → Deep representations → Generate content. Keep this chain in mind: most production failures are a break in one link, not a mysterious property of the model.*

## 2. Formal core and derivations

$$\text{AI} \supset \text{ML} \supset \text{Deep Learning}, \qquad \text{GenAI} \cap \text{DL} \neq \emptyset,\ \text{GenAI} \not\subset \text{DL}$$

Set relations first: the first three nest; GenAI overlaps. Any claim of the form 'we use AI, not ML' or 'GenAI replaces ML' should be translated into this picture before it is believed.

$$\hat{y} = f_\theta(x), \qquad \theta^* = \arg\min_\theta \frac{1}{n}\sum_{i=1}^{n} \mathcal{L}(f_\theta(x_i), y_i) + \lambda \Omega(\theta)$$

The ML contract: a parametrised function $f_\theta$, a loss $\mathcal{L}$ measuring error on examples, and regularisation $\Omega$ expressing prior preference. Rules-based AI has no $\theta^*$ estimated from data; deep learning is the case where $f_\theta$ is a deep composition; GenAI changes the target from predicting $y$ given $x$ to modelling $p(x)$ or $p(y \mid x)$ richly enough to sample new $y$.

$$p_\theta(x_1,\dots,x_T) = \prod_{t=1}^{T} p_\theta(x_t \mid x_{<t})$$

Autoregressive generation factorises a sequence into next-token conditionals. This one equation explains LLM fluency, hallucination (sampling a plausible continuation, not retrieving a fact), temperature, and why generation cost scales with output length.

$$\text{Total cost} \approx C_{\text{data}} + C_{\text{train}} + N_{\text{queries}} \cdot c_{\text{infer}} + C_{\text{eval+ops}}$$

The cost identity PMs must internalise. Classical ML often has cheap inference and expensive labelling; GenAI shifts cost to per-query inference and evaluation. A model that is 'free' to train can be ruinous to serve, and vice versa.

### Derivation / step-by-step reasoning

1. Start from the decision, not the label: what output must the system produce — a rule firing, a score, a ranking, a generated artefact, an action?
2. If the mapping can be specified exactly and stably by experts (tax calculation, eligibility rules), classical AI / deterministic software dominates: verifiable, auditable, cheap.
3. If the mapping is statistical and examples exist, ML applies: choose features or representations, a loss aligned to the business cost, and a held-out evaluation that mimics production.
4. If raw inputs are high-dimensional (pixels, audio, text) and data is plentiful, deep learning earns its keep by learning representations instead of requiring hand-engineered features.
5. If the output space is open-ended content, you need a generative model — and therefore sampling controls, groundedness checks and output evaluation, not just accuracy.
6. At each step ask what evidence would demote you to the simpler layer: simpler usually means cheaper, more interpretable and easier to regulate.

Notice what the derivation buys you as a PM. It tells you which quantities are estimated from data, which are chosen by you (thresholds, costs, hyperparameters, label definitions), and which are assumptions you are silently making about the world. In model reviews, separate those three buckets explicitly: arguments about data are settled with diagnostics, arguments about choices are settled with costs and strategy, and arguments about assumptions are settled with experiments or monitoring. Conflating them is how teams talk past each other for weeks.

## 3. Mechanism in depth

### Classical / rules-based AI

Expert systems, search, planning, constraint solvers and rule engines encode human knowledge explicitly: IF velocity exceeds threshold AND device is new THEN step up authentication. Strengths are auditability, determinism and zero training data. Weaknesses are brittleness — the world produces combinations nobody wrote rules for — and maintenance cost that grows combinatorially with rule interactions.

**Product implication.** Use rules for hard constraints, compliance boundaries and guardrails around ML, even inside GenAI products. A hybrid is usually the correct architecture, not a compromise.

**Watch out.** Rule sprawl: hundreds of interacting rules nobody fully understands, silently overriding the model. Version, test and expire rules like code.

### Machine learning

ML estimates $f_\theta$ from examples. Its power is capturing patterns too complex to hand-specify; its price is dependence on data representativeness. Every ML claim is implicitly 'on data like the training data, under conditions like the training conditions'. Distribution shift, leakage and label definition errors are therefore first-class product risks, not engineering footnotes.

**Product implication.** Budget for data and evaluation before model choice. The model is often the cheapest part; labels, pipelines and monitoring dominate lifetime cost.

**Watch out.** Treating offline accuracy as product value. A model can improve AUC and still lose money if the decision threshold, workflow or user trust is wrong.

### Deep learning

Deep networks compose many layers of simple transformations, learning hierarchical representations: edges to shapes to objects; characters to words to meaning. This removed feature engineering for perception and language, at the cost of data hunger, compute, opacity and sensitivity to training recipe. Transfer learning — pretrain once, adapt cheaply — is what made deep learning economical for most products.

**Product implication.** Ask what representation the model brings that you could not engineer, and whether a pretrained model already has it. Training from scratch is rarely the right first move.

**Watch out.** Assuming deep beats classical on tabular data. On structured business data, gradient boosting frequently matches or beats deep nets with far less cost and tuning.

### Generative AI

GenAI models a distribution and produces samples: LLMs for text/code, diffusion for images, autoregressive or diffusion models for audio/video. The output is not a prediction with a ground truth but an artefact judged on usefulness, truthfulness, style and safety. Evaluation therefore shifts from accuracy to rubrics, human preference, groundedness and task completion.

**Product implication.** Design for verification: citations, previews, undo, approval gates. Fluency is not evidence; make checking cheaper than trusting blindly.

**Watch out.** Hallucination presented with confidence, plus prompt-injection and data-leakage surfaces that discriminative models never had.

### Discriminative vs generative (the technical axis)

Discriminative models learn $p(y\mid x)$ or a boundary; generative models learn $p(x,y)$ or $p(x)$. Logistic regression is discriminative; naive Bayes and LLMs are generative in this technical sense. The distinction predicts data efficiency, calibration behaviour and what the model can do with unlabelled data.

**Product implication.** When labelled data is scarce but unlabelled data is abundant, generative/pretraining approaches have a structural advantage worth pricing.

**Watch out.** Using 'generative' loosely in vendor discussions. Pin down: generates what, conditioned on what, evaluated how?

### Foundation models and platforms

Pretrained foundation models turn AI capability into an API: one model, many tasks via prompting, retrieval or fine-tuning. This compresses time-to-prototype from months to days but introduces dependency: version changes, pricing changes, rate limits, data-processing terms and deprecation risk become product risks.

**Product implication.** Treat model provider as a critical supplier: abstraction layer, eval suite for version upgrades, fallback model, contractual clarity on data use.

**Watch out.** Building undifferentiated wrappers with no proprietary data, workflow or distribution — the moat question investors and interviewers will ask.

### Agents as the newest layer

Agents wrap a generative model in a loop with tools, memory and permissions: perceive, plan, act, observe. The model is one component; reliability comes from tool contracts, state management, approval gates and trajectory evaluation. An agent is a system design claim, not a model claim.

**Product implication.** Scope autonomy explicitly: what may it do unapproved, with what budget, and how is every action logged and reversed?

**Watch out.** Demo-driven autonomy: impressive trajectories cherry-picked from many attempts. Ask for success rate over a fixed task set, cost per success and failure taxonomy.

## 4. Worked numerical example

A fintech PM must choose technology for three features: (A) block transactions violating a regulatory limit; (B) score fraud risk; (C) draft dispute-response letters. Hypothetical annual volumes: A = 50M checks, B = 50M scores, C = 200k letters.

1. A is deterministic: rule engine, cost per check ≈ USD 0.00001 compute, total ≈ USD 500/yr, perfectly auditable. ML here would add risk with zero benefit.
2. B is ML: gradient boosting, inference USD 0.0002/score → USD 10,000/yr; labelling + pipeline + monitoring ≈ USD 120,000/yr. Data/ops dominate, as usual for classical ML.
3. C is GenAI: LLM at USD 0.02/letter → USD 4,000/yr inference, but human review at 3 min × USD 30/hr = USD 1.50/letter → USD 300,000/yr. Evaluation and oversight dominate.
4. Total ≈ USD 434,500/yr, of which model inference is under 4%. The taxonomy predicted where the money goes: rules→maintenance, ML→data/ops, GenAI→evaluation/oversight.

**Interpretation.** The lesson generalises: classify each feature by layer before estimating cost or risk, because each layer has a different dominant cost and failure mode. Teams that budget only for model/API cost under-budget GenAI oversight by an order of magnitude.

Redo this calculation with the numbers changed by roughly twenty percent in each direction. If your decision flips under small perturbations, the honest output is not a point answer but a sensitivity statement: here is the range over which the decision holds, and here is the measurement that would narrow it. That habit — reporting the stability of a conclusion, not just the conclusion — is what separates expert product judgment from dashboard reading.

## 5. Code

```python
# Classify a feature before choosing technology: decision -> layer -> eval
features = [
    {"name": "regulatory limit check", "output": "deterministic", "examples": False},
    {"name": "fraud risk score",       "output": "score",         "examples": True},
    {"name": "dispute letter draft",   "output": "open-ended text","examples": True},
    {"name": "document OCR fields",    "output": "structured",    "examples": True},
]
def layer(f):
    if f["output"] == "deterministic": return "rules/classical AI"
    if f["output"] == "open-ended text": return "GenAI (deep, generative)"
    if f["output"] == "structured": return "deep learning (perception)"
    return "classical ML"
for f in features:
    print(f["name"], "->", layer(f))
```

- The classifier is deliberately boring: most mis-scoped AI projects are classification errors at this level, not model errors.
- Extend it with volume, latency, error cost and audit requirement — those four fields decide architecture more than model benchmarks do.
- Log the layer decision and rationale; revisiting it when data or regulation changes is normal product work.

Treat the code as a specification, not a demo. Every line encodes a decision a PM should be able to defend: what data is allowed in, what is held out, what metric is computed, and what would be logged in production so the same calculation can be repeated after launch. If a prototype cannot be re-run on next month's data with the same semantics, it is not evidence yet — it is an anecdote with syntax.

## 6. Comparisons and trade-offs

| Layer | Knowledge lives in | Needs | Fails by | Evaluate with |
|---|---|---|---|---|
| Rules / classical AI | Hand-written logic | Expert specification | Brittleness, rule sprawl | Unit tests, audit |
| Classical ML | Parameters fit to features | Labelled examples, features | Shift, leakage, label error | Held-out metrics, calibration |
| Deep learning | Learned representations | Large data or pretraining | Opacity, data hunger | Held-out + slice metrics |
| GenAI | Distribution over content | Pretraining + grounding | Fluent falsehood, injection | Rubrics, groundedness, task success |
| Agents | Model + tools + state | All of the above + permissions | Compounding errors, runaway cost | Trajectory success, cost/success |

Choose the simplest layer that can meet the quality bar at the required volume, latency and audit standard — then hybridise deliberately: rules as guardrails, ML for scoring, deep models for perception, GenAI for drafting, agents only where multi-step action is worth its reliability tax.

### Diagnostics checklist

Before trusting any result on the AI/ML/deep learning/GenAI taxonomy, run five diagnostics. First, slice performance by segment, time period and input source; aggregates conceal concentrated failure. Second, compare against the simplest credible baseline and state the improvement in business units, not only in metric points. Third, inspect the worst errors individually — twenty read failures teach more than a fourth decimal of aggregate score. Fourth, test sensitivity: perturb thresholds, costs, prevalence or horizon and report where the decision flips. Fifth, verify the production path end to end — feature freshness, latency, logging, fallback behaviour — because a correct model behind a broken pipeline is a broken product. Record all five in the launch review; absence of a diagnostic is itself a finding.

Record the comparison as a decision, not a preference: options considered, evidence for each, costs assumed, operating region or population where the choice holds, and the trigger that would reopen it. Future teams inherit the context that made the choice rational, and can tell whether changed conditions invalidate it or whether it still stands. This decision record — a short paragraph in the launch review — prevents both cargo-culting the choice into unsuitable settings and relitigating it from scratch every quarter. Where evidence is thin, say so explicitly and size the rollout to the uncertainty: shadow mode, canary, or limited segment first, with the measurement that will resolve the open question named in advance.

## 7. Failure modes and traps

**AI-washing.** Calling a rule engine 'AI-powered' or an LLM wrapper 'proprietary AI'. Sophisticated buyers and interviewers probe exactly here; precise language builds credibility.

**GenAI for deterministic problems.** Using an LLM to compute eligibility, pricing or limits invites nondeterminism where correctness is binary. Generate explanations with GenAI; compute decisions deterministically.

**Deep learning on small tabular data.** Thousands of rows and twenty features rarely justify a neural net; boosted trees plus good features usually win on accuracy, cost and explainability.

**Ignoring inference economics.** A GenAI feature free in pilot can dominate COGS at scale. Model unit cost per successful task, including retries and review, before launch.

**Evaluation mismatch.** Judging GenAI by accuracy or ML by vibes. Each layer has its own evidence standard; applying the wrong one manufactures false confidence.

## 8. PM decisions, metrics and launch judgment

- Classify every roadmap item by layer; budget data, evaluation and oversight per layer, not just model cost.
- Write the failure mode you most fear for each feature and the detection mechanism; if none exists, you are not ready to launch.
- Prefer hybrids: deterministic guardrails around probabilistic components, human approval where error cost is asymmetric.
- Track cost per successful outcome (not per call) and quality by segment; averages hide the users being harmed.
- Plan provider/model exit: abstraction, eval suite, fallback. Foundation-model dependency is supplier risk.

Frame the launch decision before seeing results: primary metric, guardrails, minimum improvement worth shipping, evaluation population, and rollback trigger. Pre-committing prevents the most common self-deception in AI products — searching across metrics, segments and thresholds until something looks good, then narrating that as the plan. If the result misses the bar, the options are improve, narrow the scope, add a human in the loop, or kill; quietly moving the bar is not on the list.

In a launch or interview setting, present the AI/ML/deep learning/GenAI taxonomy as a decision package rather than a model description: the decision being changed, the population and period it applies to, the baseline policy it must beat, the primary metric in business units, guardrails by segment, operating constraints such as latency, capacity and review staffing, and the rollback trigger if realised performance diverges from the offline estimate. State the largest uncertainty explicitly and name the cheapest measurement that would reduce it, whether that is a labelled audit sample, a shadow deployment, a canary experiment or a slice analysis on recent data. This framing forces the technical material in this lesson — formulas, thresholds, curves and diagnostics — to connect to an accountable product choice, and it exposes missing evidence before users or revenue absorb the cost of discovering it.

Roll out in stages that generate evidence: shadow mode (score without acting, compare against current policy), canary (small traffic share, guardrails watched), then gradual ramp with pre-committed rollback triggers. At each stage, compare realised outcomes against the offline estimate and explain the gap before proceeding — the gap is where leakage, shift, workflow friction and user adaptation reveal themselves. Budget for the unglamorous assets that make this possible: decision logging with model version and inputs, label pipelines with maturity tracking, dashboards sliced by segment, and an owner for weekly quality review. Products fail less from weak algorithms than from missing feedback infrastructure, and that infrastructure is a PM deliverable as much as an engineering one.

## 9. Interview questions with model answers

**Q1. Is GenAI a subset of deep learning?**

Practically mostly, definitionally no. GenAI is defined by generating content from a learned distribution; Markov chains and some classical models are generative without depth, and deep classifiers are not generative. In interviews, give the set picture and an example of each region.

**Q2. When would you choose rules over ML?**

When the mapping is specifiable, stable and must be auditable — regulation, pricing, eligibility — or when labelled data does not exist and error cost is high. Also as guardrails around ML. Follow-up: rules fail brittlely, so version and test them and monitor override rates.

**Q3. Why did deep learning win in perception but not tabular data?**

Perception has compositional structure and raw high-dimensional inputs where learned representations beat hand-engineered features, given data and compute. Tabular business data has meaningful, already-engineered features, less data, and irregular decision boundaries where trees excel.

**Q4. What changes in evaluation when you move from ML to GenAI?**

Ground truth gives way to judgment: rubrics, pairwise preference, groundedness against sources, task completion, safety. You need golden sets, calibrated judges (human or LLM) and slice analysis, plus online acceptance/edit/escalation rates.

**Q5. How do you answer 'should we build an agent?'**

Decompose: is the task multi-step, tool-using and tolerant of probabilistic execution with approval gates? Price reliability: success rate over a fixed task set, cost per success, reversibility. Often a deterministic workflow with LLM steps beats a free-roaming agent.

## 10. Practice problems with solutions

**Problem 1.** Classify: spam filter, chess engine with search, image captioner, credit scorecard, autocomplete.

**Solution.** Spam filter: ML (often classical/deep). Chess search: classical AI (plus ML evaluation in modern engines). Captioner: deep + generative. Scorecard: classical ML. Autocomplete: generative (deep).

**Problem 2.** A vendor claims 'AI' for a system that is 200 IF-THEN rules. Is the claim false?

**Solution.** Not false — rules are classical AI — but probe maintenance, coverage and whether ML would generalise better. Precision beats outrage.

**Problem 3.** GenAI feature: 1M calls/month at USD 0.03, 8% need human fix at USD 2. Monthly cost?

**Solution.** Inference USD 30,000; fixes 80,000 × USD 2 = USD 160,000; total USD 190,000. Oversight dominates — reduce fix rate before negotiating token price.

**Problem 4.** Why can a deep classifier not hallucinate but an LLM can?

**Solution.** Classifier output space is closed (fixed labels); LLM samples open-ended continuations optimising plausibility, not truth. Different output contract, different failure mode.

**Problem 5.** Your ML model beats rules offline but legal requires explainable declines. Options?

**Solution.** Interpretable model (logistic/scorecard), reason codes from a surrogate, or rules for the regulated decision with ML as advisory. Quantify accuracy cost of interpretability explicitly.

## 11. Cheat sheet

| Concept | Rule / formula |
|---|---|
| AI | Umbrella: perception, reasoning, decision, action |
| ML | $\theta^*$ fit from examples by minimising loss |
| Deep learning | ML with learned multi-layer representations |
| GenAI | Samples new content from learned distribution |
| Discriminative | Models $p(y\mid x)$ / boundary |
| Generative | Models $p(x)$ or $p(x,y)$; can sample |
| Cost identity | Data + train + queries×infer + eval/ops |
| Golden rule | Simplest layer that meets bar; hybridise deliberately |

## 12. Mastery check

You have mastered the AI/ML/deep learning/GenAI taxonomy when you can, without notes: state the mental model in two sentences; write and derive the core formulas; recompute the worked example and explain its sensitivity; read the code and name every leakage, evaluation and logging decision in it; choose between the compared approaches for a stated cost structure; diagnose each failure mode from observable symptoms; and defend a ship / no-ship decision with a primary metric, guardrails and a rollback trigger. If any item is shaky, redo the numbers rather than re-reading the prose — this material is learned by computing and deciding, not by highlighting.

Keep a short decision log for this topic in your product work: the framing chosen, alternatives rejected, evidence relied upon, costs and capacities assumed, guardrails set, and the date or trigger for revisiting the decision. Expert practice is not only reaching good answers once, but making reasoning inspectable so teams can update it when data, costs, regulation or user behaviour change. That habit compounds across models and launches, and it is often the visible difference between senior product judgment and enthusiastic model advocacy in reviews with engineering, risk and executive stakeholders.

## Sources

- Russell & Norvig, Artificial Intelligence: A Modern Approach: [https://aima.cs.berkeley.edu/](https://aima.cs.berkeley.edu/)
- Goodfellow, Bengio & Courville, Deep Learning: [https://www.deeplearningbook.org/](https://www.deeplearningbook.org/)
- Hastie, Tibshirani & Friedman, Elements of Statistical Learning: [https://hastie.su.domains/ElemStatLearn/](https://hastie.su.domains/ElemStatLearn/)
- Vaswani et al., Attention Is All You Need (2017): [https://arxiv.org/abs/1706.03762](https://arxiv.org/abs/1706.03762)
