---
title: Coding agents changing PM work
group: Latest — Dec 2026 update
order: 297
---

# Coding agents changing PM work

A coding agent is a model plus a harness — file access, shell, test runner, browser, version control — that can plan, edit, execute and iterate on a codebase toward a stated goal, rather than merely completing the next line. For product managers the shift is not "engineers type faster." It is that the cost of producing a plausible implementation collapses, so the scarce inputs become a precise problem statement, acceptance criteria that can be checked automatically, and judgement about which of several generated solutions deserves to ship. Spec quality, prototyping velocity, review of generated work and build-versus-buy economics all move at once.

The centre of gravity in AI products has moved from the model call to the system around it: the loop, tools, state, verification, permissions and recovery that turn a stochastic model into a dependable colleague. Anthropic's engineering guidance makes the same point from production experience — start with the simplest composable pattern, curate the smallest set of high-signal tokens, and grade outcomes in the environment rather than the final message. A PM who specs only the prompt is speccing perhaps a fifth of the product; the rest is where reliability, cost and trust are won or lost.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Coding agents changing PM work flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Spec +</tspan><tspan x="85" dy="15">acceptance</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Coding agent</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Tests + review</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Ship + measure</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Coding agents move PM leverage upstream: spec quality, acceptance criteria and review discipline decide output quality. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

When implementation was expensive, a vague PRD was partly rescued by engineers asking questions over weeks. An agent fills ambiguity instantly and silently, producing working-looking software that encodes the wrong assumption at full speed. Think of the agent as an extremely fast, literal contractor with no product memory: it optimises exactly what the brief and tests reward. The PM's leverage therefore moves upstream (framing, constraints, examples, non-goals) and downstream (evals, diff review, rollout criteria), while the middle — writing boilerplate — is increasingly delegated.

Think of the system as a control loop with a stochastic controller. The model proposes, the harness disposes: tools execute under policy, state is checkpointed, verifiers check, budgets bound the blast radius, and recovery paths handle the inevitable bad step. Reliability comes from shortening the distance between an error and its detection, which is why verification placement, step size and reversibility matter more than raw model intelligence once you pass a capability threshold.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Spec quality as the bottleneck

Agents amplify the spec they are given. Ambiguous acceptance criteria produce confident, wrong, well-tested code. PMs now write for a tireless literal-minded implementer.

### Prototyping velocity

Disposable prototypes in hours change discovery: test real interactions instead of debating mockups, while labelling prototype code as non-production until hardened.

### Review and verification

Tests, type checks, linters, security scans and human review become the quality gate. The PM owns acceptance evidence, not line-by-line code inspection.

### Repository context

AGENTS.md-style instructions, architecture notes and examples shape agent behaviour across sessions. Curating repo context is product work with compounding returns.

### Backlog reshaping

Small well-specified tasks parallelise across agents; vague epics do not. Decomposition quality becomes a throughput lever PMs directly control.

### Risks: debt, security, IP

Generated code can import vulnerabilities, licence issues and architectural drift at machine speed. Guardrails, dependency policy and ownership rules must scale with output.

## 3. How it works, formally

A useful PM workflow has five artefacts. First, a task brief: user, job, scope, non-goals, data constraints, and examples of correct and incorrect behaviour. Second, executable acceptance criteria: unit/integration tests, eval cases, performance budgets, accessibility checks. Third, a prototype branch the agent produces, often several variants in parallel worktrees. Fourth, review: a human reads the diff for security, data handling and hidden scope creep, because tests only cover what was specified. Fifth, a decision record of what was accepted, rejected and why, which becomes context for the next task.

Throughput is bounded by review, not generation. A simple queueing view:

```
accepted_changes_per_week = min(generated_PRs, reviewer_hours / hours_per_review)
value = accepted_changes x avg_impact - rework_cost - incident_cost
```

If generation triples but review capacity is fixed, cycle time and defect escape rate rise. Metrics to own: lead time from brief to merged change, PR acceptance rate without major rewrite, escaped-defect rate, rework ratio (lines changed again within 30 days), cost per merged PR including model spend, and prototype-to-decision time. Build-versus-buy also shifts: internal tools, admin panels, migrations and one-off integrations that were previously bought or deferred become buildable in days, while anything requiring deep reliability, compliance or network effects remains a buy/partner candidate.

The quantitative core can be written compactly:

$$
\text{Throughput} \approx \frac{\text{accepted changes}}{\text{spec time} + \text{review time} + \text{rework time}}
$$

Coding agents compress implementation time, which moves the constraint to specification and review. Teams that measure only generated lines will drown in rework; teams that invest in acceptance criteria, test suites and review capacity convert agent speed into shipped value.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a payments team needs an internal dispute-triage dashboard. Previously estimated at six engineer-weeks, it was deferred. A PM writes a two-page brief with 14 acceptance tests (filter by scheme, export audit log, role-based access, p95 load under 2s on 100k rows). The agent produces three variants in one day; the team picks one, spends three days hardening auth and queries, and ships in week two. Model spend is a hypothetical USD 180; engineer time falls from 240 hours to about 40. The saving is real, but only because the brief specified audit and access rules up front — the first variant, generated from a one-line prompt, let any employee export cardholder data.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: a feature once took 5 days to build and 1 day to review. With agents, build falls to 0.5 days but vague specs push review plus rework to 3 days: cycle time 3.5 days. Investing 0.5 days in acceptance criteria and examples cuts rework to 1 day: total 2 days. The PM's half-day of spec work bought 1.5 days — the highest-leverage trade in the new workflow, and it compounds across parallel agents.

## 5. Code and artefacts

```markdown
# Task: export invoices as CSV
## Acceptance criteria
- [ ] Button on Invoices page exports current filter set
- [ ] Columns: id, date, amount, currency, status
- [ ] 10k rows export in under 5s; larger sets queue with email link
- [ ] Permission: finance role only; export logged to audit trail
## Out of scope: PDF export, scheduling
## Verify: run tests/export.spec.ts; attach sample CSV to PR
```

This is a spec an agent can execute and a reviewer can verify. Note explicit non-scope, performance and permission criteria, and named verification artefacts. PMs should maintain templates like this per work type and treat missing acceptance criteria as a defect in the task, not a detail for later.

## 6. Options, comparisons and trade-offs

| Mode | Speed | PM effort | Risk | Best for |
|---|---|---|---|---|
| Autocomplete | Moderate | Low | Low, human writes logic | Familiar code, small edits |
| Agent with brief + tests | High | High up front | Medium, review-bound | Prototypes, internal tools, migrations |
| Agent, prompt only | Very high | Minimal | High: silent wrong assumptions | Throwaway exploration only |
| Human-only build | Slow | Standard PRD | Lowest novelty risk | Core ledger, security-critical paths |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Prototype mistaken for product:** a generated demo lacks auth, observability, error handling and data retention; quoting its timeline for production misleads stakeholders.
- **Spec debt:** vague briefs produce confident, wrong software faster; ambiguity is now a defect multiplier.
- **Review collapse:** approving large diffs unread because "tests pass" — tests encode the same misunderstanding as the code.
- **Security leakage:** agents copy patterns from the repo, including hardcoded secrets or overly broad permissions.
- **Skill atrophy and ownership gaps:** nobody can explain or maintain generated subsystems.
- **Cost blindness:** parallel agents burning tokens on low-value variants; track cost per accepted change.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Reallocate your calendar: more spec and acceptance work, faster prototype-test cycles, explicit review capacity planning. Track accepted-change throughput, rework rate and escaped defects rather than agent activity. Set policy on prototype versus production code, dependency additions and security review before scale creates debt.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Accepted changes per week | Real throughput | Pair with escaped-defect rate |
| Rework rate after review | Spec quality | High rework means invest in acceptance criteria |
| Prototype-to-decision time | Discovery velocity | Label prototypes non-production by default |
| Escaped defects and security findings | Quality guardrail | Halt autonomy increases on regression |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: weekly trace and failure review with error taxonomy counts, monthly autonomy-envelope and budget review, and eval-suite refresh as production distribution shifts. Promote autonomy only on accumulated evidence, demote automatically on threshold breaches, and keep a named owner for each harness component. Agent systems degrade silently; cadence is what converts degradation into detected, owned work.

Decision checklist for this topic:

- Verify accepted changes per week — real throughput; enforce: pair with escaped-defect rate.
- Verify rework rate after review — spec quality; enforce: high rework means invest in acceptance criteria.
- Verify prototype-to-decision time — discovery velocity; enforce: label prototypes non-production by default.
- Verify escaped defects and security findings — quality guardrail; enforce: halt autonomy increases on regression.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. How does your PM job change with coding agents?**

Model answer: Upstream: sharper problem framing, acceptance criteria, decomposition and verification design; faster evidence from prototypes; less time waiting on implementation. Judgment about what to build becomes scarcer and more valuable than describing how.

Follow-up to expect: What do you stop doing? Writing implementation detail that agents and engineers decide better, and status-chasing that traces replace.

**Q2. An agent ships a feature fast but review finds security flaws. Systemic fix?**

Model answer: Guardrails in the harness: dependency allow-lists, secret and vulnerability scanning in CI, permission-scoped sandboxes, mandatory human review for sensitive paths and eval tasks for secure coding patterns.

Follow-up to expect: Who owns the flaw? The team that shipped it; the agent is not an accountable party.

### Rapid-fire follow-ups

**Q1. How does your PM job change with coding agents?** A: Less time writing feature lists, more time writing testable briefs, curating evals, reviewing diffs for product intent, and deciding among generated options. I measure lead time and rework, not lines produced.

**Q2. When would you not use a coding agent?** A: Irreversible, regulated or security-critical logic without strong tests and senior review; also where the problem itself is undefined — discovery first, generation second.

**Q3. How do you keep quality up?** A: Acceptance tests before generation, small PRs, mandatory human review of auth/data paths, escaped-defect tracking by authorship type, and rollback flags.

**Q4. Build or buy now?** A: Re-price internal and differentiating-but-simple tools as build; keep buying commodity, compliance-heavy or network-effect capabilities. Include maintenance and review cost, not just generation cost.

**Q5. What metric proves value?** A: Cost and lead time per accepted, still-alive change after 30–90 days, net of rework and incidents.

## 10. Practice problems with solutions

**Problem 1.** Build time falls 80%, review time doubles. Constraint now?

Solution: Review and spec quality. Fund acceptance criteria, tests and reviewer capacity.

**Problem 2.** Ten parallel agents, one reviewer. Expected failure?

Solution: Queueing and rubber-stamping. Cap parallelism to review capacity or add automated verification.

**Problem 3.** Prototype delights users; code is fragile. Decision?

Solution: Keep the learning, rewrite or harden behind tests before production traffic; never silently promote prototype code.

## 11. Cheat sheet

- Agent = model + harness (files, shell, tests, VCS) + brief + review.
- Scarce resources: problem framing, executable criteria, reviewer attention.
- Track: lead time, acceptance rate, rework ratio, escaped defects, cost/merged PR.
- Brief must contain non-goals, data rules, examples of wrong behaviour.
- Generation is cheap; being wrong at scale is the new expensive failure.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Spec quality as the bottleneck, Prototyping velocity, Review and verification, Repository context, Backlog reshaping, Risks); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Anthropic, Claude Code best practices: [https://www.anthropic.com/engineering/claude-code-best-practices](https://www.anthropic.com/engineering/claude-code-best-practices)
- Jimenez et al., SWE-bench: [https://arxiv.org/abs/2310.06770](https://arxiv.org/abs/2310.06770)
- OpenAI, Introducing Codex: [https://openai.com/index/introducing-codex/](https://openai.com/index/introducing-codex/)
