---
title: Agent identity, delegation chains & accountability across vendors
group: Latest — Dec 2026 update
order: 337
---
# Agent identity, delegation chains & accountability across vendors

## Definition

Agent identity and delegation is the discipline of answering, for every agent action: *which agent acted, on whose authority, within what limits, and who is accountable when it goes wrong* — especially when agents delegate to other agents across vendor boundaries. It combines authentication (proving an agent's identity), authorisation (scoped, attenuable permissions), delegation chains (A authorises B who authorises C, with rights only ever narrowing), budgets (spend, action count, time), and audit trails that reconstruct the full chain after an incident.

## Intuition

Human organisations solved a version of this with signing authority: a CFO can approve $1M, delegates $50k to a manager, who cannot re-delegate $100k or approve their own expenses. Agents break the human assumptions — they act in milliseconds, copy themselves, and cross company boundaries through protocols. The design goal is the same, though: authority should be explicit, bounded, revocable and traceable, never implied by "the agent had the API key". If your incident review starts with "which agent did this, and who let it?", the identity layer has already failed; the answer should be a query, not an investigation.

## Diagram

```text
root principal --> agent A --> agent B (cross-vendor)
   rights:  full  >  scoped token  >  attenuated token only
   every action logged with full delegation chain; revoke at root
```

## How it works / Formal theory

Each agent holds a verifiable identity (certificate, DID, or platform-issued credential) distinct from the human or organisation it serves. When delegating, it issues a scoped token — audience, permitted actions, resource limits, expiry, maximum delegation depth — and the delegate can only attenuate, never amplify, those rights. Every consequential action logs the full chain: root principal, each delegating agent, scopes granted, and the action taken. Revocation must propagate: killing a root credential invalidates downstream tokens within a defined window.

```
effective rights(delegate) subset of rights(delegator) intersect scope(token)
spend(chain) = sum of spends at every level <= root budget
accountability: loss assigned to the party whose scope
                permitted the action, per contract
```

PM decisions: default scope granularity (per-action vs per-session), delegation depth caps (commonly 2–3), budget types (money, API calls, data classes), step-up approval when a chain requests broader rights, and dispute handling — evidence packages from audit logs, liability caps, insurance, and who notifies the end user. Cross-vendor, contracts must specify log formats, retention, incident notification timelines and which party's policy engine is authoritative, because technical controls without contractual allocation just move the argument. Identity also enables reputation: per-agent success, incident and dispute rates become procurement data, letting buyers price trust instead of assuming it.

## Worked example

Hypothetical: a procurement agent (vendor A) is authorised by a retailer to reorder stock up to $25,000/week. It delegates price-checking and ordering to a supplier's agent (vendor B) with a token scoped to one SKU category, $8,000 max, 24-hour expiry, depth 1 (no further delegation). Vendor B's agent, manipulated by a poisoned product listing, orders $7,900 of counterfeit goods. The audit chain shows: root authority valid, scope respected, but B failed to verify supplier authenticity — a duty specified in contract. Hypothetical outcome: B bears the loss under its liability clause, A's logs prove the scope, and the retailer tightens policy to require step-up approval above $5,000 and allowlisted suppliers only. Without the chain, all three parties would be arguing from screenshots.

## Comparisons & trade-offs

| Model | Authority source | Scope control | Audit quality | Weakness |
|---|---|---|---|---|
| Shared API key | Possession | None | Poor | Untraceable, unrevocable per agent |
| OAuth on-behalf-of | User grant | Scopes, expiry | Good for one hop | Delegation chains awkward |
| Scoped delegation tokens | Chain of grants | Attenuation, budgets, depth | Full chain | Complexity, revocation lag |
| Human approves everything | Human | Total | Perfect | Destroys agent value at scale |

## Failure modes & traps

- **Confused deputy:** a privileged agent is tricked by a less privileged one (or by injected content) into exercising rights the requester never had.
- **Scope creep by composition:** each delegation looks narrow, but combined chains reach data or spend nobody intended.
- **Revocation lag:** root credential killed, downstream tokens keep working for hours.
- **Identity without accountability:** perfect logs, but contracts never assigned liability, so evidence settles nothing.
- **Budget bypass via parallelism:** ten delegates each under a per-agent cap collectively exceed the root budget because spend is not aggregated at the root.

## Interview follow-ups

**Q: Vendor A's agent causes loss through vendor B — who pays?** A: Whoever's scope and contractual duties permitted the action. Design so this is decidable: scoped tokens, chain audit logs, and liability clauses agreed before launch.

**Q: How deep should delegation chains go?** A: As shallow as possible — typically cap at 2–3, require step-up approval beyond, since accountability and debugging degrade with depth.

**Q: How do budgets work across a chain?** A: Root budget is authoritative; every level's spend aggregates against it in near-real time, with hard stops, not per-agent caps alone.

**Q: What must an audit record contain?** A: Root principal, each delegator and scope granted, action, resources touched, timestamps, model/tool versions, and the approval evidence if a human consented.

**Q: How is this different from ordinary IAM?** A: IAM assumes human-paced, same-organisation actors. Agents delegate dynamically across vendors, so authority must travel with the task, attenuate automatically, and expire by default.

## Operating notes

Procurement and legal should be in the room before the first cross-vendor delegation ships, not after the first loss. Contract templates need clauses for audit-log access, incident notification windows, scope-attestation, insurance and liability caps per action class. Operationally, run delegation-chain drills: revoke a root credential in staging and measure how long downstream tokens keep working, then publish that number internally as the revocation SLA. Dashboard the distribution of chain depths and scope breadths in production; drift toward deeper, broader delegation is a risk trend worth a quarterly review even when no incident has occurred.

## Cheat sheet

- Identity is not authority: prove who, then bound what, how much, how long, how deep.
- Delegation only attenuates rights; effective rights are an intersection.
- Root-aggregated budgets for money, actions and data classes.
- Revocation must propagate down the chain within a stated window.
- Logs plus contracts assign liability; either alone is insufficient.
