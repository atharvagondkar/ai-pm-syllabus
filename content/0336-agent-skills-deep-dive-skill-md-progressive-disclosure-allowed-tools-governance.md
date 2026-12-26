---
title: Agent Skills deep dive: SKILL.md, progressive disclosure, allowed-tools, governance
group: Latest — Dec 2026 update
order: 336
---

# Agent Skills deep dive: SKILL.md, progressive disclosure, allowed-tools, governance

Agent Skills are packaged units of procedural knowledge — a folder containing a `SKILL.md` file with YAML frontmatter (name, description, optionally allowed tools) plus optional scripts, references and assets — that an agent loads on demand. The defining mechanic is **progressive disclosure**: at startup the agent sees only each skill's name and description; when a task matches, it loads the full instructions; referenced files and scripts are read or executed only when needed. A skill teaches *how* to do a class of task (expense-report formatting, database migration runbook, brand-voice writing) in a portable, versionable artefact.

**Version check (December 2026).** Open Agent Skills format at agentskills.io: name and description required, optional license, compatibility, metadata and experimental allowed-tools; body recommended under 5,000 tokens and 500 lines; metadata loads at about 100 tokens per skill.

Agent interoperability stopped being a slideware topic when MCP moved to a stateless core in the 2026-07-28 specification, A2A reached a stable 1.0 in March 2026, AG-UI froze a 1.0 event specification in September 2026, and Agent Skills became an open format. The product question is no longer whether to speak a protocol, but which boundary each protocol owns, what version you pin, how identity and consent travel across it, and what you do when the other side upgrades, deprecates or misbehaves. Version discipline is now a PM deliverable, not an engineering footnote.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Agent Skills deep dive: SKILL.md, progressive disclosure, allowed-tools, governance flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Author skill</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Review + eval</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Publish</tspan><tspan x="395" dy="15">catalogue</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Monitor</tspan><tspan x="550" dy="15">triggers</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Split Agent Skills governance: SKILL.md structure, progressive disclosure, allowed-tools and lifecycle management. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

A skill is a well-organised binder on a shelf. The spine label (description) tells the agent the binder exists and when to pull it. Opening it reveals the procedure; appendices and calculators (references and scripts) stay closed until the step that needs them. Compare stuffing every procedure into the system prompt: the desk disappears under paper, attention dilutes, and updating one procedure means reissuing the whole pile. Progressive disclosure keeps context lean while making expertise discoverable.

Draw the boundary before you draw the boxes. Ask who owns identity, who can initiate, who holds state, who can refuse, and what evidence crosses the wire. Protocols differ mainly in their answers to those five questions: a tool protocol assumes a host in charge, a peer-agent protocol assumes opaque counterparties, and a user-interaction protocol assumes a human watching and intervening. If your diagram cannot show the trust boundary and the state owner, it is not yet an architecture.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### SKILL.md structure

Frontmatter for triggering and governance, body for procedure, references for depth, scripts for determinism, assets for templates. One level of reference depth keeps loading predictable.

### Progressive disclosure economics

Metadata always loaded, body on trigger, files on demand. Library size taxes every session; curation is context management.

### Allowed-tools scoping

Per-skill tool permissions as least-privilege policy. A documentation skill needs no network; a deployment skill needs approvals.

### Authoring quality

Descriptions with trigger keywords and negative cues, procedures with checks and escalation, examples and edge cases. Eval trigger precision and task lift per skill.

### Review and supply chain

Scripts are code: provenance, scanning, pinning, sandboxing. Community skills enter through the same gate as dependencies.

### Lifecycle

Ownership, versioning, usage analytics, deprecation and conflict resolution between overlapping skills.

## 3. How it works, formally

Discovery: the harness lists installed skills' metadata — roughly tens of tokens each — in context. Activation: the model (or a router) matches task intent to a description and loads the body, typically hundreds to a few thousand tokens. Execution: instructions may direct the agent to run bundled scripts (deterministic code for calculations, file transforms) or read reference files. `allowed-tools` in frontmatter can scope which tools the skill may use, a least-privilege control. Governance layers on top: signing/provenance, version pinning, per-skill evals, approval for third-party skills, and telemetry on activation and success.

```
context cost approx N_skills x metadata_tokens
             + sum over activated skills (body + references actually read)
vs monolithic prompt approx sum of ALL procedure bodies, every turn

skill ROI = (success_with - success_without) x task volume
            - (context + maintenance + review cost)
```

Description quality is the routing layer: a vague description ("helps with documents") causes false activations and missed activations alike. Treat descriptions like search ads — specific triggers, explicit non-goals. Scripts inside skills shift work from probabilistic generation to deterministic execution, which is where reliability gains usually come from: the model decides *when*, code decides *exactly how*.

The quantitative core can be written compactly:

$$
\text{Skill value} = \Delta\text{task success} \times \text{trigger precision} - \text{context and risk cost}
$$

A skill that triggers wrongly taxes every task it interrupts; a skill with no measured lift is context rent. Evaluate skills like ranking features: precision, recall, downstream success and cost.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Operate skills like a product catalogue, not a shared drive. Each published skill needs an owner, a changelog, activation telemetry and a deprecation path, because agents will keep invoking whatever remains installed. Review descriptions whenever activation precision drops; a description that was accurate for one model generation may over-trigger on the next. For enterprise rollout, stage skills by team with allowlists, and scan bundled scripts with the same static analysis applied to application code. A useful health metric is the share of installed skills activated in the last 90 days — a long tail of dormant skills is governance debt, not capability.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a finance team ships a "quarterly-close" skill. Metadata: 60 tokens. Body: 1,800 tokens of checklist and judgement rules. References: chart-of-accounts mapping (read only for reclassification steps); script: a reconciliation calculator. Across a hypothetical 300 close tasks/quarter, activation precision is 96%, task success rises from 71% to 88% versus prompt-only, and average context per task falls because the other 40 installed skills contribute only metadata. A bad update to the mapping reference is caught by the skill's eval suite (25 golden tasks) before rollout, and version pinning lets two subsidiaries stay on the prior version during their audit.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: catalogue grows to 180 skills; metadata alone costs about 18,000 tokens per session and wrong-trigger rate reaches 14%. Tiering into 45 core skills plus on-demand team packs, tightening descriptions and adding negative trigger evals cuts metadata to 4,500 tokens and wrong triggers to 5% (teaching numbers). Governance paid for itself in context and quality.

## 5. Code and artefacts

```yaml
---
name: incident-postmortem
description: Draft an incident postmortem from timeline, traces
  and tickets. Use after incidents or when asked for a postmortem.
  Not for status updates during an active incident.
allowed-tools: [read_traces, read_tickets, write_doc]
metadata: {version: "2.1.0", owner: sre, review: "2026-11"}
---
# Procedure
1. Build timeline from traces; cite sources.
2. Separate detection, mitigation, root cause.
3. Action items with owners and dates; no blame language.
```

Negative trigger cue, allowed-tools scoping and ownership metadata in frontmatter; procedure with quality rules in body. Eval suite includes postmortem tasks, near-miss status-update tasks that must not trigger, and output rubric checks.

## 6. Options, comparisons and trade-offs

| Mechanism | Loads when | Context cost | Determinism | Governance |
|---|---|---|---|---|
| System prompt blob | Every turn | Highest | Low | One owner, slow change |
| RAG over docs | Retrieved per query | Medium | Low | Corpus controls |
| MCP tool | Called by model | Schema only | High (code) | Server permissions |
| Skill | Task matches description | Metadata until activated | Mixed: prose + scripts | Versioning, signing, evals |
| Fine-tuning | Baked into weights | Zero | Medium | Hard to update/audit |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Instruction injection via skills:** an untrusted skill is untrusted instructions with tool access; marketplace skills need review, signing and sandboxing like code.
- **Description collisions:** two skills claim the same trigger; activation becomes a coin flip. Namespace and sharpen triggers.
- **Stale procedures:** the skill encodes last year's policy; without owners and expiry/review dates it confidently teaches wrong steps.
- **Over-scoped allowed-tools:** a formatting skill with shell and network access is a breach waiting for a prompt.
- **Skill sprawl:** hundreds of near-duplicate skills from different teams; discovery quality and maintenance collapse.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Run the catalogue as a product: intake, security review, eval gates, analytics and retirement. Decide official versus team versus community tiers and communicate installation as code adoption.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Trigger precision and recall | Selection quality | Negative cases in every eval suite |
| Task lift per skill | Value proof | Retire zero-lift skills |
| Metadata tokens per session | Context rent | Tier library loading |
| Script incidents and review coverage | Supply-chain safety | Unreviewed scripts blocked |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: track spec-version mix, conformance results and deprecation deadlines monthly; contract-test every integration against the pinned revision in CI; and rehearse migration or revocation before you need it. Protocol ecosystems move on published schedules — MCP on a six-month train toward 2027-03-30, A2A and AG-UI on their own cadences — so calendar the reviews instead of discovering breaking changes from partner incidents.

Decision checklist for this topic:

- Verify trigger precision and recall — selection quality; enforce: negative cases in every eval suite.
- Verify task lift per skill — value proof; enforce: retire zero-lift skills.
- Verify metadata tokens per session — context rent; enforce: tier library loading.
- Verify script incidents and review coverage — supply-chain safety; enforce: unreviewed scripts blocked.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Skills governance at enterprise scale?**

Model answer: Catalogue tiers, owner and version per skill, security review of scripts, allowed-tools policy, trigger and task evals, usage analytics and deprecation. Treat skills as software assets.

Follow-up to expect: Shadow skills? Provide fast official path or teams will route around governance.

**Q2. Description engineering: what matters?**

Model answer: What it does, when to use it, user keywords and explicit not-for cues, tested with positive and negative trigger sets. Description edits are ranking changes requiring evals.

Follow-up to expect: Length? Within 1,024 characters; precision beats keyword stuffing.

### Rapid-fire follow-ups

**Q: Skill versus MCP tool — when each?** A: Tools provide capability (call this API); skills provide procedure (how to accomplish this outcome, possibly using several tools). They compose: skills orchestrate, tools execute.

**Q: How do you evaluate a skill?** A: Golden tasks with and without the skill, measuring success, steps, cost and activation precision/recall; gate releases on no regression.

**Q: How do you govern third-party skills in an enterprise?** A: Allowlist publishers, signature verification, allowed-tools review, sandboxed script execution, version pinning and audit logs of activation.

**Q: Why progressive disclosure rather than loading everything?** A: Context is a scarce, quality-affecting resource; metadata-first keeps dozens of skills available at near-zero marginal cost.

## 10. Practice problems with solutions

**Problem 1.** Two skills overlap and conflict. Resolution?

Solution: Merge, scope by context, or precedence rules with trigger evals proving behaviour.

**Problem 2.** Skill body 12,000 tokens. Restructure?

Solution: References on demand, scripts for determinism, lean procedure body.

**Problem 3.** Community skill with network script. Gate?

Solution: Provenance, code review, sandbox, egress policy, evals before allow-listing.

## 11. Cheat sheet

- Skill = SKILL.md (metadata + procedure) + optional scripts/references/assets.
- Progressive disclosure: metadata always, body on activation, references on demand.
- Description is the router — write triggers and non-goals precisely.
- allowed-tools = least privilege; untrusted skill = untrusted code + instructions.
- Per-skill evals, versioning and owners, or skills rot silently.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (SKILL.md structure, Progressive disclosure economics, Allowed-tools scoping, Authoring quality, Review and supply chain, Lifecycle); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Agent Skills specification: [https://agentskills.io/specification](https://agentskills.io/specification)
- Anthropic, Equipping Agents for the Real World with Agent Skills: [https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
- Anthropic, Agent Skills documentation: [https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
