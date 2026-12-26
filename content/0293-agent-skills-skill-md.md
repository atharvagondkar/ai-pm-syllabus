---
title: Agent Skills (SKILL.md)
group: Latest — Dec 2026 update
order: 293
---
# Agent Skills (SKILL.md)

## Definition

Agent Skills are packaged, reusable instruction sets — commonly a SKILL.md file plus supporting resources — that teach an agent how to perform a specific task or follow a specific workflow. A skill typically contains a name and description for discovery, step-by-step instructions, examples, and optionally scripts or reference files, loaded into context only when relevant.

## Intuition

General models know a little about everything and your organisation's way of doing things not at all. Skills close that gap without fine-tuning: they encode the house method — how to write a decision memo, run an eval, review a dispute, format a regulatory report — as portable, versionable text. Progressive disclosure keeps context lean: the agent sees skill descriptions cheaply, and loads full instructions only when a task matches. For PMs, skills are how product judgement gets operationalised across many agent runs and many users.

## Diagram

```text
skill catalogue (name+description only, ~100 tokens each)
        |  task matches description?
        v
load full SKILL.md body --> follow instructions
        |  only if referenced
        v
scripts/ references/ assets/  (loaded on demand)
```

Primary source: Agent Skills specification, https://agentskills.io/specification

## How it works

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

## Worked example (hypothetical)

Hypothetical: a product team creates an "eval-design" skill for its internal agent. Description triggers on requests to evaluate AI features. Instructions: define the quality claim, construct a golden set with edge and adversarial slices, choose metrics and launch gates, specify labelling process and agreement checks, report results with failure clusters. Examples include a completed eval plan for a support-drafting feature and an anti-pattern plan with vanity metrics. A template file standardises output format. Measured hypothetically across twenty eval plans before and after: plans including adversarial slices rise from 25% to 90%, reviewer-rated completeness from 3.1 to 4.4 of 5, drafting time down by a third. The skill encoded senior practice once and applied it everywhere — the PM leverage is obvious, and so is the governance need when the practice evolves.

## Comparisons & trade-offs

| Mechanism | Strength | Weakness |
| --- | --- | --- |
| System prompt | Always present, simple | Context cost, one-size-fits-all |
| Skills (progressive disclosure) | Modular, reusable, versionable | Triggering accuracy, governance |
| Fine-tuning | Behaviour baked in | Costly to update, opaque |
| Retrieval over documents | Current knowledge | No workflow enforcement |
| Hard-coded workflow | Deterministic, auditable | Rigid, engineering-heavy |

Trade-off: flexibility versus control. Skills guide probabilistically — the agent may deviate — so safety-critical steps still need harness enforcement: permissions, validation, approval gates. Skills shape judgement; the harness bounds action. Products that confuse the two discover the difference in incidents.

## Failure modes & traps

- **Vague descriptions** causing missed triggers or false triggering on unrelated tasks.
- **Bloated skills** that consume context and dilute instruction following.
- **Stale skills** encoding superseded practice, applied confidently.
- **Ungoverned third-party skills** carrying malicious or reckless instructions.
- **No evaluation:** skills shipped on intuition, never measured against baseline.
- **Skill conflicts:** overlapping skills with contradictory instructions.
- **Safety by instruction:** relying on skill text to prevent actions the harness should block.

## Interview follow-ups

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

## Applying it

Skill libraries also benefit from ownership metadata: author, reviewer, last-verified date, and the evaluation that justifies the skill's existence. When practice changes, owners update or retire their skills on a schedule rather than leaving stale instructions in circulation. Search and discovery matter as libraries grow — duplicate skills with divergent instructions are a predictable failure, prevented by a registry with clear naming and deprecation paths that agents and humans both respect.

## Cheat sheet

- Skill = trigger description + workflow + examples + resources, loaded on demand.
- Progressive disclosure keeps context lean; description quality drives triggering.
- Encode repeated, judgement-heavy workflows; measure outcome lift.
- Governance: review, version, provenance, permissions, retirement.
- Skills shape judgement; harness bounds action — never confuse them.
- Write for a model reader: explicit steps, criteria, examples, anti-patterns.
