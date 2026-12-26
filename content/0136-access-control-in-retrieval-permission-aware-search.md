---
title: Access control in retrieval (permission-aware search)
group: TRACK B — AI Product Management (core to frontier)
order: 136
---
# Access control in retrieval (permission-aware search)
> Permission-aware retrieval: ACL sync, filtering architecture, leakage channels, and audit.
## Thesis: what this is and why it decides products

Enterprise RAG searches corpora where users have unequal rights: HR files, deal documents, customer records, privileged legal material. Permission-aware retrieval ensures a user only retrieves — and only learns from — content they are authorised for, enforced inside retrieval, synchronised with source ACLs, and audited. The failure modes are severe and subtle: post-filtering leaks through snippets and counts, stale ACLs retain revoked access, generated answers paraphrase restricted content retrieved under a service account, and embeddings themselves can leak membership. Access control is a security architecture with retrieval-quality consequences, designed with security teams from the first prototype.

## Core concepts, in the order you should reason about them

### 1. Threat model first

Who must not learn what: other customers' data, employee records, M&A material, privileged advice. Leakage channels: retrieved chunks in context, generated paraphrase, citations/snippets, result counts, autocomplete, error messages, logs. Design controls per channel; 'the model was told not to reveal' is not a control.

### 2. Filter inside retrieval

Permission filters applied during candidate generation (pre-filtering or ACL-aware indexes), never post-filtering top-k: post-filtering starves results, leaks existence via counts, and tempts fallback widening. ACL representation: user/group/role tokens on chunks, evaluated at query time against current entitlements.

### 3. ACL synchronisation

Source permissions change: joiners, movers, leavers, deal teams formed and dissolved. Sync pipelines with lag SLOs, revocation priority, and reconciliation audits comparing index ACLs to source truth. Stale ACL is retained access — measure sync lag like a security metric.

### 4. Identity propagation

Retrieval executes as the authenticated user (or with their entitlement set), never a broad service account whose results are later 'filtered by prompt'. Tool and retrieval layers receive identity from code; model-supplied identity is an injection vulnerability.

### 5. Group/role modelling trade-offs

Per-user ACLs explode index metadata; group-based ACLs risk over-sharing via broad groups. Role hierarchies, attribute-based policies, and security trimming at query time balance scale and precision. Metadata quality from ingestion caps everything.

### 6. Leakage through generation

Even correctly retrieved content can leak across sessions via memory, caching, or logs. Response caches keyed without user/entitlement, shared conversation memory, and verbose logs are cross-user channels. Cache keys include entitlement scope; memory is per-user isolated.

### 7. Audit and testing

Permission test suites: canary documents per sensitivity tier, red-team queries attempting extraction, ACL reconciliation reports, access logs for retrieved chunk IDs per answer. Auditors will ask who could have seen what, when — design the evidence trail.

### 8. Recall cost of correctness

Strict filtering reduces recall where metadata is poor or groups misaligned. Measure recall by segment under permission filtering; fix metadata/group design rather than weakening controls. Security and quality both improve with better ACL data.

## The mathematics that matters

$$
\text{retrievable}(u,d)=\mathbb{1}[u\in \mathrm{ACL}(d)\ \text{at query time}], \qquad \text{exposure window}=\text{ACL sync lag}+\text{cache TTL}
$$

Authorisation is evaluated at query time against current entitlements; exposure after revocation equals sync lag plus cache lifetimes. Both terms need SLOs and measurement. Any architecture where the model sees unauthorised content and is instructed to hide it has exposure equal to model compliance — unacceptable for restricted corpora.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Access control in retrieval (permission-aware search) diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Threat-model leakage</tspan><tspan x="98" dy="16">channels</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Capture + sync ACLs</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Filter inside</tspan><tspan x="478" dy="16">retrieval</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Isolate cache/memory</tspan><tspan x="668" dy="16">per user</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Canary + audit</tspan><tspan x="858" dy="16">continuously</tspan></text></svg><figcaption>Access control in retrieval (permission-aware search) — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): permission incident that post-filtering caused

Hypothetical: internal assistant retrieves top-10 with a service account, post-filters chunks the user cannot access, generates from the rest. Audit finds: result counts reveal existence of restricted deal documents; snippets in UI show titles before filtering; two answers paraphrase restricted content because filtering checked document ACL but not chunk-level restrictions on appendices; revoked deal-team members retain access for up to a week via ACL sync lag and response cache keyed by query only. Redesign: identity-propagated retrieval with in-index ACL filtering, chunk-level ACL inheritance verified at ingestion, hourly revocation sync with lag alerts, entitlement-scoped cache keys, canary documents per tier with weekly extraction red-teams. Recall cost 1.2 points, compensated by metadata fixes. Security architecture, measured like one.

## Code sketch

```python
def retrieve(query, user):   # identity from auth layer, never from model
    entitlements = directory.entitlements(user.id)      # current groups/roles
    results = index.search(query, k=50,
        filter={"acl_tokens": {"$in": entitlements}})   # inside retrieval
    audit_log(user.id, query, [r.chunk_id for r in results])
    return results
# Cache keys include entitlement scope; canary docs per tier are
# queried weekly by test users who must NOT retrieve them.
```

In-retrieval filtering, current entitlements, audit logging, entitlement-scoped caching, canary testing — the control set in miniature.

## Trade-offs at a glance

| Control | Prevents | Metric |
|---|---|---|
| In-retrieval ACL filtering | Starvation, count/snippet leakage | Recall by segment under filtering |
| ACL sync with revocation priority | Retained access after role change | Sync lag p95 |
| Identity propagation | Service-account over-retrieval | Red-team extraction rate |
| Entitlement-scoped cache/memory | Cross-user leakage | Cache audit, isolation tests |
| Canary documents + audits | Silent control failure | Canary retrieval by unauthorised users = 0 |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Canary leakage rate | Unauthorised retrieval of planted docs | Assumed filtering correctness |
| ACL sync lag (revocation) | Exposure window | Ingestion-time ACL only |
| Recall under permission filtering | Quality cost of correctness | Unfiltered recall comparisons |
| Audit completeness | Chunk-level access evidence | Answer logs without provenance |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Canary leakage rate, ACL sync lag (revocation), Recall under permission filtering watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Post-filtering top-k.** Leakage via counts/snippets, starved results. Filter inside retrieval.
- **Service-account retrieval + prompt filtering.** Model sees restricted content; paraphrase leaks. Identity-propagated retrieval.
- **Stale ACLs.** Revoked access retained. Sync SLOs, revocation priority, reconciliation.
- **Shared cache/memory across users.** Cross-user leakage channel. Entitlement-scoped keys, per-user isolation.
- **Chunk ACL inheritance gaps.** Appendices/restricted sections exposed. Chunk-level ACL verification at ingestion.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse post-filtering top-k in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Threat-model leakage channels with security before prototyping on restricted corpora.
- Mandate in-retrieval filtering and identity propagation; ban service-account retrieval patterns.
- Set ACL sync/revocation SLOs and canary testing as launch gates.
- Require chunk-level audit logs: who retrieved what, when, under which entitlements.
- Measure recall cost of filtering and fix metadata rather than weakening controls.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Classify corpus sensitivity; map ACL models per source.
2. Implement ACL capture/sync with revocation priority and lag alerts.
3. In-retrieval filtering with identity propagation; entitlement-scoped caches.
4. Canary documents, extraction red-teams, reconciliation audits.
5. Monitor sync lag, canary leakage, recall by segment.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Canary leakage rate, ACL sync lag (revocation), Recall under permission filtering by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: Why filter inside retrieval, not after?** A: Post-filtering leaks existence via counts/snippets, starves results, and lets restricted content reach context. In-retrieval filtering enforces authorisation before ranking.

**Q2: Service account retrieves, prompt says hide restricted. Acceptable?** A: No: model compliance is not access control; paraphrase leaks. Identity-propagated retrieval with current entitlements.

**Q3: ACL sync design?** A: Change pipelines with revocation priority, lag SLOs, reconciliation against source truth, canary verification.

**Q4: Leakage channels beyond retrieved chunks?** A: Snippets, counts, citations, caches, memory, logs, error messages — threat-model each.

## Practice problems (with solutions)

**P1.** Revocation sync lag 7 days, cache TTL 1 day. Exposure window? **Solution:** Up to ~8 days retained access — set SLOs in hours for restricted tiers.

**P2.** Recall drops 4 points under filtering in one department. Response? **Solution:** Metadata/group misalignment investigation; fix ACL data, do not weaken filtering.

**P3.** Canary document retrieved by unauthorised test user. Severity? **Solution:** Security incident: halt, root-cause filter/sync path, audit historical exposure.

**P4.** Chunk inherits document ACL but appendix is restricted. Design fix? **Solution:** Chunk-level ACL extraction/verification at ingestion; inheritance tested per document class.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Threat-model leakage channels → Capture + sync ACLs → Filter inside retrieval → Isolate cache/memory per user → Canary + audit continuously — naming the metric watched at each stage (Canary leakage rate, ACL sync lag (revocation), Recall under permission filtering), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for access control in retrieval (permission-aware search) on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for access control in retrieval (permission-aware search) from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about access control in retrieval (permission-aware search) to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Authorisation inside retrieval, at query time, as the user.
- Post-filtering and prompt-filtering leak; both are banned patterns.
- ACL sync lag + cache TTL = exposure window; SLO both.
- Caches/memory entitlement-scoped; canaries verify continuously.
- Chunk-level audit trail or it did not happen securely.

## Sources

- OWASP Top 10 for LLM Applications — https://owasp.org/www-project-top-10-for-large-language-model-applications/
- Anthropic, Building effective agents — https://www.anthropic.com/engineering/building-effective-agents
- Elasticsearch document-level security documentation — https://www.elastic.co/guide/en/elasticsearch/reference/current/document-level-security.html
- NIST SP 800-53 access control family — https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final
- Microsoft Purview / enterprise search documentation — https://learn.microsoft.com/en-us/purview/
