---
title: Enterprise knowledge: freshness, ACLs, deletions & permission-aware retrieval
group: Latest — Dec 2026 update
order: 368
---

# Enterprise knowledge: freshness, ACLs, deletions & permission-aware retrieval

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Enterprise knowledge retrieval must satisfy three constraints consumer RAG can ignore: **permission-awareness** (retrieval respects who may see what, at chunk level, mirroring source-system ACLs), **freshness** (updates and deletions reflected within stated SLAs), and **provability** (audit records of what was retrieved for whom, supporting compliance and incident investigation). The retrieval index becomes a security boundary: anything indexed is potentially answerable, so access control cannot be an afterthought filter on generated text.

## 2. Intuition
An enterprise corpus contains salary bands, unreleased earnings, legal advice and customer data, separated by permissions that exist for legal reasons. A knowledge assistant that indexes everything into one vector store and filters answers by politeness has built a very fluent data leak. The correct mental model: the index is a copy of the company's filing cabinets, and retrieval is an employee pulling files — they may only pull files their badge opens, deletions must actually shred copies, and security must be able to reconstruct who saw what.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Freshness pipeline | Change detection, incremental re-indexing, deletion propagation with measurable lag SLOs. | See failure table in section 9 |
| Permission-aware retrieval | ACL filtering inside retrieval (pre-filter) or after ranking (post-filter) — with leakage and recall consequences. | See failure table in section 9 |
| Deletion & revocation | Right-to-erasure and access revocation must reach indexes, caches, summaries and logs, provably. | See failure table in section 9 |

### 3.1 Freshness pipeline
Change detection, incremental re-indexing, deletion propagation with measurable lag SLOs. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Permission-aware retrieval
ACL filtering inside retrieval (pre-filter) or after ranking (post-filter) — with leakage and recall consequences. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Deletion & revocation
Right-to-erasure and access revocation must reach indexes, caches, summaries and logs, provably. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Enterprise knowledge: freshness, ACLs, deletions &amp; permission-aware retrieval diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Freshness pipeline</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Permission-aware</tspan><tspan x="290" dy="15">retrieval</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Deletion &amp;</tspan><tspan x="485" dy="15">revocation</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
ACL synchronisation: connectors ingest documents with their source permissions (users, groups, sharing links), map identities between systems, and keep ACLs updated as sharing changes — often harder than content sync. Retrieval-time enforcement: queries filter by the asker's permission set before ranking/generation, ideally inside the index (pre-filtering) so restricted chunks never enter context. Deletion handling: source deletions propagate to index, caches and derived summaries within SLA; legal holds override deletion where required. Freshness pipelines: change-data-capture or polling with lag monitoring per source.

```
index lag = time from source change to searchable update (p95 per source)
stale-answer rate = answers citing superseded/deleted content / total
permission-leak incidents = answers exposing restricted content (target: 0)
ACL sync coverage = documents with current ACLs / total documents
deletion SLA compliance = deletions propagated within SLA / total deletions
```

Chunk-level granularity matters: one document may mix public and restricted sections; document-level ACLs either over-restrict or leak. Derived artefacts — summaries, graphs, caches — inherit the strictest permissions of their inputs, which complicates precomputation. Testing is adversarial: permission-matrix test suites querying as users with known access, verifying restricted content never surfaces directly, paraphrased, or via summary. Audit logs record user, query, retrieved chunk IDs and answer, retained per compliance policy.

## 6. Deep mechanism: what experts actually manage
Enterprise knowledge is a security system that happens to answer questions. The core design choice is where authorisation is enforced: pre-filtering by ACL at query time inside the index (safe, needs ACL-aware index design and handles group membership churn), post-filtering ranked results (leaks via ranking signals, counts and empty-result patterns; starves recall when top-k is mostly unauthorised), or per-tenant/per-group indexes (strong isolation, multiplied cost). Freshness is the twin constraint: a revoked document still retrievable for six hours is a security incident with a latency distribution. Specify lag SLOs for create, update, delete and ACL-change separately, and test with canary documents per tenant.

Retrieval quality is a systems property: corpus, parsing, indexing, ranking, synthesis and citation each cap the ceiling, and the binding constraint is rarely the generator. Expert practice measures each stage separately, slices by question type and evidence location, and prices ingestion and query-time compute against accuracy gained. The recurring PM error is buying a more capable model to compensate for evidence that never reached the context window.

## 7. Formal model (KaTeX)
$$
\text{Leak risk}\propto P(\text{unauthorised chunk in context})\times P(\text{model surfaces it}\mid\text{in context})
$$

Once unauthorised text enters the context window, prompt instructions are not a security boundary. Keep the first probability at zero by construction.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a 20,000-employee company deploys an internal knowledge assistant over Drive, Confluence and ticketing systems. V1 indexes content with nightly ACL sync and post-generation filtering. Red-team finds two leak classes: documents unshared in the morning remain retrievable until night sync, and paraphrased restricted content passes text filters. V2: ACL-aware pre-filtering in the index, near-real-time ACL change propagation (p95 lag 4 minutes), chunk-level permissions for mixed documents, deletion SLA of 1 hour with compliance dashboard, adversarial permission tests in CI. Hypothetical results: zero leaks in quarterly red-team, stale-answer rate 0.6%, index lag p95 9 minutes for content. The cost is connector engineering exceeding the RAG pipeline itself — the normal enterprise ratio.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical: post-filtering top-50 down to authorised chunks leaves a median of 6 usable chunks for restricted users versus 18 for admins; answer quality for restricted users drops 14 points and 'no results' responses reveal that restricted material exists. Moving to ACL pre-filtering with group-bitmask metadata restores parity (within 2 points) at 8% higher index cost. Deletion lag audit: median 4 minutes, p99 7 hours due to a nightly compaction job — the p99, not the median, is what the security review will (correctly) fixate on.

## 9. Comparisons, trade-offs and failure modes
| Enforcement point | Leak risk | Performance | Complexity | Verdict |
|---|---|---|---|---|
| Prompt instruction | Very high | Fast | None | Never sufficient |
| Post-generation filter | High, paraphrase leaks | Fast | Low | Defence in depth only |
| Retrieval pre-filter by ACL | Low | Index design needed | Medium–high | Production standard |
| Per-user/tenant indexes | Lowest | Storage heavy | High | Strict isolation cases |
| Source-system search APIs | Low, native ACLs | Variable latency | Connector dependent | Where APIs allow |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| ACL sync lag | **ACL sync lag:** unshared documents remain answerable for hours or days. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Paraphrase leakage | **Paraphrase leakage:** restricted facts reworded past text-matching filters. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Summary/graph inheritance | **Summary/graph inheritance:** derived artefacts blending restricted content into shared summaries. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Deletion theatre | **Deletion theatre:** source deleted, index/cache/summary copies persist indefinitely. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Identity mapping errors | **Identity mapping errors:** group membership mismatches granting or denying access wrongly at scale. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **ACL sync lag:** unshared documents remain answerable for hours or days.
- **Paraphrase leakage:** restricted facts reworded past text-matching filters.
- **Summary/graph inheritance:** derived artefacts blending restricted content into shared summaries.
- **Deletion theatre:** source deleted, index/cache/summary copies persist indefinitely.
- **Identity mapping errors:** group membership mismatches granting or denying access wrongly at scale.

## 10. Decision table

| Situation | Expert move | Trap avoided |
|---|---|---|
| Evidence location unknown | Instrument question/evidence taxonomy first | Building the wrong modality pipeline |
| Recall@k low, groundedness high | Fix ingestion/ranking before model upgrade | Paying model prices for retrieval failures |
| Recall high, correctness low | Synthesis, context ordering, citation discipline | More retrieval volume worsening distraction |
| Accuracy up, cost/query up faster | Route by difficulty; cache stable prefixes | Unit economics invert at scale |

## 11. Code / artefact

```python
# Stage-wise measurement: never debug RAG from end-to-end score alone
def evaluate_rag(cases, retriever, generator, k=8):
    rows = []
    for case in cases:
        docs = retriever.search(case.question, k=k, acl=case.acl)
        recall = len(set(case.gold_doc_ids) & {d.id for d in docs}) / len(case.gold_doc_ids)
        answer = generator.answer(case.question, docs)
        rows.append({
            "slice": case.slice,                 # e.g. table / chart / multi-hop
            "recall_at_k": recall,
            "grounded": check_claims(answer, docs),      # per-claim support
            "citation_precision": check_citations(answer, docs),
            "correct": judge(case, answer),
            "cost_usd": answer.cost_usd,
            "latency_s": answer.latency_s,
        })
    return summarise_by_slice(rows)  # report worst slice, not only the mean
```

Treat this as a specification sketch: adapt names to your stack, but keep the invariants — slice-level reporting, version attribution, explicit gates and cost accounting are not optional extras.

## 12. PM decisions and metrics

| Metric | Why it matters | Review cadence |
|---|---|---|
| ACL-change propagation lag p99 | Directly tied to freshness pipeline and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| deletion lag p99 | Directly tied to permission-aware retrieval and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| quality parity restricted vs admin | Directly tied to deletion & revocation and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| unauthorised-chunk-in-context rate (target 0) | Directly tied to freshness pipeline and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| index cost per tenant | Directly tied to permission-aware retrieval and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Operating notes
Run permission and freshness as service-level objectives with named owners per connector: ACL sync lag, content lag, deletion propagation and leak-test results reported beside product metrics. Include permission-matrix tests in connector CI and red-team paraphrase and summary leakage quarterly. Inventory derived artefacts — summaries, graphs, caches, exports — and verify each inherits source permissions and deletion behaviour. Prepare an incident playbook for suspected leaks: revoke, purge, identify affected answers from audit logs, notify per policy. Enterprise buyers will ask for this evidence; having it ready is a competitive asset.

## 14. Interview questions with model answers and follow-ups
**Q: Where must permissions be enforced?** A: At retrieval, pre-filtering by asker ACLs inside the index, so restricted chunks never enter context; post-filters are backup, not the boundary.

**Q: How do you handle deletions?** A: Propagation pipeline with SLA to index, caches and derived artefacts, compliance dashboard, legal-hold exceptions, verification sampling.

**Q: What freshness do you promise?** A: Per-source lag SLAs measured at p95, displayed where stakes warrant, with stale-answer rate as the outcome metric.

**Q: How do you test for leaks?** A: Adversarial permission-matrix suites, red-teaming paraphrase and summary paths, continuous tests in CI on connector changes.

**Q: Audit requirements?** A: Log user, query, retrieved chunks, answer and timestamp; retention per compliance; reconstructable for incident investigation.

**Q: How do you attribute a wrong answer to retrieval versus generation?** A: Check whether gold evidence was in context: absent means ingestion/ranking; present but unused or misread means synthesis/context design. Report the split weekly; it decides where the next engineering month goes.

**Q: What is your stopping rule for added retrieval complexity?** A: Pre-commit accuracy-per-dollar and latency budgets per slice. When a technique's slice gain costs more than the value of a correct answer in that segment, stop and route around it.

**Q: How do permissions change your architecture?** A: Authorisation inside retrieval (pre-filter), never prompt instructions. Test with canary documents per tenant and measure quality parity for restricted users.

Follow-up discipline: expect the interviewer to change one variable — volume x10, stakes regulated, latency halved, budget cut — and re-run your arithmetic live. Practise stating assumptions first, then numbers, then the decision and its reversal trigger.

## 15. Practice problems with solutions
**Problem 1.** Recall@8 is 0.82 and synthesis accuracy given evidence is 0.93. Estimate end-to-end ceiling.

**Solution.** About 0.82 x 0.93 = 0.76, before citation/UX losses. Raising synthesis to 0.97 gains about 3 points; raising recall to 0.92 gains about 9 points. Fund retrieval first.

**Problem 2.** A technique lifts overall accuracy 2 points but table-question accuracy falls 6 points. Ship?

**Solution.** Not without slice analysis: if table questions are high-value or growing, the aggregate hides a regression in the segment that matters. Gate on worst-slice floors.

**Problem 3.** Ingestion cost doubles to add a modality used by 3% of queries. Justify or reject?

**Solution.** Compute cost per additional correct answer in that slice and compare with answer value and alternatives (on-demand parsing, summaries). Small slice plus high cost usually means selective ingestion.

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for enterprise knowledge and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 16. Cheat sheet
- Index is a security boundary: ACL pre-filtering at retrieval, chunk-level where mixed.
- ACL sync and deletion propagation are first-class pipelines with SLAs.
- Derived summaries/graphs/caches inherit strictest input permissions.
- Leak target is zero; test adversarially, including paraphrase paths.
- Metrics: index lag p95, stale-answer rate, deletion SLA compliance, leaks.
- Split the bundle: Freshness pipeline; Permission-aware retrieval; Deletion & revocation — own and measure each separately.
- Gate on slices and lower confidence bounds, not aggregates and point estimates.
- Quote cost per successful outcome at a latency/quality SLO, never raw attempt cost.

## 17. Mastery check
- Explain each sub-concept in section 3 without notes, with one failure example each.
- Reproduce the section 8.2 arithmetic with different inputs and state the sensitivity.
- Name the metric that would first reveal each failure in section 9, and its owner.
- State the expand/iterate/stop rule you would pre-commit for a pilot of this capability.

## Sources
- Lewis et al., Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks, NeurIPS 2020 (arXiv:2005.11401).
- Asai et al., Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection, ICLR 2024 (arXiv:2310.11511).
- Yan et al., Corrective Retrieval Augmented Generation, 2024 (arXiv:2401.15884).
- Sarthi et al., RAPTOR: Recursive Abstractive Processing for Tree-Organized Retrieval, ICLR 2024 (arXiv:2401.18059).
- Jeong et al., Adaptive-RAG: Learning to Adapt Retrieval-Augmented LLMs through Question Complexity, 2024 (arXiv:2403.14403).
- Hypothetical examples in this page are illustrative arithmetic, not reported customer results.
