---
title: coding agents and what they change for PMs (spec quality, review, prototyping velocity)
group: TRACK B — AI Product Management (core to frontier)
order: 158
---

# Coding agents and what they change for PMs (spec quality, review, prototyping velocity)

## Definition
Coding agents are AI systems that write, edit, test and debug software across a repository, given a task description: they explore code, plan changes, edit files, run tests and iterate. For product managers they change three things directly: prototypes become cheap enough to test real behaviour instead of mockups, specification quality becomes the bottleneck because agents execute ambiguity literally, and review — of agent-written code and agent-built features — becomes a core PM-adjacent skill.

## Intuition
The cost of a first draft of software has collapsed toward the cost of describing it well. That moves scarcity: not "can we build it to see it?" but "can we say precisely what we want, and can we tell whether what came back is right?" A PM who writes crisp, testable specs and can read a diff and a test report gets leverage; a PM who writes vibes gets fast, confident, wrong software.

## Diagram

```text
PM spec + acceptance tests -> coding agent drafts code + tests
  -> CI / review (human + automated) -> merge -> rollout + telemetry
Bottleneck shifts: writing code -> spec quality and review capacity
```

## How it works / Formal theory
The agent loop mirrors a junior engineer's: read the issue and relevant code, propose a plan, edit, run tests and linters, fix failures, present a diff for review. Quality depends on repository context (tests, types, documentation, conventions in instruction files) as much as on the model. Strong test suites are force multipliers: they give the agent a fast, objective feedback signal, converting open-ended generation into search with a checker.

For PMs, the workflow shifts in specific places. Discovery: build a working prototype in hours to test with users, instead of debating a Figma flow for weeks — but label prototype debt clearly, because agent code that demos well may lack auth, error handling and scale. Specification: acceptance criteria become executable; edge cases, error states and non-goals must be written down because the agent will not infer your unstated assumptions — or will infer them inventively. Estimation: implementation time compresses unevenly; boilerplate collapses, while integration, data migration, security review and rollout remain stubbornly human-paced. Roadmaps that assume uniform compression will miss.

```
where time goes after coding agents:
draft code        down sharply
spec + acceptance up in importance
review + tests    becomes the bottleneck
integration/rollout roughly unchanged
```

Review skill for PMs means reading diffs at the level of behaviour: what changed for users, what data is touched, what happens on failure, what tests were added. You are not approving code style; you are verifying the product contract.

## Worked example
Hypothetical: a PM wants to test whether merchants will use a bulk-refund tool. Previously: two weeks to a clickable mockup, inconclusive user feedback ("looks useful"). With a coding agent: one day to a working prototype on staging data, merchants actually process test refunds, and the team learns the real blocker is approval workflow, not bulk selection. The prototype is then thrown away and the real feature specced with acceptance criteria including audit logging and per-user limits — requirements the prototype conveniently lacked. Total learning time fell; total discipline required rose. Both halves matter.

## Comparisons & trade-offs
| PM practice | Before agents | With agents | Watch out |
|---|---|---|---|
| Prototyping | Mockups, Wizard-of-Oz | Working software in hours | Prototype mistaken for product |
| Specs | Prose, tribal knowledge | Testable acceptance criteria | Ambiguity executed literally |
| Estimation | Build time dominant | Review/integration dominant | Uniform-compression fallacy |
| Review | PM checks UI | PM verifies behaviour, tests, data | Rubber-stamping diffs |
| Backlog | Build capacity scarce | Judgement scarce | Building everything, shipping noise |

## Failure modes & traps
- **Prototype-to-production slide:** demo code acquiring users without security, observability or data protection. Decide explicitly: throwaway or foundation.
- **Spec ambiguity at scale:** vague tickets now produce wrong software faster; the queue of reviewable-but-wrong diffs grows.
- **Review bottleneck ignored:** generating code is cheap, verifying it is not; staffing and process must shift to review and tests.
- **Test theatre:** agent-written tests that assert whatever the agent wrote, catching nothing. Acceptance criteria should come from the spec, independently.
- **Security and licence debt:** copied patterns, exposed secrets, vulnerable dependencies entering at machine speed.
- **Deskilling the wrong way:** PMs who cannot read behaviour-level diffs lose the ability to verify what they ship.

## Interview follow-ups
**Q: How do coding agents change the PM role?**
A: Scarcity moves from build capacity to problem selection, spec precision and verification. PMs prototype real behaviour, write testable acceptance criteria, and review diffs for product contract, data and failure behaviour.

**Q: What makes a spec agent-ready?**
A: Clear goal and non-goals, user-visible behaviour, edge and error cases, data touched, acceptance criteria that can become tests, and constraints such as performance, permissions and rollout.

**Q: How do you stop prototype debt becoming production debt?**
A: Label prototypes throwaway or foundation at creation, time-box them, keep them off real data, and require a hardening checklist before any user-facing promotion.

**Q: Estimation with coding agents?**
A: Compress drafting, not verification, integration, migration, security or rollout. Estimate by work type from your own delivery data, not vendor claims.

**Q: What should a PM personally learn?**
A: Reading diffs and test output, basic repository literacy, how to write acceptance criteria as tests, and enough security awareness to ask about auth, data and secrets.

## Cheat sheet
- Coding agents collapse draft-code cost; judgement becomes scarce.
- Prototypes test real behaviour in hours — label throwaway versus foundation.
- Ambiguous specs are executed literally; acceptance criteria must be testable.
- Review and tests become the bottleneck; staff for verification.
- Estimation compresses unevenly: integration and rollout barely move.
- PM skill: verify behaviour, data and failure modes in a diff.
