---
title: Enterprise identity & governance: SSO/SCIM, RBAC, audit logs, admin controls
group: Latest — Dec 2026 update
order: 413
---
# Enterprise identity & governance: SSO/SCIM, RBAC, audit logs, admin controls

## Definition

Enterprise identity and governance is the control layer that lets a large organisation adopt an AI product without losing authority over who can use it, what agents may do, and what evidence exists afterwards. Its components are single sign-on via SAML or OpenID Connect, SCIM provisioning that creates and deprovisions accounts from the customer's identity provider, role-based access control (RBAC) for users and agents, audit logs exportable to the customer's SIEM, and admin policy controls over models, tools, data sources and autonomy levels. These features rarely win a demo, but their absence reliably kills enterprise deals in security review.

## Intuition

Consumers log in; enterprises govern. An individual user cares that sign-in is fast, while a CISO cares that a departing employee loses access within the hour, that a finance agent cannot read HR documents, and that every tool call an agent made last March can be reconstructed. Think of identity as the building's badge system, RBAC as which doors each badge opens, SCIM as HR automatically issuing and revoking badges, and audit logs as the camera archive. An AI agent needs its own badge too, scoped narrower than any human's, because it acts at machine speed on delegated authority.

## Diagram

```text
IdP --SAML/OIDC SSO + SCIM provisioning--> product
RBAC for users and agents; audit logs; admin controls
  deprovision in IdP must kill access everywhere, fast
```

## How it works / Formal theory

Design the identity lifecycle end to end. Authentication: SAML/OIDC SSO with the customer's IdP (Entra ID, Okta, Google Workspace), enforcing their MFA and conditional-access policies rather than your own passwords. Provisioning: SCIM syncs users and groups, so joiners get access and leavers lose it automatically; measure deprovisioning latency in minutes. Authorisation: RBAC roles separate platform admins, agent builders, approvers and end users, with least-privilege defaults and group-based assignment mapped from IdP groups. Agent identity: each agent or tool integration gets its own credential, scoped to specific tools, data sources and spend limits, rotatable and revocable independently.

Audit design decides whether governance is real. Log authentication events, admin changes, agent invocations, tool calls, data accessed, model and prompt versions, and approval decisions, with tamper-evident storage and export to SIEM in standard formats. Admin controls complete the picture: allowlists for models and tools, data-source restrictions, autonomy ceilings, retention settings and kill switches per agent.

```
audit_coverage = logged_security_relevant_events / total_security_relevant_events  # target 1.0
deprovisioning_latency = time from IdP disable to access revoked everywhere        # target < 60 min
```

Track security-review pass rate, time-to-SSO-live per customer, audit coverage and orphaned-account count.

## Worked example (hypothetical)

Hypothetical: a hospital group requires SSO through its IdP, automatic deprovisioning, and audit export to its SIEM before an agent may summarise clinical documents. You map IdP groups to three roles — clinician (invoke), department lead (approve agent changes), IT admin (policy) — and give the summarisation agent a scoped identity that can read only the document store, never write. During pilot, SCIM deprovisioning is tested with a dummy leaver account: access disappears in 12 minutes. Audit logs show every document the agent touched, which satisfies the privacy officer. The feature work took three weeks, but it unblocked a contract that two model-quality improvements had not, because the buying constraint was governance, not capability.

## Comparisons & trade-offs

| Control | Consumer-grade | Enterprise-grade | Why it gates deals |
| --- | --- | --- | --- |
| Sign-in | Email/password, social login | SAML/OIDC SSO, customer MFA policies | Centralised authentication policy |
| Provisioning | Manual invites | SCIM sync from IdP | Leavers lose access automatically |
| Permissions | Admin vs user | Granular RBAC, group mapping | Least privilege per team/agent |
| Agent credentials | Shared API key | Per-agent scoped identity | Revocation and attribution |
| Audit | Internal logs | Exportable, tamper-evident, SIEM-ready | Incident investigation, compliance |
| Admin policy | Settings page | Model/tool allowlists, kill switches | Central risk control |

## Failure modes & traps

- **SSO without SCIM:** users sign in through the IdP but accounts are never deprovisioned, leaving orphaned access after departures.
- **Over-privileged agents:** one shared credential with broad tool access; a prompt injection then inherits the keys to everything.
- **Audit logs nobody can read:** proprietary format, short retention, missing tool-call detail; useless in an incident.
- **Role explosion or role poverty:** fifty bespoke roles nobody maintains, or a single admin role everyone shares.
- **Governance as paid add-on surprise:** charging extra for SSO/audit after procurement assumed inclusion; enterprise buyers treat this as a trust breach.

## Interview follow-ups

**Q: Specify enterprise admin controls for an agent platform.** A: SSO/SCIM, granular RBAC mapped to IdP groups, per-agent scoped identities, model/tool allowlists, autonomy ceilings, kill switches, and SIEM-exportable audit logs covering tool calls and approvals.

**Q: How do you sequence identity work on a roadmap?** A: SSO first to pass review, SCIM and RBAC next for lifecycle safety, then audit export and policy controls; measure time-to-SSO-live per customer.

**Q: An agent needs to act for a user — whose permissions apply?** A: The intersection of the agent's scoped identity and the user's entitlements, logged with both identities for attribution.

**Q: What do you measure?** A: Security-review pass rate, deprovisioning latency, audit coverage and orphaned accounts, reviewed monthly.

## Cheat sheet

- SSO (SAML/OIDC) + SCIM provisioning + RBAC + audit export + admin policy = enterprise gate.
- Agents get their own scoped, revocable identities; never shared API keys.
- Effective permission = agent scope ∩ user entitlement, logged with both.
- Targets: audit coverage 1.0, deprovisioning under 60 minutes, zero orphaned accounts.
- Governance features unblock revenue; sequence them before marginal model gains for enterprise segments.
