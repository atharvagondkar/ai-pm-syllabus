---
title: MCP authorisation & enterprise identity: OAuth, CIMD vs deprecated DCR, scopes, consent UX
group: Latest — Dec 2026 update
order: 326
---
# MCP authorisation & enterprise identity: OAuth, CIMD vs deprecated DCR, scopes, consent UX

> L5. Agent protocols & interoperability deep dive (2026)

## Definition

MCP authorisation governs how hosts, clients and servers prove identity and obtain permission to act: OAuth-based flows for remote servers, client identification via Client ID Metadata Documents (CIMD) replacing deprecated Dynamic Client Registration (DCR), scope design, consent UX, issuer validation, and enterprise-managed authorisation through identity providers. This is where enterprise MCP deals stall: security teams must be convinced that an agent acting through tools cannot exceed the user's authority or leak tokens across issuers.

## Intuition

Connecting an agent to company systems is delegating a slice of an employee's authority to software that can be talked into things. Authorisation design decides how big that slice is, how visibly it is granted, how quickly it can be revoked, and whether audit can reconstruct who authorised what. Consent screens that ask for everything forever get clicked through and then blamed; scopes that mirror real tasks earn trust and pass security review.

## Diagram

```text
host/client --CIMD (client ID = metadata URL)--> authorisation server
      |            (DCR deprecated, fallback only)        |
      |<---------------- scoped token --------------------+
      v
MCP server checks issuer + audience + scopes + user consent
```

Primary source: MCP project, "The 2026-07-28 Specification", https://blog.modelcontextprotocol.io/posts/2026-07-28/

## How it works / Formal theory

Flow sketch for remote MCP servers: the client discovers the server's authorisation requirements, redirects the user to the authorisation server (often the enterprise IdP), the user authenticates and consents to scopes, and the client receives tokens bound to that issuer and audience, presented per request. Key checks: issuer validation (tokens accepted only from expected issuers — token reuse across issuers is a known attack), audience/resource binding (a token for one server must not work at another), expiry and refresh discipline, and scope enforcement server-side on every call, not merely at consent time.

Client identification: DCR let clients register dynamically, creating sprawl of unvetted client identities; CIMD instead lets a client publish a metadata document at a URL that serves as its client ID, so authorisation servers can fetch, verify and apply policy to known client metadata — better for enterprise allowlisting and accountability. Enterprise-managed authorisation lets the organisation's IdP and admin policy pre-authorise approved host/server combinations, reducing per-user consent fatigue while keeping central revocation. Scope design mirrors tasks: `payments:read`, `payments:refund:limited` rather than `admin`; step-up consent when a task needs a sensitive scope, instead of blanket upfront grants.

Metrics: connection completion rate, scope-approval drop-off, time-to-connect, revocation latency, audit coverage (percentage of tool calls attributable to user + client + scope). Risks: confused-deputy attacks (server tricked into using its privileges for an attacker), over-broad scopes, consent phishing lookalikes, tokens in logs. Source context: MCP project, "The 2026-07-28 Specification" (2026-07-28), https://blog.modelcontextprotocol.io/posts/2026-07-28/

Consent UX deserves the same design care as checkout. Show who is asking (host and server identity), what scopes mean in plain language, what data classes are involved, duration, and how to revoke — with deny as easy as allow. Progressive consent beats upfront walls: ask for read scopes at connect, step up for write scopes at first use with task context. Admin consoles need the fleet view: connected servers per user/team, scopes granted, last use, one-click revoke, and policy templates by role. These surfaces are where enterprise trust is won after the protocol works; budget them as first-class product, not settings-page afterthoughts.

## Worked example

Hypothetical: an enterprise platform launches MCP connections to finance systems. Version one requests broad scopes upfront; security review blocks, and user consent completion is 41%. Redesign: CIMD-identified clients allowlisted by IT, IdP-managed authorisation for approved combinations, task-shaped scopes with step-up consent for refund actions, plain-language consent showing data classes and revocation path. Security approves in one cycle; connection completion rises to 78%, scope-approval drop-off concentrates on the refund step-up where it belongs, and audit covers 100% of tool calls with user/client/scope attribution (hypothetical). Auth design, not model quality, unblocked the deal.

## Comparisons & trade-offs

| Mechanism | Trust model | Enterprise fit | Friction | Watch out |
|---|---|---|---|---|
| API keys | Shared secret | Poor: no user context | Low | Leakage, no scoping/revocation granularity |
| OAuth + DCR | Dynamic client registration | Weak: client sprawl | Medium | Unvetted clients |
| OAuth + CIMD | Verifiable client metadata | Strong: allowlisting | Medium | Metadata hosting/validation |
| Enterprise-managed auth | IdP/admin policy | Strongest | Low for users | Admin tooling burden |
| Broad scopes | Grant everything once | Fails review | Low then high regret | Blast radius |

## Failure modes & traps

- **Token reuse across issuers:** accepting tokens from unexpected authorisation servers.
- **Audience confusion:** token for one MCP server replayed at another.
- **Confused deputy:** server privileges abused via crafted requests.
- **Consent fatigue/phishing:** lookalike prompts training users to approve anything.
- **Scope creep:** read access quietly expanding to write/admin.
- **Revocation lag:** disconnected users retaining working tokens.

## Interview follow-ups

**Q1. Design MCP auth for an enterprise platform.** A: OAuth with IdP, CIMD client identity and allowlisting, task-shaped scopes, step-up consent, issuer/audience validation, audit, fast revocation.

**Q2. CIMD vs DCR?** A: CIMD publishes verifiable client metadata at a URL for policy/allowlisting; DCR's dynamic registration created unvetted client sprawl and is deprecated.

**Q3. Scope design principles?** A: Mirror tasks, least privilege, separate read/write/destructive, step-up for sensitive actions.

**Q4. Consent UX that passes security and users?** A: Plain language, who/what/duration/revoke, progressive consent, deny as easy as allow, admin fleet view.

**Q5. Metrics?** A: Connection completion, scope drop-off, revocation latency, audit coverage, auth-related incidents.

## Cheat sheet

- OAuth + enterprise IdP; validate issuer and audience on every call.
- CIMD for verifiable client identity; DCR deprecated.
- Task-shaped scopes, step-up consent, least privilege.
- Enterprise-managed authorisation cuts fatigue, keeps central revocation.
- Audit every tool call: user + client + scope + server.
