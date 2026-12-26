---
title: Coding agents and what they change for PMs (spec quality, review, prototyping velocity)
group: TRACK B — AI Product Management (core to frontier)
order: 158
---


# Coding agents and what they change for PMs (spec quality, review, prototyping velocity)

## Definition
Coding agents are AI systems that write, edit, test and debug software across a repository, given a task description: they explore code, plan changes, edit files, run tests and iterate. For product managers they change three things directly: prototypes become cheap enough to test real behaviour instead of mockups, specification quality becomes the bottleneck because agents execute ambiguity literally, and review — of agent-written code and agent-built features — becomes a core PM-adjacent skill.

## Intuition
The cost of a first draft of software has collapsed toward the cost of describing it well. That moves scarcity: not "can we build it to see it?" but "can we say precisely what we want, and can we tell whether what came back is right?" A PM who writes crisp, testable specs and can read a diff and a test report gets leverage; a PM who writes vibes gets fast, confident, wrong software.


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

## Deep dive: the mechanisms that decide quality

Most summaries of coding agents and what they change for pms (spec quality, review, prototyping velocity) stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Spec quality becomes the bottleneck

When implementation is cheap, ambiguity is expensive: coding agents execute the spec they were given, including its unstated assumptions. Product managers who write precise problem statements, acceptance criteria, and edge cases get leverage; vague tickets get fast, confident, wrong code.

Operationally, spec quality becomes the bottleneck should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Review load shifts, not disappears

Generated code still needs review, tests, and security scrutiny — often more, because volume rises. The scarce skill moves from writing code to specifying, verifying, and integrating it, and teams that cut review to match generation speed accumulate defects at machine pace.

The practical test for review load shifts, not disappears is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Prototyping velocity and its trap

Working prototypes in hours change discovery: stakeholders react to behaviour instead of documents. The trap is prototype-as-product — untested, unsecured code promoted to production because it demos well, carrying none of the hardening the roadmap assumed.

Operationally, prototyping velocity and its trap should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Estimation and roadmap honesty

Coding agents compress some tasks dramatically and others barely at all — novel architecture, gnarly integrations, and regulatory logic resist acceleration. Roadmaps that apply a uniform speedup factor will be wrong in both directions.

Judge estimation and roadmap honesty by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

## Formalism and measurement

Measure the whole cycle, not generation time: if specification, review, and rework grow to consume the generation saving, the agent changed where time goes without reducing it — still useful, but not the promised multiple.

$$
\text{Net velocity gain} = \frac{T_{\text{spec}} + T_{\text{generate}} + T_{\text{review}} + T_{\text{rework}}}{T_{\text{baseline}} }
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: a feature that took ten engineer-days end to end. With a coding agent: specification and acceptance criteria take 1.5 days (more than before, deliberately), generation 0.5 days, review and test hardening 3 days, rework from two misunderstood edge cases 2 days — total 7 days, a 1.4x gain, not the 10x the generation step suggests. The same team then invests in reusable spec templates and contract tests; rework falls to 0.5 days and review to 2, total 4.5 days, a 2.2x gain. The compounding asset was not the agent; it was the specification and verification infrastructure around it — which is precisely the part product management owns.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Coding agents and what they change for PMs (spec quality, review, prototyping velocity) flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Spec written</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Agent</tspan><tspan x="237" dy="15">implements</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Review and test</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Ship or iterate</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a spec-and-acceptance template: problem, non-goals, edge cases, acceptance tests, and rollout criteria that coding agents consume directly. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Cycle time by stage | Spec, generation, review, and rework time per change | Early warning before users or auditors find the problem. |
| Defect escape rate | Bugs reaching production per change, agent versus human authored | Early warning before users or auditors find the problem. |
| Spec rework rate | Changes requiring major rework from misunderstood requirements | Early warning before users or auditors find the problem. |

The failure to design against first is this: prototype code reaches production without tests, security review, or ownership, because it already 'works'. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects decide whether an agent feature survives contact with production. Every additional step multiplies the chance of a silent deviation, so reliability must be budgeted per step, not quoted per demo. Latency and cost also compound: a design that is charming at three tool calls can be unusable at thirty, both because the user waits and because each intermediate artefact becomes context that later steps must re-read. State is the third compounding quantity — the longer a task runs, the more its working memory diverges from the systems of record it touches, and the more a resume, retry, or partial failure needs an explicit reconciliation rule rather than a hopeful re-run. Finally, autonomy changes the user's job from doing to supervising, and supervision is itself work that must be designed, staffed, and measured; an agent that saves ten minutes of execution but creates twelve minutes of checking has negative value no matter how impressive the trajectory looks in a launch review.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Engineering reports 3x faster coding but release cadence is unchanged. Where do you look?**

Answer: At the stages around generation: review queues, test and compliance gates, integration, and rework. The constraint moved; product leverage is in unblocking the new constraint — spec quality, automated verification, smaller batch sizes — not in more generation.

**Practice 2. How should PM estimation change with coding agents?**

Answer: Estimate by task type with measured cycle times, separating specifiable implementation (large gains) from novel or heavily constrained work (small gains), and include review and rework explicitly. Uniform speedup factors are how roadmaps lose credibility.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether cycle time by stage is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit spec quality becomes the bottleneck — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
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

## Sources

- Anthropic, “Building Effective Agents” (engineering guide): https://www.anthropic.com/engineering/building-effective-agents
- Yao et al., “ReAct: Synergizing Reasoning and Acting in Language Models” (2022): https://arxiv.org/abs/2210.03629
- Model Context Protocol documentation: https://modelcontextprotocol.io/
