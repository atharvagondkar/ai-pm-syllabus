---
title: RAG evals, agent/trajectory evals, multimodal evals
group: TRACK B — AI Product Management (core to frontier)
order: 173
---


# RAG evals, agent/trajectory evals, multimodal evals

## Definition
These are evaluation specialisations for systems whose failures hide between components. RAG evals separately measure retrieval (did we fetch the right passages) and generation (did the answer use them faithfully). Agent/trajectory evals measure multi-step episodes: completion, step quality, tool correctness, harm, cost. Multimodal evals measure systems consuming or producing images, audio and documents, where perception errors and reasoning errors must be distinguished.

## Intuition
A single end-to-end score on a compound system is a fever reading without a diagnosis. The patient is unwell; you still do not know whether to prescribe antibiotics or surgery. Component evals are the diagnostic tests: each isolates one organ — retriever, generator, planner, tool layer, vision encoder — so fixes land where the fault is instead of where the argument is loudest.


## How it works / Formal theory
RAG: retrieval metrics include recall@k (fraction of needed passages in top k), precision@k and ranking quality such as MRR or nDCG where graded relevance exists. Generation metrics include faithfulness/groundedness (claims supported by retrieved context), answer relevance, and citation correctness. The diagnostic matrix matters: good retrieval plus unfaithful answer means generation or prompt work; poor retrieval plus fluent answer means the model is confabulating from memory — the dangerous cell, because output quality masks system failure until the corpus changes.

Agent evals, covered in depth earlier in this syllabus, add trajectory judging, harmful-action rate and cost/time distributions to state-verified completion. Multimodal evals add perception checks: OCR accuracy on documents, object/region grounding, chart reading, audio transcription word error rate by accent — each measured before reasoning over the perceived content, because a model cannot reason correctly over a misread number. Cross-modal consistency matters too: does the caption match the image, does the spoken answer match the displayed figures?

```
diagnose before fixing:
retrieval recall@5 = 0.92, faithfulness = 0.78  -> generation problem
retrieval recall@5 = 0.61, answer quality = 0.85 -> confabulation risk
perception WER = 18% on accented speech          -> fix ASR before prompts
```

Shared discipline across all three: stratified golden sets, slice reporting, calibrated judges, and harm weighting. What changes is where the instrumentation points.

## Worked example
Hypothetical: a document-QA product over insurance policies scores 76% answer correctness and the team debates a bigger model. Component evals: retrieval recall@5 is 0.94, faithfulness 0.81, and errors concentrate in tables — premium figures read from the wrong row. Perception check on table extraction: 71% cell accuracy on multi-page tables. The fix is table-aware parsing and citation-to-cell verification, not a model swap. Correctness rises to 88% at the same inference cost. The component view also prevents a classic waste: fine-tuning generation to compensate for retrieval or parsing faults, which bakes today's workaround into tomorrow's rigidity.

Budgeting component evals deserves a rule of thumb: instrument the component whose failure would be hardest to detect end-to-end. Retrieval failure masked by fluent generation, perception failure masked by plausible reasoning, and unsafe trajectory masked by successful completion are exactly the failures averages hide. If a component's faults are visible in final outcomes quickly and unambiguously, end-to-end measurement may suffice; where masking is possible, component evals are not optional refinement but the only honest signal.

## Comparisons & trade-offs
| Eval type | Isolates | Key metrics | Classic blind spot |
|---|---|---|---|
| RAG retrieval | Fetching | Recall@k, precision@k, MRR/nDCG | Fluent answers hiding poor retrieval |
| RAG generation | Using context | Faithfulness, citation correctness | Judging against context that was wrong |
| Agent trajectory | Step quality and safety | Completion, tool precision, harm, cost | Final-message grading |
| Multimodal perception | Seeing/hearing | OCR accuracy, WER, grounding | Reasoning blamed for perception errors |
| End-to-end only | Overall outcome | Task success | No diagnosis, fixes by opinion |

## Failure modes & traps
- **End-to-end score only:** every fix is a guess; teams upgrade models for parsing faults.
- **Faithfulness judged against retrieved context without checking retrieval:** faithful to the wrong passage scores well.
- **Citation presence counted, correctness ignored:** decorative citations that do not support the claim.
- **Perception unmeasured in multimodal systems:** reasoning prompts tuned to compensate for misread inputs.
- **Trajectory judged by final message:** fluent completion claims, nothing actually done.
- **Slice blindness:** table-heavy documents, accented speech or one language failing inside a healthy average.

## Deep dive: the mechanisms that decide quality

Most summaries of rag evals, agent/trajectory evals, multimodal evals stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### RAG evaluation

Retrieval quality (recall at k, ranking) and generation quality (faithfulness, citation accuracy) fail independently and must be scored independently, or fixes target the wrong stage. Own companion deep dive.

Judge rag evaluation by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Agent and trajectory evaluation

Outcome success plus trajectory quality — tool correctness, step efficiency, recovery behaviour — over repeated runs, because single-run agent scores are anecdotes. Own companion deep dive.

The practical test for agent and trajectory evaluation is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Multimodal evaluation

Image, document, and audio inputs add grounding failures: misread charts, missed table rows, hallucinated visual details. Evaluation sets must include the degradations production actually contains. Own companion deep dive.

The practical test for multimodal evaluation is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Shared failure taxonomy

Across modalities, one taxonomy lets leadership see total harm and lets teams compare fixes. Fragmented scorecards per modality hide where the next unit of effort belongs.

The practical test for shared failure taxonomy is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

## Formalism and measurement

For retrieval-augmented systems, end quality factorises into retrieval sufficiency and generation faithfulness; measuring only the product leaves the team unable to assign the fix.

$$
P(\text{good answer}) = P(\text{retrieval suffices}) \times P(\text{faithful} \mid \text{retrieval})
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: a policy assistant answers correctly 82% of the time. Instrumenting the stages shows retrieval surfaces sufficient evidence in 90% of cases, and generation is faithful given sufficient evidence 91% of the time: 0.90 x 0.91 = 0.819, matching the observed rate. The factorisation directs investment: raising faithfulness to 97% through citation-constrained generation yields 0.873, while raising retrieval to 96% yields 0.874 — comparable gains, so choose by cost and risk. Without factorisation, teams typically buy a bigger model, which may move neither term much. The same factorising instinct applies to agents (per-step success) and multimodal pipelines (perception then reasoning).

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="RAG evals, agent/trajectory evals, multimodal evals flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Retrieval</tspan><tspan x="72" dy="15">scored</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Trajectory</tspan><tspan x="237" dy="15">scored</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Multimodal</tspan><tspan x="402" dy="15">scored</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Failures</tspan><tspan x="567" dy="15">clustered</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a modality eval plan: stage-wise metrics, shared taxonomy, and separate companion suites for RAG, agent, and multimodal quality. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Stage-wise pass rates | Retrieval, generation, trajectory, and perception scores separately | Early warning before users or auditors find the problem. |
| End-to-end success | User-visible task success with margins | Early warning before users or auditors find the problem. |
| Failure class distribution | Shared taxonomy counts across modalities | Early warning before users or auditors find the problem. |

The failure to design against first is this: end-to-end scores move and nobody can say which stage caused it, so fixes are guesswork. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects are where evaluation programmes quietly succeed or fail. A metric that becomes a target invites optimisation against its blind spots, so every headline number needs a paired counter-metric that would move if the team were gaming the first. Sampling choices are equally consequential: an eval set drawn only from easy, recent, English-language, high-volume traffic will certify a system that fails exactly the users with the least recourse. Judge and rubric drift mean last quarter's score is not automatically comparable to this quarter's, so versioning the instrument is as important as versioning the model. And evaluation has an opportunity cost — every hour of labelling spent re-confirming a stable slice is an hour not spent probing a new failure class — which is why mature teams budget eval effort by decision value: what launch, rollback, or investment decision will this measurement actually change?

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Answer quality drops after a chunking change. Localise the fault.**

Answer: Compare retrieval recall at k and faithfulness given retrieval before and after. Chunking primarily moves retrieval; if faithfulness also moved, suspect context-length or ordering effects on generation.

**Practice 2. Why score trajectories if outcomes are what users see?**

Answer: Outcomes tell you that quality moved; trajectories tell you why, and whether success was luck, excess cost, or unsafe tool use that happened to end well.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether stage-wise pass rates is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit rag evaluation — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: RAG answers are wrong. First diagnostic?**
A: Split retrieval from generation: recall@k on labelled queries, faithfulness of answers to retrieved context. The cell of that matrix decides the fix.

**Q: Why is good answer quality with poor retrieval dangerous?**
A: The model is answering from memory; quality collapses when facts change or leave its training data, and citations become decoration.

**Q: How do multimodal evals differ?**
A: Perception is measured separately — OCR, transcription, grounding — before reasoning, plus cross-modal consistency. Otherwise fixes target the wrong layer.

**Q: Agent evals in one line?**
A: State-verified completion plus trajectory quality, tool correctness, harmful actions and cost/time distributions, over repeated runs.

**Q: What do all three share?**
A: Stratified golden sets, slice reporting, calibrated judges, harm weighting — and instrumentation pointed at components, not only outcomes.

## Companion deep dives

This topic bundles distinct mechanisms that each merit separate treatment:

- [RAG evals](0173a-rag-evals.html)
- [Agent trajectory evals](0173b-agent-trajectory-evals.html)
- [Multimodal evals](0173c-multimodal-evals.html)

## Cheat sheet
- Compound systems need component evals, not only end-to-end scores.
- RAG: recall@k for retrieval, faithfulness and citation correctness for generation.
- Good answers plus poor retrieval equals confabulation risk.
- Multimodal: measure perception before reasoning; check cross-modal consistency.
- Agents: completion, trajectory, harm, cost — repeated runs.
- Diagnose the failing layer before buying a bigger model.

## Sources

- OpenAI, “Working with evals” (developer documentation): https://platform.openai.com/docs/guides/evals
- Hamel Husain, “Your AI Product Needs Evals”: https://hamel.dev/blog/posts/evals/
- Zheng et al., “Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena” (2023): https://arxiv.org/abs/2303.16634
