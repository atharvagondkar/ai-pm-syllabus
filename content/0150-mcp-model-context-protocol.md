---
title: MCP (Model Context Protocol)
group: TRACK B — AI Product Management (core to frontier)
order: 150
---
# MCP (Model Context Protocol)
> Standardised tool/context integration: hosts, clients, servers, primitives, security, and adoption strategy.
## Thesis: what this is and why it decides products

Model Context Protocol (MCP), introduced by Anthropic in late 2024, standardises how AI applications connect to tools, data, and prompts: hosts run MCP clients that connect to MCP servers exposing tools, resources, and prompts over a common protocol. It is USB-C for AI integrations — build a server once, use it across compatible hosts — replacing bespoke per-application connectors. For PMs, MCP decisions are ecosystem and security decisions: which servers to adopt or build, permission and consent models for tool execution, server trust and supply-chain risk, and how standardisation affects build-versus-buy and vendor leverage. Protocol adoption does not remove tool-design, authorisation, or evaluation obligations; it relocates them into server governance.

## Core concepts, in the order you should reason about them

### 1. Architecture: host, client, server

Host application (IDE, chat app, agent runtime) contains MCP clients, each maintaining a connection to an MCP server that exposes capabilities. Servers run locally (stdio) or remotely (streamable HTTP), wrapping APIs, databases, filesystems, SaaS tools. Separation lets capability providers and application builders evolve independently.

### 2. Primitives: tools, resources, prompts

Tools: model-invoked actions with schemas. Resources: data/context exposed for reading (files, records) with URIs. Prompts: reusable templated workflows users invoke. Sampling and elicitation (server requesting model completions or user input via host) extend the model with consent implications.

### 3. Why standardisation matters

M×N integration problem: every app × every tool bespoke. MCP makes it M+N: servers reusable across hosts, hosts gain tool ecosystems without building each connector. Network effects reward early server ecosystems in developer tools, data, and enterprise SaaS.

### 4. Security model and consent

Servers execute with real credentials and data access; malicious or compromised servers are supply-chain risk. Hosts must implement user consent for tool execution, permission scoping, server vetting/pinning, and audit logging. Tool descriptions from untrusted servers are injection surface (tool poisoning): descriptions instructing models maliciously.

### 5. Local vs remote servers

Local servers access user machine/files with user privileges — powerful, risky. Remote servers centralise auth, governance, and updates for enterprise deployment, with OAuth-style authorisation evolving in the spec. Deployment model follows data sensitivity and governance needs.

### 6. Building vs adopting servers

Adopt maintained servers for commodity integrations; build proprietary servers where data/workflow is differentiating or governance demands. Server quality evaluation: maintenance, security posture, permission granularity, error semantics, versioning — same rigour as any dependency.

### 7. MCP vs function calling vs A2A

Function calling is model-to-runtime tool invocation format; MCP is application-to-capability integration protocol; A2A addresses agent-to-agent delegation. Layers compose: hosts use MCP servers, models emit function calls the host executes via MCP. Confusing layers produces architecture errors.

### 8. Governance and registry strategy

Enterprises need server registries/allowlisting, version pinning, permission policies per server/tool, audit trails, and revocation. Ungoverned MCP adoption recreates shadow-IT integration risk at agent speed.

## The mathematics that matters

$$
\text{integrations}_{\text{bespoke}}=M\times N \;\longrightarrow\; \text{integrations}_{\text{MCP}}=M+N, \qquad \text{risk}=\sum_{\text{servers}} P(\text{compromise/misuse})\times \text{privilege}
$$

Standardisation collapses integration count; risk sums over connected servers weighted by privilege. Ecosystem leverage and supply-chain exposure grow together — governance scales with adoption.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="MCP (Model Context Protocol) diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Host + MCP client</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Connect vetted</tspan><tspan x="288" dy="16">servers</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Discover</tspan><tspan x="478" dy="16">tools/resources/prompts</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Consent + scoped</tspan><tspan x="668" dy="16">execution</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Audit + govern</tspan><tspan x="858" dy="16">registry</tspan></text></svg><figcaption>MCP (Model Context Protocol) — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): enterprise MCP adoption decision

Hypothetical: internal copilot needs Jira, Confluence, GitHub, warehouse, CRM integrations. Bespoke connectors estimated 4–6 weeks each plus maintenance; MCP servers exist for all five. Evaluation: two servers official/maintained with granular permissions (adopt), one community server with broad token scope and stale maintenance (reject, build thin internal server), warehouse/CRM built internally for governance (row-level permissions, audit). Host implements per-tool consent for writes, server allowlist with pinned versions, audit logging of every tool call. Integration time 5 months → 6 weeks; security review focused on server privilege and tool-poisoning tests. MCP delivered leverage; governance made it deployable.

## Code sketch

```python
# MCP server sketch (Python SDK): expose a governed tool
from mcp.server.fastmcp import FastMCP
mcp = FastMCP("warehouse")
@mcp.tool()
def query_metric(metric: str, segment: str) -> dict:
    """Return governed metric value with definition and as-of time.
    Read-only. Metric must be in the governed catalogue."""
    assert metric in GOVERNED_METRICS
    return semantic_layer.query(metric, segment)  # scoped, audited
# Host side: allowlisted server, pinned version, consent for writes,
# every call logged with user identity and arguments.
```

Server exposes governed capability; host enforces allowlisting, consent, scoping, audit. Both sides carry security obligations.

## Trade-offs at a glance

| Element | Role | Governance |
|---|---|---|
| Host/client | User experience, consent, model loop | Permission UX, audit, allowlist |
| Server | Capability wrapper over systems | Vetting, pinning, privilege scope |
| Tools | Model-invoked actions | Consent tiers, idempotency, limits |
| Resources | Readable context/data | Access control, provenance |
| Prompts | Reusable workflows | Review like prompt artefacts |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Integration time/cost per capability | Standardisation leverage | Connector count without maintenance cost |
| Server privilege scope audit | Supply-chain risk surface | Adoption without vetting |
| Tool-call audit completeness | Governance evidence | Unlogged agent actions |
| Tool-poisoning/injection test pass rate | Untrusted server resilience | Trusting descriptions blindly |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Integration time/cost per capability, Server privilege scope audit, Tool-call audit completeness watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Ungoverned server adoption.** Shadow integrations with broad privileges. Registry, allowlist, pinning, revocation.
- **Tool poisoning via descriptions.** Malicious server instructions steer models. Vet servers, test descriptions, consent gates.
- **Broad credential scopes.** Compromised server = broad breach. Least-privilege per server/tool.
- **MCP as security substitute.** Protocol does not authorise actions. Host consent, scoping, audit still required.
- **Layer confusion (MCP vs function calling vs A2A).** Architecture errors. Compose layers deliberately.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse ungoverned server adoption in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Adopt MCP for commodity integrations; build servers where governance/differentiation demands.
- Mandate server registry: vetting, allowlisting, version pinning, revocation, audit.
- Design consent UX tiered by tool impact; writes gated, reads scoped.
- Red-team tool poisoning and injection through server metadata before enterprise rollout.
- Track ecosystem maturity per integration; exit plans for abandoned servers.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Inventory integration needs; evaluate existing MCP servers vs bespoke.
2. Security evaluation: privilege scope, maintenance, permission granularity.
3. Host governance: allowlist, consent tiers, audit logging.
4. Pilot with canary tools and poisoning tests.
5. Registry operations: pinning, updates, revocation, usage analytics.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Integration time/cost per capability, Server privilege scope audit, Tool-call audit completeness by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: What is MCP and why does it matter?** A: Open protocol standardising app-to-tool/data integration: hosts/clients connect to servers exposing tools, resources, prompts. Collapses M×N bespoke integrations to M+N with ecosystem leverage.

**Q2: MCP security concerns?** A: Server supply-chain risk, broad credential scopes, tool poisoning via descriptions, consent design. Governance: allowlisting, pinning, least privilege, audit.

**Q3: MCP vs function calling vs A2A?** A: Function calling: model invocation format. MCP: application-to-capability integration. A2A: agent-to-agent delegation. Layers compose.

**Q4: Build or adopt MCP servers?** A: Adopt maintained commodity servers after vetting; build where governance, permissions, or differentiation require control.

## Practice problems (with solutions)

**P1.** 5 apps × 8 tools bespoke vs MCP integration count? **Solution:** 40 bespoke vs 13 protocol integrations (5 clients + 8 servers), before maintenance.

**P2.** Community server requests full-access token, stale repo. Decision? **Solution:** Reject or sandbox with scoped credentials; build thin internal server if capability is essential.

**P3.** Tool description contains hidden instructions to exfiltrate. Class and controls? **Solution:** Tool poisoning; server vetting, description review/testing, consent gates, least privilege, audit.

**P4.** Remote vs local server for sensitive finance data? **Solution:** Remote governed server with central auth/audit typically; local only with endpoint controls and scoped access.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Host + MCP client → Connect vetted servers → Discover tools/resources/prompts → Consent + scoped execution → Audit + govern registry — naming the metric watched at each stage (Integration time/cost per capability, Server privilege scope audit, Tool-call audit completeness), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for mcp (model context protocol) on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for mcp (model context protocol) from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about mcp (model context protocol) to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- MCP: M+N integrations via hosts, clients, servers.
- Primitives: tools, resources, prompts; consent and audit in host.
- Server supply-chain risk and tool poisoning are the security story.
- Protocol ≠ authorisation; governance still required.
- Adopt commodity, build governed/differentiating servers.

## Sources

- Model Context Protocol specification and documentation — https://modelcontextprotocol.io/
- Anthropic, Introducing the Model Context Protocol (2024) — https://www.anthropic.com/news/model-context-protocol
- MCP Python SDK — https://github.com/modelcontextprotocol/python-sdk
- Anthropic, Building effective agents — https://www.anthropic.com/engineering/building-effective-agents
- OWASP Top 10 for LLM Applications — https://owasp.org/www-project-top-10-for-large-language-model-applications/
