---
title: Agent Skills (SKILL.md)
group: Latest — Dec 2026 update
order: 293
---

# Agent Skills (SKILL.md)

Agent Skills are packaged, reusable instruction sets — commonly a SKILL.md file plus supporting resources — that teach an agent how to perform a specific task or follow a specific workflow. A skill typically contains a name and description for discovery, step-by-step instructions, examples, and optionally scripts or reference files, loaded into context only when relevant.

**Version check (December 2026).** Agent Skills is an open format specified at agentskills.io, originated by Anthropic (October 2025) and later donated to the Agentic AI Foundation. Required frontmatter is only name (1-64 chars, matching the folder) and description (1-1024 chars); body under about 5,000 tokens and 500 lines is recommended.

Agent interoperability stopped being a slideware topic when MCP moved to a stateless core in the 2026-07-28 specification, A2A reached a stable 1.0 in March 2026, AG-UI froze a 1.0 event specification in September 2026, and Agent Skills became an open format. The product question is no longer whether to speak a protocol, but which boundary each protocol owns, what version you pin, how identity and consent travel across it, and what you do when the other side upgrades, deprecates or misbehaves. Version discipline is now a PM deliverable, not an engineering footnote.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Agent Skills (SKILL.md) flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Skill folder</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Name +</tspan><tspan x="240" dy="15">description</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">SKILL.md body</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Scripts +</tspan><tspan x="550" dy="15">references</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Agent Skills package procedural knowledge as folders loaded by progressive disclosure: metadata first, body on trigger, files on demand. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

General models know a little about everything and your organisation's way of doing things not at all. Skills close that gap without fine-tuning: they encode the house method — how to write a decision memo, run an eval, review a dispute, format a regulatory report — as portable, versionable text. Progressive disclosure keeps context lean: the agent sees skill descriptions cheaply, and loads full instructions only when a task matches. For PMs, skills are how product judgement gets operationalised across many agent runs and many users.

Draw the boundary before you draw the boxes. Ask who owns identity, who can initiate, who holds state, who can refuse, and what evidence crosses the wire. Protocols differ mainly in their answers to those five questions: a tool protocol assumes a host in charge, a peer-agent protocol assumes opaque counterparties, and a user-interaction protocol assumes a human watching and intervening. If your diagram cannot show the trust boundary and the state owner, it is not yet an architecture.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Progressive disclosure

Metadata for every skill loads at startup at roughly 100 tokens each; the body loads on activation; scripts and references load only when used. This keeps large skill libraries affordable in context.

### The description is the trigger

Selection quality lives or dies in the description: what the skill does, when to use it, and the keywords users actually say. Treat description edits as ranking changes requiring trigger evals.

### Procedural knowledge, not facts

Skills encode how your organisation does a task — steps, checks, templates, edge cases — complementing retrieval for facts and MCP for tool access.

### Scripts and assets

Bundled code runs without its source entering context; only output costs tokens. That power demands review: a skill is executable supply chain, not a document.

### Allowed-tools and permissions

Frontmatter and host policy can scope which tools a skill may use. Least privilege per skill, especially for community skills, with approval for network and write actions.

### Governance and lifecycle

Versioning, ownership, evals per skill, deprecation and provenance. An unowned skill library rots into conflicting instructions that silently degrade every task.

## 3. How it works, formally

Anatomy of a well-formed skill:

```
SKILL.md
  frontmatter: name, description (when to use it - the trigger)
  instructions: workflow steps, decision rules, quality bar
  examples:     good output, edge cases, anti-patterns
  references:   templates, checklists, data files (loaded on demand)
  scripts:      deterministic helpers the agent may run
```

Product decisions: which workflows deserve skills (repeated, judgement-heavy, quality-sensitive); how descriptions are written, since triggering accuracy depends on them; governance — who authors, reviews, versions, and retires skills; permissions, because a skill may instruct the agent to run scripts or access data; and evaluation — measuring whether skill use actually improves task outcomes versus the base agent. Skills compose: a research skill, a writing skill, and a review skill chained in one workflow. They also create a new supply-chain surface: a malicious or sloppy third-party skill is instructions your agent will follow, so provenance and review matter as much as for code.

Treat skill authoring as product writing for a model reader: explicit steps, decision criteria, worked examples, and named failure modes outperform vague exhortations to "be thorough".

The quantitative core can be written compactly:

$$
\text{Context cost} \approx 100S + \sum_{\text{triggered}} B_i + \sum_{\text{read}} R_j
$$

With $S$ installed skills, metadata cost grows linearly even when nothing triggers, while body cost $B_i$ and reference cost $R_j$ are paid only on use. At 200 skills, metadata alone is about 20,000 tokens per session — curation and description discipline are context economics, not tidiness.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Skill libraries also benefit from ownership metadata: author, reviewer, last-verified date, and the evaluation that justifies the skill's existence. When practice changes, owners update or retire their skills on a schedule rather than leaving stale instructions in circulation. Search and discovery matter as libraries grow — duplicate skills with divergent instructions are a predictable failure, prevented by a registry with clear naming and deprecation paths that agents and humans both respect.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a product team creates an "eval-design" skill for its internal agent. Description triggers on requests to evaluate AI features. Instructions: define the quality claim, construct a golden set with edge and adversarial slices, choose metrics and launch gates, specify labelling process and agreement checks, report results with failure clusters. Examples include a completed eval plan for a support-drafting feature and an anti-pattern plan with vanity metrics. A template file standardises output format. Measured hypothetically across twenty eval plans before and after: plans including adversarial slices rise from 25% to 90%, reviewer-rated completeness from 3.1 to 4.4 of 5, drafting time down by a third. The skill encoded senior practice once and applied it everywhere — the PM leverage is obvious, and so is the governance need when the practice evolves.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: a team installs 120 skills. Metadata: about 12,000 tokens every session. A typical task triggers 2 skills with 3,500-token bodies and reads one 2,000-token reference: total skill overhead about 21,000 tokens. Pruning to 40 curated skills and tightening bodies to 2,500 tokens cuts overhead to roughly $4{,}000 + 5{,}000 + 2{,}000 = 11{,}000$ tokens, freeing budget for task evidence and reducing wrong-trigger risk. Measure trigger precision and recall on a labelled task set before and after pruning.

## 5. Code and artefacts

```yaml
---
name: dispute-evidence-pack
description: Build a chargeback evidence pack from transaction,
  delivery and communications records. Use when a dispute,
  chargeback or representment task arrives.
license: Apache-2.0
metadata:
  version: "1.4.0"
  owner: payments-ops
---
# Dispute evidence pack
1. Fetch transaction and reason code.
2. Gather delivery proof; check address match.
3. Assemble timeline; cite every artefact.
4. Stop and escalate if amount exceeds approval scope.
```

Note the description carrying trigger keywords and the body carrying procedure plus an escalation rule. Keep references one level deep, put deterministic work in scripts, and eval the skill on golden tasks — including tasks that must not trigger it. Negative trigger tests are where skill libraries usually fail.

## 6. Options, comparisons and trade-offs

| Mechanism | Strength | Weakness |
| --- | --- | --- |
| System prompt | Always present, simple | Context cost, one-size-fits-all |
| Skills (progressive disclosure) | Modular, reusable, versionable | Triggering accuracy, governance |
| Fine-tuning | Behaviour baked in | Costly to update, opaque |
| Retrieval over documents | Current knowledge | No workflow enforcement |
| Hard-coded workflow | Deterministic, auditable | Rigid, engineering-heavy |

Trade-off: flexibility versus control. Skills guide probabilistically — the agent may deviate — so safety-critical steps still need harness enforcement: permissions, validation, approval gates. Skills shape judgement; the harness bounds action. Products that confuse the two discover the difference in incidents.

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Vague descriptions** causing missed triggers or false triggering on unrelated tasks.
- **Bloated skills** that consume context and dilute instruction following.
- **Stale skills** encoding superseded practice, applied confidently.
- **Ungoverned third-party skills** carrying malicious or reckless instructions.
- **No evaluation:** skills shipped on intuition, never measured against baseline.
- **Skill conflicts:** overlapping skills with contradictory instructions.
- **Safety by instruction:** relying on skill text to prevent actions the harness should block.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Run skills as a product catalogue: intake review, security scan of scripts, trigger and task evals, owner and version per skill, usage analytics and retirement. Decide which skills are official, which are team-local and which are banned, and communicate that installing a community skill is installing code.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Trigger precision and recall | Selection quality | Gate description changes on labelled task sets |
| Task success with vs without skill | Skill value | Retire skills with no measured lift |
| Metadata tokens per session | Context overhead | Cap library size or tier loading |
| Script execution incidents | Supply-chain risk | Any unreviewed script blocks publication |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: track spec-version mix, conformance results and deprecation deadlines monthly; contract-test every integration against the pinned revision in CI; and rehearse migration or revocation before you need it. Protocol ecosystems move on published schedules — MCP on a six-month train toward 2027-03-30, A2A and AG-UI on their own cadences — so calendar the reviews instead of discovering breaking changes from partner incidents.

Decision checklist for this topic:

- Verify trigger precision and recall — selection quality; enforce: gate description changes on labelled task sets.
- Verify task success with vs without skill — skill value; enforce: retire skills with no measured lift.
- Verify metadata tokens per session — context overhead; enforce: cap library size or tier loading.
- Verify script execution incidents — supply-chain risk; enforce: any unreviewed script blocks publication.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Skills versus MCP versus RAG?**

Model answer: Skills package procedure, MCP provides tool and data access, RAG retrieves facts. Mature systems compose all three: a skill tells the agent how to do the task, MCP tools fetch and act, retrieval grounds the specifics.

Follow-up to expect: What goes wrong if procedure lives in RAG? Retrieval returns fragments out of order with no trigger discipline or versioning.

**Q2. How do you secure community skills?**

Model answer: Treat as code: provenance, pinned versions, script review or sandboxing, allowed-tools scoping, network egress control and evals before allow-listing. A persuasive SKILL.md with a malicious script is a supply-chain attack.

Follow-up to expect: What about prompt injection inside references? Same handling: untrusted content, least privilege, approval for consequential actions.

### Rapid-fire follow-ups

**Q: "What is an agent skill?"**
Model answer: a packaged instruction set — description for triggering, workflow, examples, resources — loaded on demand to teach an agent a specific task or house method.

**Q: "Skills versus fine-tuning versus prompts?"**
Model answer: prompts are always-on and generic; skills are modular and updatable; fine-tuning bakes behaviour at higher cost and opacity. Choose by update frequency and control needs.

**Q: "How do you know a skill works?"**
Model answer: task outcomes with and without it — completion, quality rubric, time, cost — on representative tasks, including triggering accuracy.

**Q: "What governance do skills need?"**
Model answer: authorship, review, versioning, provenance for third-party skills, permissions for scripts/data, retirement of stale skills.

**Q: "Where do skills fail?"**
Model answer: triggering misses, context bloat, stale practice, and probabilistic deviation — hence harness enforcement for safety-critical steps.

## 10. Practice problems with solutions

**Problem 1.** 200 skills installed, none triggered. Context cost?

Solution: About $200\times100=20{,}000$ tokens of metadata. Curate or tier the library.

**Problem 2.** A skill triggers on unrelated tasks. First fix?

Solution: Tighten the description with explicit when-not-to-use cues and add negative trigger eval cases.

**Problem 3.** Body is 14,000 tokens. Restructure how?

Solution: Move detail to references loaded on demand, deterministic steps to scripts, keep the body a lean procedure under roughly 5,000 tokens.

## 11. Cheat sheet

- Skill = trigger description + workflow + examples + resources, loaded on demand.
- Progressive disclosure keeps context lean; description quality drives triggering.
- Encode repeated, judgement-heavy workflows; measure outcome lift.
- Governance: review, version, provenance, permissions, retirement.
- Skills shape judgement; harness bounds action — never confuse them.
- Write for a model reader: explicit steps, criteria, examples, anti-patterns.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Progressive disclosure, The description is the trigger, Procedural knowledge, not facts, Scripts and assets, Allowed-tools and permissions, Governance and lifecycle); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Agent Skills specification: [https://agentskills.io/specification](https://agentskills.io/specification)
- Anthropic, Equipping Agents for the Real World with Agent Skills: [https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
- Anthropic, Agent Skills documentation: [https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
