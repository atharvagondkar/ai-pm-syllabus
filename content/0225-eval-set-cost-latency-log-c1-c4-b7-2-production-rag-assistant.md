---
title: eval set + cost/latency log. [C1, C4, B7] 2. Production RAG assistant
group: TRACK C — AI Engineering (builder track: your technical stand-out)
order: 225
---

# eval set + cost/latency log. [C1, C4, B7] 2. Production RAG assistant

## Definition

This page covers two linked builder projects: first, building an eval set with a cost/latency log for an AI feature; second, a production retrieval-augmented generation (RAG) assistant over bank policy and product documents with hybrid search, reranking, citations, permission-aware retrieval, and an eval dashboard. An eval set is a fixed, labelled collection of representative inputs with expected outputs or scoring rubrics, used to measure quality before and after every change. A cost/latency log records, per request, tokens in and out, model used, time to first token, total latency, and computed cost, so quality can be traded against money and speed with evidence.

## Intuition

Shipping an LLM feature without an eval set is flying with the instruments taped over: every prompt tweak feels like an improvement because the last demo looked good. The eval set is the instrument panel, and the cost/latency log is the fuel gauge. For the RAG assistant, the intuition is that retrieval quality caps answer quality — a model cannot cite a policy clause it never retrieved — so most engineering effort belongs in ingestion, chunking, search, and permissions, not in prompt decoration.

## Diagram

<svg viewBox="0 0 650 180" width="100%" height="auto" role="img" aria-label="Flow diagram: Golden eval set to Hybrid retrieval to Cited answer to Cost/latency log" style="max-width:650px;display:block;margin:1rem auto;color:inherit"><rect x="10" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="80" y="90" text-anchor="middle" fill="currentColor" font-size="13">Golden eval set</text><line x1="150" y1="90" x2="170" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="170,90 160,84 160,96" fill="currentColor"/><rect x="170" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="240" y="90" text-anchor="middle" fill="currentColor" font-size="13">Hybrid retrieval</text><line x1="310" y1="90" x2="330" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="330,90 320,84 320,96" fill="currentColor"/><rect x="330" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="400" y="90" text-anchor="middle" fill="currentColor" font-size="13">Cited answer</text><line x1="470" y1="90" x2="490" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="490,90 480,84 480,96" fill="currentColor"/><rect x="490" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="560" y="90" text-anchor="middle" fill="currentColor" font-size="13">Cost/latency log</text><text x="325" y="160" text-anchor="middle" fill="currentColor" font-size="12">Feedback: measure outcomes at each stage; failures route back for correction, not silently forward.</text></svg>

*Figure: Golden eval set → Hybrid retrieval → Cited answer → Cost/latency log. Read the diagram as a control system, not a poster: each stage produces evidence the next stage depends on, and the feedback path — measurement, exception handling, correction — is where product quality is actually decided. When something breaks in production or in an interview case, locate the failing stage first; most root causes are stage-local (bad inputs, weak validation, missing feedback) rather than mysterious system-wide failures.*

## How it works

Building the eval set: sample real or realistic queries across intents (policy lookup, product eligibility, procedure steps, edge cases, out-of-scope questions that should be refused), label expected behaviour, and split into a development set for iteration and a held-out set touched rarely. Score with a mix of deterministic checks (citation present, refusal when required), retrieval metrics, and rubric-based judging calibrated against human labels.

```
Recall@k        = relevant chunks in top k / total relevant chunks
MRR             = mean(1 / rank of first relevant chunk)
Faithfulness    = claims supported by retrieved text / total claims
Cost per query  = embedding + rerank + (prompt tokens x p_in + output x p_out)
p95 latency     = 95th percentile end-to-end time (report p50/p95/p99)
```

The RAG pipeline: parse documents preserving structure (headings, tables), chunk by section with overlap, embed chunks, and index both vectors and keywords (BM25) for hybrid search — keyword search catches exact terms like product codes and clause numbers that embeddings blur. Retrieve a generous candidate set (say top 50), rerank with a cross-encoder to top 5-8, filter by the requester's permissions before anything reaches the prompt, then generate with citations to chunk IDs. Permission-aware retrieval is non-negotiable in a bank: a teller must not receive answers grounded in restricted credit-policy documents, and the filter must apply at retrieval time, not as a post-hoc redaction of the answer. The dashboard tracks recall@k, faithfulness, answer relevance, refusal correctness, cost per query, and p95 latency per release.

## Deep dive: operating anatomy

Three structural points separate expert handling of this topic from surface familiarity. Each one changes what you would build, measure or say in a review.

**1.** An eval set is a contract: representative slices (common, edge, adversarial, permission-denied), labelled expected behaviour, and a scoring rubric agreed before model shopping begins. Without slice weights, a demo set silently optimises for easy questions.

**2.** Production RAG quality is mostly retrieval and permissions, not generation. Hybrid lexical+vector search, reranking, metadata filters and permission-aware indexing decide whether the right, authorised passage is even in context; the LLM can only cite what it was given.

**3.** Log cost and latency per request from day one — tokens in/out, model, time-to-first-token, retrieval time, cache hits — because retrofitting attribution after a bill shock rarely reconstructs which feature or customer drove spend.

A useful discipline is to state, for any proposal in this area, four things explicitly: who bears the risk if it goes wrong, what evidence would prove it is working, what the failure mode looks like for the worst-affected segment (not the average user), and what the exit or rollback path is. Proposals that cannot answer those four questions are not ready, however elegant the mechanism. In regulated financial contexts a fifth question applies: which rule, licence condition or supervisory expectation constrains the design, and who owns compliance with it. Naming the constraint early is faster than discovering it in review, and it signals the judgement senior stakeholders are actually assessing.

## Worked example

Hypothetical: 300 eval questions over 12,000 policy chunks. Pure vector search gives recall@8 of 0.81; adding BM25 hybrid lifts it to 0.89, and reranking lifts faithfulness from 0.88 to 0.94 because the best clause rises into the context. Cost per query is an assumed $0.011, dominated by generation tokens; trimming context from 8 chunks to 5 after reranking cuts cost 28% with faithfulness unchanged within noise. p95 latency is 3.4 seconds, of which reranking is 0.4 — acceptable for an internal assistant, too slow for a customer chat surface, which would force a smaller reranker or fewer candidates. The log makes each of these trades a measured decision instead of an opinion.

## Worked numerical: decision arithmetic

A policy assistant serves 120,000 queries/month. Each query averages 3,200 input tokens (retrieved context dominates) and 450 output tokens. Illustrative prices: $2.50 per million input tokens, $10 per million output tokens. Caching cuts input cost 30% on 40% of queries.

| Item | Calculation |
|---|---|
| Input tokens | 120,000 × 3,200 = 384M |
| Input cost pre-cache | 384 × $2.50 = $960 |
| Cache saving | $960 × 40% × 30% = $115.20 |
| Output cost | 54M × $10 = $540 |
| Monthly total | $960 − $115.20 + $540 = $1,384.80 |

**Formula:** Cost/query = (input tokens × input price + output tokens × output price) with cache adjustment. **Result:** ≈$0.0115 per query all-in for model spend.

Context size is the lever: trimming retrieved context from 3,200 to 2,200 tokens via reranking saves about $300/month here and usually improves groundedness too. Output length matters less than teams expect at these ratios.

Sensitivity: doubling traffic to 240,000 queries doubles model cost to ≈$2,770/month, but support deflection value scales linearly too — judge cost per resolved query, not cost per query.

Note the method, because it transfers: state assumptions before arithmetic, keep units explicit, compute the decision-relevant quantity (net contribution, risk-adjusted return, conversion impact) rather than the vanity quantity, then stress the one assumption most likely to be wrong. In interviews, narrating that sequence earns more credit than the final number; in production, it is how pricing, threshold and roadmap decisions survive scrutiny from finance, risk and engineering partners who each distrust a different assumption.

## Comparisons & trade-offs

| Choice | Gain | Cost/risk |
|---|---|---|
| Vector-only search | Simple, semantic matching | Misses codes, names, exact clauses |
| Hybrid (BM25 + vector) | Better recall on exact terms | Two indexes to maintain, fusion tuning |
| Cross-encoder reranking | Big precision gain in top chunks | Added latency and per-query cost |
| Larger context window | Fewer missed clauses | Cost, latency, "lost in the middle" dilution |
| Fine-tuning on policy text | Fluent house style | Stale the day policy changes; no citations |
| Permission filter at retrieval | No leakage into prompt or logs | ACL metadata must be maintained per chunk |

## PM metrics & instrumentation

| Metric | Definition | Target / guardrail |
|---|---|---|
| Recall@k | Gold passage in top-k retrieved | ≥90% on golden set |
| Groundedness | Claims supported by citations | Human-audited sample weekly |
| Cost per resolved query | Model+infra ÷ resolved queries | Vs human-handling cost |
| p95 latency | End-to-end, incl. retrieval | Within channel budget (e.g. <4s) |

Instrument these before launch, not after the first incident. Concretely: define each metric's numerator, denominator, segment cuts and data owner in the spec; log the events needed to compute them at decision time (including the inputs to any automated decision, so outcomes can be audited and replayed); and build the dashboard view that shows the headline metric beside its guardrails, because a metric improving while its guardrail deteriorates is usually a warning, not a win. Review cadence should match decision cadence — daily for fraud, liquidity and operational risk; weekly for funnel and quality metrics; monthly or quarterly for portfolio, conduct and capability measures. Finally, pre-commit thresholds: the value at which you would pause, roll back or escalate, agreed while calm, prevents motivated reasoning when numbers move against a launched feature.

Segmentation is non-negotiable. Averages conceal concentrated harm and concentrated value: cut every metric by the dimensions along which risk and behaviour actually vary — customer segment, channel, geography, ticket size, tenure, vulnerability indicators where lawful and appropriate. If a segment is too small to measure, that is itself a finding about launch scope.

## Decision & experiment design

Frame the next decision in this area as an explicit bet: hypothesis, primary metric, guardrails, minimum detectable effect, duration and the decision each outcome triggers. Where randomised experiments are feasible and ethical, use them with pre-registered success criteria; where they are not — pricing changes with fairness duties, risk controls, regulatory deadlines — use phased rollouts, holdout geographies or segments, champion/challenger comparisons and before/after analysis with matched cohorts, and say plainly what causal confidence the design can and cannot support. Beware the three standard self-deceptions: peeking at results until significance appears, attributing seasonal or mix shifts to your change, and declaring victory on a proxy metric whose link to the real outcome was never validated. A short decision memo recording assumptions, alternatives rejected and reversal triggers is worth more than a long post-hoc justification.

## Failure modes & traps

- Eval questions written by the builders from the same documents they indexed — unrealistically clean phrasing, inflated scores.
- Judging answers without checking citations actually support the claims; fluent fabrication with real-looking references.
- Permission checks applied to the answer instead of retrieval, leaking restricted content through summaries and logs.
- Chunking that splits tables and numbered conditions away from their headings, destroying meaning.
- Stale index: policy updated in the source system, assistant still citing the superseded version; freshness SLAs and document versioning are product requirements.
- Reporting average latency while p99 users wait 15 seconds; always report percentiles.
- Optimising cost per query while refusal behaviour on out-of-scope questions quietly degrades.

Two further traps apply across this whole domain. First, optimising the measured proxy while the real outcome rots: approval rate without fraud and complaint guardrails, alert volume without precision, application volume without conversion, engagement without primary-account behaviour. Every headline metric needs a named counter-metric owned by someone with authority to stop the line. Second, silent scope creep in automated decisions: a model, rule or process approved for one segment, ticket size or purpose gradually applied to others without revalidation. Periodic re-approval against current usage — not original intent — is the control.

## Interview answers

**Q: How big should the eval set be?**
A: Large enough that a meaningful quality change exceeds noise — a few hundred labelled cases for a focused assistant, stratified by intent and difficulty, growing from production failures. State confidence intervals rather than pretending 50 cases settle a 2% difference.

**Q: Retrieval recall is high but answers are still wrong. Where do you look?**
A: Context assembly and generation: chunk order, dilution, conflicting document versions, and whether the model follows citation instructions. Faithfulness scoring separates retrieval failure from generation failure.

**Q: How do you prove the assistant will not leak restricted policy?**
A: Permission-filtered retrieval, adversarial eval cases where the answer exists only in restricted documents, and audit logs showing which chunks grounded each answer for each user role.

**Q: What belongs in the cost/latency log?**
A: Per request: model, tokens in/out, retrieval and rerank timings, time to first token, total latency, computed cost, and eval-relevant IDs — aggregated to cost per successful answer, not just per call.

**Model-answer structure for this topic.** Open with the definition in one sentence, then the mechanism (who does what, where risk and money sit), then a number (the worked arithmetic above, with assumptions stated), then the trade-off and failure mode, and close with how you would measure success. That five-part spine — definition, mechanism, number, trade-off, metric — answers most follow-ups before they are asked and signals senior structure. If pushed on an area you do not know, say what you know, reason from first principles visibly, and state what you would verify; calibrated honesty outscores fluent invention, especially in regulated domains where interviewers test for it deliberately.

## Practice

**Exercise 1 (numerical).** Recompute the worked numerical above with the key assumption changed by ±30% (volume, rate or conversion, whichever drives the result). State whether the decision flips, and at what threshold value it would flip. *Method:* solve for the break-even value of that assumption algebraically before substituting numbers; break-even thinking is the transferable skill.

**Exercise 2 (judgement).** Answer quality drops after a model upgrade while retrieval metrics are flat. First three checks?

*Worked solution:* Diff prompts/context actually sent (truncation, ordering), check refusal/format regressions on the golden set by slice, and verify citation behaviour — then A/B old vs new on identical retrieved contexts to isolate generation from retrieval.

**Exercise 3 (design).** Draft a one-page spec for improving this area in a product you know: problem and segment, mechanism, primary metric and two guardrails from the table above, risks and compliance constraints, phased rollout with rollback trigger, and the decision memo you would write if results were ambiguous. Time-box to 45 minutes; review against the four questions in the deep-dive section (risk bearer, evidence, worst-affected segment, exit path).

## Cheat sheet

- Eval set: stratified, labelled, dev/held-out split; grow it from real failures.
- RAG quality ceiling = retrieval recall; hybrid search + reranking is the standard lift.
- Metrics: recall@k, MRR, faithfulness, refusal correctness, cost/query, p50/p95/p99 latency.
- Permissions filter at retrieval time; citations must be verified, not decorative.
- Freshness: document versioning and index-update SLA are part of the product.
- Decision arithmetic: state assumptions, compute net/risk-adjusted value, stress the fragile assumption, know the break-even.
- Every headline metric needs a guardrail counter-metric with an owner empowered to pause or roll back.
- Segment before concluding: averages hide concentrated harm and value.
- Interview spine: definition → mechanism → number → trade-off/failure → metric.

## Sources

Primary and authoritative sources for verification and deeper reading (regulator, scheme, standards-body and employer publications; check for updates, as rules and guidance change):

- NIST — AI Risk Management Framework and digital-identity guidance: https://www.nist.gov/
- OWASP — LLM and application-security guidance: https://owasp.org/
- Monetary Authority of Singapore — regulation, payments and fintech guidance: https://www.mas.gov.sg/
