---
title: NLP Tasks: Summarisation & Translation — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 103.2
---

# NLP Tasks: Summarisation & Translation — Complete Deep Dive

Summarisation compresses text preserving key information; translation renders meaning across languages. Both are generation tasks judged by faithfulness, coverage, fluency and usefulness — not single ground truth. Extractive vs abstractive summarisation, encoder-decoder vs decoder LLM approaches, evaluation metrics (ROUGE, BLEU, COMET, human rubrics) with known blind spots, hallucination/omission risks, length/style control, multilingual quality inequities. This lesson covers task framing (audience, purpose, length), decoding controls, faithfulness evaluation, terminology consistency, post-editing workflows, and production guardrails for high-stakes domains finance/legal/medical where fluent errors carry liability.

This lesson is written to expert depth for an AI product manager: intuition first, then the formal core with derivations in KaTeX, a fully worked numerical example, runnable-style code, comparisons, failure modes, product decisions, interview questions with model answers, practice problems with solutions, and a cheat sheet. Read it actively — recompute every number, and for each formula ask what decision it changes, what assumption it hides, and what breaks when that assumption fails in production data.

## 1. Intuition and mental model

Summary is lossy compression with editorial judgment: what matters depends audience/purpose — executive summary, support ticket summary, legal clause summary different selections same source. Translation is meaning preservation under linguistic/cultural transformation: idiom, register, terminology, formatting. Generative models fluently produce plausible summaries/translations that omit critical caveats or invent details. Evaluation must separate fluency (sounds good) from faithfulness (supported by source) and coverage (key points retained), because fluency is easiest and most misleading.

<svg viewBox="0 0 640 170" width="100%" height="auto" role="img" aria-label="Flow diagram: Source text to Encode / prompt to Generate summary / translation to Evaluate faithfulness &amp; quality" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="85" dy="0">Source text</tspan></text>
<line x1="152" y1="80" x2="171" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="175" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="240" dy="0">Encode / prompt</tspan></text>
<line x1="307" y1="80" x2="326" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="330" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="395" dy="0">Generate summary</tspan><tspan x="395" dy="16">/ translation</tspan></text>
<line x1="462" y1="80" x2="481" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="485" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="550" dy="0">Evaluate</tspan><tspan x="550" dy="16">faithfulness &amp;</tspan><tspan x="550" dy="16">quality</tspan></text>
</svg>

*Figure 1: The working flow for summarisation and translation — Source text → Encode / prompt → Generate summary / translation → Evaluate faithfulness & quality. Keep this chain in mind: most production failures are a break in one link, not a mysterious property of the model.*

## 2. Formal core and derivations

$$\text{ROUGE-N}=\frac{\sum_{gram\in ref}\text{count}_{match}(gram)}{\sum_{gram\in ref}\text{count}(gram)}$$

ROUGE recall n-gram overlap summary vs reference; ROUGE-L longest common subsequence. Lexical overlap proxy, penalises valid paraphrase, rewards copying.

$$\text{BLEU}=BP\cdot\exp\left(\sum_n w_n\log p_n\right)$$

BLEU modified n-gram precision + brevity penalty translation vs references. Corpus metric, weak sentence-level, paraphrase penalised; COMET learned metric correlates human judgment better.

$$\text{Faithfulness}=\frac{\text{supported claims in output}}{\text{total claims in output}}, \quad \text{Coverage}=\frac{\text{key source points retained}}{\text{total key points}}$$

Claim-level evaluation decomposition: decompose output claims, verify support source (human/NLI/LLM judge calibrated), key-point coverage rubric.

$$P(y\mid x)=\prod_t P(y_t\mid y_{<t},x), \quad \text{decoding: greedy/beam/sampling}$$

Generation decoding trade-offs: beam search translation/summary faithfulness, sampling diversity/creativity, temperature/length penalties control output.

$$\text{Compression ratio}=\frac{|source|}{|summary|}, \quad \text{length control via prompt/constraint}$$

Compression/length specification product requirement; too short omits caveats, too long defeats purpose. Evaluate quality at target length.

### Derivation / step-by-step reasoning

1. Task spec: audience, purpose, length, style, must-include/exclude, terminology, faithfulness tolerance, human review level.
2. Approach: extractive sentence selection (faithful, disjointed), abstractive generation (fluent, hallucination), hybrid extract-then-rewrite with citations.
3. Evaluation design: reference metrics ROUGE/BLEU/COMET screening, human rubric faithfulness/coverage/fluency/usefulness, claim verification, slice language/domain/length.
4. Decoding/controls: beam vs sampling, length penalty, terminology constraints/glossary, format preservation, numbers/entities copy mechanisms.
5. Workflow: post-editing effort measurement, reviewer UI source highlighting/citations, feedback corrections data loop, liability sign-off high stakes.

Notice what the derivation buys you as a PM. It tells you which quantities are estimated from data, which are chosen by you (thresholds, costs, hyperparameters, label definitions), and which are assumptions you are silently making about the world. In model reviews, separate those three buckets explicitly: arguments about data are settled with diagnostics, arguments about choices are settled with costs and strategy, and arguments about assumptions are settled with experiments or monitoring. Conflating them is how teams talk past each other for weeks.

## 3. Mechanism in depth

### Extractive vs abstractive

Extractive selects source sentences: faithful, traceable, choppy, length control coarse. Abstractive rewrites: fluent, concise, hallucination/omission risk. Hybrid citation-grounded generation balances.

**Product implication.** High-stakes default extractive/citation-grounded; abstractive with claim verification.

**Watch out.** Abstractive summary legal/financial without faithfulness gate; fluent invented caveat reversal.

### Evaluation metric limits

ROUGE/BLEU lexical overlap, reference dependence, paraphrase penalty. COMET/BERTScore learned similarity better correlation, still proxy. Human rubric decisive, judge calibration needed.

**Product implication.** Metric suite + human sample; metric gaming awareness.

**Watch out.** Optimising ROUGE/BLEU leaderboard while faithfulness/coverage unmeasured.

### Faithfulness and omission

Hallucinated entities/numbers, negation flips, omitted conditions/exceptions, attribution errors. Claim decomposition + source verification (NLI/human) quantifies.

**Product implication.** Faithfulness rate launch gate by domain risk; numbers/entities exact-match checks.

**Watch out.** Summary fluency demo accepted; critical exception omitted in production.

### Translation quality dimensions

Adequacy (meaning), fluency, terminology, register/locale, formatting/numbers, cultural adaptation. Language-pair quality varies resource level; pivot translation compounds errors.

**Product implication.** Language-pair slice evaluation, glossary/terminology management, native reviewer sampling.

**Watch out.** English-centric quality claim global launch; low-resource language failure.

### Length, style, audience control

Prompt/constraint length adherence imperfect; style/register specification; audience-specific selection. Evaluate at target length/style, truncation behaviour.

**Product implication.** Length/style adherence metrics in evaluation suite.

**Watch out.** Summary length uncontrolled, downstream UI/workflow breaks.

### Post-editing workflow economics

Human post-edit time/quality vs from-scratch; reviewer tooling source alignment/citations; correction data fine-tuning loop. Automation value measured workflow outcome.

**Product implication.** Pilot post-editing effort/quality before scale claims.

**Watch out.** Model quality metric up, reviewer time unchanged due trust/verification burden.

## 4. Worked numerical example

Meeting summary evaluation: output 12 claims, 10 supported, 2 unsupported (invented deadline, wrong owner). Source key points 15, retained 11. ROUGE-2 0.42. Translation BLEU 38, COMET high, terminology errors 3/100 terms.

1. Faithfulness $=10/12=83.3\\%$; coverage $=11/15=73.3\\%$. ROUGE 0.42 alone hides invented deadline — claim metrics gate launch for operational summaries.
2. Omission analysis: retained points miss budget exception and risk caveat — key-point weighting by importance, not count alone; rubric severity scoring.
3. Translation terminology 97% accuracy; finance terms glossary constraint + post-edit sampling; BLEU corpus screening, human adequacy/fluency rubric decisive.
4. Workflow: reviewer verification time with citations/highlighting 4 min vs 9 min without; automation value includes tooling, not model alone.

**Interpretation.** Summarisation/translation quality = faithfulness + coverage/adequacy + fluency + control, evaluated claim/segment level with human rubrics. Lexical metrics screen, never certify.

Redo this calculation with the numbers changed by roughly twenty percent in each direction. If your decision flips under small perturbations, the honest output is not a point answer but a sensitivity statement: here is the range over which the decision holds, and here is the measurement that would narrow it. That habit — reporting the stability of a conclusion, not just the conclusion — is what separates expert product judgment from dashboard reading.

## 5. Code

```python
# Evaluation sketch: lexical metrics + claim faithfulness rubric
# rouge = evaluate.load("rouge"); bleu/comet for translation screening.
claims = decompose_claims(summary)          # human or calibrated LLM judge
supported = [verify_against_source(c, source) for c in claims]
faithfulness = sum(supported) / len(claims)
coverage = retained_key_points(summary, key_points) / len(key_points)
print(f"faithfulness={faithfulness:.2f} coverage={coverage:.2f}")
# Exact checks: numbers, entities, dates in output must match source.
# Slice by language, domain, length; human rubric sample calibrated.
```

- Claim decomposition/judge calibrated against human labels; judge bias monitored.
- Numbers/entities/dates deterministic exact-match verification layer.
- Reference metrics reported with human rubric, never alone launch gate.

Treat the code as a specification, not a demo. Every line encodes a decision a PM should be able to defend: what data is allowed in, what is held out, what metric is computed, and what would be logged in production so the same calculation can be repeated after launch. If a prototype cannot be re-run on next month's data with the same semantics, it is not evidence yet — it is an anecdote with syntax.

## 6. Comparisons and trade-offs

| Approach | Faithfulness | Fluency | Control | Use |
|---|---|---|---|---|
| Extractive | High, traceable | Choppy | Length coarse | High-stakes, citations |
| Abstractive LLM | Hallucination risk | High | Prompt length/style | General summaries+verification |
| Enc-dec MT/summary | Trained transformation | High | Beam/glossary | Translation, domain fine-tune |
| Hybrid extract-rewrite | Grounded citations | High | Structured | Enterprise document workflows |
| Human post-edit | Highest with reviewer | High | Full | Liability domains |

Specify audience/length/faithfulness tolerance, choose extractive/abstractive/hybrid, evaluate claims/coverage/terminology human-calibrated, design post-editing workflow. Fluency is entry ticket, faithfulness is product.

### Diagnostics checklist

Before trusting any result on summarisation and translation, run five diagnostics. First, slice performance by segment, time period and input source; aggregates conceal concentrated failure. Second, compare against the simplest credible baseline and state the improvement in business units, not only in metric points. Third, inspect the worst errors individually — twenty read failures teach more than a fourth decimal of aggregate score. Fourth, test sensitivity: perturb thresholds, costs, prevalence or horizon and report where the decision flips. Fifth, verify the production path end to end — feature freshness, latency, logging, fallback behaviour — because a correct model behind a broken pipeline is a broken product. Record all five in the launch review; absence of a diagnostic is itself a finding.

Record the comparison as a decision, not a preference: options considered, evidence for each, costs assumed, operating region or population where the choice holds, and the trigger that would reopen it. Future teams inherit the context that made the choice rational, and can tell whether changed conditions invalidate it or whether it still stands. This decision record — a short paragraph in the launch review — prevents both cargo-culting the choice into unsuitable settings and relitigating it from scratch every quarter. Where evidence is thin, say so explicitly and size the rollout to the uncertainty: shadow mode, canary, or limited segment first, with the measurement that will resolve the open question named in advance.

## 7. Failure modes and traps

**ROUGE/BLEU certification.** Lexical proxy treated truth. Human faithfulness/coverage rubric.

**Omitted caveats.** Key exceptions dropped. Weighted key-point coverage, severity rubric.

**Invented numbers/entities.** Exact-match verification, grounding citations.

**Language-pair inequity.** Low-resource quality hidden aggregate. Pair slices, native review.

**Length/style drift.** Control adherence unmeasured. Length/style metrics.

**Reference bias.** Single reference summary/translation treated unique truth; valid alternatives penalised, evaluation design needs multiple references or rubric-based human judgment.

## 8. PM decisions, metrics and launch judgment

- Audience/purpose/length/faithfulness spec before model choice.
- Claim faithfulness + coverage launch gates domain risk.
- Terminology/glossary and locale management translation.
- Post-editing workflow pilot effort/quality economics.
- Language/domain/length slice evaluation.
- Maintain golden evaluation sets per language pair, document type and audience, refreshed with production failures and terminology changes, because summarisation and translation quality drifts with content mix even when model version stays fixed.

Frame the launch decision before seeing results: primary metric, guardrails, minimum improvement worth shipping, evaluation population, and rollback trigger. Pre-committing prevents the most common self-deception in AI products — searching across metrics, segments and thresholds until something looks good, then narrating that as the plan. If the result misses the bar, the options are improve, narrow the scope, add a human in the loop, or kill; quietly moving the bar is not on the list.

In a launch or interview setting, present summarisation and translation as a decision package rather than a model description: the decision being changed, the population and period it applies to, the baseline policy it must beat, the primary metric in business units, guardrails by segment, operating constraints such as latency, capacity and review staffing, and the rollback trigger if realised performance diverges from the offline estimate. State the largest uncertainty explicitly and name the cheapest measurement that would reduce it, whether that is a labelled audit sample, a shadow deployment, a canary experiment or a slice analysis on recent data. This framing forces the technical material in this lesson — formulas, thresholds, curves and diagnostics — to connect to an accountable product choice, and it exposes missing evidence before users or revenue absorb the cost of discovering it.

Roll out in stages that generate evidence: shadow mode (score without acting, compare against current policy), canary (small traffic share, guardrails watched), then gradual ramp with pre-committed rollback triggers. At each stage, compare realised outcomes against the offline estimate and explain the gap before proceeding — the gap is where leakage, shift, workflow friction and user adaptation reveal themselves. Budget for the unglamorous assets that make this possible: decision logging with model version and inputs, label pipelines with maturity tracking, dashboards sliced by segment, and an owner for weekly quality review. Products fail less from weak algorithms than from missing feedback infrastructure, and that infrastructure is a PM deliverable as much as an engineering one.

## 9. Interview questions with model answers

**Q1. ROUGE/BLEU limitations?**

Lexical overlap reference-dependent, paraphrase penalised, faithfulness blind. Screening plus COMET/human rubric claim evaluation.

**Q2. Extractive vs abstractive high-stakes?**

Extractive/citation-grounded faithfulness/traceability; abstractive fluency with claim verification/human review.

**Q3. Faithfulness vs coverage?**

Supported output claims vs retained key source points; both needed, omissions vs inventions distinct failures.

**Q4. Beam vs sampling decoding?**

Beam search high-probability faithful transformation; sampling diversity creativity, hallucination risk. Task/risk decides.

**Q5. Translation quality beyond BLEU?**

Adequacy, fluency, terminology, register/locale, formatting; COMET + native human rubric pair slices.

**Q6. Citations in summaries: value?**

Grounding, reviewer verification speed, omission/hallucination detection and user trust; citation accuracy itself must be evaluated because plausible citations can point to irrelevant source passages.

## 10. Practice problems with solutions

**Problem 1.** Claims 20, supported18: faithfulness?

**Solution.** 90%.

**Problem 2.** Key points 10 retained7: coverage?

**Solution.** 70%.

**Problem 3.** BLEU high, terminology errors finance: gate?

**Solution.** Glossary constraint, human post-edit, terminology accuracy metric.

**Problem 4.** Summary omits exception clause: failure type?

**Solution.** Coverage/omission severity, weighted key points.

**Problem 5.** Compression 2000→200 words ratio?

**Solution.** 10:1.

## 11. Cheat sheet

| Concept | Rule / formula |
|---|---|
| ROUGE/BLEU | Lexical screening proxies |
| Faithfulness | Supported claims/total claims |
| Coverage | Retained key points/total |
| Control | Length/style/terminology adherence |
| Workflow | Post-edit effort+quality |
| Golden rule | Fluency entry, faithfulness product |

## 12. Mastery check

You have mastered summarisation and translation when you can, without notes: state the mental model in two sentences; write and derive the core formulas; recompute the worked example and explain its sensitivity; read the code and name every leakage, evaluation and logging decision in it; choose between the compared approaches for a stated cost structure; diagnose each failure mode from observable symptoms; and defend a ship / no-ship decision with a primary metric, guardrails and a rollback trigger. If any item is shaky, redo the numbers rather than re-reading the prose — this material is learned by computing and deciding, not by highlighting.

Keep a short decision log for this topic in your product work: the framing chosen, alternatives rejected, evidence relied upon, costs and capacities assumed, guardrails set, and the date or trigger for revisiting the decision. Expert practice is not only reaching good answers once, but making reasoning inspectable so teams can update it when data, costs, regulation or user behaviour change. That habit compounds across models and launches, and it is often the visible difference between senior product judgment and enthusiastic model advocacy in reviews with engineering, risk and executive stakeholders.

## Sources

- Lin, ROUGE (2004): [https://aclanthology.org/W04-1013/](https://aclanthology.org/W04-1013/)
- Papineni et al., BLEU (2002): [https://aclanthology.org/P02-1040/](https://aclanthology.org/P02-1040/)
- Rei et al., COMET (2020): [https://arxiv.org/abs/2009.09025](https://arxiv.org/abs/2009.09025)
- Lewis et al., BART (2020): [https://arxiv.org/abs/1910.13461](https://arxiv.org/abs/1910.13461)
