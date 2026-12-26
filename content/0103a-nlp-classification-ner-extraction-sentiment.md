---
title: NLP Tasks: Classification, NER, Extraction & Sentiment — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 103.1
---

# NLP Tasks: Classification, NER, Extraction & Sentiment — Complete Deep Dive

Core NLP understanding tasks convert text into structured decisions: classification assigns categories (intent, topic, spam, sentiment), named entity recognition tags spans (person, organisation, amount, date), extraction pulls fields/relations into schema, sentiment estimates polarity/aspect opinion. Encoder models, decoder LLMs with structured outputs, and hybrid rules+models compete on quality, latency, cost, calibration and auditability. This lesson covers task framing/taxonomy, BIO span labelling, extraction schema/grounding, sentiment aspect and sarcasm limits, evaluation (per-class F1, span exact/partial F1, field accuracy), annotation guidelines/agreement, and production routing with confidence/abstention. Summarisation/translation generation tasks follow in lesson 0103b.

This lesson is written to expert depth for an AI product manager: intuition first, then the formal core with derivations in KaTeX, a fully worked numerical example, runnable-style code, comparisons, failure modes, product decisions, interview questions with model answers, practice problems with solutions, and a cheat sheet. Read it actively — recompute every number, and for each formula ask what decision it changes, what assumption it hides, and what breaks when that assumption fails in production data.

## 1. Intuition and mental model

Classification answers 'which bucket?', NER 'where are the things?', extraction 'what are field values?', sentiment 'how positive toward what aspect?' Same text, different output structures and evaluation strictness. Span boundaries and schema definitions are product decisions: does 'New York City Council' entity include Council, amount include currency, date normalised ISO? Annotation guidelines encode these choices; model learns guideline, disagreements reveal ambiguity. Confidence routing sends uncertain/borderline to human, automation rate vs error trade-off explicit.

<svg viewBox="0 0 640 170" width="100%" height="auto" role="img" aria-label="Flow diagram: Text input to Encode context to Labels / spans / fields to Validate &amp; route" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="85" dy="0">Text input</tspan></text>
<line x1="152" y1="80" x2="171" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="175" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="240" dy="0">Encode context</tspan></text>
<line x1="307" y1="80" x2="326" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="330" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="395" dy="0">Labels / spans /</tspan><tspan x="395" dy="16">fields</tspan></text>
<line x1="462" y1="80" x2="481" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="485" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="550" dy="0">Validate &amp; route</tspan></text>
</svg>

*Figure 1: The working flow for NLP classification, NER, extraction and sentiment — Text input → Encode context → Labels / spans / fields → Validate & route. Keep this chain in mind: most production failures are a break in one link, not a mysterious property of the model.*

## 2. Formal core and derivations

$$P(y\mid x)=\text{softmax}(W h_{[CLS]}+b) \quad\text{(classification)}$$

Encoder pooled representation to label distribution; multi-label sigmoid per label. Calibration/threshold/abstention per lesson 0087.

$$\text{BIO tags: } B\text{-PER } I\text{-PER } O\ B\text{-ORG}\dots, \qquad \hat{t}_i=\arg\max P(t_i\mid x)$$

Token classification span labelling; CRF layer enforces valid transitions (I-PER cannot follow B-ORG). Span F1 exact boundary+type strict, partial credit variants stated.

$$\text{Extraction: } x\to\{field_1:value_1,\dots\} \text{ with span grounding } value=x[s:e]$$

Schema-constrained extraction; grounding values to source spans enables audit/hallucination check. Normalisation (dates, amounts, IDs) separate deterministic step.

$$\text{Aspect sentiment: } (aspect,\ polarity,\ intensity,\ span)$$

Document polarity insufficient product reviews/support: battery negative, camera positive. Aspect-based sentiment extraction tuples evaluated component-wise.

$$\text{Span F1}=\frac{2TP_{span}}{2TP_{span}+FP_{span}+FN_{span}}$$

Exact span match TP; token-level F1 flatters boundary errors. Report exact, partial, per-type, boundary error analysis.

### Derivation / step-by-step reasoning

1. Taxonomy/schema design: label definitions, exclusivity, hierarchy, borderline examples, annotation guideline versioning; agreement kappa/span agreement measured.
2. Model choice: encoder classifier/token head volume efficiency; decoder LLM few-shot/structured flexibility; hybrid rules for deterministic patterns (IDs, amounts regex) + model context.
3. Evaluation: per-class P/R/F1, confusion taxonomy, span exact/partial, field-level accuracy+normalisation, calibration/abstention coverage-accuracy.
4. Error analysis: boundary, type confusion, negation, sarcasm, domain terms, language/code-switch slices; guideline vs model vs data fix attribution.
5. Production: confidence routing human review, schema validation, grounding check, drift/language monitoring, feedback labelling loop.

Notice what the derivation buys you as a PM. It tells you which quantities are estimated from data, which are chosen by you (thresholds, costs, hyperparameters, label definitions), and which are assumptions you are silently making about the world. In model reviews, separate those three buckets explicitly: arguments about data are settled with diagnostics, arguments about choices are settled with costs and strategy, and arguments about assumptions are settled with experiments or monitoring. Conflating them is how teams talk past each other for weeks.

## 3. Mechanism in depth

### Taxonomy and annotation guidelines

Intent/topic/sentiment labels, entity types, extraction schema defined with examples/counterexamples, hierarchy, multi-label rules. Guideline ambiguity caps model quality/agreement.

**Product implication.** Guideline owner, version, adjudication process; agreement by label/span type tracked.

**Watch out.** Taxonomy designed in meeting, annotators improvise borderlines, model learns inconsistency.

### Encoder vs decoder LLM

Encoder fine-tuned: cheap, calibrated, consistent, needs labels. Decoder prompted: flexible schema, few-shot, cost/latency, output parsing/hallucination risk, prompt sensitivity.

**Product implication.** Bake-off quality/cost/latency/calibration/slices at volume; hybrid cascade LLM fallback uncertain encoder cases.

**Watch out.** LLM for 10M/day classification encoder solves; or encoder project when labels fluid weekly.

### NER span boundaries and types

Nested entities, metonymy, ambiguous types, domain entities (financial instruments, drugs). BIO/CRF, span-based models, LLM extraction trade-offs.

**Product implication.** Boundary rules examples; exact vs partial F1 reporting; per-type slices.

**Watch out.** Token F1 headline hiding boundary/type errors downstream joins break on.

### Extraction grounding and normalisation

Values must occur/support in source; normalised dates/amounts/IDs deterministic validation; missing field abstention vs hallucinated fill. Schema validation + span citation.

**Product implication.** Grounding check automated; field-level accuracy + hallucination rate metrics.

**Watch out.** LLM fills plausible missing fields; downstream systems trust fabricated data.

### Sentiment and aspect limits

Sarcasm, negation, mixed sentiment, cultural/language expression, aspect attribution. Star-rating proxy labels noisy. Sentiment as signal, not truth about satisfaction.

**Product implication.** Aspect-level evaluation, language slices, human validation sample; combine behavioural metrics.

**Watch out.** Document sentiment dashboard driving product decisions without aspect/validity checks.

### Confidence, abstention, routing

Calibrated confidence thresholds auto-accept vs human review; coverage-accuracy trade-off; review feedback labels improve model/guidelines.

**Product implication.** Automation rate target with error budget; review queue capacity staffed.

**Watch out.** Forcing label every input including OOD/new intent/language; silent errors.

## 4. Worked numerical example

Support intent: 20 classes, encoder macro-F1 0.88, LLM few-shot 0.86, volume 2M/day. NER amounts/dates span F1 exact 0.93 partial 0.97. Extraction invoice fields accuracy 96%, hallucinated missing field rate 1.5%.

1. Classification economics: encoder cost/latency fraction LLM, quality higher, calibration better — encoder production, LLM for new intent discovery/long-tail fallback.
2. NER boundary errors: amount span excludes currency symbol 4% cases; downstream parser expects currency — guideline/schema fix or normalisation layer, exact F1 reflects product impact.
3. Extraction hallucination 1.5% missing-field fabrication unacceptable finance automation; grounding+schema validation+abstention routing reduces auto-accept error, coverage trade-off reported.
4. Sentiment aspect: overall positive 70% masks battery aspect negative spike after update; aspect slice triggers product investigation document polarity missed.

**Interpretation.** NLP understanding quality is taxonomy+guidelines+evaluation strictness+routing system. Model family secondary to output contract clarity.

Redo this calculation with the numbers changed by roughly twenty percent in each direction. If your decision flips under small perturbations, the honest output is not a point answer but a sensitivity statement: here is the range over which the decision holds, and here is the measurement that would narrow it. That habit — reporting the stability of a conclusion, not just the conclusion — is what separates expert product judgment from dashboard reading.

## 5. Code

```python
# Encoder classification + token NER sketch (Hugging Face style)
# clf = AutoModelForSequenceClassification.from_pretrained("encoder", num_labels=20)
# ner = AutoModelForTokenClassification.from_pretrained("encoder", num_labels=len(BIO_TAGS))
# Train with label guidelines versioned; evaluate per-class / span-exact F1.
# Extraction: schema validation + span grounding check before auto-accept.
def validate_extraction(doc, fields):
    for name, f in fields.items():
        if f["value"] is not None and f["span_text"] not in doc:
            return False, f"ungrounded {name}"   # route to human review
    return True, "ok"
# Confidence routing: auto-accept calibrated p>=tau, else human queue.
```

- BIO tag mapping/subword alignment bugs common: label only first subtoken or all, consistent train/eval.
- Schema/grounding validation deterministic layer around probabilistic extraction.
- Per-class/span-type/language slices in evaluation report, counts+CIs.

Treat the code as a specification, not a demo. Every line encodes a decision a PM should be able to defend: what data is allowed in, what is held out, what metric is computed, and what would be logged in production so the same calculation can be repeated after launch. If a prototype cannot be re-run on next month's data with the same semantics, it is not evidence yet — it is an anecdote with syntax.

## 6. Comparisons and trade-offs

| Task | Output | Model default | Metric |
|---|---|---|---|
| Classification | Label(s) | Encoder head | Macro/per-class F1, calibration |
| NER | Typed spans | Encoder token/CRF | Exact span F1 per type |
| Extraction | Schema fields+spans | Encoder/LLM+validation | Field accuracy, hallucination rate |
| Sentiment | Polarity/aspect tuples | Encoder/LLM | Aspect F1, polarity accuracy slices |
| Intent routing | Label+confidence | Encoder+abstention | Coverage-accuracy, downstream success |

Define output contract and evaluation strictness first, bake-off encoder/decoder/hybrid at volume, route uncertainty to humans, ground extraction. Structured understanding is product infrastructure.

### Diagnostics checklist

Before trusting any result on NLP classification, NER, extraction and sentiment, run five diagnostics. First, slice performance by segment, time period and input source; aggregates conceal concentrated failure. Second, compare against the simplest credible baseline and state the improvement in business units, not only in metric points. Third, inspect the worst errors individually — twenty read failures teach more than a fourth decimal of aggregate score. Fourth, test sensitivity: perturb thresholds, costs, prevalence or horizon and report where the decision flips. Fifth, verify the production path end to end — feature freshness, latency, logging, fallback behaviour — because a correct model behind a broken pipeline is a broken product. Record all five in the launch review; absence of a diagnostic is itself a finding.

Record the comparison as a decision, not a preference: options considered, evidence for each, costs assumed, operating region or population where the choice holds, and the trigger that would reopen it. Future teams inherit the context that made the choice rational, and can tell whether changed conditions invalidate it or whether it still stands. This decision record — a short paragraph in the launch review — prevents both cargo-culting the choice into unsuitable settings and relitigating it from scratch every quarter. Where evidence is thin, say so explicitly and size the rollout to the uncertainty: shadow mode, canary, or limited segment first, with the measurement that will resolve the open question named in advance.

## 7. Failure modes and traps

**Guideline ambiguity.** Agreement/model ceiling low. Examples/adjudication/versioning.

**Token F1 flattery.** Boundary errors hidden. Exact span F1 per type.

**Extraction hallucination.** Missing fields fabricated. Grounding/schema/abstention.

**Sentiment validity.** Sarcasm/aspect/language ignored. Aspect slices, behavioural triangulation.

**OOD forced labelling.** New intent/language silent errors. Abstention/OOD routing.

## 8. PM decisions, metrics and launch judgment

- Taxonomy/schema/guideline ownership and versioning.
- Bake-off encoder/LLM/hybrid volume economics calibration.
- Automation coverage vs error budget with review capacity.
- Grounding/hallucination metrics extraction launch gate.
- Language/domain/segment slices evaluation.

Frame the launch decision before seeing results: primary metric, guardrails, minimum improvement worth shipping, evaluation population, and rollback trigger. Pre-committing prevents the most common self-deception in AI products — searching across metrics, segments and thresholds until something looks good, then narrating that as the plan. If the result misses the bar, the options are improve, narrow the scope, add a human in the loop, or kill; quietly moving the bar is not on the list.

In a launch or interview setting, present NLP classification, NER, extraction and sentiment as a decision package rather than a model description: the decision being changed, the population and period it applies to, the baseline policy it must beat, the primary metric in business units, guardrails by segment, operating constraints such as latency, capacity and review staffing, and the rollback trigger if realised performance diverges from the offline estimate. State the largest uncertainty explicitly and name the cheapest measurement that would reduce it, whether that is a labelled audit sample, a shadow deployment, a canary experiment or a slice analysis on recent data. This framing forces the technical material in this lesson — formulas, thresholds, curves and diagnostics — to connect to an accountable product choice, and it exposes missing evidence before users or revenue absorb the cost of discovering it.

Roll out in stages that generate evidence: shadow mode (score without acting, compare against current policy), canary (small traffic share, guardrails watched), then gradual ramp with pre-committed rollback triggers. At each stage, compare realised outcomes against the offline estimate and explain the gap before proceeding — the gap is where leakage, shift, workflow friction and user adaptation reveal themselves. Budget for the unglamorous assets that make this possible: decision logging with model version and inputs, label pipelines with maturity tracking, dashboards sliced by segment, and an owner for weekly quality review. Products fail less from weak algorithms than from missing feedback infrastructure, and that infrastructure is a PM deliverable as much as an engineering one.

## 9. Interview questions with model answers

**Q1. Encoder vs LLM classification?**

Volume/labels/calibration/cost favour encoder; fluid taxonomy/few-shot/long-tail LLM. Hybrid cascade often best.

**Q2. Exact vs partial span F1?**

Exact boundary+type product strictness; partial diagnostic. Report both, per type.

**Q3. Extraction hallucination control?**

Schema constraint, span grounding validation, missing-field abstention, human routing, hallucination rate metric.

**Q4. Sentiment limitations?**

Sarcasm/negation/mixed/aspect/culture; aspect tuples, slices, triangulate behaviour.

**Q5. Annotation agreement low: action?**

Guideline/taxonomy ambiguity analysis, examples/adjudication before scaling labels/model blame.

## 10. Practice problems with solutions

**Problem 1.** Span TP80 FP20 FN20 exact F1?

**Solution.** P=R=80%, F1=80%.

**Problem 2.** Macro F1 vs micro with rare intent: report?

**Solution.** Both + per-class; macro weights rare intent equally.

**Problem 3.** Extraction field present 90%, accuracy on present 98%, hallucinate missing 5%: concern?

**Solution.** Fabrication downstream trust; grounding/abstention required.

**Problem 4.** BIO sequence B-PER I-ORG valid?

**Solution.** No, type transition invalid; CRF/constraints prevent.

**Problem 5.** Coverage 80% accuracy 98% vs coverage100% accuracy92%: decision?

**Solution.** Error budget/review capacity economics; routing trade-off explicit.

## 11. Cheat sheet

| Concept | Rule / formula |
|---|---|
| Classification | Label, macro F1, calibration |
| NER | BIO spans, exact F1/type |
| Extraction | Schema+grounding+abstention |
| Sentiment | Aspect tuples, validity slices |
| Routing | Confidence coverage-accuracy |
| Guidelines | Taxonomy versioned, agreement tracked |

## 12. Mastery check

You have mastered NLP classification, NER, extraction and sentiment when you can, without notes: state the mental model in two sentences; write and derive the core formulas; recompute the worked example and explain its sensitivity; read the code and name every leakage, evaluation and logging decision in it; choose between the compared approaches for a stated cost structure; diagnose each failure mode from observable symptoms; and defend a ship / no-ship decision with a primary metric, guardrails and a rollback trigger. If any item is shaky, redo the numbers rather than re-reading the prose — this material is learned by computing and deciding, not by highlighting.

Keep a short decision log for this topic in your product work: the framing chosen, alternatives rejected, evidence relied upon, costs and capacities assumed, guardrails set, and the date or trigger for revisiting the decision. Expert practice is not only reaching good answers once, but making reasoning inspectable so teams can update it when data, costs, regulation or user behaviour change. That habit compounds across models and launches, and it is often the visible difference between senior product judgment and enthusiastic model advocacy in reviews with engineering, risk and executive stakeholders.

## Sources

- Devlin et al., BERT (2019): [https://arxiv.org/abs/1810.04805](https://arxiv.org/abs/1810.04805)
- Hugging Face Transformers documentation: [https://huggingface.co/docs/transformers/](https://huggingface.co/docs/transformers/)
- Tjong Kim Sang & De Meulder, CoNLL-2003 NER: [https://arxiv.org/abs/cs/0306050](https://arxiv.org/abs/cs/0306050)
- Pontiki et al., SemEval Aspect Based Sentiment Analysis: [https://aclanthology.org/S14-2004/](https://aclanthology.org/S14-2004/)
