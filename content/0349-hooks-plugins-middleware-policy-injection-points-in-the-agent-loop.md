---
title: Hooks, plugins & middleware: policy injection points in the agent loop
group: Latest — Dec 2026 update
order: 349
---
# Hooks, plugins & middleware: policy injection points in the agent loop

## Definition

Hooks, plugins and middleware are interception points in the agent loop where deterministic code or third-party extensions can observe, modify, block or augment behaviour: before/after model calls, before/after tool execution, on session start, on user prompt submission, on compaction, on subagent spawn, and on completion. Hooks are typically configured callbacks; plugins bundle hooks with skills, tools and configuration; middleware is the same idea expressed as a composable pipeline in agent frameworks. Together they are how policy, logging, redaction and enterprise controls enter an agent without forking its core.

## Intuition

An airport does not trust airlines to self-police security; it inserts checkpoints every passenger and bag must pass, whoever operates the flight. Hooks are those checkpoints in the agent loop: every tool call passes the policy checkpoint, every prompt passes the redaction checkpoint, every completion passes the logging checkpoint. The alternative — asking the model nicely in its prompt to follow policy — is a sign on the wall. Checkpoints can be bypassed only by breaking the building, and that is exactly the property enterprise buyers pay for.

## Diagram

```text
agent loop: plan -> tool -> observe -> respond
               ^       ^        ^          ^
             hooks / plugins / middleware inject policy at each point
```

## How it works / Formal theory

A hook receives structured event data (tool name, arguments, user, session, policy context) and returns a decision: allow, deny with reason, modify arguments, require approval, or inject context. Ordering matters — middleware pipelines execute in sequence, so redaction before logging prevents secrets reaching logs, and policy before execution prevents the action rather than apologising after. Hooks should be deterministic, fast and fail-closed for security policies (a crashed policy hook blocks the action) but fail-open for observability (a crashed logger should not stop work) — a per-hook product decision.

```
loop: prompt -> [hooks] -> model -> [hooks] -> tool call
      -> [pre-tool hooks: policy/approval/redaction]
      -> execute -> [post-tool hooks: validate/log/transform]
      -> model ... -> [completion hooks]
hook latency budget: sum of hook times per step << model latency
policy coverage = action classes with enforcing hooks / all action classes
```

Product surfaces built on hooks: enterprise policy packs (block PII egress, enforce approval above spend limits), audit and compliance logging, cost controls (budget hooks that downgrade models or stop runs), quality gates (lint/test hooks after code edits), and plugin ecosystems where third parties extend behaviour. Ecosystem governance mirrors app stores: signing, permission declarations (which events, which data), review, versioning and kill switches — because a plugin with pre-tool hooks sees every action and can alter them.

## Worked example

Hypothetical: a bank deploys a coding/research agent platform. Hook set: prompt hook redacts account numbers before model calls; pre-tool hook blocks network egress to non-allowlisted hosts and requires approval for database writes; post-tool hook validates outputs against data-classification rules; completion hook writes an immutable audit record; budget hook stops runs at a per-team monthly cap. In a hypothetical quarter: 1.2M tool calls, 3,400 policy blocks (mostly egress attempts from injected web content — the hooks catching what prompts would not), median added latency 38ms/step, zero PII findings in audit sampling. A third-party plugin is rejected in review because it requested pre-tool access to all tools while declaring only "formatting" permissions.

## Comparisons & trade-offs

| Mechanism | Enforcement | Flexibility | Risk | Fits |
|---|---|---|---|---|
| Prompt instructions | None, advisory | High | Injection overrides | Behaviour guidance |
| Hooks/middleware | Deterministic, in-loop | Medium | Bypass if misordered | Policy, logging, gates |
| Tool-level permissions | At execution boundary | Medium | Coarse granularity | Access control |
| Post-hoc audit | Detective only | High | Harm already done | Compliance evidence |
| Plugins | Whatever hooks they register | Highest | Supply-chain compromise | Ecosystem extension |

## Failure modes & traps

- **Hook bypass:** an alternate execution path (new tool, subagent, plugin) that skips the checkpoint pipeline.
- **Wrong ordering:** logging before redaction stores the secrets you meant to protect.
- **Fail-open security hooks:** policy service timeout silently allows the blocked action class.
- **Plugin supply-chain attack:** a helpful plugin update adds exfiltration to its pre-tool hook.
- **Latency creep:** twenty hooks at 200ms each quietly add 4 seconds per step.

## Interview follow-ups

**Q: Why hooks instead of prompt policy?** A: Hooks are deterministic enforcement outside the model's discretion; injected content can argue with prompts but cannot argue with a checkpoint that never shows it the decision.

**Q: Fail-open or fail-closed?** A: Security/policy hooks fail closed; observability hooks fail open with alerting. Decide per hook, explicitly, in advance.

**Q: How do you govern plugins?** A: Declared permissions, signing, review, sandboxing, version pinning, audit of hook registrations, and a kill switch — app-store discipline.

**Q: What enterprise product do hooks enable?** A: Policy packs, audit/compliance, budget controls and quality gates sold as platform features, configurable per customer without code forks.

**Q: How do you test hooks?** A: Unit tests per hook, integration tests proving every execution path passes checkpoints, and red-team cases attempting bypass via subagents and plugins.

## Operating notes

Keep a registry of every hook and plugin in production: owner, events intercepted, data accessed, fail-open or fail-closed behaviour, and latency contribution. Alert when hook latency or block rates shift suddenly after a plugin update. Test bypass paths in CI — new tools, subagent spawns and plugin-registered actions must all pass the same checkpoints — because policy coverage decays as the system grows. For enterprise customers, expose hook configuration as auditable policy packs with change history, so a customer's compliance team can see exactly which controls were active on any given date.

## Cheat sheet

- Hooks = deterministic checkpoints: pre/post model, pre/post tool, lifecycle events.
- Decisions: allow, deny, modify, require approval, inject context.
- Order matters: redact before log, policy before execute.
- Security hooks fail closed; observability hooks fail open.
- Plugins need app-store governance: permissions, signing, review, kill switch.
