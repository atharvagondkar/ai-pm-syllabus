---
title: Query rewriting and HyDE deep dive
group: TRACK B — AI Product Management (core to frontier)
order: 134.1
---
# Query rewriting and HyDE deep dive
> Split page from 0134: conversational rewriting, expansion, decomposition, hypothetical documents.
## Thesis: what this is and why it decides products

User queries are short, ambiguous, conversational, and vocabulary-mismatched to documents. Query rewriting resolves context, expands terms, and decomposes multi-part questions; HyDE bridges vocabulary gaps via hypothetical answer embeddings. Both are measured levers with drift risks: rewriting can change intent, HyDE can hallucinate retrieval astray. This split page covers techniques, evaluation by query class, and pipeline integration.

## Core concepts, in the order you should reason about them

### 1. Conversational rewriting

Resolve pronouns/ellipsis from history into standalone queries. Essential for multi-turn retrieval; errors compound when history misread. Keep original query alongside rewrite in candidate generation.

### 2. Expansion and synonym handling

Acronym expansion, domain synonyms, spelling correction, entity normalisation. Controlled vocabularies for enterprise jargon; expansion drift monitored by recall/precision per query class.

### 3. Decomposition and multi-query

Split multi-part questions into sub-queries, retrieve per sub-query, fuse. Improves coverage for comparative/multi-hop questions at latency cost.

### 4. HyDE mechanism

Generate hypothetical answer, embed, retrieve similar real documents. Bridges question–document vocabulary gap; hypothetical specifics can mislead on identifier/rare-entity queries.

### 5. Rewrite model choice and latency

Small fast models, caching repeated rewrites, conditional rewriting (only conversational/ambiguous queries). Latency budget per surface.

### 6. Evaluation by query class

Recall/precision/answer accuracy with vs without each technique, split conversational/standalone/identifier/multi-part. Adopt conditionally where evidence supports.

## The mathematics that matters

$$
\text{rewrite value}=\Delta\text{recall@K}-\lambda\,\text{latency}-\mu\,\text{drift rate}
$$

Adopt rewriting/HyDE per query class where recall gain exceeds latency and intent-drift costs, measured on labelled sets.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Query rewriting and HyDE deep dive diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Classify query type</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0"></tspan><tspan x="288" dy="16">Rewrite/expand/decompose</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Optional HyDE</tspan><tspan x="478" dy="16">candidates</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Fuse with original</tspan><tspan x="668" dy="16">query</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Eval by query class</tspan></text></svg><figcaption>Query rewriting and HyDE deep dive — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): conditional rewriting deployment

Hypothetical: follow-up queries (32% traffic) recall@10 68% raw, 89% rewritten; standalone queries rewriting neutral, identifier queries HyDE −3pt recall. Deployment: rewrite conversational only, original+rewrite fusion, HyDE disabled for identifier class, enabled for conceptual questions (+2.5pt). Latency +90ms p95 on rewritten segment. Conditional adoption by evidence.

## Code sketch

```python
def prepare_queries(query, history):
    qs = [query]
    if is_conversational(query, history):
        qs.append(rewrite_standalone(query, history))
    if is_conceptual(query) and not has_identifiers(query):
        qs.append(hyde_document(query))   # hypothetical answer for embedding
    return qs  # fuse candidates from all, permission-filtered
```

Conditional techniques by query class, original query always retained.

## Trade-offs at a glance

| Technique | Helps | Hurts |
|---|---|---|
| Conversational rewrite | Follow-ups, ellipsis | History misreading drift |
| Expansion | Jargon/acronyms | Intent broadening |
| Decomposition | Multi-part questions | Latency, fusion complexity |
| HyDE | Vocabulary gap, conceptual | Identifier/rare-entity queries |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Recall@K by query class | Conditional adoption evidence | Aggregate-only |
| Intent drift rate in rewrites | Rewriting safety | Recall without drift audit |
| Added latency p95 | Budget adherence | Quality-only decisions |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Recall@K by query class, Intent drift rate in rewrites, Added latency p95 watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Rewriting everything.** Drift/latency on standalone queries. Conditional application.
- **HyDE on identifiers.** Hallucinated specifics misretrieve. Class gating.
- **Dropping original query.** Rewrite errors unrecoverable. Fusion retains original.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse rewriting everything in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Require per-query-class evidence for rewriting/HyDE adoption.
- Budget rewrite latency; cache and condition application.
- Audit intent drift in sampled rewrites.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Label query classes; baseline recall per class.
2. Test rewrite/expansion/HyDE conditionally.
3. Deploy with fusion, caching, latency budgets.
4. Monitor drift and recall by class.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Recall@K by query class, Intent drift rate in rewrites, Added latency p95 by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: Query rewriting value/risks?** A: Resolves conversational context and vocabulary gaps; drift and latency risks managed conditionally.

**Q2: HyDE mechanism and limits?** A: Hypothetical answer embedding bridges vocabulary; hallucinated specifics hurt identifier queries.

**Q3: Decomposition when?** A: Multi-part/comparative questions needing coverage across sub-queries.

## Practice problems (with solutions)

**P1.** Follow-up recall 68%→89% rewritten; standalone neutral. Deployment? **Solution:** Conditional rewriting for conversational class only.

**P2.** HyDE conceptual +2.5pt, identifier −3pt. Design? **Solution:** Class-gated HyDE with identifier detection.

**P3.** Rewrite latency 400ms p95, budget 150ms. Options? **Solution:** Smaller model, caching, conditional application, async prefetch.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Classify query type → Rewrite/expand/decompose → Optional HyDE candidates → Fuse with original query → Eval by query class — naming the metric watched at each stage (Recall@K by query class, Intent drift rate in rewrites, Added latency p95), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for query rewriting and hyde deep dive on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for query rewriting and hyde deep dive from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about query rewriting and hyde deep dive to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Rewrite conditionally by query class; keep original query.
- HyDE bridges vocabulary, misleads on identifiers.
- Drift and latency priced against recall gain.

## Sources

- Gao et al., HyDE (2022) — https://arxiv.org/abs/2212.10496
- Anthropic, Contextual Retrieval — https://www.anthropic.com/engineering/contextual-retrieval
- LangChain retrieval documentation — https://python.langchain.com/docs/concepts/retrieval/
