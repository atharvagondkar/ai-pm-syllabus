---
title: Multi-source / enterprise search
group: TRACK B — AI Product Management (core to frontier)
order: 137
---
# Multi-source / enterprise search
> Federated search across drives, wikis, tickets, CRM: connectors, ranking fusion, and governance.
## Thesis: what this is and why it decides products

Enterprise knowledge lives across drives, wikis, tickets, CRM, email, code, and chat — each with its own permissions, freshness, structure, and vocabulary. Multi-source search must federate or unify these into one ranked, permission-aware, cited answer surface. The hard problems are not embedding quality but connectors that respect ACLs, deduplication across sources, ranking calibration between heterogeneous corpora, freshness per source, and governance over what is searchable by whom. Build-versus-buy (enterprise search platforms versus custom RAG) is decided by connector coverage, permission fidelity, and operating cost — evaluated with labelled cross-source queries, not demos on one clean wiki.

## Core concepts, in the order you should reason about them

### 1. Federation vs unified index

Federated: query each source's native search, merge results — preserves source permissions/freshness, ranking calibration hard. Unified: ingest everything into one index — ranking consistent, ACL/freshness sync burden yours. Hybrid: unify high-value sources, federate long tail. Choice follows permission fidelity and operating capacity.

### 2. Connectors as products

Each connector handles auth, ACL extraction, incremental sync, deletions, rate limits, schema mapping. Connector quality varies wildly; evaluate per source: coverage, ACL fidelity, sync lag, deletion propagation. A connector that ingests content without ACLs is a security incident scheduled.

### 3. Cross-source ranking calibration

Scores from different indexes/corpora are incomparable; source bias (wiki outranking tickets regardless of relevance) emerges. Rank fusion, learned calibration on labelled cross-source queries, source priors by intent, and deduplication of mirrored content are required for coherent results.

### 4. Deduplication across sources

Same document in Drive, attached to tickets, pasted in wiki: duplicates crowd results and contradict by version. Near-duplicate detection, canonical source selection, and result clustering keep answers authoritative.

### 5. Intent-based source routing

Policy questions → policy corpus; customer questions → CRM/tickets; how-to → wiki/runbooks. Query intent classification routes or weights sources, cutting latency and noise. Routing errors hide answers; measure recall by intent/source.

### 6. Freshness heterogeneity

Chat/tickets change minutely, policies monthly, archives never. Per-source freshness SLOs and recency weighting by intent; stale-source indicators in UI. Uniform nightly sync makes fast sources feel broken.

### 7. Governance and scope

What is in scope for search, who approves new sources, retention and legal-hold interaction, sensitive-source exclusions. Search scope creep into email/chat raises privacy and works-council issues in many jurisdictions — governance before connectors.

### 8. Evaluation across sources

Labelled queries with expected source(s), recall by source/intent, permission canaries per source, freshness tests. Single-source evals certify nothing about the federated whole.

## The mathematics that matters

$$
\text{score}(d)=\sum_{\text{sources}} w_{\text{intent,source}}\cdot \mathrm{RRF}_{\text{source}}(d)-\lambda\,\text{staleness}(d), \qquad \text{recall}=\frac{\text{expected sources surfaced}}{\text{expected sources}}
$$

Intent-weighted rank fusion with staleness penalties, tuned on labelled cross-source queries. Weights encode product policy (authoritative sources outrank chat for policy questions) — explicit, reviewed, and measured, not emergent from index sizes.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Multi-source / enterprise search diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Govern scope +</tspan><tspan x="98" dy="16">sources</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Connectors with ACL</tspan><tspan x="288" dy="16">fidelity</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Dedupe + calibrate</tspan><tspan x="478" dy="16">ranking</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Intent routing +</tspan><tspan x="668" dy="16">freshness</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Cross-source eval +</tspan><tspan x="858" dy="16">canaries</tspan></text></svg><figcaption>Multi-source / enterprise search — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): federation calibration fix

Hypothetical: assistant over wiki, Drive, tickets, CRM. Baseline unified index: wiki content dominates results (clean text, keyword-rich), ticket resolutions — where fixes actually live — rank below fold; answer accuracy 78%, support agents distrust it. Labelled cross-source query set (800 queries with expected sources) shows ticket recall@5 only 54%. Fixes: intent routing (incident/how-to → tickets+runbooks weighted), rank-fusion calibration, deduplication of mirrored docs, ticket-specific chunking (resolution-focused), freshness weighting for tickets. Ticket recall@5 54%→86%, answer accuracy 78%→89%, agent adoption follows. The embedding model never changed; source architecture did.

## Code sketch

```python
SOURCES = {  # per-source contract: ACL fidelity, freshness SLO, weight by intent
  "policy":  {"acl": "native", "lag_slo_min": 15,  "weight": {"policy_q": 1.0}},
  "tickets": {"acl": "native", "lag_slo_min": 5,   "weight": {"incident": 1.0}},
  "wiki":    {"acl": "groups", "lag_slo_min": 240, "weight": {"howto": 0.9}},
}
def search(query, user):
    intent = classify_intent(query)
    per_source = [src.search(query, user, k=30) for src in routed(intent)]
    return dedupe_and_fuse(per_source, weights=SOURCES, intent=intent)
```

Per-source contracts — ACL fidelity, freshness SLO, intent weights — enforced in routing and fusion. Connectors without ACL fidelity do not join the index.

## Trade-offs at a glance

| Architecture | Strength | Burden |
|---|---|---|
| Federated native search | Permission/freshness fidelity | Ranking calibration |
| Unified index | Consistent ranking, chunking control | ACL/sync/deletion operations |
| Hybrid | Best sources unified, tail federated | Two systems to operate |
| Buy enterprise platform | Connectors, governance included | Cost, customisation limits |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Recall by source and intent | Federation quality localisation | Aggregate recall hiding source failure |
| ACL fidelity / canary leakage per source | Permission correctness | Connector marketing claims |
| Sync lag per source vs SLO | Freshness honesty | Uniform lag reporting |
| Duplicate rate in top results | Corpus coherence | Result crowding unmeasured |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Recall by source and intent, ACL fidelity / canary leakage per source, Sync lag per source vs SLO watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Connector without ACL fidelity.** Restricted content searchable by all. Gate sources on permission evidence.
- **Source bias in ranking.** Clean wiki outranks authoritative tickets/policies. Calibration on labelled cross-source queries.
- **Duplicate mirroring.** Contradictory versions crowd results. Dedupe and canonical selection.
- **Scope creep into email/chat.** Privacy/legal exposure. Governance approval per source.
- **Uniform freshness policy.** Fast sources stale, slow sources over-synced. Per-source SLOs.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse connector without acl fidelity in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Govern source scope with legal/privacy/HR before connecting email/chat corpora.
- Gate each connector on ACL fidelity, sync lag, deletion propagation evidence.
- Fund labelled cross-source query sets; calibrate ranking and routing on them.
- Set per-source freshness SLOs and intent weights as reviewed product policy.
- Evaluate build-vs-buy on connector coverage and operating cost, not demo quality.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Inventory sources, sensitivity, ACL models, owner approval.
2. Evaluate connectors per source against fidelity/SLO contracts.
3. Implement dedupe, fusion calibration, intent routing.
4. Cross-source labelled eval; permission canaries per source.
5. Operate per-source SLO dashboards; govern new-source additions.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Recall by source and intent, ACL fidelity / canary leakage per source, Sync lag per source vs SLO by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: Federated vs unified enterprise search?** A: Federation preserves source permissions/freshness but complicates ranking; unified index gives ranking control with ACL/sync burden. Hybrid is common; permission fidelity decides.

**Q2: Why does wiki content dominate results?** A: Clean keyword-rich text outranks tickets/policies without calibration. Intent routing, rank fusion weights, labelled cross-source evals fix source bias.

**Q3: Connector evaluation criteria?** A: Coverage, ACL fidelity, incremental sync lag, deletion propagation, rate limits, schema mapping — evidenced per source, canary-tested.

**Q4: Governance for searching email/chat?** A: Scope approval with legal/privacy/HR, purpose limitation, retention/legal-hold interaction, sensitive exclusions before connecting.

## Practice problems (with solutions)

**P1.** Ticket recall@5 54%, wiki 95%, aggregate 85%. Diagnosis? **Solution:** Source bias/calibration failure; aggregate hides it. Intent routing and fusion weights.

**P2.** Connector syncs content hourly, ACLs daily. Risk? **Solution:** Revoked access retained up to a day; ACL lag SLO must match sensitivity tier.

**P3.** Same policy in Drive (v3), wiki (v2), ticket attachment (v1). Design? **Solution:** Dedupe with canonical version selection; supersession metadata; cluster results.

**P4.** Buy platform vs build: deciding evidence? **Solution:** Connector coverage/ACL fidelity for your sources, TCO including operations, customisation needs — tested on labelled queries.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Govern scope + sources → Connectors with ACL fidelity → Dedupe + calibrate ranking → Intent routing + freshness → Cross-source eval + canaries — naming the metric watched at each stage (Recall by source and intent, ACL fidelity / canary leakage per source, Sync lag per source vs SLO), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for multi-source / enterprise search on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for multi-source / enterprise search from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about multi-source / enterprise search to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Connectors gated on ACL fidelity, freshness, deletions.
- Ranking calibration across sources is the hard problem.
- Intent routing + dedupe + per-source SLOs.
- Govern scope before connecting sensitive sources.
- Labelled cross-source queries certify the whole.

## Sources

- Elasticsearch enterprise search documentation — https://www.elastic.co/guide/en/enterprise-search/current/index.html
- Microsoft Search / Copilot connector documentation — https://learn.microsoft.com/en-us/microsoftsearch/
- Glean enterprise search resources — https://www.glean.com/
- Thakur et al., BEIR (2021) — https://arxiv.org/abs/2104.08663
- Anthropic, Contextual Retrieval — https://www.anthropic.com/engineering/contextual-retrieval
