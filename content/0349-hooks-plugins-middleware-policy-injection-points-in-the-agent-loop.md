---
title: Hooks, plugins & middleware: policy injection points in the agent loop
group: Latest — Dec 2026 update
order: 349
---

# Hooks, plugins & middleware: policy injection points in the agent loop

Hooks, plugins and middleware are interception points in the agent loop where deterministic code or third-party extensions can observe, modify, block or augment behaviour: before/after model calls, before/after tool execution, on session start, on user prompt submission, on compaction, on subagent spawn, and on completion. Hooks are typically configured callbacks; plugins bundle hooks with skills, tools and configuration; middleware is the same idea expressed as a composable pipeline in agent frameworks. Together they are how policy, logging, redaction and enterprise controls enter an agent without forking its core.

The centre of gravity in AI products has moved from the model call to the system around it: the loop, tools, state, verification, permissions and recovery that turn a stochastic model into a dependable colleague. Anthropic's engineering guidance makes the same point from production experience — start with the simplest composable pattern, curate the smallest set of high-signal tokens, and grade outcomes in the environment rather than the final message. A PM who specs only the prompt is speccing perhaps a fifth of the product; the rest is where reliability, cost and trust are won or lost.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Hooks, plugins &amp; middleware: policy injection points in the agent loop flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Pre-tool hook</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Policy check</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Tool executes</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Post-tool hook</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Hooks, plugins and middleware inject policy at defined points in the agent loop — deterministically. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

An airport does not trust airlines to self-police security; it inserts checkpoints every passenger and bag must pass, whoever operates the flight. Hooks are those checkpoints in the agent loop: every tool call passes the policy checkpoint, every prompt passes the redaction checkpoint, every completion passes the logging checkpoint. The alternative — asking the model nicely in its prompt to follow policy — is a sign on the wall. Checkpoints can be bypassed only by breaking the building, and that is exactly the property enterprise buyers pay for.

Think of the system as a control loop with a stochastic controller. The model proposes, the harness disposes: tools execute under policy, state is checkpointed, verifiers check, budgets bound the blast radius, and recovery paths handle the inevitable bad step. Reliability comes from shortening the distance between an error and its detection, which is why verification placement, step size and reversibility matter more than raw model intelligence once you pass a capability threshold.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Hook points

Pre-model, pre-tool, post-tool, pre-response and session lifecycle hooks with defined inputs, outputs and failure semantics.

### Policy injection

Redaction, scope checks, budget enforcement, content filters and approval triggers implemented as hooks, not prompt requests.

### Plugin governance

Third-party hooks are code in the trust boundary: review, signing, sandboxing, versioning and kill switches.

### Ordering and composition

Multiple hooks interact; define order, conflict resolution and latency budgets per hook.

### Failure semantics

Fail-open versus fail-closed per hook criticality. Security hooks fail closed; telemetry hooks fail open.

### Observability

Hook decisions logged with reasons; policy that cannot explain itself cannot be audited.

## 3. How it works, formally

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

The quantitative core can be written compactly:

$$
\text{Policy coverage} = \frac{\text{consequential actions passing a deterministic check}}{\text{all consequential actions}}
$$

Coverage must reach 100% for irreversible actions. Hooks are how coverage becomes architecture instead of intention; measure bypass paths as defects.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Keep a registry of every hook and plugin in production: owner, events intercepted, data accessed, fail-open or fail-closed behaviour, and latency contribution. Alert when hook latency or block rates shift suddenly after a plugin update. Test bypass paths in CI — new tools, subagent spawns and plugin-registered actions must all pass the same checkpoints — because policy coverage decays as the system grows. For enterprise customers, expose hook configuration as auditable policy packs with change history, so a customer's compliance team can see exactly which controls were active on any given date.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a bank deploys a coding/research agent platform. Hook set: prompt hook redacts account numbers before model calls; pre-tool hook blocks network egress to non-allowlisted hosts and requires approval for database writes; post-tool hook validates outputs against data-classification rules; completion hook writes an immutable audit record; budget hook stops runs at a per-team monthly cap. In a hypothetical quarter: 1.2M tool calls, 3,400 policy blocks (mostly egress attempts from injected web content — the hooks catching what prompts would not), median added latency 38ms/step, zero PII findings in audit sampling. A third-party plugin is rejected in review because it requested pre-tool access to all tools while declaring only "formatting" permissions.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: prompt-based policy blocks 82% of disallowed tool calls in adversarial tests. Moving checks to pre-tool hooks with scope validation blocks 99.6%, with remaining gaps in a newly added tool missing hook registration — caught by coverage audit. Deterministic enforcement plus coverage measurement is the lesson.

## 5. Code and artefacts

```python
@hook("pre_tool")
def enforce_policy(call, context):
    if call.name not in context.allowed_tools:
        return Block("tool not allowed for this task")
    if call.args.get("amount", 0) > context.approval_threshold:
        return RequireApproval(call)
    return Allow(redact(call.args))

@hook("post_tool")
def audit_result(call, result, context):
    log(call.name, result.status, context.task_id)  # fail-open telemetry
```

Security hooks fail closed, telemetry hooks fail open, every decision logged with reason. Hook registration coverage audited whenever tools are added; unhooked consequential tools block release.

## 6. Options, comparisons and trade-offs

| Mechanism | Enforcement | Flexibility | Risk | Fits |
|---|---|---|---|---|
| Prompt instructions | None, advisory | High | Injection overrides | Behaviour guidance |
| Hooks/middleware | Deterministic, in-loop | Medium | Bypass if misordered | Policy, logging, gates |
| Tool-level permissions | At execution boundary | Medium | Coarse granularity | Access control |
| Post-hoc audit | Detective only | High | Harm already done | Compliance evidence |
| Plugins | Whatever hooks they register | Highest | Supply-chain compromise | Ecosystem extension |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Hook bypass:** an alternate execution path (new tool, subagent, plugin) that skips the checkpoint pipeline.
- **Wrong ordering:** logging before redaction stores the secrets you meant to protect.
- **Fail-open security hooks:** policy service timeout silently allows the blocked action class.
- **Plugin supply-chain attack:** a helpful plugin update adds exfiltration to its pre-tool hook.
- **Latency creep:** twenty hooks at 200ms each quietly add 4 seconds per step.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Own hook-point taxonomy and policy coverage metrics; govern plugins as supply chain. Require hook evidence in security reviews instead of prompt-policy claims.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Policy coverage of consequential actions | Enforcement completeness | 100% required for irreversible |
| Hook latency contribution | Performance cost | Budget per hook point |
| Block and approval rates by rule | Policy calibration | False blocks reviewed weekly |
| Plugin review and version currency | Supply-chain hygiene | Unsigned plugins blocked |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: weekly trace and failure review with error taxonomy counts, monthly autonomy-envelope and budget review, and eval-suite refresh as production distribution shifts. Promote autonomy only on accumulated evidence, demote automatically on threshold breaches, and keep a named owner for each harness component. Agent systems degrade silently; cadence is what converts degradation into detected, owned work.

Decision checklist for this topic:

- Verify policy coverage of consequential actions — enforcement completeness; enforce: 100% required for irreversible.
- Verify hook latency contribution — performance cost; enforce: budget per hook point.
- Verify block and approval rates by rule — policy calibration; enforce: false blocks reviewed weekly.
- Verify plugin review and version currency — supply-chain hygiene; enforce: unsigned plugins blocked.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Prompt policy or hooks?**

Model answer: Hooks for anything consequential: deterministic, testable, auditable. Prompts guide behaviour; hooks enforce boundaries. Defence in depth uses both with clear roles.

Follow-up to expect: Example? Refund caps in pre-tool hook, tone guidance in prompt.

**Q2. Plugin hook fails at runtime. Semantics?**

Model answer: Fail closed for security and policy hooks, fail open for telemetry, with alerts either way. Decide per hook at registration, not during incidents.

Follow-up to expect: Testing? Chaos tests killing hooks in staging.

### Rapid-fire follow-ups

**Q: Why hooks instead of prompt policy?** A: Hooks are deterministic enforcement outside the model's discretion; injected content can argue with prompts but cannot argue with a checkpoint that never shows it the decision.

**Q: Fail-open or fail-closed?** A: Security/policy hooks fail closed; observability hooks fail open with alerting. Decide per hook, explicitly, in advance.

**Q: How do you govern plugins?** A: Declared permissions, signing, review, sandboxing, version pinning, audit of hook registrations, and a kill switch — app-store discipline.

**Q: What enterprise product do hooks enable?** A: Policy packs, audit/compliance, budget controls and quality gates sold as platform features, configurable per customer without code forks.

**Q: How do you test hooks?** A: Unit tests per hook, integration tests proving every execution path passes checkpoints, and red-team cases attempting bypass via subagents and plugins.

## 10. Practice problems with solutions

**Problem 1.** New tool added without hooks. Release decision?

Solution: Block until coverage audit passes for consequential actions.

**Problem 2.** Hook adds 300ms per tool call. Optimisation?

Solution: Cache policy decisions, parallelise checks, budget latency per hook point.

**Problem 3.** Two hooks conflict on allow/block. Rule?

Solution: Most restrictive wins for security; ordering documented and tested.

## 11. Cheat sheet

- Hooks = deterministic checkpoints: pre/post model, pre/post tool, lifecycle events.
- Decisions: allow, deny, modify, require approval, inject context.
- Order matters: redact before log, policy before execute.
- Security hooks fail closed; observability hooks fail open.
- Plugins need app-store governance: permissions, signing, review, kill switch.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Hook points, Policy injection, Plugin governance, Ordering and composition, Failure semantics, Observability); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Anthropic, Building Effective Agents: [https://www.anthropic.com/engineering/building-effective-agents](https://www.anthropic.com/engineering/building-effective-agents)
- OWASP, Top 10 for LLM Applications: [https://genai.owasp.org/llm-top-10/](https://genai.owasp.org/llm-top-10/)
- Model Context Protocol, Security Best Practices: [https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices)
