---
title: MCP registry, discovery & server trust scoring as a product
group: Latest — Dec 2026 update
order: 327
---

# MCP registry, discovery & server trust scoring as a product

An MCP registry is a catalogue where hosts and users discover MCP servers — their tools, publisher, version, auth requirements and quality signals — and trust scoring is the system that rates servers for safety and reliability. As a product, the registry balances open ecosystem growth against curation: verification badges, version pinning, usage and quality telemetry, takedown policy, and ranking that agents as well as humans can consume. With hundreds of servers and no quality signal, discovery without trust is an attack surface.

Agent interoperability stopped being a slideware topic when MCP moved to a stateless core in the 2026-07-28 specification, A2A reached a stable 1.0 in March 2026, AG-UI froze a 1.0 event specification in September 2026, and Agent Skills became an open format. The product question is no longer whether to speak a protocol, but which boundary each protocol owns, what version you pin, how identity and consent travel across it, and what you do when the other side upgrades, deprecates or misbehaves. Version discipline is now a PM deliverable, not an engineering footnote.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="MCP registry, discovery &amp; server trust scoring as a product flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Publish server</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Verify + score</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Discover +</tspan><tspan x="395" dy="15">install</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Monitor +</tspan><tspan x="550" dy="15">revoke</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: MCP registries turn server discovery into a trust product: verification, scoring, curation and revocation. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

App stores taught the lesson: distribution plus trust infrastructure creates an ecosystem; distribution alone creates malware with good marketing. MCP servers are more sensitive than apps — they receive credentials and act inside company systems, and their tool descriptions steer models. A registry's real product is therefore confidence: that this server is who it claims, does what it describes, and will not quietly change behaviour after approval.

Draw the boundary before you draw the boxes. Ask who owns identity, who can initiate, who holds state, who can refuse, and what evidence crosses the wire. Protocols differ mainly in their answers to those five questions: a tool protocol assumes a host in charge, a peer-agent protocol assumes opaque counterparties, and a user-interaction protocol assumes a human watching and intervening. If your diagram cannot show the trust boundary and the state owner, it is not yet an architecture.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Registry functions

Catalogue, search, versioning, compatibility metadata and install flows. Discovery quality decides whether good servers get used.

### Verification

Publisher identity, domain control, spec conformance, security scanning and permission review before listing.

### Trust scoring

Signals: maintenance activity, conformance, scope requests, incident history, usage and reviews — weighted transparently, gamed eventually, audited continuously.

### Curation tiers

Official, verified, community and private enterprise catalogues with different bars. Enterprises need private registries with allow-listing.

### Revocation and incidents

Fast delisting, version yanking and user notification when a server turns malicious or breaks. Revocation speed is a trust metric.

### Marketplace economics

Revenue share, paid placement disclosure and ranking integrity. Paid ranking without disclosure destroys registry trust.

## 3. How it works, formally

Registry functions: submission and identity verification (publisher domain/organisation, signing keys), metadata standards (tools/resources/prompts, scopes requested, data handling, pricing, support), version management with changelogs and pinning, automated scanning (tool-description analysis for injection patterns, permission breadth, known-vulnerability checks), telemetry aggregation (installs, call success/failure rates, latency, error classes — privacy-respecting), human review tiers, and takedown/appeal processes.

Trust score design:

```
trust = w1*identity_verification + w2*review_tier + w3*telemetry_quality
      + w4*scope_minimality + w5*maintenance_recency - incidents_penalty
```

Publish score components, not just a number, so admins can apply policy ("only verified, read-only, reviewed servers for finance"). Ranking must resist gaming: install counts can be bought, telemetry can be fabricated by colluding hosts; weight verified enterprise usage and failure rates over raw popularity. Agent-facing discovery matters too: hosts may query the registry programmatically, so metadata must be machine-readable, signed, and cacheable, with clear deprecation signals. Business model options: free public registry as ecosystem infrastructure, paid enterprise private registry with allowlisting and policy, verification fees, or marketplace revenue share.

Governance is the long-term product. Policies for impersonation (lookalike server names), abandoned servers with live credentials, vulnerability disclosure, and emergency takedown need to exist before the first incident. Transparency reports — submissions, rejections, takedowns, incident counts — build the credibility that makes badges mean something. Private enterprise registries mirror the public one with internal servers and stricter policy, and synchronisation between them (approved public servers promoted internally) is a feature admins will pay for. Metrics: activation per server, time-to-first-successful-call, failure rate by trust tier, trust incidents, percentage of installs on verified/pinned versions.

The quantitative core can be written compactly:

$$
\text{Trust score} = \sum w_i \cdot \text{signal}_i \quad \text{with hard fails for identity, conformance and abuse}
$$

Scores summarise; hard fails decide. A popular server requesting excessive scopes or failing conformance must not average its way to trust. Publish scoring inputs so publishers can improve and users can judge.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a platform's open registry lists 900 servers; enterprise admins refuse to enable it after a lookalike "payments" server harvests API keys from early adopters. Relaunch introduces publisher verification tied to domain control, signed releases, scope badges (read-only versus write versus destructive), telemetry-based quality tiers, and version pinning with diff alerts when tool descriptions change. Enterprise activation rises from 3% to 31% of accounts (hypothetical), installs concentrate on verified servers, and the trust tier becomes a sales asset: "only reviewed servers can touch finance data" is enforced by policy, not hope.

Discovery UX must serve two audiences at once. Humans need search, categories, comparisons and plain-language risk badges; client agents and gateways need signed, machine-readable metadata, capability queries and deprecation signals. Design both surfaces from the same registry data so they cannot diverge. Recommendation ranking should expose its factors — relevance, trust tier, failure rate, scope breadth — and let enterprise admins override ranking with policy. Featured placement, if sold, must be labelled and never override trust tiers; a registry that sells trust signals destroys the asset it exists to create.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: registry lists 2,000 servers; top-decile by installs includes 3 requesting broad write scopes with stale maintenance. Introducing verification tiers and scope-risk flags shifts enterprise installs toward verified servers and cuts security-review rejections by half (teaching numbers). Registry design is security policy expressed as ranking.

## 5. Code and artefacts

```json
{
  "server": "payments-mcp", "publisher": "verified:example.com",
  "spec_versions": ["2026-07-28"], "conformance": "pass",
  "scopes_requested": ["invoices:read"],
  "trust": {"tier": "verified", "score": 0.91,
            "signals": {"maintenance": 0.9, "incidents": 1.0,
                        "scope_risk": 0.85}},
  "revoked": false
}
```

Expose trust signals machine-readably so hosts can enforce policy: minimum tier, maximum scope risk, spec version requirements. Hosts that ignore registry signals reintroduce the risk the registry exists to remove.

## 6. Options, comparisons and trade-offs

| Model | Ecosystem growth | Trust | Admin control | Revenue path |
|---|---|---|---|---|
| Open uncurated registry | Fastest | Low, incidents likely | Minimal | Weak |
| Curated marketplace | Slower, review bottleneck | High | Medium | Fees, revenue share |
| Verified + telemetry tiers | Balanced | High, transparent | Policy by tier | Enterprise registry upsell |
| Private enterprise registry | Internal only | Highest | Full allowlisting | SaaS platform fee |
| Federated registries | Broad | Varies by operator | Policy composition | Infrastructure services |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Impersonation:** lookalike names/descriptions stealing credentials and calls.
- **Rug-pull updates:** approved server changing tool behaviour post-review.
- **Score gaming:** fake installs/telemetry inflating trust.
- **Review bottleneck:** curation so slow the ecosystem routes around it.
- **Opaque scoring:** a number nobody can audit or set policy on.
- **Abandoned servers:** unmaintained, credentialed, still installable.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Define listing bars, scoring transparency, revocation SLAs and enterprise private-registry features. Resist growth metrics that reward listing volume over verified quality.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Verified share of installs | Trust product health | Enterprise segment sliced separately |
| Time to revoke malicious server | Incident response | SLA with public reporting |
| Scope-risk distribution of listings | Ecosystem safety | Flag broad-scope publishers |
| Search-to-install conversion by tier | Discovery quality | Ranking integrity audits |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: track spec-version mix, conformance results and deprecation deadlines monthly; contract-test every integration against the pinned revision in CI; and rehearse migration or revocation before you need it. Protocol ecosystems move on published schedules — MCP on a six-month train toward 2027-03-30, A2A and AG-UI on their own cadences — so calendar the reviews instead of discovering breaking changes from partner incidents.

Decision checklist for this topic:

- Verify verified share of installs — trust product health; enforce: enterprise segment sliced separately.
- Verify time to revoke malicious server — incident response; enforce: sla with public reporting.
- Verify scope-risk distribution of listings — ecosystem safety; enforce: flag broad-scope publishers.
- Verify search-to-install conversion by tier — discovery quality; enforce: ranking integrity audits.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. How do you score server trust without gaming?**

Model answer: Multiple costly-to-fake signals, hard fails, transparent inputs, audit and revocation history. Assume gaming; make it expensive and detectable.

Follow-up to expect: What never trades off? Identity verification and conformance for verified tier.

**Q2. Public registry or private enterprise catalogue?**

Model answer: Both: public for discovery, private allow-listed for enterprise control, with the same verification pipeline feeding each.

Follow-up to expect: Sync risk? Revocations must propagate to private catalogues immediately.

### Rapid-fire follow-ups

**Q1. Design an MCP marketplace.** A: Verified publishers, signed/pinned versions, scope badges, telemetry quality tiers, transparent trust components, takedown policy, enterprise private registry.

**Q2. Curation vs openness?** A: Tiered trust — open listing, verified/reviewed badges, policy by tier — rather than a binary gate.

**Q3. Trust score ingredients?** A: Identity, review tier, call success/failure telemetry, scope minimality, maintenance, incident history; publish components.

**Q4. Prevent rug pulls?** A: Version pinning, tool-description diff alerts, re-review on material change, signed releases.

**Q5. Metrics?** A: Activation per server, failure rate by tier, trust incidents, verified-install share, time-to-first-success.

## 10. Practice problems with solutions

**Problem 1.** Popular server requests full write scopes. Listing decision?

Solution: List with scope-risk flags or restrict tier until scopes narrow; popularity does not offset risk.

**Problem 2.** Publisher domain changes hands. Registry action?

Solution: Re-verify identity, flag installs, require re-attestation before verified tier continues.

**Problem 3.** Paid placement requested. Policy?

Solution: Disclose clearly or refuse; undisclosed paid ranking corrupts trust scoring.

## 11. Cheat sheet

- Registry product = confidence: identity, behaviour, stability.
- Tiered trust with published components; policy by tier.
- Signed, pinned versions; diff alerts on tool-description changes.
- Weight verified quality telemetry over install popularity.
- Takedown, impersonation and transparency policies from day one.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Registry functions, Verification, Trust scoring, Curation tiers, Revocation and incidents, Marketplace economics); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Model Context Protocol specification 2026-07-28: [https://modelcontextprotocol.io/specification/2026-07-28/](https://modelcontextprotocol.io/specification/2026-07-28/)
- Model Context Protocol, Security Best Practices: [https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices)
- OWASP, Top 10 for LLM Applications: [https://genai.owasp.org/llm-top-10/](https://genai.owasp.org/llm-top-10/)
