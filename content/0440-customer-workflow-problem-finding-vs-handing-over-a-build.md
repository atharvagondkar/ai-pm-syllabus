---
title: Customer-workflow problem-finding vs handing over a build
group: Latest — Dec 2026 update
order: 440
---
# Customer-workflow problem-finding vs handing over a build

> L14. Forward Deployed Product Manager (FDPM) syllabus (2026)

## Definition

Customer-workflow problem-finding is the forward-deployed discipline of discovering the real problem inside a customer's actual workflow before scoping a solution, as opposed to handing over a pre-scoped build that matches the customer's initial request. The request is treated as a hypothesis, not a specification. Problem-finding examines four layers where AI work typically breaks: execution (can the system carry out the steps), evaluation (can anyone tell whether the output is good), orchestration (do steps, tools and people hand over cleanly), and debugging (when it fails, can the cause be found and fixed). It also probes recovery from failure, retrieval quality and partial failure — the messy middle where demos end and production begins.

## Intuition

Customers describe symptoms in the vocabulary of solutions they have seen. "We need an agent" may mean "our analysts drown in copy-paste", "our search returns the wrong document", or "nobody trusts the output, so everyone rechecks everything". Each diagnosis implies a different build, and two of the three may need no agent at all. Handing over the requested build feels responsive and is often how shelfware is born: the artefact arrives, the workflow pain remains, and adoption quietly dies. Problem-finding is slower in week one and faster overall, because it spends effort where the cost actually sits. The mental shift is from vendor to clinician-engineer: your deliverable is a validated problem and a measured improvement, not a feature.

## How it works / Formal framework

Run a problem-finding session in five moves. **Observe:** shadow real work and collect real cases, especially exceptions, workarounds and rework loops; workarounds are signposts to unmet needs. **Trace:** follow one case end to end across people, systems and data, noting every hand-off, wait and manual check. **Probe the four layers:** execution failures (timeouts, tool errors), evaluation gaps (no agreed definition of good), orchestration breaks (steps in the wrong order, missing context), debugging blindness (no logs, no replay). **Stress the edges:** ask what happens on partial failure — half the documents retrieved, one system down, a confident but wrong answer — and how a human recovers. **Validate and quantify:** rank candidate problems by frequency × cost, and confirm with the customer which pain, if removed, changes behaviour or economics.

A simple prioritisation rule keeps the session honest:

```text
Problem value = frequency x cost per occurrence
                x probability the fix is adopted
                - cost to build, run and review
Pursue the highest-value problem, not the loudest request.
If value <= 0 for every candidate, say so and stop.
```

Retrieval quality deserves explicit probing in any document-grounded system: sample questions, inspect what was retrieved, and separate "the right passage was not found" from "the passage was found but misused", because the fixes differ completely. Likewise, recovery design — retries, fallbacks, human hand-off with context — should be scoped as part of the problem, not discovered after launch.

## Diagram

```text
 Customer request ("build us an agent")
                |
                v
   Observe real work + exceptions
                |
   Trace one case end to end
                |
   Probe: execution | evaluation |
          orchestration | debugging
                |
   Stress: partial failure, recovery,
           retrieval quality
                |
   Rank by frequency x cost x adoption
                |
        Validated problem statement
                |
        Only now: scope the build
```

## Worked example

Hypothetical example: an insurer asks for an agent to draft claims summaries. Shadowing shows, hypothetically, adjusters handle 300 claims weekly and drafting takes 10 minutes each, but they spend 25 minutes hunting documents across three systems and rechecking summaries because source citations are missing. Tracing reveals retrieval returns superseded policy versions, so even perfect drafting would be distrusted. The validated problem is therefore retrieval quality plus provenance, not drafting speed. A scoped fix — version-aware retrieval with citations and a confidence flag routing uncertain cases to a human — is piloted on 50 claims. Hypothetically, hunting time falls to 8 minutes and rechecking halves, saving roughly 300 × 20 minutes ≈ 100 hours weekly at full rollout, whereas the requested drafting agent alone would have saved 50 hours and left the trust problem untouched. Problem-finding doubled the value by refusing the initial scope.

## Comparisons & trade-offs

| Stance | Speed to artefact | Fit to real pain | Adoption risk | Trust effect |
|---|---|---|---|---|
| Hand over requested build | Fast | Often poor | High | Erodes when unused |
| Problem-find, then build | Slower start | High | Lower | Builds credibility |
| Problem-find indefinitely | None | High but stale | Work never ships | Erodes through delay |
| Build a probe to learn | Medium | Improves with evidence | Medium | Good if framed as experiment |
| Decline after validation | Fast decision | Honest | None | Builds long-term trust |

## Failure modes & traps

The first trap is interviewing managers instead of watching operators; stated process and real process diverge precisely where the pain lives. Second is falling in love with the four-layer framework and auditing everything, when the job is to find the one problem worth solving now — time-box the session and rank ruthlessly. Third is treating evaluation as an afterthought: if the customer cannot say what a good output looks like, no build can be judged, and that gap is itself a finding. Fourth is ignoring partial failure, so the system works in the demo and strands users when one dependency degrades. Fifth is validating the problem with the sponsor but not the users, who then route around the solution. Finally, beware problem-finding as theatre, where the conclusion was fixed in advance; if every session ends with the originally requested build, the process is decoration.

## Interview follow-ups

1. **How do you push back on a customer's requested build without losing trust?** Reframe the request as a shared hypothesis, propose a short observation period, and agree the metric that will decide scope.
2. **What do you probe first in an AI workflow?** Where cost concentrates, then the four layers — execution, evaluation, orchestration, debugging — plus recovery and partial failure.
3. **How do you separate retrieval failure from generation failure?** Inspect retrieved passages for sampled questions; if the right passage is absent, fix retrieval before touching prompts or models.
4. **When is handing over the build actually right?** When the problem is already validated, the workflow is understood, and delay costs more than residual uncertainty.
5. **How do you prove problem-finding paid off?** Compare the value of the validated problem solved against the value the original request would have delivered, using the same frequency × cost arithmetic.

## Mastery check

- Run a problem-finding session plan on one workflow: observation targets, trace steps, four-layer probes, partial-failure questions and a ranking rule.
- Explain in 60 seconds why a customer request is a hypothesis, with one example where the real problem differed from the request.
- Give one case where you would skip problem-finding and build immediately, and defend the exception.

## Sources

- Reshma Sriraman: https://www.linkedin.com/posts/reshmawithai_after-interviewing-more-than-100-ai-engineers-activity-7525895826699882496-Ve7K
