---
title: 'Multiplayer and multi-surface agents: shared sessions, identity attribution, presence and handoff'
group: Latest — Dec 2026 update
order: 496
---
# Multiplayer and multi-surface agents: shared sessions, identity attribution, presence and handoff

> L5. Agent protocols & interoperability deep dive (2026)

## Definition

Multiplayer agents are shared sessions where several people steer, observe or approve one agent's work; multi-surface agents continue the same work across chat, embedded UI, mobile, voice and other surfaces. The seed post maps MCP Apps plus a standard API to multi-surface and emerging identity standards to multiplayer; both mappings are author framing, not shipped MCP features. Apps (stable, sandboxed iframe) help one surface render rich UI, and the identity roadmap — DPoP, Workload Identity Federation, ID-JAG and Enterprise-Managed Authorization, RFC 8693 token exchange — addresses agent and workload identity and delegation. Neither by itself answers the multiplayer product questions: who asked, who approved, whose permissions the shared agent acts with, who may see which surface, and how conflicts resolve when two people steer at once. That attribution gap is the PM's spec to write.

> Evidence note: built from public LinkedIn posts paraphrased 2026-12-29 and primary MCP/Claude sources; author claims are labelled unverified, roadmap items are not firm commitments, and beta/stable/GA status is stated per primitive. Worked examples use hypothetical numbers, labelled as such, unless a source is named.

## Intuition

A single-user agent has one principal and the permission story is merely hard. A shared agent has several principals with different authority, and every action needs an answer to 'on whose behalf, approved by whom, visible to whom'. Without that, multiplayer degenerates into the most permissive participant's credentials doing everyone's bidding, audit trails that blame the agent, and surfaces leaking context to people who should never have seen it. Presence and handoff are the visible layer — who is here, who is steering, continuing on another device — but attribution is the load-bearing layer. Identity standards will help prove which workload and which delegation chain acted; the product still decides what each participant may ask, approve and see.

## How it works / Formal framework

- **Participant roles and per-participant consent.** Owner, steerer, approver, observer roles with explicit grants; joining a session is not consent to every action class, and leaving revokes future action on that person's behalf.
- **Attribution on every action.** Each tool call stamps requesting participant, approving participant where required, delegation chain and surface. Audit answers who, not just what, or multiplayer does not ship to enterprise.
- **Permission intersection, not union.** Shared agent acts with the intersection of session policy and the requesting participant's authority; one participant's credentials never serve another's request.
- **Presence, steering and conflict rules.** Visible presence, single-steerer or queued-steering arbitration, explicit handoff of control, and conflict resolution for concurrent edits to shared artefacts.
- **Cross-surface continuity with visibility rules.** Session state follows the user across surfaces, but each surface renders only what its viewer may see; handoff preserves attribution and pending approvals, not just transcript.

The quantitative spine is:

$$\text{attribution completeness}=\frac{\text{actions with requester}+\text{approver}+\text{delegation chain}}{\text{all actions}}\qquad \text{effective authority}=\text{session policy}\cap\text{requester authority}$$

Attribution completeness should be 100% before enterprise multiplayer ships; anything less means some actions cannot be answered for. Effective authority as an intersection is the rule that prevents permission bleed between participants.

## Diagram

```text
Participants join with roles and consent
        |
        v
Presence and steering arbitration
        |
        v
Request attributed to participant and surface
        |
        v
Authority = session policy intersect requester
        |
        v
Action, approval and audit with full attribution
```

## Worked example

Hypothetical worked example (illustrative numbers only). A three-person incident-review agent is shared by an engineer, a support lead and an external vendor. The engineer can run diagnostics, the support lead can approve customer-facing messages, the vendor can observe redacted timelines only. In the first design, the agent acted with the session creator's credentials: a vendor-prompted query returned unredacted customer data, caught in audit review before launch. The redesign stamps every tool call with requester and delegation chain, intersects authority per requester, redacts per viewer on each surface, and requires support-lead approval for outbound messages regardless of who drafted them. Attribution completeness in audit reaches 100%, permission-denial rate settles at 4% of requests (mostly vendor overreach, correctly denied), and cross-device handoff preserves a pending approval instead of dropping it. The feature that sold the pilot was not presence avatars; it was the audit answer.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Single-principal agent, screen-shared | Trivial permission story | No attribution, credential bleed, observers can steer by proxy | Demos and trusted pairs only |
| Shared session, permission union | Frictionless, everything works | Most permissive participant defines everyone's authority | Never with mixed-trust participants |
| Shared session, intersection plus attribution | Auditable, enterprise-viable, safe mixed trust | More denials to explain, role design work upfront | Team and customer-facing multiplayer |
| Separate agents per participant, shared artefacts | Clean authority per agent | Coordination and conflict handling moves to artefacts | When participants should not share an agent at all |

Ask any multiplayer design one question: show me the audit line for the last action — who asked, who approved, whose authority, which surface. If the answer is 'the agent', the design is not ready.

## Failure modes & traps

- Treating identity-roadmap arrival as multiplayer solved; workload identity does not decide participant roles or visibility.
- Permission union by default because intersection produces visible denials during demos.
- Surfaces rendering the full session to every viewer regardless of role or redaction.
- Handoff that moves transcript but drops pending approvals, attribution or consent state.
- Presence and avatars shipped before attribution, optimising the visible layer over the load-bearing one.

## Interview follow-ups

**1. Two participants steer in opposite directions. Resolution?**
Steering arbitration: single active steerer with visible handoff, or queued instructions with conflict surfacing. Never silent last-writer-wins on actions.

**2. What does the external participant see on mobile versus desktop?**
The same redaction policy per viewer on every surface; surface changes rendering, never authority or visibility.

**3. How do approvals work when the approver leaves?**
Pending approvals expire or escalate per policy, attributed to the departed approver's absence; they never auto-approve by timeout on high-stakes classes.

**4. Where do DPoP, WIF and ID-JAG actually help?**
Proving workload identity and delegation chains across services, replacing pasted keys and long-lived tokens. They strengthen attribution evidence; product roles remain yours.

**5. Metric that proves multiplayer is safe to expand?**
Attribution completeness at 100%, denial rate explained by policy, zero cross-participant data exposure in audit sampling, handoff success rate.

## Mastery check

- Write the participant role and consent matrix for a shared session.
- Specify attribution fields for every action and the audit query that proves them.
- Define steering arbitration and approval expiry rules.
- Map visibility per role across at least two surfaces.

## Sources

- Sydney Runkle, 2026-12-28, seed post: all-in on MCP for 2027, persistent agents, Tasks/Events/Skills/Elicitation/Apps, roadmap — https://lnkd.in/p/dFbmWssC (author claims labelled; 6B downloads unverified)
- MCP project, roadmap (updated 2026-11-16; current thinking, not firm commitments; next spec targeted 2027-03-30) — https://modelcontextprotocol.io/development/roadmap (primary source)
- Darko Herceg, 2026-07-19, future of MCP 2027: stateless, Tasks, Enterprise-Managed Authorization, Apps, Server Cards — https://www.linkedin.com/posts/darko-herceg-073a322b9_the-future-of-mcp-whats-coming-in-2027-activity-7484607997344710656-ysAb (pre-spec-final; Server Cards still beta/working-group)
- Re-verify fast-changing spec, extension-status and host-support claims against primary documentation before building or teaching; treat reported numbers as author claims until replicated.
