---
title: RAG evaluation: recall@k, faithfulness, answer relevance
group: TRACK B — AI Product Management (core to frontier)
order: 144
---
# RAG evaluation: recall@k, faithfulness, answer relevance
> Measuring retrieval and generation separately: metrics, golden sets, judges, and regression gates. Split: 0144a–0144c.
## Thesis: what this is and why it decides products

RAG evaluation decomposes end-to-end quality into retrieval (recall@k, precision, ranking), generation faithfulness (claims supported by evidence), and answer relevance/correctness — because each stage has different fixes and aggregate scores conceal which stage regressed. Golden sets with labelled relevant chunks and reference answers, calibrated LLM judges, claim-level faithfulness audits, and segment reporting form the measurement system. Evaluation is not a launch checklist; it is the regression gate for every corpus, chunking, embedding, prompt, and model change, plus production sampling that catches distribution drift. Split pages 0144a–0144c go deep on retrieval metrics, faithfulness, and answer relevance/end-to-end evaluation.

## Core concepts, in the order you should reason about them

### 1. Golden set construction

Representative queries from real traffic plus edge/adversarial cases; labelled relevant chunks/documents; reference answers or rubrics; segment tags (language, intent, difficulty, source). Label quality and coverage decide eval validity; refresh as corpus and traffic evolve, append production failures.

### 2. Retrieval metrics: recall@k, precision, MRR, nDCG

Recall@k ceilings answer accuracy; precision@k measures context signal density; MRR/nDCG reward ranking relevant evidence high. Report at production k and candidate K separately. Retrieval evals run fast and gate indexing/chunking/embedding changes.

### 3. Faithfulness / groundedness

Claim-level support by retrieved evidence: supported/total claims, citation precision. Judge models calibrated against human claim labels; numeric claims gated stricter. Faithfulness separates generation discipline from retrieval quality.

### 4. Answer relevance and correctness

Does the answer address the question, completely, at right specificity — and is it correct against reference/rubric? Relevance without correctness is fluent evasion; correctness without relevance is unusable. Rubric scoring with calibrated judges plus human sampling.

### 5. Context precision/recall (RAGAS-style)

Context precision: retrieved chunks relevant; context recall: needed information retrieved. Frameworks like RAGAS operationalise these with LLM judges — useful with calibration, dangerous as unexamined scores.

### 6. Abstention and unanswerable questions

Golden sets include questions the corpus cannot answer; correct behaviour is abstention/escalation. Forced answering inflates hallucination. Measure abstention precision/recall alongside accuracy.

### 7. Segment and slice reporting

Metrics by language, intent, document type, difficulty, permission segment. Aggregate improvement hiding segment regression does not ship. Slice discovery on production failures finds unlabelled weak segments.

### 8. Regression gates and production sampling

CI gates on golden-set stage metrics for every bundle/corpus change; production sampling with human/judge audits for drift; judge recalibration cadence. Eval infrastructure is a product with owners and budget.

## The mathematics that matters

$$
\text{recall@k}=\frac{|\text{relevant}\cap\text{top-}k|}{|\text{relevant}|}, \quad \text{faithfulness}=\frac{\text{supported claims}}{\text{claims}}, \quad \mathrm{Acc}\le\text{recall@K}\times\text{faithfulness ceiling}
$$

Stage metrics bound end-to-end accuracy and localise regressions. Report with intervals and segment slices; size golden sets to decisions. A two-point aggregate move on 200 queries is noise; stage metrics on the same set often reveal the real story.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="RAG evaluation: recall@k, faithfulness, answer relevance diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Build labelled</tspan><tspan x="98" dy="16">golden set</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Measure retrieval</tspan><tspan x="288" dy="16">stage</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Measure faithfulness</tspan><tspan x="478" dy="16">claims</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Measure</tspan><tspan x="668" dy="16">relevance/correctness</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Gate changes +</tspan><tspan x="858" dy="16">sample production</tspan></text></svg><figcaption>RAG evaluation: recall@k, faithfulness, answer relevance — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): eval system catching what aggregate hid

Hypothetical: RAG assistant aggregate accuracy stable 90% across a chunking change — shipped. Segment/stage eval (added after complaints): recall@10 Hindi queries fell 92%→83% (new chunker mishandles Devanagari headings), faithfulness stable, English recall +2 points masking Hindi loss in aggregate. Rollback chunker for Hindi documents, structure-aware fix, regression gate added: per-language recall@k non-regression. Later, faithfulness audit finds numeric-claim support 89% versus 96% overall; verification pass added for numerics. The eval system — stage-wise, segmented, claim-level — converted invisible regressions into gated engineering.

## Code sketch

```python
# Stage-wise RAG eval on labelled golden set
for case in golden:  # query, relevant_chunk_ids, reference, segment tags
    retrieved = retrieve(case.query, k=10)
    recall = len(set(retrieved) & case.relevant) / len(case.relevant)
    answer = generate(case.query, retrieved[:4])
    faith = claim_support(answer, retrieved[:4])     # calibrated judge
    relev = rubric_score(answer, case.reference)     # calibrated judge
    log(case.segment, recall, faith, relev)
# Gates: per-segment recall/faithfulness non-regression; intervals reported.
```

Retrieval, faithfulness, relevance logged per segment — the minimum viable RAG eval harness.

## Trade-offs at a glance

| Stage | Metric | Fix it points to |
|---|---|---|
| Retrieval | Recall@k, nDCG | Chunking, embeddings, hybrid, rewriting |
| Context quality | Precision@k | Reranking, k tuning, compression |
| Generation | Faithfulness, citation precision | Grounding, verification, abstention |
| Answer | Relevance, correctness vs rubric | Prompt, model, completeness design |
| Behaviour | Abstention precision/recall | Thresholds, evidence sufficiency rules |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Recall@k by segment | Retrieval ceiling localisation | Aggregate accuracy only |
| Claim faithfulness + numeric subset | Generation discipline | Answer-level judge scores |
| Answer relevance/correctness rubric | User-facing quality | Relevance without correctness |
| Abstention correctness | Unanswerable handling | Forced-answer accuracy |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Recall@k by segment, Claim faithfulness + numeric subset, Answer relevance/correctness rubric watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Aggregate-only evaluation.** Segment/stage regressions ship. Stage-wise segmented gates.
- **Uncalibrated LLM judges.** Fluency bias inflates scores. Human-label calibration, audit samples.
- **No unanswerable cases.** Hallucination on weak evidence unmeasured. Abstention evals included.
- **Stale golden sets.** Corpus/traffic drift unrepresented. Refresh and production-failure appends.
- **Eval without gates.** Measurement theatre. CI regression gates on bundle/corpus changes.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse aggregate-only evaluation in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Fund golden sets and stage-wise eval harness as launch prerequisites.
- Gate changes on per-segment recall/faithfulness non-regression with intervals.
- Calibrate judges against human labels; audit production samples continuously.
- Include unanswerable and adversarial cases; measure abstention correctness.
- Assign eval ownership and refresh cadence; stale evals are false assurance.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Build labelled golden set with segments and unanswerable cases.
2. Implement stage metrics: recall, precision, faithfulness, relevance.
3. Calibrate judges on human labels; set segment gates.
4. Wire CI regression gates for corpus/bundle changes.
5. Production sampling, failure appends, judge recalibration cadence.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Recall@k by segment, Claim faithfulness + numeric subset, Answer relevance/correctness rubric by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: RAG evaluation design?** A: Stage-wise: recall@k/precision for retrieval, claim faithfulness/citation precision for generation, relevance/correctness rubrics for answers, abstention behaviour — segmented, gated, judge-calibrated.

**Q2: Recall@k vs faithfulness?** A: Recall: needed evidence retrieved. Faithfulness: claims supported by evidence. Different stages, different fixes; both bound accuracy.

**Q3: LLM-as-judge risks?** A: Fluency/confidence bias, position bias, drift. Calibrate against human labels, audit samples, use rubrics and pairwise designs carefully.

**Q4: Golden set maintenance?** A: Refresh with traffic/corpus, append production failures, rotate private holdout, version sets with corpus snapshots.

## Practice problems (with solutions)

**P1.** Relevant chunks 4, retrieved top-10 contains 3. Recall@10? **Solution:** $3/4=75\%$; answer ceiling constrained accordingly.

**P2.** Faithfulness 97%, recall@10 80%, accuracy 78%. Bottleneck? **Solution:** Retrieval: generation faithful to insufficient evidence. Fix recall first.

**P3.** Judge scores rise, human audit flat after prompt change. Interpretation? **Solution:** Judge gaming/fluency bias; recalibrate, gate on human-audited sample.

**P4.** Aggregate +1pt, Hindi segment −6pt. Ship? **Solution:** No under segment non-regression gates; fix or route segment.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Build labelled golden set → Measure retrieval stage → Measure faithfulness claims → Measure relevance/correctness → Gate changes + sample production — naming the metric watched at each stage (Recall@k by segment, Claim faithfulness + numeric subset, Answer relevance/correctness rubric), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for rag evaluation: recall@k, faithfulness, answer relevance on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for rag evaluation: recall@k, faithfulness, answer relevance from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about rag evaluation: recall@k, faithfulness, answer relevance to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Stage-wise metrics localise; aggregate conceals.
- Recall ceilings accuracy; faithfulness disciplines generation.
- Claim-level, segmented, interval-reported, gated.
- Judges calibrated against human labels or not trusted.
- Unanswerable cases and abstention are first-class evals.

## Sources

- Es et al., RAGAS (2023) — https://arxiv.org/abs/2309.15217
- Barnett et al., Seven Failure Points in RAG (2024) — https://arxiv.org/abs/2401.05856
- Thakur et al., BEIR (2021) — https://arxiv.org/abs/2104.08663
- Anthropic, Contextual Retrieval — https://www.anthropic.com/engineering/contextual-retrieval
- Hamel Husain, Your AI Product Needs Evals — https://hamel.dev/blog/posts/evals/
