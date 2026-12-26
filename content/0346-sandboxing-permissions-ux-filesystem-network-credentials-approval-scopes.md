---
title: Sandboxing & permissions UX: filesystem, network, credentials, approval scopes
group: Latest — Dec 2026 update
order: 346
---

# Sandboxing & permissions UX: filesystem, network, credentials, approval scopes

Sandboxing and permissions UX is the design of where an agent may act and what it must ask before acting: filesystem boundaries (which directories, read vs write), network access (which hosts, egress rules), credential handling (scoped, short-lived, never pasted into context), and approval scopes (per-action, per-session, per-category, with expiry). It resolves the central tension of agents — usefulness requires real access, safety requires bounded access — as a product surface users understand and control, not merely an infrastructure setting.

The centre of gravity in AI products has moved from the model call to the system around it: the loop, tools, state, verification, permissions and recovery that turn a stochastic model into a dependable colleague. Anthropic's engineering guidance makes the same point from production experience — start with the simplest composable pattern, curate the smallest set of high-signal tokens, and grade outcomes in the environment rather than the final message. A PM who specs only the prompt is speccing perhaps a fifth of the product; the rest is where reliability, cost and trust are won or lost.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Sandboxing &amp; permissions UX: filesystem, network, credentials, approval scopes flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Scope</tspan><tspan x="85" dy="15">permissions</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Sandbox</tspan><tspan x="240" dy="15">execution</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Approve</tspan><tspan x="395" dy="15">elevation</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Audit actions</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Sandboxing and permissions UX bound what agents can touch: filesystem, network, credentials and approval scopes. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

You would not give a new contractor your house keys, bank login and a blank cheque because the job is "fix things". You would agree rooms they may enter, tools they may use, a spending limit, and which decisions need a phone call. Agents deserve the same graduated trust, with one advantage: their boundaries can be enforced mechanically and logged completely. The UX challenge is making boundaries legible without interrogating the user forty times a task — approval fatigue is itself a security failure, because tired users approve anything.

Think of the system as a control loop with a stochastic controller. The model proposes, the harness disposes: tools execute under policy, state is checkpointed, verifiers check, budgets bound the blast radius, and recovery paths handle the inevitable bad step. Reliability comes from shortening the distance between an error and its detection, which is why verification placement, step size and reversibility matter more than raw model intelligence once you pass a capability threshold.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Filesystem scoping

Workspace-only access, read versus write regions, protected paths. Agents should not browse home directories by default.

### Network egress

Allow-listed destinations, no arbitrary internet for consequential agents, exfiltration monitoring.

### Credential handling

Scoped, short-lived, audience-bound credentials injected by harness, never pasted into prompts or logs.

### Approval scopes

Approve once, for session, for task class or never — with expiry and revocation. Scope choices are security UX.

### Sandbox technology

Containers, VMs, restricted runtimes and browser isolation matched to risk tier and performance needs.

### Permission UX

Show action, target, consequence and scope duration in plain language; batch low-risk approvals, never train rubber-stamping.

## 3. How it works, formally

Defence in depth, each layer assuming the others fail. **Isolation:** run agent code/tools in containers/VMs with no ambient access to host files or internal network. **Least privilege:** per-task credentials scoped to specific resources and actions, short-lived, minted by a broker so secrets never enter model context. **Policy engine:** deterministic rules evaluated before tool execution — allow, deny, or require approval — based on action type, target, cost and reversibility. **Approval UX:** previews/dry-runs showing exact diffs or charges, scope choices ("once", "this session", "always for this folder"), and undo where possible. **Audit:** every action, approval and denial logged with identity and scope.

```
risk(action) approx irreversibility x blast radius x data sensitivity
approve if risk > threshold(user, task tier); else proceed with logging + undo
approval fatigue: P(careful review) falls as approvals per task rises;
  budget approvals like latency — spend them on high-risk actions
blocked-action rate = policy denials / attempted actions
```

A crucial distinction is proposal versus authority: the model *proposes* actions; the harness/policy *authorises* them. Prompt instructions like "never delete files" are proposals to itself; a filesystem mounted read-only is authority. Design approval scopes so common safe patterns can be granted once (write within project folder) while dangerous ones always interrupt (network egress to new hosts, credential use, payments). Defaults should start restrictive and earn relaxation through demonstrated reliability and user choice, per workspace or customer.

The quantitative core can be written compactly:

$$
\text{Exposure} = \text{reachable data} \times \text{write power} \times \text{egress} \times \text{credential lifetime}
$$

Shrink every factor: narrow data reach, read-mostly defaults, allow-listed egress, short-lived scoped credentials. Approval UX then guards the residual consequential actions instead of everything.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Measure permission friction as carefully as security. Funnel analysis from approval requested to approved, denied, or abandoned, segmented by action class, shows where scopes are miscalibrated. Review denied actions monthly: frequent denials of the same class mean users are telling you the boundary is wrong, in one direction or the other. Test the sandbox adversarially on a schedule — prompt-injection attempts to exfiltrate files, reach metadata endpoints, or misuse brokered credentials — and treat every success as a severity-rated bug. Publish a plain-language permissions summary for enterprise admins; trust in the boundary is a sales feature, not only a control.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a coding agent for enterprise teams. Sandbox: per-task container, repo mounted read-write, rest of filesystem invisible, network egress allowlisted to package registries, credentials brokered per tool call with 5-minute expiry. Approvals: file edits inside the repo proceed with diffs shown; shell commands outside an allowlist, any network call to a new host, and pushes to protected branches require approval with preview. Hypothetical metrics after rollout: median approvals per task 1.8 (down from 11 in the naive design), approval override/deny rate 4% (users actually reading), blocked-action rate 0.6%, zero credential exposures, and task completion up because users stopped abandoning mid-approval-storm. Security and usability improved together once approvals were spent only where risk lived.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: coding agent with full filesystem and network access triggers security rejection. Scoped design — workspace write, dependency-registry egress only, short-lived repo credentials, approval for pushes — passes review and cuts approval prompts from 31 to 4 per task (teaching numbers). Least privilege improved both security and usability.

## 5. Code and artefacts

```yaml
sandbox_policy:
  filesystem: {read: [workspace], write: [workspace/src, workspace/tests]}
  network: {egress_allowlist: [registry.npmjs.org, pypi.org]}
  credentials: {scope: repo_push, ttl_minutes: 15, inject: harness}
  approvals:
    - {action: git_push, scope: per_task}
    - {action: dependency_add, scope: per_package}
  audit: {log_actions: true, redact_secrets: true}
```

Policy as configuration reviewed by security and product together. Approval scopes per task or package balance friction against blast radius; permanent broad approvals should expire and re-justify.

## 6. Options, comparisons and trade-offs

| Control | Protects against | User friction | Weakness |
|---|---|---|---|
| Prompt-only rules | Accidental misbehaviour | None | Injection ignores prompts |
| Sandbox isolation | Host/data compromise | Setup complexity | Escape bugs, performance |
| Scoped credentials | Credential theft/misuse | Broker complexity | Scope design errors |
| Policy engine | Dangerous action classes | Occasional blocks | Rule maintenance |
| Per-action approval | Anything user catches | High fatigue | Rubber-stamping |
| Undo/versioning | Reversible mistakes | Storage | Useless for sent/paid actions |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Approval fatigue:** forty prompts a task; the forty-first, destructive one gets clicked through.
- **Secrets in context:** API keys pasted into prompts leak into logs, traces and model outputs.
- **Over-broad scopes:** "always allow shell" granted once, exploited by injected instructions forever.
- **Sandbox theatre:** isolated container with the whole home directory mounted and unrestricted egress.
- **No dry-run:** approval prompt says "run migration?" without showing what changes; consent without information.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Design permission tiers with security, measure approval burden and override behaviour, and market sandboxing as enterprise trust evidence. Default narrow; elevation is a designed moment, not a settings page.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Approval prompts per task | Friction burden | Too many trains rubber-stamping |
| Scope excess vs usage | Least privilege reality | Unused write access revoked |
| Egress violations blocked | Exfiltration defence | Alert and investigate patterns |
| Override and denial rates | Gate calibration | Audit approved consequential actions |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: weekly trace and failure review with error taxonomy counts, monthly autonomy-envelope and budget review, and eval-suite refresh as production distribution shifts. Promote autonomy only on accumulated evidence, demote automatically on threshold breaches, and keep a named owner for each harness component. Agent systems degrade silently; cadence is what converts degradation into detected, owned work.

Decision checklist for this topic:

- Verify approval prompts per task — friction burden; enforce: too many trains rubber-stamping.
- Verify scope excess vs usage — least privilege reality; enforce: unused write access revoked.
- Verify egress violations blocked — exfiltration defence; enforce: alert and investigate patterns.
- Verify override and denial rates — gate calibration; enforce: audit approved consequential actions.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Users approve everything instantly. Redesign?**

Model answer: Fewer, more meaningful approvals: batch low-risk, show consequences, scope durations, audit outcomes and auto-approve proven-safe classes within envelope.

Follow-up to expect: Risk? Approval theatre creates liability without protection.

**Q2. Agent needs internet research plus code execution. Sandbox design?**

Model answer: Separate capabilities: browsing with egress controls and content treated as untrusted, execution sandboxed without credentials, approval for writes and pushes.

Follow-up to expect: Injection path? Web content instructing code execution; policy boundary between them.

### Rapid-fire follow-ups

**Q: Design permissions for a high-stakes long-running agent.** A: Isolated sandbox, brokered short-lived scoped credentials, policy engine classifying actions by reversibility and blast radius, approvals with previews only above a risk threshold, full audit, undo where possible.

**Q: How do you fight approval fatigue?** A: Budget approvals, batch low-risk actions under scoped grants with expiry, auto-allow reversible in-boundary work with logging, reserve interrupts for irreversible/costly actions.

**Q: Where do credentials live?** A: In a broker/vault outside model context; tools receive scoped tokens at execution time; the model never sees raw secrets.

**Q: Prompt rules versus enforcement?** A: Prompts guide behaviour; only harness/policy/sandbox enforce it. Assume injected content will argue with prompts and win sometimes.

**Q: What metrics show permissions UX is healthy?** A: Approvals per task, deny rate, blocked-action rate, incident rate, task completion, and time-to-approve distribution.

## 10. Practice problems with solutions

**Problem 1.** Credential TTL 30 days for agent. Fix?

Solution: Short-lived scoped tokens injected by harness, rotated, audience-bound.

**Problem 2.** Write access to entire repo including CI config. Risk?

Solution: Supply-chain compromise path; protect sensitive paths, approval for CI changes.

**Problem 3.** Egress open to any host. Controls?

Solution: Allow-list, proxy logging, exfiltration anomaly alerts.

## 11. Cheat sheet

- Model proposes, harness authorises; prompts are not enforcement.
- Sandbox + least-privilege scoped credentials + policy engine + audit.
- Spend approvals on irreversible, costly, sensitive actions; preview before consent.
- Scope grants: once / session / category, always with expiry and revocation.
- Secrets never enter model context; broker them at tool execution.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Filesystem scoping, Network egress, Credential handling, Approval scopes, Sandbox technology, Permission UX); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Anthropic, How We Contain Claude Across Products: [https://www.anthropic.com/engineering/how-we-contain-claude](https://www.anthropic.com/engineering/how-we-contain-claude)
- OWASP, Top 10 for LLM Applications: [https://genai.owasp.org/llm-top-10/](https://genai.owasp.org/llm-top-10/)
- Model Context Protocol, Security Best Practices: [https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices)
