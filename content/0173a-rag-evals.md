---
title: RAG evals
group: TRACK B — AI Product Management (core to frontier)
order: 173.1
---

# RAG evals

## Definition

Retrieval-augmented generation fails in two independent places: retrieval may not surface sufficient evidence, and generation may not faithfully use the evidence it has. RAG evaluation therefore scores the stages separately — retrieval recall and ranking, generation faithfulness and citation accuracy — alongside end-to-end answer quality. Teams that measure only final answers cannot assign fixes: a wrong answer might need better chunking, better embeddings, reranking, stricter generation constraints, or fresher source data, and each fix has different owners and costs. Stage-wise evaluation converts RAG quality from a mystery into an engineering backlog.

## Deep dive: the mechanisms that decide quality

Most summaries of rag evals stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Retrieval metrics

Recall at k, precision, ranking quality, and evidence sufficiency judged against the question. Sufficiency — could a careful reader answer from this context — is the metric generation actually depends on.

Judge retrieval metrics by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Faithfulness and groundedness

Every material claim should be supported by retrieved evidence; unsupported claims are hallucinations with citations nearby. Score claim-level support, not vibes.

Judge faithfulness and groundedness by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Citation accuracy

Citations must resolve to sources that actually support the attached claim. Decorative citations are worse than none because they manufacture verifiability.

The practical test for citation accuracy is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Freshness and access control

Stale sources and permission leaks are RAG-specific harms: evaluate answer correctness against current policy and test that retrieval respects user permissions.

Judge freshness and access control by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

## Formalism and measurement

Factorising answer quality by evidence sufficiency and faithfulness assigns each failure to its stage; the lucky term should be small and never relied upon.

$$
P(\text{good answer}) = P(\text{evidence sufficient}) \times P(\text{faithful} \mid \text{sufficient}) + P(\text{lucky} \mid \text{insufficient})
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: a policy assistant answers correctly 81% of the time. Judged evidence sufficiency is 89%, faithfulness given sufficient evidence is 90%, and answers are occasionally right despite insufficient evidence. Stage analysis shows retrieval failures concentrate in recently updated policies — an ingestion freshness problem — while faithfulness failures involve numbers copied from the wrong table row. Fixes diverge: ingestion pipeline and freshness SLAs for retrieval; citation-constrained generation and numeric verification for faithfulness. A single end-to-end score would have funded a model upgrade addressing neither.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="RAG evals flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Query issued</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Evidence</tspan><tspan x="237" dy="15">retrieved</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Answer</tspan><tspan x="402" dy="15">generated</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Faithfulness</tspan><tspan x="567" dy="15">scored</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a RAG eval suite: stage-wise metrics, sufficiency judgements, faithfulness scoring, and freshness and permission tests. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Evidence sufficiency rate | Retrieved context judged sufficient to answer | Early warning before users or auditors find the problem. |
| Faithfulness rate | Material claims supported by retrieved evidence | Early warning before users or auditors find the problem. |
| Citation support accuracy | Citations whose source supports the claim | Early warning before users or auditors find the problem. |

The failure to design against first is this: end-to-end scores hide whether retrieval or generation is failing, so investment targets the wrong stage. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects are where evaluation programmes quietly succeed or fail. A metric that becomes a target invites optimisation against its blind spots, so every headline number needs a paired counter-metric that would move if the team were gaming the first. Sampling choices are equally consequential: an eval set drawn only from easy, recent, English-language, high-volume traffic will certify a system that fails exactly the users with the least recourse. Judge and rubric drift mean last quarter's score is not automatically comparable to this quarter's, so versioning the instrument is as important as versioning the model. And evaluation has an opportunity cost — every hour of labelling spent re-confirming a stable slice is an hour not spent probing a new failure class — which is why mature teams budget eval effort by decision value: what launch, rollback, or investment decision will this measurement actually change?

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Answers worsened after a chunking change. Localise.**

Answer: Compare evidence sufficiency and faithfulness before and after. Chunking moves retrieval first; faithfulness movement suggests context ordering or length effects.

**Practice 2. Citations present on every answer. Grounded?**

Answer: Only if cited sources support the claims. Audit citation support at claim level; decorative citations are a trust hazard.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether evidence sufficiency rate is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit retrieval metrics — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Failure modes and traps

- Measuring only final answers, leaving stage attribution to guesswork.
- Citations that resolve but do not support the attached claim.
- Stale ingestion silently answering from superseded policy.
- Retrieval ignoring user permissions, leaking restricted documents.

The common thread is that each failure is detectable before it is expensive, provided the metrics above are actually watched by a named owner. Treat this list as a pre-mortem checklist at design review: for every item, point to the control, the signal, and the response — or record the residual risk explicitly at the right authority level.

## Interview questions and model answers

**Q: Recall at k versus evidence sufficiency?**
A: Recall measures finding known relevant items; sufficiency judges whether retrieved context can actually answer the question. Sufficiency is closer to user quality; recall is easier to compute.

**Q: How do you evaluate faithfulness at scale?**
A: Claim decomposition with judge scoring calibrated against human labels, plus deterministic checks for numbers and citations, sampled human audit for drift.

## Cheat sheet

- Retrieval metrics: Recall at k, precision, ranking quality, and evidence sufficiency judged against the question.
- Faithfulness and groundedness: Every material claim should be supported by retrieved evidence; unsupported claims are hallucinations with citations nearby.
- Citation accuracy: Citations must resolve to sources that actually support the attached claim.
- Freshness and access control: Stale sources and permission leaks are RAG-specific harms: evaluate answer correctness against current policy and test that retrieval respects user permissions.
- Measure against the simpler baseline; complexity must earn its cost.
- Bound the downside in code and process, not in intentions.

## Sources

- OpenAI, “Working with evals” (developer documentation): https://platform.openai.com/docs/guides/evals
- Hamel Husain, “Your AI Product Needs Evals”: https://hamel.dev/blog/posts/evals/
- Zheng et al., “Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena” (2023): https://arxiv.org/abs/2303.16634
