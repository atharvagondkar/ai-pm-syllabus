---
title: Enterprise identity & governance: SSO/SCIM, RBAC, audit logs, admin controls
group: Latest — Dec 2026 update
order: 413
---

# Enterprise identity & governance: SSO/SCIM, RBAC, audit logs, admin controls

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Enterprise identity and governance is the control layer that lets a large organisation adopt an AI product without losing authority over who can use it, what agents may do, and what evidence exists afterwards. Its components are single sign-on via SAML or OpenID Connect, SCIM provisioning that creates and deprovisions accounts from the customer's identity provider, role-based access control (RBAC) for users and agents, audit logs exportable to the customer's SIEM, and admin policy controls over models, tools, data sources and autonomy levels. These features rarely win a demo, but their absence reliably kills enterprise deals in security review.

## 2. Intuition
Consumers log in; enterprises govern. An individual user cares that sign-in is fast, while a CISO cares that a departing employee loses access within the hour, that a finance agent cannot read HR documents, and that every tool call an agent made last March can be reconstructed. Think of identity as the building's badge system, RBAC as which doors each badge opens, SCIM as HR automatically issuing and revoking badges, and audit logs as the camera archive. An AI agent needs its own badge too, scoped narrower than any human's, because it acts at machine speed on delegated authority.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| SSO/SCIM | SAML/OIDC single sign-on and automated provisioning/deprovisioning from customer IdP. | See failure table in section 9 |
| RBAC & admin controls | Role granularity, tenant admin boundaries, approval workflows, break-glass access. | See failure table in section 9 |
| Audit logs | Who did what, when, including agent actions under delegated identity; exportable to customer SIEM. | See failure table in section 9 |

### 3.1 SSO/SCIM
SAML/OIDC single sign-on and automated provisioning/deprovisioning from customer IdP. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 RBAC & admin controls
Role granularity, tenant admin boundaries, approval workflows, break-glass access. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Audit logs
Who did what, when, including agent actions under delegated identity; exportable to customer SIEM. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Enterprise identity &amp; governance: SSO/SCIM, RBAC, audit logs, admin controls diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">SSO/SCIM</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">RBAC &amp; admin</tspan><tspan x="290" dy="15">controls</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Audit logs</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Design the identity lifecycle end to end. Authentication: SAML/OIDC SSO with the customer's IdP (Entra ID, Okta, Google Workspace), enforcing their MFA and conditional-access policies rather than your own passwords. Provisioning: SCIM syncs users and groups, so joiners get access and leavers lose it automatically; measure deprovisioning latency in minutes. Authorisation: RBAC roles separate platform admins, agent builders, approvers and end users, with least-privilege defaults and group-based assignment mapped from IdP groups. Agent identity: each agent or tool integration gets its own credential, scoped to specific tools, data sources and spend limits, rotatable and revocable independently.

Audit design decides whether governance is real. Log authentication events, admin changes, agent invocations, tool calls, data accessed, model and prompt versions, and approval decisions, with tamper-evident storage and export to SIEM in standard formats. Admin controls complete the picture: allowlists for models and tools, data-source restrictions, autonomy ceilings, retention settings and kill switches per agent.

```
audit_coverage = logged_security_relevant_events / total_security_relevant_events  # target 1.0
deprovisioning_latency = time from IdP disable to access revoked everywhere        # target < 60 min
```

Track security-review pass rate, time-to-SSO-live per customer, audit coverage and orphaned-account count.

## 6. Deep mechanism: what experts actually manage
Enterprise identity is table stakes that decides deals before features are discussed. Requirements stack: SSO (SAML/OIDC) with customer IdP, SCIM provisioning so joiners/leavers propagate automatically, RBAC granular enough to separate admin, builder, operator and auditor, and audit logs covering human and agent actions exportable to the customer's SIEM with retention guarantees. Agent identity extends the model: agents as principals with scoped, expiring credentials, delegation chains from user to agent to tool, and revocation that actually propagates. Build identity as platform capability once; retrofitting per enterprise deal creates incompatible one-offs and security debt.

Cloud platform decisions are estate, identity, data-gravity and contract decisions wearing technical clothes. Model quality differences between hyperscalers are usually smaller than differences in security boundary fit, regional availability, procurement path and exit cost. Names and packaging churn annually — fact-check against primary documentation at decision time, date every claim in customer-facing material, and architect for portability where leverage matters. Price the whole system per successful task, including platform meters, support and capacity risk.

## 7. Formal model (KaTeX)
$$
\text{Access risk}\propto \text{privilege breadth}\times \text{credential lifetime}\times \text{revocation lag}
$$

Shrink all three factors for human and agent principals; audit logs verify the shrinkage.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a hospital group requires SSO through its IdP, automatic deprovisioning, and audit export to its SIEM before an agent may summarise clinical documents. You map IdP groups to three roles — clinician (invoke), department lead (approve agent changes), IT admin (policy) — and give the summarisation agent a scoped identity that can read only the document store, never write. During pilot, SCIM deprovisioning is tested with a dummy leaver account: access disappears in 12 minutes. Audit logs show every document the agent touched, which satisfies the privacy officer. The feature work took three weeks, but it unblocked a contract that two model-quality improvements had not, because the buying constraint was governance, not capability.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical enterprise review findings: SSO present, SCIM absent (manual deprovisioning, 11 stale accounts found), audit logs retained 30 days versus required 400, agent tools sharing one API key. Remediation roadmap sequenced by deal-blocking order: SCIM and audit export first (two quarters), agent scoped identity next. Win rate in regulated segment rises after remediation; more importantly, stale-account risk closes. PM lesson: identity roadmap items carry revenue attribution like features.

## 9. Comparisons, trade-offs and failure modes
| Control | Consumer-grade | Enterprise-grade | Why it gates deals |
| --- | --- | --- | --- |
| Sign-in | Email/password, social login | SAML/OIDC SSO, customer MFA policies | Centralised authentication policy |
| Provisioning | Manual invites | SCIM sync from IdP | Leavers lose access automatically |
| Permissions | Admin vs user | Granular RBAC, group mapping | Least privilege per team/agent |
| Agent credentials | Shared API key | Per-agent scoped identity | Revocation and attribution |
| Audit | Internal logs | Exportable, tamper-evident, SIEM-ready | Incident investigation, compliance |
| Admin policy | Settings page | Model/tool allowlists, kill switches | Central risk control |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| SSO without SCIM | **SSO without SCIM:** users sign in through the IdP but accounts are never deprovisioned, leaving orphaned access after departures. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Over-privileged agents | **Over-privileged agents:** one shared credential with broad tool access; a prompt injection then inherits the keys to everything. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Audit logs nobody can read | **Audit logs nobody can read:** proprietary format, short retention, missing tool-call detail; useless in an incident. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Role explosion or role poverty | **Role explosion or role poverty:** fifty bespoke roles nobody maintains, or a single admin role everyone shares. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Governance as paid add-on surprise | **Governance as paid add-on surprise:** charging extra for SSO/audit after procurement assumed inclusion; enterprise buyers treat this as a trust breach. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **SSO without SCIM:** users sign in through the IdP but accounts are never deprovisioned, leaving orphaned access after departures.
- **Over-privileged agents:** one shared credential with broad tool access; a prompt injection then inherits the keys to everything.
- **Audit logs nobody can read:** proprietary format, short retention, missing tool-call detail; useless in an incident.
- **Role explosion or role poverty:** fifty bespoke roles nobody maintains, or a single admin role everyone shares.
- **Governance as paid add-on surprise:** charging extra for SSO/audit after procurement assumed inclusion; enterprise buyers treat this as a trust breach.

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
| SSO/SCIM coverage | Directly tied to sso/scim and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| stale account count | Directly tied to rbac & admin controls and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| audit log retention/export | Directly tied to audit logs and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| agent credential scope/lifetime | Directly tied to sso/scim and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| revocation propagation time | Directly tied to rbac & admin controls and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Specify enterprise admin controls for an agent platform.** A: SSO/SCIM, granular RBAC mapped to IdP groups, per-agent scoped identities, model/tool allowlists, autonomy ceilings, kill switches, and SIEM-exportable audit logs covering tool calls and approvals.

**Q: How do you sequence identity work on a roadmap?** A: SSO first to pass review, SCIM and RBAC next for lifecycle safety, then audit export and policy controls; measure time-to-SSO-live per customer.

**Q: An agent needs to act for a user — whose permissions apply?** A: The intersection of the agent's scoped identity and the user's entitlements, logged with both identities for attribution.

**Q: What do you measure?** A: Security-review pass rate, deprovisioning latency, audit coverage and orphaned accounts, reviewed monthly.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for enterprise identity & governance and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- SSO (SAML/OIDC) + SCIM provisioning + RBAC + audit export + admin policy = enterprise gate.
- Agents get their own scoped, revocable identities; never shared API keys.
- Effective permission = agent scope ∩ user entitlement, logged with both.
- Targets: audit coverage 1.0, deprovisioning under 60 minutes, zero orphaned accounts.
- Governance features unblock revenue; sequence them before marginal model gains for enterprise segments.
- Split the bundle: SSO/SCIM; RBAC & admin controls; Audit logs — own and measure each separately.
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
