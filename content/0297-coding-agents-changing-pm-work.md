---
title: Coding agents changing PM work
group: Latest — Dec 2026 update
order: 297
---
# Coding agents changing PM work

> L1. Agentic products & harness era (2026)

## Definition

A coding agent is a model plus a harness — file access, shell, test runner, browser, version control — that can plan, edit, execute and iterate on a codebase toward a stated goal, rather than merely completing the next line. For product managers the shift is not "engineers type faster." It is that the cost of producing a plausible implementation collapses, so the scarce inputs become a precise problem statement, acceptance criteria that can be checked automatically, and judgement about which of several generated solutions deserves to ship. Spec quality, prototyping velocity, review of generated work and build-versus-buy economics all move at once.

## Intuition

When implementation was expensive, a vague PRD was partly rescued by engineers asking questions over weeks. An agent fills ambiguity instantly and silently, producing working-looking software that encodes the wrong assumption at full speed. Think of the agent as an extremely fast, literal contractor with no product memory: it optimises exactly what the brief and tests reward. The PM's leverage therefore moves upstream (framing, constraints, examples, non-goals) and downstream (evals, diff review, rollout criteria), while the middle — writing boilerplate — is increasingly delegated.

## Diagram

```text
PM spec (problem, acceptance criteria, evals)
        |
        v
coding agent --> branch/PR --> tests + review --> merge
        ^                              |
        +---- PM feedback on behaviour, not just code ----+
```

## How it works / Formal theory

A useful PM workflow has five artefacts. First, a task brief: user, job, scope, non-goals, data constraints, and examples of correct and incorrect behaviour. Second, executable acceptance criteria: unit/integration tests, eval cases, performance budgets, accessibility checks. Third, a prototype branch the agent produces, often several variants in parallel worktrees. Fourth, review: a human reads the diff for security, data handling and hidden scope creep, because tests only cover what was specified. Fifth, a decision record of what was accepted, rejected and why, which becomes context for the next task.

Throughput is bounded by review, not generation. A simple queueing view:

```
accepted_changes_per_week = min(generated_PRs, reviewer_hours / hours_per_review)
value = accepted_changes x avg_impact - rework_cost - incident_cost
```

If generation triples but review capacity is fixed, cycle time and defect escape rate rise. Metrics to own: lead time from brief to merged change, PR acceptance rate without major rewrite, escaped-defect rate, rework ratio (lines changed again within 30 days), cost per merged PR including model spend, and prototype-to-decision time. Build-versus-buy also shifts: internal tools, admin panels, migrations and one-off integrations that were previously bought or deferred become buildable in days, while anything requiring deep reliability, compliance or network effects remains a buy/partner candidate.

## Worked example

Hypothetical: a payments team needs an internal dispute-triage dashboard. Previously estimated at six engineer-weeks, it was deferred. A PM writes a two-page brief with 14 acceptance tests (filter by scheme, export audit log, role-based access, p95 load under 2s on 100k rows). The agent produces three variants in one day; the team picks one, spends three days hardening auth and queries, and ships in week two. Model spend is a hypothetical $180; engineer time falls from 240 hours to about 40. The saving is real, but only because the brief specified audit and access rules up front — the first variant, generated from a one-line prompt, let any employee export cardholder data.

## Comparisons & trade-offs

| Mode | Speed | PM effort | Risk | Best for |
|---|---|---|---|---|
| Autocomplete | Moderate | Low | Low, human writes logic | Familiar code, small edits |
| Agent with brief + tests | High | High up front | Medium, review-bound | Prototypes, internal tools, migrations |
| Agent, prompt only | Very high | Minimal | High: silent wrong assumptions | Throwaway exploration only |
| Human-only build | Slow | Standard PRD | Lowest novelty risk | Core ledger, security-critical paths |

## Failure modes & traps

- **Prototype mistaken for product:** a generated demo lacks auth, observability, error handling and data retention; quoting its timeline for production misleads stakeholders.
- **Spec debt:** vague briefs produce confident, wrong software faster; ambiguity is now a defect multiplier.
- **Review collapse:** approving large diffs unread because "tests pass" — tests encode the same misunderstanding as the code.
- **Security leakage:** agents copy patterns from the repo, including hardcoded secrets or overly broad permissions.
- **Skill atrophy and ownership gaps:** nobody can explain or maintain generated subsystems.
- **Cost blindness:** parallel agents burning tokens on low-value variants; track cost per accepted change.

## Interview follow-ups

**Q1. How does your PM job change with coding agents?** A: Less time writing feature lists, more time writing testable briefs, curating evals, reviewing diffs for product intent, and deciding among generated options. I measure lead time and rework, not lines produced.

**Q2. When would you not use a coding agent?** A: Irreversible, regulated or security-critical logic without strong tests and senior review; also where the problem itself is undefined — discovery first, generation second.

**Q3. How do you keep quality up?** A: Acceptance tests before generation, small PRs, mandatory human review of auth/data paths, escaped-defect tracking by authorship type, and rollback flags.

**Q4. Build or buy now?** A: Re-price internal and differentiating-but-simple tools as build; keep buying commodity, compliance-heavy or network-effect capabilities. Include maintenance and review cost, not just generation cost.

**Q5. What metric proves value?** A: Cost and lead time per accepted, still-alive change after 30–90 days, net of rework and incidents.

## Cheat sheet

- Agent = model + harness (files, shell, tests, VCS) + brief + review.
- Scarce resources: problem framing, executable criteria, reviewer attention.
- Track: lead time, acceptance rate, rework ratio, escaped defects, cost/merged PR.
- Brief must contain non-goals, data rules, examples of wrong behaviour.
- Generation is cheap; being wrong at scale is the new expensive failure.
