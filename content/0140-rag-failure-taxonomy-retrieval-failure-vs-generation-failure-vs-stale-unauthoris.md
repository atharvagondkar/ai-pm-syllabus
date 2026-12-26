---
title: RAG failure taxonomy
group: TRACK B — AI Product Management (core to frontier)
order: 140
---
# RAG failure taxonomy
> Retrieval vs generation vs stale/unauthorised: diagnosing which stage broke before fixing anything. Split: 0140a–0140c.
## Thesis: what this is and why it decides products

RAG failures look identical from outside — a wrong answer — but arise from distinct stages with distinct fixes: ingestion gaps, retrieval misses, ranking errors, context assembly defects, generation unfaithfulness, stale or unauthorised content, and evaluation blindness. A taxonomy with stage-wise diagnostics converts incident response from model-swapping superstition into engineering: reproduce with labelled cases, localise the stage, apply the class remedy, add regression cases. This page maps the taxonomy; split pages 0140a–0140c go deep on retrieval failure, generation failure, and stale/unauthorised content.

## Core concepts, in the order you should reason about them

### 1. Ingestion failures

Content missing, unparsed, garbled OCR, flattened tables, missing metadata/ACLs. Symptom: 'no information' or unfindable facts that exist in source systems. Diagnostic: source-to-index audit, parse quality metrics. Fix: ingestion pipeline, not prompts.

### 2. Retrieval failures (recall)

Relevant chunks never surface: vocabulary mismatch, embedding weakness, chunking boundaries, filters excluding evidence. Diagnostic: recall@k on labelled queries, oracle-context test (supply gold chunks; if answer fixes, retrieval was the fault). Fix: hybrid search, chunking, contextual retrieval, query rewriting.

### 3. Ranking failures (precision)

Relevant chunks retrieved but buried below distractors; context filled with marginal evidence. Diagnostic: precision@k, rank position of gold chunks, accuracy vs k. Fix: reranking, fusion tuning, fewer better chunks.

### 4. Context assembly failures

Evidence present but lost-in-the-middle, truncated, contradicted by stale chunks, or diluted by history/tools. Diagnostic: position sweeps, context manifest inspection. Fix: ordering, budgets, compression, freshness filters.

### 5. Generation failures

Evidence sufficient, answer unfaithful: parametric fill-in, numeric slips, citation theatre, instruction non-compliance, over/under-abstention. Diagnostic: oracle-context accuracy ceiling, claim-level groundedness. Fix: grounding constraints, verification, schema, abstention design, model/prompt changes.

### 6. Stale content failures

Superseded policies, old prices, dissolved relationships answered confidently. Diagnostic: freshness-labelled evals, source-version audit. Fix: supersession, effective-date filters, freshness SLOs.

### 7. Unauthorised content failures

Permission-blind retrieval, ACL sync lag, cross-user cache/memory leakage. Diagnostic: canary documents, extraction red-teams. Fix: in-retrieval filtering, identity propagation, sync SLOs. Security incident class, not quality class.

### 8. Evaluation blindness

No labelled sets, aggregate-only metrics, judge bias: failures invisible until users report them. Diagnostic: metric audit against taxonomy. Fix: stage-wise evals, segment reporting, production sampling.

## The mathematics that matters

$$
P(\text{correct})=P(\text{ingested})P(\text{retrieved}\mid\text{ingested})P(\text{ranked in context})P(\text{faithful}\mid\text{evidence})P(\text{current}\cap\text{authorised})
$$

Stage probabilities multiply; the smallest factor dominates. Oracle tests estimate factors independently: gold-context answering isolates generation; recall@k isolates retrieval; source audits isolate ingestion. Fix the smallest factor first — it has the highest marginal return.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="RAG failure taxonomy diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Reproduce labelled</tspan><tspan x="98" dy="16">failure</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Oracle-context test</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Localise stage</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Apply class remedy</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Regression-case the</tspan><tspan x="858" dy="16">failure</tspan></text></svg><figcaption>RAG failure taxonomy — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): taxonomy-driven incident response

Hypothetical: answer accuracy drops 91%→84% after corpus expansion. Stage diagnostics: ingestion audit finds new source's tables flattened (ingestion); recall@50 falls 94%→89% (retrieval dilution from duplicate versions); oracle-context accuracy stable 95% (generation innocent); freshness audit finds superseded versions outranking current (stale). Fixes sequenced by factor size: table-aware parsing for new source, deduplication/supersession, reranker retune. Accuracy 92.5% in two weeks, no model change. Without taxonomy, the roadmap item was a frontier-model upgrade quoted at 3x token cost — which would have preserved every defect at higher price.

## Code sketch

```python
# Stage localisation for a failing case
def diagnose(case):
    if not in_index(case.gold_doc):        return "ingestion"
    if case.gold_chunk not in retrieve(case.q, k=50): return "retrieval-recall"
    if case.gold_chunk not in context(case.q):        return "ranking/assembly"
    if not faithful(answer(case), case.gold_chunk):   return "generation"
    if is_stale(case.gold_doc) or not authorised(case): return "stale/unauthorised"
    return "evaluation/labelling"
# Aggregate diagnoses over sampled failures -> fix smallest stage factor first.
```

Executable taxonomy: every sampled failure classified, distribution drives investment. Oracle-context testing separates retrieval from generation definitively.

## Trade-offs at a glance

| Stage | Signature diagnostic | Typical fix |
|---|---|---|
| Ingestion | Source-to-index audit | Parsing/OCR/table pipeline |
| Retrieval recall | Recall@k, oracle test | Hybrid, chunking, rewriting |
| Ranking precision | Gold-chunk rank position | Reranking, fusion tuning |
| Assembly | Position/context manifest | Ordering, budgets, compression |
| Generation | Oracle-context ceiling, groundedness | Grounding, verification, abstention |
| Stale/unauthorised | Freshness audit, canaries | Supersession, ACL architecture |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Stage failure distribution | Where sampled failures localise | Aggregate accuracy only |
| Recall@k and oracle-context accuracy | Retrieval vs generation separation | Model-blaming without isolation |
| Groundedness claim-level | Generation faithfulness | Fluency scores |
| Freshness/canary metrics | Stale/unauthorised exposure | Quality-only dashboards |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Stage failure distribution, Recall@k and oracle-context accuracy, Groundedness claim-level watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Model upgrade as universal fix.** Stage defects persist at higher cost. Localise stage before funding.
- **Aggregate-only monitoring.** Stage regressions hide. Stage-wise metrics by segment.
- **No oracle testing.** Retrieval vs generation argued by opinion. Gold-context tests settle it.
- **Security class treated as quality.** Unauthorised retrieval is an incident. Canaries and ACL architecture.
- **Failures not regression-cased.** Same defect recurs. Every incident becomes a labelled case.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse model upgrade as universal fix in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Require stage localisation in RAG quality reviews and incident reports.
- Fund stage-wise eval infrastructure: labelled queries, oracle tests, groundedness audits.
- Sequence fixes by smallest stage factor; resist model-upgrade reflex.
- Treat unauthorised-content failures as security incidents with separate process.
- Append every production failure to regression sets by class.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Sample and label production failures.
2. Classify by taxonomy; run oracle/stage diagnostics.
3. Fix smallest stage factor; measure delta.
4. Regression-case each class; add stage metrics to dashboards.
5. Review failure distribution monthly; reallocate investment.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Stage failure distribution, Recall@k and oracle-context accuracy, Groundedness claim-level by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: RAG accuracy dropped. First moves?** A: Sample failures, classify by stage, oracle-context test to separate retrieval from generation, recall@k and ingestion/freshness audits. Fix smallest factor; model change last.

**Q2: Retrieval vs generation failure: how distinguish?** A: Supply gold evidence: if answer becomes correct, retrieval/ranking failed; if still wrong, generation/grounding failed.

**Q3: Stale vs unauthorised failures?** A: Stale: superseded content answered confidently — freshness/supersession fixes. Unauthorised: permission architecture failure — security incident process.

**Q4: Why taxonomy over aggregate accuracy?** A: Stages multiply; aggregate cannot localise investment. Failure distribution directs fixes to highest-return stage.

## Practice problems (with solutions)

**P1.** Ingested .95, retrieved .89, ranked .93, faithful .95. Ceiling? **Solution:** $0.95\times0.89\times0.93\times0.95\approx74.7\%$; retrieval factor smallest — fix first.

**P2.** Oracle-context accuracy 96%, production 84%. Localisation? **Solution:** Retrieval/ranking/assembly lose 12 points; generation near ceiling.

**P3.** Gold chunk rank 23, context top-4. Class and fix? **Solution:** Ranking precision; reranking/fusion, candidate depth.

**P4.** Canary restricted doc retrieved by test user. Process? **Solution:** Security incident: halt, root-cause ACL path, exposure audit.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Reproduce labelled failure → Oracle-context test → Localise stage → Apply class remedy → Regression-case the failure — naming the metric watched at each stage (Stage failure distribution, Recall@k and oracle-context accuracy, Groundedness claim-level), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for rag failure taxonomy on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for rag failure taxonomy from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about rag failure taxonomy to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Wrong answers have stages; localise before fixing.
- Oracle-context test separates retrieval from generation.
- Stage factors multiply; fix the smallest first.
- Unauthorised = security incident, not quality ticket.
- Every failure becomes a regression case by class.

## Sources

- Barnett et al., Seven Failure Points When Engineering a RAG System (2024) — https://arxiv.org/abs/2401.05856
- Anthropic, Contextual Retrieval — https://www.anthropic.com/engineering/contextual-retrieval
- Es et al., RAGAS (2023) — https://arxiv.org/abs/2309.15217
- Lewis et al., RAG (2020) — https://arxiv.org/abs/2005.11401
- OWASP Top 10 for LLM Applications — https://owasp.org/www-project-top-10-for-large-language-model-applications/
