---
title: Agent Skills deep dive: SKILL.md, progressive disclosure, allowed-tools, governance
group: Latest — Dec 2026 update
order: 336
---
# Agent Skills deep dive: SKILL.md, progressive disclosure, allowed-tools, governance

## Definition

Agent Skills are packaged units of procedural knowledge — a folder containing a `SKILL.md` file with YAML frontmatter (name, description, optionally allowed tools) plus optional scripts, references and assets — that an agent loads on demand. The defining mechanic is **progressive disclosure**: at startup the agent sees only each skill's name and description; when a task matches, it loads the full instructions; referenced files and scripts are read or executed only when needed. A skill teaches *how* to do a class of task (expense-report formatting, database migration runbook, brand-voice writing) in a portable, versionable artefact.

## Intuition

A skill is a well-organised binder on a shelf. The spine label (description) tells the agent the binder exists and when to pull it. Opening it reveals the procedure; appendices and calculators (references and scripts) stay closed until the step that needs them. Compare stuffing every procedure into the system prompt: the desk disappears under paper, attention dilutes, and updating one procedure means reissuing the whole pile. Progressive disclosure keeps context lean while making expertise discoverable.

## Diagram

```text
catalogue: name+description (~100 tokens/skill)
        |  match
        v
SKILL.md body (<5k tokens) --> scripts/references/assets on demand
  allowed-tools: experimental, pre-approved tool list
```

Primary source: Agent Skills specification (allowed-tools is experimental), https://agentskills.io/specification

## How it works / Formal theory

Discovery: the harness lists installed skills' metadata — roughly tens of tokens each — in context. Activation: the model (or a router) matches task intent to a description and loads the body, typically hundreds to a few thousand tokens. Execution: instructions may direct the agent to run bundled scripts (deterministic code for calculations, file transforms) or read reference files. `allowed-tools` in frontmatter can scope which tools the skill may use, a least-privilege control. Governance layers on top: signing/provenance, version pinning, per-skill evals, approval for third-party skills, and telemetry on activation and success.

```
context cost approx N_skills x metadata_tokens
             + sum over activated skills (body + references actually read)
vs monolithic prompt approx sum of ALL procedure bodies, every turn

skill ROI = (success_with - success_without) x task volume
            - (context + maintenance + review cost)
```

Description quality is the routing layer: a vague description ("helps with documents") causes false activations and missed activations alike. Treat descriptions like search ads — specific triggers, explicit non-goals. Scripts inside skills shift work from probabilistic generation to deterministic execution, which is where reliability gains usually come from: the model decides *when*, code decides *exactly how*.

## Worked example

Hypothetical: a finance team ships a "quarterly-close" skill. Metadata: 60 tokens. Body: 1,800 tokens of checklist and judgement rules. References: chart-of-accounts mapping (read only for reclassification steps); script: a reconciliation calculator. Across a hypothetical 300 close tasks/quarter, activation precision is 96%, task success rises from 71% to 88% versus prompt-only, and average context per task falls because the other 40 installed skills contribute only metadata. A bad update to the mapping reference is caught by the skill's eval suite (25 golden tasks) before rollout, and version pinning lets two subsidiaries stay on the prior version during their audit.

## Comparisons & trade-offs

| Mechanism | Loads when | Context cost | Determinism | Governance |
|---|---|---|---|---|
| System prompt blob | Every turn | Highest | Low | One owner, slow change |
| RAG over docs | Retrieved per query | Medium | Low | Corpus controls |
| MCP tool | Called by model | Schema only | High (code) | Server permissions |
| Skill | Task matches description | Metadata until activated | Mixed: prose + scripts | Versioning, signing, evals |
| Fine-tuning | Baked into weights | Zero | Medium | Hard to update/audit |

## Failure modes & traps

- **Instruction injection via skills:** an untrusted skill is untrusted instructions with tool access; marketplace skills need review, signing and sandboxing like code.
- **Description collisions:** two skills claim the same trigger; activation becomes a coin flip. Namespace and sharpen triggers.
- **Stale procedures:** the skill encodes last year's policy; without owners and expiry/review dates it confidently teaches wrong steps.
- **Over-scoped allowed-tools:** a formatting skill with shell and network access is a breach waiting for a prompt.
- **Skill sprawl:** hundreds of near-duplicate skills from different teams; discovery quality and maintenance collapse.

## Interview follow-ups

**Q: Skill versus MCP tool — when each?** A: Tools provide capability (call this API); skills provide procedure (how to accomplish this outcome, possibly using several tools). They compose: skills orchestrate, tools execute.

**Q: How do you evaluate a skill?** A: Golden tasks with and without the skill, measuring success, steps, cost and activation precision/recall; gate releases on no regression.

**Q: How do you govern third-party skills in an enterprise?** A: Allowlist publishers, signature verification, allowed-tools review, sandboxed script execution, version pinning and audit logs of activation.

**Q: Why progressive disclosure rather than loading everything?** A: Context is a scarce, quality-affecting resource; metadata-first keeps dozens of skills available at near-zero marginal cost.

## Operating notes

Operate skills like a product catalogue, not a shared drive. Each published skill needs an owner, a changelog, activation telemetry and a deprecation path, because agents will keep invoking whatever remains installed. Review descriptions whenever activation precision drops; a description that was accurate for one model generation may over-trigger on the next. For enterprise rollout, stage skills by team with allowlists, and scan bundled scripts with the same static analysis applied to application code. A useful health metric is the share of installed skills activated in the last 90 days — a long tail of dormant skills is governance debt, not capability.

## Cheat sheet

- Skill = SKILL.md (metadata + procedure) + optional scripts/references/assets.
- Progressive disclosure: metadata always, body on activation, references on demand.
- Description is the router — write triggers and non-goals precisely.
- allowed-tools = least privilege; untrusted skill = untrusted code + instructions.
- Per-skill evals, versioning and owners, or skills rot silently.
