---
title: dependencies and critical path
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 41
---
# dependencies and critical path

## Definition
A dependency exists when one piece of work cannot start or finish until another delivers something: an API, a decision, data, an approval, a person. The critical path is the longest chain of dependent tasks through a project network; its length sets the earliest possible finish, and any delay on it delays the whole project. Tasks off the critical path have float (slack) — the amount they can slip before becoming critical. Critical Path Method (CPM) computes earliest/latest start and finish for every task from durations and precedence links.

## Intuition
Most project plans fail not because average work is slow but because one chain — often involving another team or an external certifier — was never made explicit. Managing the average task is wasteful; managing the longest chain and its near-critical rivals is the job. Dependencies are also where PMs earn their keep, because no single engineering team sees the whole graph.

## How it works / Formal theory
Forward and backward passes over the network:

```
Earliest finish EF = earliest start ES + duration
ES of a task = max(EF of all predecessors)
Total float = latest start LS - earliest start ES
Critical path = chain where float = 0; project duration = its length
```

Dependency types matter: finish-to-start (normal), start-to-start (parallel drafting), finish-to-finish, and leads/lags (certification begins 5 days after submission). Dependency categories: internal technical (shared service), external (scheme, regulator, vendor), resource (one security reviewer for six teams), and decision dependencies (pricing sign-off) which are the most commonly forgotten. Mitigations include decoupling via mocks, contract tests, and feature flags; sequencing to start long-lead items first; buffer placement before integration points (critical-chain thinking); and explicit dependency owners with dates in a RAID log. Near-critical paths deserve watching: a path with 3 days of float becomes critical after one bad week.

## Diagram

```text
        [Tasks + durations]
            |
            v
        [Dependencies (predecessors)]
            |
            v
        [Forward pass: earliest finish]
            |
            v
        [Critical path (float = 0)]
            |
            v
        [Protect / shorten bottleneck]
```

## Worked example
Hypothetical launch: API build 15 days, then partner certification 20 days, then phased rollout 10 days = 45-day critical path. In parallel, marketing site 12 days and support training 8 days feeding rollout give that path 20+ days of float. If certification slips 5 days, launch slips 5 days regardless of engineering speed. The PM therefore starts certification paperwork during API build (start-to-start with lag), negotiates a sandbox pre-check, and protects the certifier slot — effort spent speeding the website would change nothing.

## Comparisons & trade-offs
| Approach | Strength | Cost/risk |
|---|---|---|
| Full CPM network | Precise float, what-if analysis | Maintenance burden, false precision |
| Dependency board + owners | Visible, lightweight | No float calculation |
| Decoupling (mocks, flags) | Removes links entirely | Contract drift if tests are weak |
| Buffers on critical chain | Absorbs variance where it matters | Buffers get consumed silently |
| Big-bang integration | Simple planning | All risk concentrated at the end |

## Failure modes & traps
- Hidden decision dependencies: legal, risk, or pricing approval discovered at the end with a three-week queue.
- Resource dependencies ignored: three "parallel" streams all needing the same data engineer.
- Treating every dependency as finish-to-start, serialising work that could overlap with stubs.
- Gold-plating off-critical-path work while the critical chain starves for reviewers.
- No re-computation after slips: last month's float numbers quoted as current truth.

## Interview follow-ups
**Q1. Two teams block each other. What do you do?** Map both directions, find the minimal interface each needs, agree a contract/mock so both proceed, and set an integration date with owners.
**Q2. How do you find the critical path in an Agile programme?** At epic/milestone level, not story level: durations in Sprints, external gates included, recomputed each planning cycle.
**Q3. A non-critical task is late. Panic?** Check remaining float; act only if float erosion threatens the path or the same cause affects critical work.
**Q4. How much buffer?** Sized from variance of the chain — reference-class overruns — placed before the launch gate, owned by the PM, not hidden inside each estimate.
**Q5. Dependency on a regulator with no SLA?** Start earliest, submit in stages, design a launch variant that excludes the regulated feature, and communicate the range honestly.

## Signals & measurement
Track dependency performance: commitments met on time by provider team, average slip, and escalations per quarter. Patterns identify systemic bottlenecks — a shared service, a review board — whose capacity investment unlocks many projects at once, often the highest-leverage portfolio decision available.

## PM practice notes
Maintain a dependency register reviewed weekly: dependency, provider team, consumer, needed-by date, committed date, owner on both sides, and fallback. The needed-by versus committed gap is the early-warning signal; a negative gap discovered six weeks out is a negotiation, discovered six days out is a crisis. Escalate with options, not complaints: resequence, decouple, add capacity to the provider, or move the launch — each priced. For external gates such as scheme certification or app review, learn the provider's calendar and rejection reasons in advance; first submissions commonly fail on documentation details that a pre-check would catch. After launch, audit which dependencies actually bit, and feed that into the next plan's reference class.

## Cheat sheet
- Critical path = longest dependent chain, float = 0; it sets the finish date.
- Float = latest start − earliest start; watch near-critical paths.
- Catalogue technical, external, resource, and decision dependencies.
- Decouple with contracts/mocks/flags; start long-lead external gates first.
- Speeding non-critical work does not move the date.
