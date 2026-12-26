---
title: Security review & procurement: SOC 2, HIPAA, GDPR/DPDP, questionnaires, trust centres
group: Latest — Dec 2026 update
order: 415
---

# Security review & procurement: SOC 2, HIPAA, GDPR/DPDP, questionnaires, trust centres

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Security review and procurement is the process by which an enterprise verifies a vendor before purchase: certifications such as SOC 2 and ISO 27001, sector regimes such as HIPAA for health data, privacy law compliance under GDPR or DPDP, penetration-test summaries, data-flow diagrams, sub-processor lists and long security questionnaires. For AI products the review adds model providers, training-data terms, human-review access, eval practices and incident handling for model failures. A PM who treats this as paperwork after the sale discovers it is actually a product surface: review cycle time determines revenue timing.

## 2. Intuition
Imagine procurement as a border crossing where your product's evidence is its passport. Strong certifications are visas stamped in advance; missing documents mean weeks in secondary inspection while competitors with tidier paperwork walk through. The questions are predictable — encryption, access control, retention, sub-processors, incident response — which means answers can be productised: a trust centre, standard evidence pack, pre-filled questionnaire responses and architecture diagrams maintained like features. AI adds new border questions about where prompts go and who can read them, and vague answers there stall deals that classic SaaS reviews would pass.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Certifications | SOC 2, ISO 27001 and sector regimes (HIPAA where applicable) as evidence, scoped correctly. | See failure table in section 9 |
| Privacy law | GDPR/DPDP and peers: lawful basis, DPA terms, data-subject rights, breach notification. | See failure table in section 9 |
| Questionnaires & trust centres | Reusable evidence library; answer once, maintain continuously, publish proactively. | See failure table in section 9 |

### 3.1 Certifications
SOC 2, ISO 27001 and sector regimes (HIPAA where applicable) as evidence, scoped correctly. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Privacy law
GDPR/DPDP and peers: lawful basis, DPA terms, data-subject rights, breach notification. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Questionnaires & trust centres
Reusable evidence library; answer once, maintain continuously, publish proactively. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Security review &amp; procurement: SOC 2, HIPAA, GDPR/DPDP, questionnaires, trust centres diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Certifications</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Privacy law</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Questionnaires &amp;</tspan><tspan x="485" dy="15">trust centres</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Build an evidence system, not one-off answers. Maintain a trust centre with certifications, pen-test summaries, data-flow and architecture diagrams, sub-processor list, retention and training-data terms, and AI-specific addenda covering model providers, human review, eval gates and content-safety controls. Map common questionnaire frameworks (SIG, CAIQ) to canonical answers so each review reuses approved text. Track where reviews stall: identity, residency, retention and sub-processors dominate AI deals, so pre-empt those with product features and documentation.

```
review_cycle_days   = signature_date - security_review_start
questionnaire_reuse = answers_from_canonical_library / total_questions
blocked_deals       = deals_stalled_on_compliance / total_enterprise_deals
```

Certification scope matters: a SOC 2 report covering the core platform but excluding the new agent service invites findings. Sequence certifications by segment — SOC 2 Type II and ISO 27001 for general enterprise, HIPAA readiness where health data is involved, GDPR/DPDP documentation for respective regions. Give sales a review-readiness checklist so expectations are set before signature, and staff a security-review owner who can join customer calls.

## 6. Deep mechanism: what experts actually manage
Security review is a sales-cycle product surface. Certifications (SOC 2 Type II, ISO 27001) provide scoped evidence — check scope covers the actual product and subprocessors, and observation windows are current. Sector/privacy regimes add obligations: HIPAA for US health data with BAAs, GDPR/India DPDP for personal data with DPAs, breach timelines and data-subject rights support. Operationally, maintain a trust centre and evidence library so questionnaires are assembled from maintained artefacts rather than heroics per deal; track questionnaire cycle time as a funnel metric. Never overclaim: a roadmap control described as present becomes a contractual misrepresentation when discovered.

Cloud platform decisions are estate, identity, data-gravity and contract decisions wearing technical clothes. Model quality differences between hyperscalers are usually smaller than differences in security boundary fit, regional availability, procurement path and exit cost. Names and packaging churn annually — fact-check against primary documentation at decision time, date every claim in customer-facing material, and architect for portability where leverage matters. Price the whole system per successful task, including platform meters, support and capacity risk.

## 7. Formal model (KaTeX)
$$
\text{Review cycle time}= \text{evidence assembly}+\text{customer analysis}+\text{remediation negotiation}
$$

Cut assembly time with maintained evidence; analysis time falls when evidence is scoped and current.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a bank's vendor-risk process asks 380 questions and requests data-flow diagrams showing every model call. Your canonical library answers 310 questions immediately; the remaining 70 cluster on prompt retention and human review. You respond with the zero-retention configuration, named model sub-processors, and a policy that human reviewers see only customer-approved redacted samples. Review completes in 5 weeks instead of the bank's typical 12. The PM lesson is quantified: if average enterprise deal is USD 240,000 and review delay pushes two deals per quarter across a quarter boundary, evidence quality is a revenue feature worth dedicated roadmap capacity.

Questionnaire quality also compounds commercially: consistent, evidence-backed answers reduce follow-up rounds, which are where calendar time actually accumulates. Assign an owner for the canonical library, review it quarterly against product changes, and retire claims the product no longer supports before a customer auditor does it for you. Where a control is genuinely missing, a dated remediation plan with compensating controls usually preserves more trust than optimistic wording that collapses under evidence requests.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical: median security review 11 weeks, of which 5 weeks is vendor-side evidence hunting. Trust centre with current SOC 2, pen-test summary, DPA templates, subprocessor list, architecture/data-flow docs and pre-answered questionnaire library cuts vendor-side time to 1 week; median cycle falls to 6 weeks. Two deals previously lost to review fatigue close. Maintenance cost: 0.3 FTE keeping evidence current — budgeted as revenue infrastructure, with expiry alerts on every artefact.

## 9. Comparisons, trade-offs and failure modes
| Evidence | Proves | Typical gap in AI products |
| --- | --- | --- |
| SOC 2 Type II / ISO 27001 | Controls operate over time | New agent service outside audit scope |
| Pen-test summary | External attack surface tested | Prompt-injection testing absent |
| Data-flow diagram | Where prompts/outputs travel | Logs, traces and eval tools omitted |
| Sub-processor list | Supply-chain transparency | Model providers unnamed |
| AI addendum | Training use, human review, evals | Marketing claims without contractual backing |
| Incident policy | Response and notification | Model-failure incidents undefined |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Certification scope gaps | **Certification scope gaps:** audited platform, unaudited AI features; reviewers find the seam immediately. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Questionnaire improvisation | **Questionnaire improvisation:** each deal answered from scratch with inconsistent claims that later become contractual liabilities. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Overclaiming compliance | **Overclaiming compliance:** 'HIPAA compliant' or 'GDPR certified' phrasing that misstates how these regimes work and erodes trust. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Stale trust centre | **Stale trust centre:** expired reports and old diagrams signal weak control discipline. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Sales promising review outcomes | **Sales promising review outcomes:** timelines and exceptions committed before security owners see the requirements. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Certification scope gaps:** audited platform, unaudited AI features; reviewers find the seam immediately.
- **Questionnaire improvisation:** each deal answered from scratch with inconsistent claims that later become contractual liabilities.
- **Overclaiming compliance:** 'HIPAA compliant' or 'GDPR certified' phrasing that misstates how these regimes work and erodes trust.
- **Stale trust centre:** expired reports and old diagrams signal weak control discipline.
- **Sales promising review outcomes:** timelines and exceptions committed before security owners see the requirements.

## 10. Decision table

| Situation | Expert move | Trap avoided |
|---|---|---|
| Customer estate on one cloud | Default to that cloud unless eval/regulatory gap is decisive | Fighting identity/networking gravity |
| Vendor discount for long commit | Price exit cost and portability clauses into the deal | Discount bought with dependence |
| Regional/regulatory constraint | Verify processing residency and support-access paths | Residency claim failing legal review |
| Platform rebrand/GA change | Re-verify names, scope and pricing in primary docs; update artefacts | Questionnaires answered with stale facts |

## 11. Code / artefact

```python
# Score platforms on estate-first criteria; weights agreed before demos
CRITERIA = ["estate_fit", "identity_governance", "model_eval_on_own_tasks",
            "agent_runtime", "data_residency", "unit_cost", "exit_portability"]

def score_platforms(candidates, weights):
    assert abs(sum(weights.values()) - 1.0) < 1e-9
    ranking = []
    for name, scores in candidates.items():
        total = sum(weights[c] * scores[c] for c in CRITERIA)
        ranking.append((name, round(total, 3), scores))
    return sorted(ranking, key=lambda x: -x[1])

# Re-run at renewal or after major platform changes; archive dated evidence.
```

Treat this as a specification sketch: adapt names to your stack, but keep the invariants — slice-level reporting, version attribution, explicit gates and cost accounting are not optional extras.

## 12. PM decisions and metrics

| Metric | Why it matters | Review cadence |
|---|---|---|
| security review cycle time | Directly tied to certifications and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| evidence artefact currency | Directly tied to privacy law and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| questionnaire reuse rate | Directly tied to questionnaires & trust centres and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| certification scope coverage | Directly tied to certifications and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| deals delayed/lost in review | Directly tied to privacy law and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Get an AI product through a bank's vendor-risk process.** A: Lead with trust-centre evidence, data-flow diagrams including model calls and logs, named sub-processors, retention/training terms, eval and human-review policies, and a named security owner on calls; track stall points and fix them as product work.

**Q: Which certification first?** A: SOC 2 Type II or ISO 27001 by segment geography, then sector regimes where the pipeline demands them; scope must include the AI service.

**Q: How do you cut review cycle time?** A: Canonical answer library mapped to SIG/CAIQ, pre-filled packs, and product features for the recurring blockers: SSO/SCIM, residency, retention, audit export.

**Q: A customer demands an exception you cannot meet?** A: State the gap plainly, offer compensating controls or deployment-model alternatives, and price the work if it is buildable.

**Q: How do you compare hyperscaler AI platforms?** A: Estate/identity fit, model evals on own tasks, agent runtime maturity, residency, fully loaded unit cost and exit — weighted before demos, evidenced from primary docs.

**Q: What is your lock-in mitigation?** A: Portable agent code, standard protocols, owned prompts/evals, export-tested data/memory/traces, contractual egress/portability terms, rehearsed exit.

**Q: When is multi-cloud worth its tax?** A: When customer estate, regulation or capacity risk demands it and revenue covers duplicated operations; otherwise deliberate single-cloud with exit plan.

Follow-up discipline: expect the interviewer to change one variable — volume x10, stakes regulated, latency halved, budget cut — and re-run your arithmetic live. Practise stating assumptions first, then numbers, then the decision and its reversal trigger.

## 14. Practice problems with solutions
**Problem 1.** Provisioned throughput at 60% of on-demand price; expected utilisation 45%. Buy?

**Solution.** No: break-even utilisation is 60%. At 45% provisioned costs more per unit than on-demand.

**Problem 2.** Discount 20% for 3-year commit; exit cost estimated USD 150,000; annual spend USD 400,000. Evaluate.

**Solution.** Headline saving USD 240,000 over term versus exit exposure and lost flexibility. Negotiate portability/termination terms; risk-adjust before signing.

**Problem 3.** Security review asks where inference processing occurs. Answer standard?

**Solution.** Named regions for processing and rest, deployment type, subprocessor list, support-access controls and retention — evidenced, dated, from primary docs.

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for security review & procurement and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Procurement is a product surface: review cycle time moves revenue.
- Trust centre + canonical questionnaire library + AI addendum, maintained like features.
- AI-specific evidence: model sub-processors, training use, human review, eval gates, prompt data flows.
- Certification scope must cover the agent service, not just the core platform.
- Metrics: review_cycle_days, questionnaire_reuse, blocked_deals.
- Split the bundle: Certifications; Privacy law; Questionnaires & trust centres — own and measure each separately.
- Gate on slices and lower confidence bounds, not aggregates and point estimates.
- Quote cost per successful outcome at a latency/quality SLO, never raw attempt cost.

## 16. Mastery check
- Explain each sub-concept in section 3 without notes, with one failure example each.
- Reproduce the section 8.2 arithmetic with different inputs and state the sensitivity.
- Name the metric that would first reveal each failure in section 9, and its owner.
- State the expand/iterate/stop rule you would pre-commit for a pilot of this capability.

## Sources
- AWS, Amazon Bedrock AgentCore overview — https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html (primary; verify current services, GA status and pricing).
- Google Cloud, Google Cloud Next 2026 wrap-up — https://cloud.google.com/blog/topics/google-cloud-next/google-cloud-next-2026-wrap-up (primary; Gemini Enterprise Agent Platform as evolution of Vertex AI, ADK).
- Microsoft Learn, What is Microsoft Foundry? — https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry (primary; Foundry resource model, Azure OpenAI upgrade path, model catalogue).
- Regulatory/certification primary sources at use time: SOC 2 / ISO 27001 scope statements, HIPAA, GDPR and India DPDP texts, and each cloud's trust centre.
- Hypothetical examples in this page are illustrative arithmetic, not reported customer results.
