---
title: MCP authorisation & enterprise identity: OAuth, CIMD vs deprecated DCR, scopes, consent UX
group: Latest — Dec 2026 update
order: 326
---

# MCP authorisation & enterprise identity: OAuth, CIMD vs deprecated DCR, scopes, consent UX

MCP authorisation governs how hosts, clients and servers prove identity and obtain permission to act: OAuth-based flows for remote servers, client identification via Client ID Metadata Documents (CIMD) replacing deprecated Dynamic Client Registration (DCR), scope design, consent UX, issuer validation, and enterprise-managed authorisation through identity providers. This is where enterprise MCP deals stall: security teams must be convinced that an agent acting through tools cannot exceed the user's authority or leak tokens across issuers.

**Version check (December 2026).** Against MCP 2026-07-28: servers are OAuth 2.1 resource servers with Protected Resource Metadata (RFC 9728); registration priority is pre-registration, then Client ID Metadata Documents, then deprecated Dynamic Client Registration (RFC 7591, removable no earlier than the first revision on or after 2027-07-28), then manual entry; RFC 9207 iss validation required; token passthrough forbidden; enterprise-managed authorisation stabilised.

Agent interoperability stopped being a slideware topic when MCP moved to a stateless core in the 2026-07-28 specification, A2A reached a stable 1.0 in March 2026, AG-UI froze a 1.0 event specification in September 2026, and Agent Skills became an open format. The product question is no longer whether to speak a protocol, but which boundary each protocol owns, what version you pin, how identity and consent travel across it, and what you do when the other side upgrades, deprecates or misbehaves. Version discipline is now a PM deliverable, not an engineering footnote.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="MCP authorisation &amp; enterprise identity: OAuth, CIMD vs deprecated DCR, scopes, consent UX flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Discover auth</tspan><tspan x="85" dy="15">server</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Register via</tspan><tspan x="240" dy="15">CIMD</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Consent +</tspan><tspan x="395" dy="15">scopes</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Scoped token</tspan><tspan x="550" dy="15">use</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: MCP authorisation: OAuth 2.1 resource servers, CIMD preferred over deprecated DCR, scopes and consent UX. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Connecting an agent to company systems is delegating a slice of an employee's authority to software that can be talked into things. Authorisation design decides how big that slice is, how visibly it is granted, how quickly it can be revoked, and whether audit can reconstruct who authorised what. Consent screens that ask for everything forever get clicked through and then blamed; scopes that mirror real tasks earn trust and pass security review.

Draw the boundary before you draw the boxes. Ask who owns identity, who can initiate, who holds state, who can refuse, and what evidence crosses the wire. Protocols differ mainly in their answers to those five questions: a tool protocol assumes a host in charge, a peer-agent protocol assumes opaque counterparties, and a user-interaction protocol assumes a human watching and intervening. If your diagram cannot show the trust boundary and the state owner, it is not yet an architecture.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Resource server model

MCP servers validate tokens issued by an authorisation server; they do not mint identity. Protected Resource Metadata tells clients where to authenticate.

### CIMD: Client ID Metadata Documents

The client_id is an HTTPS URL hosting a JSON metadata document with client name and redirect URIs. Portable across authorisation servers, no registration write, no unbounded client database.

### Deprecated DCR

Dynamic Client Registration mints per-install client ids and self-asserted metadata. Kept for compatibility inside the deprecation window; plan removal, rate-limit meanwhile.

### Scopes and step-up

Least-privilege scopes per tool class, incremental step-up via challenges when more access is needed, scope hierarchies accounted server-side.

### Consent UX

Who is asking, what scopes, what data, for how long — in language users can judge. Localhost redirect warnings matter because CIMD proves domain ownership, not local process identity.

### Enterprise identity

SSO, IdP-gated token issuance and enterprise-managed authorisation let organisations centrally control which agents and servers employees may use.

## 3. How it works, formally

Flow sketch for remote MCP servers: the client discovers the server's authorisation requirements, redirects the user to the authorisation server (often the enterprise IdP), the user authenticates and consents to scopes, and the client receives tokens bound to that issuer and audience, presented per request. Key checks: issuer validation (tokens accepted only from expected issuers — token reuse across issuers is a known attack), audience/resource binding (a token for one server must not work at another), expiry and refresh discipline, and scope enforcement server-side on every call, not merely at consent time.

Client identification: DCR let clients register dynamically, creating sprawl of unvetted client identities; CIMD instead lets a client publish a metadata document at a URL that serves as its client ID, so authorisation servers can fetch, verify and apply policy to known client metadata — better for enterprise allowlisting and accountability. Enterprise-managed authorisation lets the organisation's IdP and admin policy pre-authorise approved host/server combinations, reducing per-user consent fatigue while keeping central revocation. Scope design mirrors tasks: `payments:read`, `payments:refund:limited` rather than `admin`; step-up consent when a task needs a sensitive scope, instead of blanket upfront grants.

Metrics: connection completion rate, scope-approval drop-off, time-to-connect, revocation latency, audit coverage (percentage of tool calls attributable to user + client + scope). Risks: confused-deputy attacks (server tricked into using its privileges for an attacker), over-broad scopes, consent phishing lookalikes, tokens in logs. Source context: MCP project, "The 2026-07-28 Specification" (2026-07-28), https://blog.modelcontextprotocol.io/posts/2026-07-28/

Consent UX deserves the same design care as checkout. Show who is asking (host and server identity), what scopes mean in plain language, what data classes are involved, duration, and how to revoke — with deny as easy as allow. Progressive consent beats upfront walls: ask for read scopes at connect, step up for write scopes at first use with task context. Admin consoles need the fleet view: connected servers per user/team, scopes granted, last use, one-click revoke, and policy templates by role. These surfaces are where enterprise trust is won after the protocol works; budget them as first-class product, not settings-page afterthoughts.

The quantitative core can be written compactly:

$$
\text{Authorisation quality} = \text{identity assurance} \times \text{scope minimality} \times \text{consent comprehension}
$$

Weakness in any factor voids the others: strong identity with over-broad scopes, or minimal scopes granted through incomprehensible consent, both fail enterprise review. Measure consent comprehension and scope usage, not only protocol compliance.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: an enterprise platform launches MCP connections to finance systems. Version one requests broad scopes upfront; security review blocks, and user consent completion is 41%. Redesign: CIMD-identified clients allowlisted by IT, IdP-managed authorisation for approved combinations, task-shaped scopes with step-up consent for refund actions, plain-language consent showing data classes and revocation path. Security approves in one cycle; connection completion rises to 78%, scope-approval drop-off concentrates on the refund step-up where it belongs, and audit covers 100% of tool calls with user/client/scope attribution (hypothetical). Auth design, not model quality, unblocked the deal.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: a server requests read-write scopes across all data classes; consent completion is 38% and enterprise security rejects onboarding. Splitting scopes by tool class, defaulting read-only and stepping up for writes lifts completion to 71% and passes review (teaching numbers). Scope design is conversion design and security design simultaneously.

## 5. Code and artefacts

```json
{
  "client_id": "https://host.example.com/oauth/client-metadata.json",
  "client_name": "Example Agent Host",
  "redirect_uris": ["https://host.example.com/oauth/callback"],
  "grant_types": ["authorization_code"],
  "response_types": ["code"]
}
// The URL itself is the client_id (CIMD). Authorisation servers
// fetch and validate it; SSRF protections apply to the fetch.
```

CIMD moves trust to domain control and metadata validation; authorisation servers must fetch defensively and apply admission policy for unknown domains. Clients key persisted credentials by issuer and re-register when the authorisation server changes.

## 6. Options, comparisons and trade-offs

| Mechanism | Trust model | Enterprise fit | Friction | Watch out |
|---|---|---|---|---|
| API keys | Shared secret | Poor: no user context | Low | Leakage, no scoping/revocation granularity |
| OAuth + DCR | Dynamic client registration | Weak: client sprawl | Medium | Unvetted clients |
| OAuth + CIMD | Verifiable client metadata | Strong: allowlisting | Medium | Metadata hosting/validation |
| Enterprise-managed auth | IdP/admin policy | Strongest | Low for users | Admin tooling burden |
| Broad scopes | Grant everything once | Fails review | Low then high regret | Blast radius |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Token reuse across issuers:** accepting tokens from unexpected authorisation servers.
- **Audience confusion:** token for one MCP server replayed at another.
- **Confused deputy:** server privileges abused via crafted requests.
- **Consent fatigue/phishing:** lookalike prompts training users to approve anything.
- **Scope creep:** read access quietly expanding to write/admin.
- **Revocation lag:** disconnected users retaining working tokens.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Own scope taxonomy and consent copy, sequence CIMD adoption and DCR retirement, and design enterprise admin controls for allow-listed servers and scopes. Track consent completion and scope-grant patterns as product metrics.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Consent completion by scope bundle | Consent UX quality | Over-broad bundles show as abandonment |
| Scope usage vs granted | Least privilege reality | Unused write scopes get revoked by policy |
| CIMD vs DCR traffic share | Migration progress | DCR retirement date from telemetry |
| Auth error classes by client | Interoperability | iss validation and step-up failures visible |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: track spec-version mix, conformance results and deprecation deadlines monthly; contract-test every integration against the pinned revision in CI; and rehearse migration or revocation before you need it. Protocol ecosystems move on published schedules — MCP on a six-month train toward 2027-03-30, A2A and AG-UI on their own cadences — so calendar the reviews instead of discovering breaking changes from partner incidents.

Decision checklist for this topic:

- Verify consent completion by scope bundle — consent ux quality; enforce: over-broad bundles show as abandonment.
- Verify scope usage vs granted — least privilege reality; enforce: unused write scopes get revoked by policy.
- Verify cimd vs dcr traffic share — migration progress; enforce: dcr retirement date from telemetry.
- Verify auth error classes by client — interoperability; enforce: iss validation and step-up failures visible.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. CIMD versus DCR?**

Model answer: CIMD: portable URL client_id, metadata fetched on demand, no registration database, domain-verified identity. DCR: per-install minted ids, self-asserted metadata, unbounded storage — deprecated in 2026-07-28 with a migration window.

Follow-up to expect: Migration order? Pre-registered, then CIMD, then DCR fallback, then manual.

**Q2. How do you design scopes for tools?**

Model answer: By action class and data sensitivity, read before write, step-up for consequential tools, hierarchies explicit. Consent shows consequences per scope in plain language.

Follow-up to expect: Anti-pattern? One broad scope for all tools to reduce consent friction.

### Rapid-fire follow-ups

**Q1. Design MCP auth for an enterprise platform.** A: OAuth with IdP, CIMD client identity and allowlisting, task-shaped scopes, step-up consent, issuer/audience validation, audit, fast revocation.

**Q2. CIMD vs DCR?** A: CIMD publishes verifiable client metadata at a URL for policy/allowlisting; DCR's dynamic registration created unvetted client sprawl and is deprecated.

**Q3. Scope design principles?** A: Mirror tasks, least privilege, separate read/write/destructive, step-up for sensitive actions.

**Q4. Consent UX that passes security and users?** A: Plain language, who/what/duration/revoke, progressive consent, deny as easy as allow, admin fleet view.

**Q5. Metrics?** A: Connection completion, scope drop-off, revocation latency, audit coverage, auth-related incidents.

## 10. Practice problems with solutions

**Problem 1.** Client presents credentials issued by a different authorisation server. Behaviour?

Solution: Reject and re-register; credentials are bound to issuer.

**Problem 2.** Consent screen shows raw scope strings only. Fix?

Solution: Plain-language consequences, data classes, duration and revocation path.

**Problem 3.** Unknown CIMD domain requests sensitive scopes. Policy?

Solution: Admission policy: allow-list, step-up review or deny by scope sensitivity; SSRF-safe metadata fetch.

## 11. Cheat sheet

- OAuth + enterprise IdP; validate issuer and audience on every call.
- CIMD for verifiable client identity; DCR deprecated.
- Task-shaped scopes, step-up consent, least privilege.
- Enterprise-managed authorisation cuts fatigue, keeps central revocation.
- Audit every tool call: user + client + scope + server.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Resource server model, CIMD, Deprecated DCR, Scopes and step-up, Consent UX, Enterprise identity); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Model Context Protocol, Authorisation specification 2026-07-28: [https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)
- Model Context Protocol, 2026-07-28 announcement: [https://blog.modelcontextprotocol.io/posts/2026-07-28/](https://blog.modelcontextprotocol.io/posts/2026-07-28/)
- RFC 9728, OAuth Protected Resource Metadata: [https://www.rfc-editor.org/rfc/rfc9728](https://www.rfc-editor.org/rfc/rfc9728)
