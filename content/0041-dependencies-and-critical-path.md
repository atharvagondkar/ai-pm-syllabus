---
title: dependencies and critical path
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 41
---
# dependencies and critical path

## Definition

A dependency exists when one piece of work cannot start or finish until another delivers something: an API, a decision, data, an approval, a person. The critical path is the longest chain of dependent tasks through a project network; its length sets the earliest possible finish, and any delay on it delays the whole project. Tasks off the critical path have float (slack) — the amount they can slip before becoming critical. Critical Path Method (CPM) computes earliest/latest start and finish for every task from durations and precedence links.

## Intuition — why this decides outcomes

Most project plans fail not because average work is slow but because one chain — often involving another team or an external certifier — was never made explicit. Managing the average task is wasteful; managing the longest chain and its near-critical rivals is the job. Dependencies are also where PMs earn their keep, because no single engineering team sees the whole graph.

For an AI PM this is not project-management trivia. Model work inserts dependencies that classic software plans miss: data access approvals, labelling capacity, evaluation sign-off, vendor model rate limits, and a risk review that only convenes fortnightly. The launch date is set by the longest of those chains, not by how fast the demo was built, so dependency literacy is what separates a credible roadmap from a hopeful one.

## Core concepts, split apart

Bundled syllabus titles hide several distinct mechanisms. Each sub-concept below is treated on its own terms — what it is, when it dominates, and how it interacts with the others — because interviewers and executives probe exactly the seams between them.

### 1. Finish-to-start and other link types

Finish-to-start is the default: certification cannot begin until the build is submitted. Start-to-start with a lag lets documentation, training, and evaluation-set construction overlap the build they describe. Finish-to-finish suits parallel sign-offs that must land together. Experts deliberately convert finish-to-start links into start-to-start links with stubs, mocks, and draft submissions, because serialisation is usually a habit, not a law of physics.

### 2. Float, near-critical paths, and path switching

Float is insurance denominated in days. The dangerous paths are near-critical ones with two or three days of float: one slipped review promotes them to critical, and the team discovers a second bottleneck it never staffed. Recompute float at every planning cycle and track float erosion rate; a path losing float every week will be critical before launch even if it is not critical today.

### 3. Resource dependencies

A network diagram assumes unlimited people. In reality one security reviewer, one data engineer, or one labelling vendor serialises nominally parallel streams. Resource-levelling the plan — checking that no person is on two critical tasks at once — routinely moves launch dates by weeks and is the single most skipped step in product plans.

### 4. Decision and external dependencies

Approvals are tasks with durations and queues: pricing sign-off, model-risk review, scheme certification, app-store review, data-protection impact assessment. They have owners, lead times, and rejection rates, yet rarely appear on boards. External gates also have calendars — submission windows, freeze periods, assessor holidays — that must be learned before committing a date.

### 5. Decoupling as dependency removal

The strongest move is deleting a link: contract tests against a mocked partner API, feature flags that let code ship dark, shadow-mode model evaluation that needs no customer traffic, synthetic data that unblocks development before production data access lands. Each decoupling trades a schedule risk for a fidelity risk, which must be retired at a named integration checkpoint.

## Formal model and formulas

Forward and backward passes over the network:

```
Earliest finish EF = earliest start ES + duration
ES of a task = max(EF of all predecessors)
Total float = latest start LS - earliest start ES
Critical path = chain where float = 0; project duration = its length
```

Dependency types matter: finish-to-start (normal), start-to-start (parallel drafting), finish-to-finish, and leads/lags (certification begins 5 days after submission). Dependency categories: internal technical (shared service), external (scheme, regulator, vendor), resource (one security reviewer for six teams), and decision dependencies (pricing sign-off) which are the most commonly forgotten. Mitigations include decoupling via mocks, contract tests, and feature flags; sequencing to start long-lead items first; buffer placement before integration points (critical-chain thinking); and explicit dependency owners with dates in a RAID log. Near-critical paths deserve watching: a path with 3 days of float becomes critical after one bad week.

The governing relationship, in KaTeX form, is:

$$
\text{Float}_i = LS_i - ES_i, \qquad T_{\text{project}} = \max_{\text{paths } p} \sum_{i \in p} d_i
$$

Project duration equals the longest path, not the average task. Shortening any task off that path changes nothing; shortening a critical task helps only until a rival path becomes equally long, at which point both must be compressed together — the classic reason crashing a plan yields diminishing returns.

## Diagram

<svg viewBox="0 0 640 175" width="100%" height="auto" role="img" aria-label="From task list to the chain that sets the launch date" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><rect x="20" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="84" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="84" dy="0">Map tasks and</tspan><tspan x="84" dy="15">owners</tspan></text><line x1="152" y1="88" x2="172" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M172 88 l-7 -4 v8 z" fill="currentColor"/><rect x="177" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="241" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="241" dy="0">Expose</tspan><tspan x="241" dy="15">dependencies</tspan></text><line x1="309" y1="88" x2="329" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M329 88 l-7 -4 v8 z" fill="currentColor"/><rect x="334" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="398" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="398" dy="0">Compute float</tspan></text><line x1="466" y1="88" x2="486" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M486 88 l-7 -4 v8 z" fill="currentColor"/><rect x="491" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="555" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="555" dy="0">Protect critical</tspan><tspan x="555" dy="15">chain</tspan></text><text x="320" y="155" text-anchor="middle" fill="currentColor" font-size="12" opacity="0.75">From task list to the chain that sets the launch date</text></svg>

*Figure: From task list to the chain that sets the launch date. Read left to right; each box is a decision or state the PM can inspect, and each arrow is where evidence, delay, or risk enters.*

## Worked example

Hypothetical launch: API build 15 days, then partner certification 20 days, then phased rollout 10 days = 45-day critical path. In parallel, marketing site 12 days and support training 8 days feeding rollout give that path 20+ days of float. If certification slips 5 days, launch slips 5 days regardless of engineering speed. The PM therefore starts certification paperwork during API build (start-to-start with lag), negotiates a sandbox pre-check, and protects the certifier slot — effort spent speeding the website would change nothing.

## Worked example 2 — the numbers, end to end

A payments AI feature: data-access approval 10 days, labelling 15 days, model build 12 days (needs data and labels), risk review 8 days, phased rollout 7 days. Critical chain: 10 + 15 + 12 + 8 + 7 = 52 days if labelling waits for data access. Overlapping labelling of already-approved historical data (start-to-start) cuts 8 days, giving 44. Marketing pages (10 days) and support training (6 days) carry over 25 days of float. If the risk committee meets fortnightly and the submission misses a slot, add up to 14 days — so the PM books the committee slot on day one and works backwards, rather than discovering the calendar at day 40.

## Comparisons and trade-offs

| Approach | Strength | Cost/risk |
|---|---|---|
| Full CPM network | Precise float, what-if analysis | Maintenance burden, false precision |
| Dependency board + owners | Visible, lightweight | No float calculation |
| Decoupling (mocks, flags) | Removes links entirely | Contract drift if tests are weak |
| Buffers on critical chain | Absorbs variance where it matters | Buffers get consumed silently |
| Big-bang integration | Simple planning | All risk concentrated at the end |

The expert trade-off is planning fidelity versus planning cost. Full CPM at story level decays within a sprint and creates false precision; CPM at milestone level, refreshed each cycle, keeps the signal. Spend modelling effort where variance and external control are highest, and manage the rest with visible boards and owners.

## Failure modes and traps

- Hidden decision dependencies: legal, risk, or pricing approval discovered at the end with a three-week queue.

- Resource dependencies ignored: three "parallel" streams all needing the same data engineer.

- Treating every dependency as finish-to-start, serialising work that could overlap with stubs.

- Gold-plating off-critical-path work while the critical chain starves for reviewers.

- No re-computation after slips: last month's float numbers quoted as current truth.

Two deeper traps: treating estimates as commitments, so float is computed from optimistic durations and evaporates on first contact; and buffer theft, where every team pads its own task, the pads are invisible, and the project still launches late because padding does not pool. Centralised, PM-owned buffer placed before the launch gate absorbs variance far more efficiently than distributed padding, because not every task slips at once.

## PM metrics and signals

| Metric | Definition / healthy signal | How a PM uses it |
|---|---|---|
| Dependency hit rate | Share of provider commitments met on the committed date; healthy above 85% | Identifies systemic bottleneck teams worth capacity investment |
| Float erosion | Days of float lost per week on near-critical paths | Early warning weeks before a path turns critical |
| Needed-by vs committed gap | Consumer needed-by date minus provider committed date | Negative gap six weeks out is a negotiation; six days out is a crisis |
| External gate cycle time | Submission to approval, including rejection loops | Sizes buffers and submission timing for certifiers and reviewers |

Track dependency performance: commitments met on time by provider team, average slip, and escalations per quarter. Patterns identify systemic bottlenecks — a shared service, a review board — whose capacity investment unlocks many projects at once, often the highest-leverage portfolio decision available.

## PM practice notes — operating cadence

Maintain a dependency register reviewed weekly: dependency, provider team, consumer, needed-by date, committed date, owner on both sides, and fallback. The needed-by versus committed gap is the early-warning signal; a negative gap discovered six weeks out is a negotiation, discovered six days out is a crisis. Escalate with options, not complaints: resequence, decouple, add capacity to the provider, or move the launch — each priced. For external gates such as scheme certification or app review, learn the provider's calendar and rejection reasons in advance; first submissions commonly fail on documentation details that a pre-check would catch. After launch, audit which dependencies actually bit, and feed that into the next plan's reference class.

Weekly: review the dependency register, recompute float on the top three paths, and escalate negative gaps with priced options. At each milestone: audit which dependencies actually bit and update reference-class durations. Before committing any external date: confirm external gate calendars and book scarce reviewer slots.

## Interview answers

Answer structure that scores: state the mechanism first, name the trade-off, quantify with a labelled hypothetical or a real metric, then close with the decision rule you would apply. The follow-ups below are practice-style, with model answers.

**Q1. Two teams block each other. What do you do?** Map both directions, find the minimal interface each needs, agree a contract/mock so both proceed, and set an integration date with owners.

**Q2. How do you find the critical path in an Agile programme?** At epic/milestone level, not story level: durations in Sprints, external gates included, recomputed each planning cycle.

**Q3. A non-critical task is late. Panic?** Check remaining float; act only if float erosion threatens the path or the same cause affects critical work.

**Q4. How much buffer?** Sized from variance of the chain — reference-class overruns — placed before the launch gate, owned by the PM, not hidden inside each estimate.

**Q5. Dependency on a regulator with no SLA?** Start earliest, submit in stages, design a launch variant that excludes the regulated feature, and communicate the range honestly.

**Hard follow-up. Your launch is blocked by a partner API that slips every sprint. Engineering wants to keep waiting; leadership wants a date. What do you do?**

*Model answer.* I would price three options: keep waiting (date range from the partner's actual slip history, not their promises), decouple behind an adapter with contract tests and launch on a mock-backed limited cohort, or descope the partner-dependent slice and launch the rest. I would recommend decoupling if the interface is stable enough to contract-test, because it converts an uncontrolled external dependency into a controlled integration checkpoint, and I would give leadership the range and the trigger date at which we switch options automatically.

## Practice problems with solutions

**Problem 1. Tasks A(5) then B(4) then D(3); A then C(9) then D. Find the critical path and float of B.**

*Solution.* Path A-B-D = 12 days; A-C-D = 17 days, so A-C-D is critical. B can start as late as day 10 (D must start day 14, B takes 4) versus earliest start day 5, so float is 5 days.

**Problem 2. Three parallel streams each need the same ML engineer for 2 weeks. The plan shows 2 weeks total. What is wrong and what is the real duration?**

*Solution.* A resource dependency serialises them: 3 x 2 = 6 weeks unless scope is cut or capacity added. Resource-levelling, not the network diagram, sets the date.

**Problem 3. Certification takes 20 days with a 30% first-submission rejection rate adding 10 days. What buffer do you plan?**

*Solution.* Expected duration = 20 + 0.3 x 10 = 23 days, but plan to a percentile, not the mean: holding 30 days covers the rejection case. State both numbers and the pre-check that reduces rejection probability.



## Mastery checklist — can you do each of these without notes?

- Explain **Finish-to-start and other link types** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Float, near-critical paths, and path switching** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Resource dependencies** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Decision and external dependencies** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Decoupling as dependency removal** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Work the numeric example above from scratch and state which assumption the answer is most sensitive to.
- Name the top three failure modes and the guardrail for each, without looking.
- Answer the hard follow-up aloud in under three minutes using mechanism, trade-off, quantification, decision rule.

## Decision checklist for the job

When this topic lands on your desk, work the list in order. First, name which sub-concept is actually in play — finish-to-start and other link types, float, near-critical paths, and path switching, resource dependencies, decision and external dependencies, decoupling as dependency removal — because each has different mechanics, evidence, and owners, and treating them as one blob is the most common source of muddled decisions. Second, state the decision required, its owner, and its deadline in writing; analysis without a decision attached decays into commentary. Third, pull the governing metrics from the table above and check them by segment or slice, not only in aggregate, since averages routinely hide the cohort that is actually harmed or actually winning. Fourth, price at least two real options, including doing nothing, with cost, benefit, risk, and reversibility for each. Fifth, name the failure mode you are most exposed to from the list above and the guardrail that would catch it early. Finally, record the decision, the dissent, and the trigger that would reopen it, so the organisation learns instead of relitigating.

In interviews, the same checklist becomes your answer structure: mechanism first, sub-concepts distinguished, a quantified worked example, trade-offs named, metrics and guardrails stated, and a decision rule to close. Candidates who recite definitions sound junior; candidates who run this checklist on the interviewer's scenario sound like they have already done the job. Practise by taking one practice problem above per day and answering aloud in under three minutes, then checking your answer against the solution for missing metrics, missing slices, and missing reversibility thinking.

## Cheat sheet

- Critical path = longest dependent chain, float = 0; it sets the finish date.

- Float = latest start − earliest start; watch near-critical paths.

- Catalogue technical, external, resource, and decision dependencies.

- Decouple with contracts/mocks/flags; start long-lead external gates first.

- Speeding non-critical work does not move the date.
- Formula to remember: $\text{Float}_i = LS_i - ES_i, \qquad T_{\text{project}} = \max_{\text{paths } p} \sum_{i \in p} d_i$
- Decision rule: Manage the longest chain and its near-critical rivals; everything else is noise.

## Sources

- [Critical path method — Wikipedia](https://en.wikipedia.org/wiki/Critical_path_method)
- [Program evaluation and review technique — Wikipedia](https://en.wikipedia.org/wiki/Program_evaluation_and_review_technique)
- [Theory of Constraints / critical chain — Wikipedia](https://en.wikipedia.org/wiki/Critical_chain_project_management)
