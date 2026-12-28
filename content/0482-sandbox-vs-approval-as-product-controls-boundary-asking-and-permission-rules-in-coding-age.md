---
title: 'Sandbox vs approval as product controls: boundary, asking, and permission rules in coding agents'
group: Latest — Dec 2026 update
order: 482
---
# Sandbox vs approval as product controls: boundary, asking, and permission rules in coding agents

> L7. Agent harness, context & memory deep dive (2026)

## Definition

A sandbox is a boundary: the set of files, network destinations and system resources an agent process can physically touch, ideally enforced by the operating system rather than by the agent's own code. An approval policy is a different control: it decides when a human is asked before an action proceeds. A permission rule (allow / ask / deny) is a third control, usually evaluated in-process by the harness before a tool runs. The product error this lesson exists to prevent is selling these three as one knob called 'safety'. Approving every command still loses a secrets file inside the boundary; a tight sandbox needs almost no approvals because the worst case is bounded. Orlando Agostinho's Codex explainer makes the distinction crisply — sandbox sets the boundary, approval decides when it asks before crossing — and Christophe Paka's vocabulary post adds that the sandbox blocks regardless of the human's answer. As a PM, your artefact is not the mechanism; it is the default configuration, the escalation semantics, and the metric that proves users are neither rubber-stamping nor blocked.

> Evidence note: built from public LinkedIn posts paraphrased 2026-12-29; post/study claims are author-reported, vendor defaults change fast — re-verify against primary docs.

## Intuition

Think of a building. The sandbox is the walls and locked rooms: what exists for the agent at all. Permission rules are the house rules posted inside: never open the safe, always knock before the server room. Approval is the knock itself — a moment where a human spends attention. Each control fails differently. Walls fail by being drawn around the wrong rooms (workspace-write that quietly includes credential stores). House rules fail by being prose the model can talk itself around, or patterns that miss a path variant. Knocks fail by fatigue: ask often enough and the human approves reflexively, at which point approval is theatre with latency. Good product design therefore spends human attention only where the boundary cannot be drawn tighter and the action is irreversible or outward-facing — network egress, pushes, deletes, spending — and makes everything inside the boundary flow without interruption. Network is an independent axis: workspace-write without network is a local risk; with network it is an exfiltration channel, and one-off escalation must not become standing permission.

## How it works / Formal framework

- **Draw the boundary first (sandbox).** Workspace-write default; credential/home/system paths outside or read-denied. State it in user language ('edit this repo, no SSH keys, no network'), not flag names.
- **Layer permission rules inside it.** Allow/ask/deny per tool/pattern: deny .env/key reads, ask for destructive/outward actions, allow routine reads/tests. Rules are harness code; instruction files request, hooks enforce.
- **Spend approvals sparingly.** Prompts carry exact command/diff/destination and scoped allow-once/pattern/deny choices. Measure approve rate and decision time; near-100% approval means noise, not control.
- **Treat escalation as a loan, not a gift.** One-off escalation expires with the action/session; standing widening needs a findable, revocable settings change with audit entry.
- **Make the safe path the fast path.** Painful secure defaults drive users to permissive mode permanently; rising full-access share is a product defect signal.

The quantitative spine of the decision is:

$$\text{residual risk}\approx P(\text{bad action proposed})\times P(\text{not blocked}\mid\text{boundary, rules})\times P(\text{approved}\mid\text{asked})\times\text{blast radius}$$

Fatigue drives the approval term toward 1, deleting that layer. Keep every term measurably below 1: boundaries shrink blast radius, deny rules block known-bad, rare approvals stay real.

## Diagram

```text
Model proposes action
        |
        v
Permission rules: allow / ask / deny
        |
        v
Approval prompt (only if ask)
        |
        v
Sandbox boundary enforces reach
        |
        v
Execute + audit trail
```

## Worked example

Hypothetical worked example (illustrative numbers only). A coding-agent product defaults to asking before every shell command. Telemetry shows 214 approvals per active user per week, a 99.2% approve rate and median decision time of 0.8 seconds — the human layer is already gone, but the friction remains. Worse, a red-team exercise reads a .env file inside the workspace without any prompt, because reads were auto-allowed and the boundary included it. The redesign inverts the emphasis: sandbox becomes workspace-write with secrets paths denied at the boundary, network off by default, deny rules for credential patterns, auto-allow for reads/tests/builds inside the boundary, and approvals reserved for network egress, pushes, deletes and writes outside the workspace. Approvals fall to roughly 9 per user per week, approve rate to 87% with a 6-second median decision — evidence the prompt now carries information. Ship rule, pre-committed: task success down at most 2 points, secrets reads blocked at the boundary, full-access share falling.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Ask before everything | Feels safe, simple to explain | Approval fatigue; boundary still wide; secrets readable | Demos and first-run trust |
| Sandbox-tight, approve rarely | Fast flow, bounded worst case, meaningful prompts | Boundary engineering per OS; edge cases need escalation UX | Default for coding agents |
| Permission rules only, no sandbox | Portable, no OS dependency | In-process checks; shell escapes and path tricks bypass | Constrained environments, defence-in-depth layer |
| Full access / YOLO mode | Zero friction | Blast radius is the user's whole machine and credentials | Disposable VMs/containers only |

## Failure modes & traps

- Calling approval a security boundary. Approval is an attention control; the sandbox is the boundary. Conflating them in docs or sales material creates the exact incident this lesson describes.
- One-off escalation that persists. 'Allow network this once' becoming a standing setting converts a moment of trust into permanent exposure.
- Deny rules written as prompt prose. 'Never read .env' in an instruction file is a request the model may miss under injection; enforcement belongs in harness code or the sandbox.
- Measuring prompts shown instead of approve rate and decision time — the fatigue signal is invisible in volume metrics.
- Network bundled into a general 'full access' toggle instead of its own axis with its own default and audit.

## Interview follow-ups

**1. Your agent asks before every command yet still read a secrets file. Which layer failed?**
All three were misassigned: reads were auto-allowed (rules), the boundary included the secrets path (sandbox), and approval volume had trained reflexive yeses (attention). Redesign each layer separately and prove the block happens at the boundary, without a prompt.

**2. What default would you ship for an enterprise tier vs an indie tier?**
Same boundary architecture, different policy packs: enterprise gets managed settings users cannot widen, egress allowlists and audit export; indie gets the tight default with discoverable, revocable widening. Never sell a weaker boundary as a tier feature.

**3. How do you know approvals are working rather than theatre?**
Approve rate materially below 100%, decision times consistent with reading, deny/override events reviewed, and red-team prompts that a fatigued user would wave through caught by rules or boundary instead.

**4. A competitor ships 'autonomous mode' with no prompts. Your move?**
Compete on bounded autonomy: same flow inside a provable boundary, publish the boundary spec and red-team results, and make the competitor's blast radius the comparison — without claiming your approvals alone make you safe.

**5. Where does prompt injection fit in this control stack?**
Injection raises P(bad action proposed) toward 1, which is precisely why downstream terms must not depend on the model: boundary and deny rules assume the proposal is hostile and still contain it.

## Mastery check

- Explain sandbox, permission rules and approval as three independent controls, each with its own failure mode.
- Specify defaults, escalation expiry and audit for a coding agent, with network as its own axis.
- Define the fatigue metrics (approve rate, decision time, mode distribution) and their rollback thresholds.
- Defend the design when the model is fully prompt-injected: what still cannot happen, and why?

## Sources

- Orlando Agostinho, sandbox is not an approval (Codex) — https://www.linkedin.com/posts/oagostinho_a-sandbox-is-not-an-approval-one-sets-the-activity-7504821309399441408-XKFq
- Shailesh Zope, Claude Code single-request trace (.env deny rule, hooks enforce vs prose requests) — https://www.linkedin.com/posts/shailesh-zope-264a3076_claudecode-agenticai-harnessengineering-activity-7503188817290543104-bE6B
- Hamza Abili, OpenCode sandbox plugin and policy placement — https://www.linkedin.com/posts/hamzaabili_github-hamza-abiliopencode-sandbox-opencode-activity-7539606075746983937-Fezl
- Creator posts above are starting points, not authority: re-verify fast-changing vendor, protocol and pricing claims against primary documentation, and treat reported numbers as author claims until replicated.
