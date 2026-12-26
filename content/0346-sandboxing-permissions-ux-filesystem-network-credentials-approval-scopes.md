---
title: Sandboxing & permissions UX: filesystem, network, credentials, approval scopes
group: Latest — Dec 2026 update
order: 346
---
# Sandboxing & permissions UX: filesystem, network, credentials, approval scopes

## Definition

Sandboxing and permissions UX is the design of where an agent may act and what it must ask before acting: filesystem boundaries (which directories, read vs write), network access (which hosts, egress rules), credential handling (scoped, short-lived, never pasted into context), and approval scopes (per-action, per-session, per-category, with expiry). It resolves the central tension of agents — usefulness requires real access, safety requires bounded access — as a product surface users understand and control, not merely an infrastructure setting.

## Intuition

You would not give a new contractor your house keys, bank login and a blank cheque because the job is "fix things". You would agree rooms they may enter, tools they may use, a spending limit, and which decisions need a phone call. Agents deserve the same graduated trust, with one advantage: their boundaries can be enforced mechanically and logged completely. The UX challenge is making boundaries legible without interrogating the user forty times a task — approval fatigue is itself a security failure, because tired users approve anything.

## Diagram

```text
agent --> sandbox (filesystem / network / credentials scoped)
              |  approval prompt for out-of-scope actions
              v
        allowed action executes; everything else blocked+logged
```

## How it works / Formal theory

Defence in depth, each layer assuming the others fail. **Isolation:** run agent code/tools in containers/VMs with no ambient access to host files or internal network. **Least privilege:** per-task credentials scoped to specific resources and actions, short-lived, minted by a broker so secrets never enter model context. **Policy engine:** deterministic rules evaluated before tool execution — allow, deny, or require approval — based on action type, target, cost and reversibility. **Approval UX:** previews/dry-runs showing exact diffs or charges, scope choices ("once", "this session", "always for this folder"), and undo where possible. **Audit:** every action, approval and denial logged with identity and scope.

```
risk(action) approx irreversibility x blast radius x data sensitivity
approve if risk > threshold(user, task tier); else proceed with logging + undo
approval fatigue: P(careful review) falls as approvals per task rises;
  budget approvals like latency — spend them on high-risk actions
blocked-action rate = policy denials / attempted actions
```

A crucial distinction is proposal versus authority: the model *proposes* actions; the harness/policy *authorises* them. Prompt instructions like "never delete files" are proposals to itself; a filesystem mounted read-only is authority. Design approval scopes so common safe patterns can be granted once (write within project folder) while dangerous ones always interrupt (network egress to new hosts, credential use, payments). Defaults should start restrictive and earn relaxation through demonstrated reliability and user choice, per workspace or customer.

## Worked example

Hypothetical: a coding agent for enterprise teams. Sandbox: per-task container, repo mounted read-write, rest of filesystem invisible, network egress allowlisted to package registries, credentials brokered per tool call with 5-minute expiry. Approvals: file edits inside the repo proceed with diffs shown; shell commands outside an allowlist, any network call to a new host, and pushes to protected branches require approval with preview. Hypothetical metrics after rollout: median approvals per task 1.8 (down from 11 in the naive design), approval override/deny rate 4% (users actually reading), blocked-action rate 0.6%, zero credential exposures, and task completion up because users stopped abandoning mid-approval-storm. Security and usability improved together once approvals were spent only where risk lived.

## Comparisons & trade-offs

| Control | Protects against | User friction | Weakness |
|---|---|---|---|
| Prompt-only rules | Accidental misbehaviour | None | Injection ignores prompts |
| Sandbox isolation | Host/data compromise | Setup complexity | Escape bugs, performance |
| Scoped credentials | Credential theft/misuse | Broker complexity | Scope design errors |
| Policy engine | Dangerous action classes | Occasional blocks | Rule maintenance |
| Per-action approval | Anything user catches | High fatigue | Rubber-stamping |
| Undo/versioning | Reversible mistakes | Storage | Useless for sent/paid actions |

## Failure modes & traps

- **Approval fatigue:** forty prompts a task; the forty-first, destructive one gets clicked through.
- **Secrets in context:** API keys pasted into prompts leak into logs, traces and model outputs.
- **Over-broad scopes:** "always allow shell" granted once, exploited by injected instructions forever.
- **Sandbox theatre:** isolated container with the whole home directory mounted and unrestricted egress.
- **No dry-run:** approval prompt says "run migration?" without showing what changes; consent without information.

## Interview follow-ups

**Q: Design permissions for a high-stakes long-running agent.** A: Isolated sandbox, brokered short-lived scoped credentials, policy engine classifying actions by reversibility and blast radius, approvals with previews only above a risk threshold, full audit, undo where possible.

**Q: How do you fight approval fatigue?** A: Budget approvals, batch low-risk actions under scoped grants with expiry, auto-allow reversible in-boundary work with logging, reserve interrupts for irreversible/costly actions.

**Q: Where do credentials live?** A: In a broker/vault outside model context; tools receive scoped tokens at execution time; the model never sees raw secrets.

**Q: Prompt rules versus enforcement?** A: Prompts guide behaviour; only harness/policy/sandbox enforce it. Assume injected content will argue with prompts and win sometimes.

**Q: What metrics show permissions UX is healthy?** A: Approvals per task, deny rate, blocked-action rate, incident rate, task completion, and time-to-approve distribution.

## Operating notes

Measure permission friction as carefully as security. Funnel analysis from approval requested to approved, denied, or abandoned, segmented by action class, shows where scopes are miscalibrated. Review denied actions monthly: frequent denials of the same class mean users are telling you the boundary is wrong, in one direction or the other. Test the sandbox adversarially on a schedule — prompt-injection attempts to exfiltrate files, reach metadata endpoints, or misuse brokered credentials — and treat every success as a severity-rated bug. Publish a plain-language permissions summary for enterprise admins; trust in the boundary is a sales feature, not only a control.

## Cheat sheet

- Model proposes, harness authorises; prompts are not enforcement.
- Sandbox + least-privilege scoped credentials + policy engine + audit.
- Spend approvals on irreversible, costly, sensitive actions; preview before consent.
- Scope grants: once / session / category, always with expiry and revocation.
- Secrets never enter model context; broker them at tool execution.
