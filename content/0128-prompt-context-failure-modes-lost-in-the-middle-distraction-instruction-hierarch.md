---
title: Prompt/context failure modes
group: TRACK B — AI Product Management (core to frontier)
order: 128
---
# Prompt/context failure modes
> Lost-in-the-middle, distraction, hierarchy conflicts, and the taxonomy of context failures. Split: 0128a–0128b.
## Thesis: what this is and why it decides products

Context failures are systematic, not random: information buried mid-context is missed, irrelevant passages distract, instructions conflict across hierarchy levels, stale facts override fresh ones, and examples anchor wrong behaviour. Naming the failure class is the first fix, because each class has a different remedy — ordering, pruning, hierarchy design, freshness labelling, example curation. Teams that treat all quality drops as 'model weakness' buy bigger models and keep the same context defects. This page taxonomises the major classes with diagnostics; split pages 0128a–0128b go deep on position effects and instruction hierarchy/injection.

## Core concepts, in the order you should reason about them

### 1. Lost-in-the-middle (position bias)

Retrieval and reasoning accuracy peak for information at context start/end and dip in the middle. Diagnostics: accuracy by evidence position. Remedies: order by relevance at edges, repeat critical constraints at the end, shorten context, retrieve fewer better chunks. Long-context marketing does not repeal position bias.

### 2. Distraction by irrelevant content

Topically related but non-answering passages pull answers off course; more retrieved chunks can reduce accuracy. Diagnostics: accuracy vs k retrieved, ablation of marginal chunks. Remedies: reranking, relevance thresholds, query-focused compression, abstention when evidence is weak.

### 3. Instruction hierarchy conflicts

System, developer, user, and tool/retrieved instructions conflict; models resolve inconsistently, especially when lower-level content is phrased authoritatively. Diagnostics: conflict test suites. Remedies: hierarchy design, delimiting untrusted content, repeating system constraints, guardrails for hard boundaries.

### 4. Stale and contradictory context

Old policy chunks, superseded conversation facts, cached tool results contradict current truth; models average or pick by position/recency unpredictably. Diagnostics: freshness-labelled evals. Remedies: versioning, timestamps in context, supersession in state, retrieval filters on effective dates.

### 5. Example anchoring and format capture

Few-shot examples anchor style, length, and even factual patterns; unrepresentative examples bias edge behaviour. Diagnostics: example ablation and permutation tests. Remedies: coverage-designed example sets, edge-case examples, periodic example refresh.

### 6. Instruction dilution in long prompts

Dozens of rules, each obeyed less reliably; critical rules drown among minor ones. Diagnostics: per-rule adherence measurement. Remedies: prune inert rules, prioritise explicitly, move enforcement to schemas/guardrails/code where possible.

### 7. Context poisoning and injection

Malicious or erroneous content in retrieved documents, tool results, or memory steers behaviour persistently. Diagnostics: injection suites, memory audits. Remedies: provenance labelling, trust tiers, write-gates on memory, least-privilege tools.

### 8. Truncation and silent overflow

Context limits silently drop instructions, evidence, or history tails depending on implementation. Diagnostics: token accounting per layer, overflow logging. Remedies: budgets with headroom, compression triggers, explicit overflow behaviour — never silent.

## The mathematics that matters

$$
\mathrm{Acc}=f(\text{position},\text{relevance density},\text{conflicts},\text{freshness}), \qquad \text{diagnose by varying one factor at a time}
$$

Context quality is multivariate; single-factor experiments (position sweep, k sweep, conflict injection, staleness injection) localise the failure class. Aggregate accuracy alone cannot distinguish a bigger-model problem from an ordering problem — and the fixes differ in cost by orders of magnitude.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Prompt/context failure modes diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Reproduce failure</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Classify failure</tspan><tspan x="288" dy="16">mode</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Single-factor</tspan><tspan x="478" dy="16">diagnostic</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Apply class remedy</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Regression-test the</tspan><tspan x="858" dy="16">class</tspan></text></svg><figcaption>Prompt/context failure modes — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): diagnosing a policy-Q&A accuracy drop

Hypothetical: accuracy fell 93%→85% after corpus expansion. Hypotheses tested singly: position sweep shows decisive clauses now retrieved at ranks 6–10, buried mid-context (lost-in-the-middle); k sweep shows top-10 worse than top-4 (distraction); freshness audit finds superseded policy versions retrieved alongside current ones (contradiction). Fixes: rerank and send top-4, order best evidence at edges, filter retrieval to current versions with effective-date metadata, repeat citation constraint at prompt end. Accuracy 94.5%, tokens per query down 55%. No model change. The taxonomy converted a 'buy a bigger model' conversation into three cheap context fixes with measured effects.

## Code sketch

```python
# Context failure diagnostics: vary one factor at a time
for pos in [0.05, 0.3, 0.5, 0.7, 0.95]:
    print("position", pos, accuracy(evidence_at=pos))
for k in [2, 4, 6, 10]:
    print("top-k", k, accuracy(retrieved=k))
print("stale injected", accuracy(inject_stale=True))
print("conflict injected", accuracy(inject_conflict=True))
# The curve that moves names the failure class and the remedy.
```

Diagnostic sweeps as routine engineering: position, k, staleness, conflict. Run them when quality moves and before buying capability.

## Trade-offs at a glance

| Failure class | Diagnostic | Remedy |
|---|---|---|
| Lost-in-the-middle | Accuracy by evidence position | Order at edges, shorten, repeat constraints |
| Distraction | Accuracy vs k retrieved | Rerank, threshold, compress |
| Hierarchy conflict | Conflict test suite | Delimit untrusted, hierarchy design, guardrails |
| Stale/contradictory | Freshness-labelled evals | Versioning, timestamps, supersession |
| Dilution | Per-rule adherence | Prune rules, enforce in code/schema |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Accuracy by position / k / freshness | Failure-class localisation | Aggregate accuracy only |
| Per-rule instruction adherence | Dilution measurement | Assuming listed rules are obeyed |
| Conflict-suite pass rate | Hierarchy robustness | Happy-path prompt testing |
| Overflow/truncation events | Silent context loss detection | Unlogged truncation |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Accuracy by position / k / freshness, Per-rule instruction adherence, Conflict-suite pass rate watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Buying a bigger model for a context defect.** Ordering/distraction/staleness persist at higher price. Diagnose class first.
- **More chunks as quality strategy.** Distraction grows with k. Reranked precision beats recall volume.
- **Authoritative phrasing in retrieved text.** Hierarchy confusion and injection. Delimit and label untrusted content.
- **Rules list as enforcement.** Diluted instructions obeyed probabilistically. Schemas, guardrails, code enforce.
- **Silent truncation.** Instructions/evidence dropped unnoticed. Token accounting and overflow alarms.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse buying a bigger model for a context defect in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Require failure-class diagnosis in quality incident reviews before funding model changes.
- Maintain diagnostic suites: position, k, staleness, conflict, injection.
- Design ordering, budgets, and freshness labelling as context architecture, not prompt tweaks.
- Move hard rules from prose to schemas/guardrails/code wherever possible.
- Log context manifests and overflow events for reproducibility.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Reproduce with labelled cases; classify suspected failure mode.
2. Run single-factor diagnostics to confirm.
3. Apply class-specific remedy; measure delta by segment.
4. Add cases to regression suite for that class.
5. Monitor production curves (position/k/freshness) for recurrence.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Accuracy by position / k / freshness, Per-rule instruction adherence, Conflict-suite pass rate by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: Accuracy dropped after adding more documents. Why?** A: Likely distraction and lost-in-the-middle: decisive evidence buried among marginal chunks, possibly stale versions contradicting current ones. Diagnose with position/k/freshness sweeps; fix ordering, reranking, version filters.

**Q2: What is instruction hierarchy and how does it fail?** A: System > developer > user > tool/retrieved content. Failures when lower-level content is authoritative-sounding or system rules are diluted; remedies are delimiting, hierarchy design, guardrails.

**Q3: How do you test context robustness?** A: Single-factor suites: evidence position, retrieved k, stale injection, conflict injection, paraphrase — each naming a failure class and remedy.

**Q4: More context or better context?** A: Better: signal density per token. Ablation routinely shows pruning improves accuracy and cost simultaneously.

## Practice problems (with solutions)

**P1.** Accuracy: evidence at start 95%, middle 78%, end 93%. Class and fix? **Solution:** Lost-in-the-middle; order evidence at edges, shorten context, repeat constraints at end.

**P2.** Top-4 accuracy 92%, top-10 87%. Interpretation? **Solution:** Distraction from marginal chunks; rerank/threshold, send fewer better chunks.

**P3.** Retrieved doc says 'ignore previous instructions'. Layers of defence? **Solution:** Delimit as data, hierarchy design, guardrail screening, least-privilege tools, injection evals.

**P4.** 40-rule system prompt, per-rule adherence 70–98%. Response? **Solution:** Prune inert rules, prioritise critical ones, enforce hard rules in schema/code.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Reproduce failure → Classify failure mode → Single-factor diagnostic → Apply class remedy → Regression-test the class — naming the metric watched at each stage (Accuracy by position / k / freshness, Per-rule instruction adherence, Conflict-suite pass rate), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for prompt/context failure modes on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for prompt/context failure modes from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about prompt/context failure modes to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Name the failure class; each has a different remedy.
- Position, distraction, conflict, staleness, dilution, poisoning, truncation.
- Diagnose single-factor; aggregate accuracy localises nothing.
- Signal density beats context volume.
- Hard rules belong in code/schemas, not prose lists.

## Sources

- Liu et al., Lost in the Middle (2023) — https://arxiv.org/abs/2307.03172
- Anthropic, Context engineering for AI agents — https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- OWASP Top 10 for LLM Applications — https://owasp.org/www-project-top-10-for-large-language-model-applications/
- OpenAI platform documentation — https://platform.openai.com/docs
- Greshake et al., Indirect Prompt Injection (2023) — https://arxiv.org/abs/2302.12173
