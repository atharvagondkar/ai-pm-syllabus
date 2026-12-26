---
title: Agent identity, delegation chains & accountability across vendors
group: Latest — Dec 2026 update
order: 337
---

# Agent identity, delegation chains & accountability across vendors

Agent identity and delegation is the discipline of answering, for every agent action: *which agent acted, on whose authority, within what limits, and who is accountable when it goes wrong* — especially when agents delegate to other agents across vendor boundaries. It combines authentication (proving an agent's identity), authorisation (scoped, attenuable permissions), delegation chains (A authorises B who authorises C, with rights only ever narrowing), budgets (spend, action count, time), and audit trails that reconstruct the full chain after an incident.

Agent interoperability stopped being a slideware topic when MCP moved to a stateless core in the 2026-07-28 specification, A2A reached a stable 1.0 in March 2026, AG-UI froze a 1.0 event specification in September 2026, and Agent Skills became an open format. The product question is no longer whether to speak a protocol, but which boundary each protocol owns, what version you pin, how identity and consent travel across it, and what you do when the other side upgrades, deprecates or misbehaves. Version discipline is now a PM deliverable, not an engineering footnote.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Agent identity, delegation chains &amp; accountability across vendors flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Principal</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Delegation</tspan><tspan x="240" dy="15">chain</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Agent acts</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Audit +</tspan><tspan x="550" dy="15">liability</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Agent identity and delegation chains make cross-vendor accountability traceable: who authorised what, through whom. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Human organisations solved a version of this with signing authority: a CFO can approve USD 1M, delegates USD 50k to a manager, who cannot re-delegate USD 100k or approve their own expenses. Agents break the human assumptions — they act in milliseconds, copy themselves, and cross company boundaries through protocols. The design goal is the same, though: authority should be explicit, bounded, revocable and traceable, never implied by "the agent had the API key". If your incident review starts with "which agent did this, and who let it?", the identity layer has already failed; the answer should be a query, not an investigation.

Draw the boundary before you draw the boxes. Ask who owns identity, who can initiate, who holds state, who can refuse, and what evidence crosses the wire. Protocols differ mainly in their answers to those five questions: a tool protocol assumes a host in charge, a peer-agent protocol assumes opaque counterparties, and a user-interaction protocol assumes a human watching and intervening. If your diagram cannot show the trust boundary and the state owner, it is not yet an architecture.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Agent identity

Distinct identities for agents versus users and services, with credentials, attestation and revocation. Shared API keys destroy accountability.

### Delegation chains

User to host to agent to subagent to tool, each hop scoped and recorded. Authority must narrow, never widen, along the chain.

### Scoped authorisation

Per-task, per-tool, time-bound grants with audience validation. Standing broad authority is the anti-pattern.

### Accountability records

Immutable audit of authorisation, actions and outcomes across vendors, sufficient to reconstruct incidents and settle disputes.

### Liability allocation

Contracts assign responsibility for agent errors across platform, agent vendor, tool provider and deploying customer before incidents test the gaps.

### Revocation and incident response

Kill switches per agent, chain and credential; propagation speed across vendors measured and rehearsed.

## 3. How it works, formally

Each agent holds a verifiable identity (certificate, DID, or platform-issued credential) distinct from the human or organisation it serves. When delegating, it issues a scoped token — audience, permitted actions, resource limits, expiry, maximum delegation depth — and the delegate can only attenuate, never amplify, those rights. Every consequential action logs the full chain: root principal, each delegating agent, scopes granted, and the action taken. Revocation must propagate: killing a root credential invalidates downstream tokens within a defined window.

```
effective rights(delegate) subset of rights(delegator) intersect scope(token)
spend(chain) = sum of spends at every level <= root budget
accountability: loss assigned to the party whose scope
                permitted the action, per contract
```

PM decisions: default scope granularity (per-action vs per-session), delegation depth caps (commonly 2–3), budget types (money, API calls, data classes), step-up approval when a chain requests broader rights, and dispute handling — evidence packages from audit logs, liability caps, insurance, and who notifies the end user. Cross-vendor, contracts must specify log formats, retention, incident notification timelines and which party's policy engine is authoritative, because technical controls without contractual allocation just move the argument. Identity also enables reputation: per-agent success, incident and dispute rates become procurement data, letting buyers price trust instead of assuming it.

The quantitative core can be written compactly:

$$
\text{Authority at hop } h \subseteq \text{authority at hop } h-1, \qquad \text{audit completeness} \to 1
$$

Two invariants: authority only narrows along delegation chains, and every consequential action is attributable to a principal and a chain. Violations of either are architecture defects, not policy gaps.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Procurement and legal should be in the room before the first cross-vendor delegation ships, not after the first loss. Contract templates need clauses for audit-log access, incident notification windows, scope-attestation, insurance and liability caps per action class. Operationally, run delegation-chain drills: revoke a root credential in staging and measure how long downstream tokens keep working, then publish that number internally as the revocation SLA. Dashboard the distribution of chain depths and scope breadths in production; drift toward deeper, broader delegation is a risk trend worth a quarterly review even when no incident has occurred.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a procurement agent (vendor A) is authorised by a retailer to reorder stock up to USD 25,000/week. It delegates price-checking and ordering to a supplier's agent (vendor B) with a token scoped to one SKU category, USD 8,000 max, 24-hour expiry, depth 1 (no further delegation). Vendor B's agent, manipulated by a poisoned product listing, orders USD 7,900 of counterfeit goods. The audit chain shows: root authority valid, scope respected, but B failed to verify supplier authenticity — a duty specified in contract. Hypothetical outcome: B bears the loss under its liability clause, A's logs prove the scope, and the retailer tightens policy to require step-up approval above USD 5,000 and allowlisted suppliers only. Without the chain, all three parties would be arguing from screenshots.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: a refund flows user to host agent to partner agent to payment tool. Scoped grants cap amount and merchant; audit records each hop. When a wrong refund occurs, reconstruction takes 20 minutes and liability lands per contract. Without chain records, the same incident becomes weeks of vendor dispute. Identity infrastructure is dispute infrastructure.

## 5. Code and artefacts

```json
{
  "principal": "user:u-481", "agent": "agent:disputes-v3",
  "delegation": [
    {"from": "user:u-481", "to": "host:claims", "scope": ["dispute:read"]},
    {"from": "host:claims", "to": "agent:disputes-v3",
     "scope": ["dispute:investigate"], "expires": "2026-12-26T12:00Z"},
    {"from": "agent:disputes-v3", "to": "tool:payments",
     "scope": ["refund:issue:max_50"], "task": "t-991"}]
}
```

Each hop narrows scope and carries expiry and task binding. Tokens validate audience at every boundary; passthrough of upstream credentials is forbidden. Audit joins chain records with tool outcomes.

## 6. Options, comparisons and trade-offs

| Model | Authority source | Scope control | Audit quality | Weakness |
|---|---|---|---|---|
| Shared API key | Possession | None | Poor | Untraceable, unrevocable per agent |
| OAuth on-behalf-of | User grant | Scopes, expiry | Good for one hop | Delegation chains awkward |
| Scoped delegation tokens | Chain of grants | Attenuation, budgets, depth | Full chain | Complexity, revocation lag |
| Human approves everything | Human | Total | Perfect | Destroys agent value at scale |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Confused deputy:** a privileged agent is tricked by a less privileged one (or by injected content) into exercising rights the requester never had.
- **Scope creep by composition:** each delegation looks narrow, but combined chains reach data or spend nobody intended.
- **Revocation lag:** root credential killed, downstream tokens keep working for hours.
- **Identity without accountability:** perfect logs, but contracts never assigned liability, so evidence settles nothing.
- **Budget bypass via parallelism:** ten delegates each under a per-agent cap collectively exceed the root budget because spend is not aggregated at the root.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Require identity and delegation design in every cross-vendor agent contract, with revocation SLAs and audit evidence formats agreed pre-launch. Price accountability features into enterprise tiers.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Audit completeness for consequential actions | Attributability | Missing chain records block scale |
| Scope narrowing violations | Authority discipline | Zero tolerance, alert immediately |
| Revocation propagation time | Incident control | Rehearsed across vendors |
| Dispute reconstruction time | Accountability value | Target minutes, not weeks |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: track spec-version mix, conformance results and deprecation deadlines monthly; contract-test every integration against the pinned revision in CI; and rehearse migration or revocation before you need it. Protocol ecosystems move on published schedules — MCP on a six-month train toward 2027-03-30, A2A and AG-UI on their own cadences — so calendar the reviews instead of discovering breaking changes from partner incidents.

Decision checklist for this topic:

- Verify audit completeness for consequential actions — attributability; enforce: missing chain records block scale.
- Verify scope narrowing violations — authority discipline; enforce: zero tolerance, alert immediately.
- Verify revocation propagation time — incident control; enforce: rehearsed across vendors.
- Verify dispute reconstruction time — accountability value; enforce: target minutes, not weeks.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Agent causes loss across three vendors. Who pays?**

Model answer: Whoever contracts assign, proven by delegation-chain audit: who authorised, what scope, which agent acted, what evidence existed. Without records, everyone disputes and the customer pays in delay.

Follow-up to expect: Prevention? Liability matrix and audit formats agreed before launch.

**Q2. Why distinct agent identities?**

Model answer: Attribution, scoped permissions, revocation and behaviour analytics per agent. Acting as the user or a shared service account erases all four.

Follow-up to expect: User experience? Consent shows agent identity and scope plainly.

### Rapid-fire follow-ups

**Q: Vendor A's agent causes loss through vendor B — who pays?** A: Whoever's scope and contractual duties permitted the action. Design so this is decidable: scoped tokens, chain audit logs, and liability clauses agreed before launch.

**Q: How deep should delegation chains go?** A: As shallow as possible — typically cap at 2–3, require step-up approval beyond, since accountability and debugging degrade with depth.

**Q: How do budgets work across a chain?** A: Root budget is authoritative; every level's spend aggregates against it in near-real time, with hard stops, not per-agent caps alone.

**Q: What must an audit record contain?** A: Root principal, each delegator and scope granted, action, resources touched, timestamps, model/tool versions, and the approval evidence if a human consented.

**Q: How is this different from ordinary IAM?** A: IAM assumes human-paced, same-organisation actors. Agents delegate dynamically across vendors, so authority must travel with the task, attenuate automatically, and expire by default.

## 10. Practice problems with solutions

**Problem 1.** Subagent requests broader scope than parent holds. Decision?

Solution: Deny by invariant; escalate to principal for new grant if justified.

**Problem 2.** Credential leak for one agent. Response?

Solution: Revoke agent identity, propagate across chain, audit actions in exposure window, rotate and review scope.

**Problem 3.** Vendor cannot produce audit records. Contract consequence?

Solution: Scale blocked until evidence formats and retention meet the bar.

## 11. Cheat sheet

- Identity is not authority: prove who, then bound what, how much, how long, how deep.
- Delegation only attenuates rights; effective rights are an intersection.
- Root-aggregated budgets for money, actions and data classes.
- Revocation must propagate down the chain within a stated window.
- Logs plus contracts assign liability; either alone is insufficient.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Agent identity, Delegation chains, Scoped authorisation, Accountability records, Liability allocation, Revocation and incident response); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Model Context Protocol, Authorisation specification 2026-07-28: [https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)
- A2A Protocol specification: [https://a2a-protocol.org/latest/specification/](https://a2a-protocol.org/latest/specification/)
- NIST, AI Risk Management Framework: [https://www.nist.gov/itl/ai-risk-management-framework](https://www.nist.gov/itl/ai-risk-management-framework)
