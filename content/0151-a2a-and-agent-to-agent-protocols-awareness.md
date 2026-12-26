---
title: A2A and agent-to-agent protocols awareness
group: TRACK B — AI Product Management (core to frontier)
order: 151
---


# A2A and agent-to-agent protocols awareness

## Definition
Agent-to-agent protocols standardise how autonomous agents discover each other, advertise capabilities, delegate tasks and exchange results across organisational or vendor boundaries. The best-known example is Google's Agent2Agent (A2A) protocol, announced by Google in 2025 and now at v1.0: each agent publishes an Agent Card, a JSON document describing identity, skills, supported interfaces and authentication requirements, and clients submit tasks that move through states (`TASK_STATE_SUBMITTED`, `TASK_STATE_WORKING`, `TASK_STATE_INPUT_REQUIRED`, `TASK_STATE_AUTH_REQUIRED`, then terminal completed/failed/canceled/rejected), exchanging messages and artefacts over JSON-RPC, gRPC or HTTP+JSON bindings, with streaming and push notifications for long-running work.

## Intuition
MCP connects an agent to tools: things that do exactly what they are told. A2A connects an agent to another agent: a counterpart that interprets, plans, may ask clarifying questions, may refuse, and returns a result whose steps you cannot fully inspect. The analogy is API versus hiring a contractor. With a tool you specify the operation; with an agent you specify the outcome and negotiate the rest.


## How it works / Formal theory
Discovery means fetching the Agent Card from its well-known URL (`/.well-known/agent-card.json`), a registry, or direct configuration and reading skills and authentication schemes. Delegation means sending a task with a message; the remote agent may stream status updates, request more input — a first-class state, unlike tool calls — and finally return artefacts: documents, structured data, files. Identity and trust rest on standard web mechanisms: TLS, OAuth or API keys declared in the card, and JWS-signed Agent Cards (in v1.0) for card-integrity verification. The remote agent's reasoning, tools and prompts stay opaque; you contract on inputs, outputs and service levels.

Opacity changes the product maths. With a tool, failure is an error code. With a delegated agent, failure can be a plausible-looking wrong artefact delivered on time. The contract therefore needs acceptance criteria, and the client needs verification: programmatic checks, sampling, or a reviewing agent. Cost becomes two-sided — your agent's tokens plus the remote agent's price — and latency sums two planning loops.

```
total latency ~ client planning + remote task time + verification
total cost    = client tokens + remote agent fee + verification cost
```

MCP standardises vertical integration (agent down to tools and data); A2A standardises horizontal collaboration (agent across to peers). They compose: your agent uses MCP to reach your systems and A2A to delegate, say, travel booking or compliance review to a specialist agent run by another firm.

## Worked example
Hypothetical: a procurement agent must source quotes for 200 laptops. It discovers three supplier agents from their cards and sends each the same specification task. One returns in 40 seconds; one asks a clarifying question about warranty, entering input-required; one returns a quote 18% below the others but with consumer-grade machines quietly substituted. Without verification, the cheapest wins and the error surfaces at delivery. With an acceptance check — quoted model numbers must match the specification exactly, verified programmatically — the substitution is caught and that agent's reliability score drops. Notice where the product work sits: the acceptance test and the scorecard, not the protocol plumbing.

## Comparisons & trade-offs
| Dimension | Tool via MCP | Peer agent via A2A | Human contractor |
|---|---|---|---|
| Contract | Exact operation | Outcome plus acceptance criteria | Outcome plus judgement |
| Transparency | Full | Opaque internals | Partial |
| Failure mode | Error code | Plausible wrong result | Variable, accountable |
| Clarifying questions | No | Yes, as a task state | Yes |
| Accountability to user | Yours | Still yours, contractually shared | Theirs, partly |

## Failure modes & traps
- **Trusting the Agent Card:** capability claims are self-declared. Verify with test tasks; track delivered quality per agent over time.
- **No acceptance criteria:** delegating outcomes without machine-checkable criteria invites plausible wrong artefacts.
- **Looping delegation:** agents delegating to each other in cycles, burning budget. Carry task lineage and depth limits in every task.
- **Data leakage:** the task message may carry customer data to a third party. Classify what may leave your boundary before delegating anything.
- **Accountability gap:** your user blames you, not the remote agent. UX, refunds and escalation must assume the failure is yours.
- **Premature standardisation bets:** the space is young; isolate protocol specifics behind your own delegation interface so you can swap.

## Deep dive: the mechanisms that decide quality

Most summaries of a2a and agent-to-agent protocols awareness stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Discovery and the Agent Card

The Agent Card is a machine-readable claim about identity, skills, interfaces, and authentication — and a claim is all it is. Treat discovery as the start of due diligence, not the end: verify the operator behind the card, pin the card version you tested against, and re-verify when it changes, because a silently updated card can expand the skills you delegate to or weaken the authentication you relied on.

Operationally, discovery and the agent card should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Task lifecycle as a contract

Submitted, working, input-required, auth-required, and the terminal states are not plumbing; they are the contract surface where your product promises meet another operator's behaviour. Design timeouts, cancellation semantics, and partial-artefact handling per state, because a task stuck in working for six hours is a user-facing failure even if the protocol behaved perfectly.

The practical test for task lifecycle as a contract is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Verification of opaque results

Opacity is the defining economic fact of delegation: you cannot inspect the reasoning, so you must inspect the result. Machine-checkable acceptance criteria, sampled human review, and a per-agent reliability scorecard convert trust from a feeling into a measured quantity with a trend line.

Operationally, verification of opaque results should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Data classification before delegation

Every task message is a potential data export. Classify fields by sensitivity, minimise what leaves your boundary, and record exactly what was sent to whom — that record is what your privacy review, your incident response, and your customer commitments will all be built from.

Operationally, data classification before delegation should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

## Formalism and measurement

Delegation is worth it only when the expected value of an accepted artefact exceeds the full cost stack: your agent's tokens, the remote fee, verification, and the expected loss from a bad artefact that slips through.

$$
\text{Expected value} = P(\text{accept}) \cdot V - \left(C_{\text{client}} + C_{\text{remote}} + C_{\text{verify}} + P(\text{bad}) \cdot L\right)
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: a quote-sourcing task is worth USD 40 of analyst time when accepted. The remote agent charges USD 6, your client agent costs USD 1.50 in tokens, programmatic verification costs USD 0.20, acceptance probability is 0.85, and a bad quote that slips through costs USD 120 in rework with probability 0.03. Expected value = 0.85 x 40 - (1.50 + 6 + 0.20 + 0.03 x 120) = 34 - 11.30 = USD 22.70 per task. Remove verification and the slip-through probability rises to 0.12: expected value falls to 34 - (7.50 + 14.40) = USD 12.10. Verification costing twenty cents bought ten dollars of expected value — the usual shape of this trade.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="A2A and agent-to-agent protocols awareness flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Discover Agent</tspan><tspan x="72" dy="15">Card</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Delegate task</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Verify artefact</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Score</tspan><tspan x="567" dy="15">reliability</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a delegation scorecard: per remote agent, acceptance rate, slip-through rate, latency distribution, and cost per accepted task, reviewed like a vendor SLA. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Acceptance rate | Share of delegated tasks whose artefacts pass acceptance checks | Early warning before users or auditors find the problem. |
| Slip-through rate | Bad artefacts accepted, found later by users or audits | Early warning before users or auditors find the problem. |
| Cost per accepted task | All-in delegation cost divided by accepted artefacts | Early warning before users or auditors find the problem. |

The failure to design against first is this: a plausible-looking wrong artefact is accepted because nobody wrote machine-checkable acceptance criteria, and the error surfaces at the customer. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects decide whether an agent feature survives contact with production. Every additional step multiplies the chance of a silent deviation, so reliability must be budgeted per step, not quoted per demo. Latency and cost also compound: a design that is charming at three tool calls can be unusable at thirty, both because the user waits and because each intermediate artefact becomes context that later steps must re-read. State is the third compounding quantity — the longer a task runs, the more its working memory diverges from the systems of record it touches, and the more a resume, retry, or partial failure needs an explicit reconciliation rule rather than a hopeful re-run. Finally, autonomy changes the user's job from doing to supervising, and supervision is itself work that must be designed, staffed, and measured; an agent that saves ten minutes of execution but creates twelve minutes of checking has negative value no matter how impressive the trajectory looks in a launch review.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. A supplier agent is 30% cheaper but its acceptance rate is 70% versus 92% for the incumbent. When is switching right?**

Answer: Compare cost per accepted task, not fee per task. At fees of USD 7 versus USD 10, cost per accepted task is 7/0.70 = USD 10.00 versus 10/0.92 = USD 10.87 — the cheaper agent wins on that term, but only if slip-through rates and rework costs are comparable; a higher slip-through rate can reverse the answer, which is why the scorecard needs all three numbers.

**Practice 2. Why is input-required a first-class state rather than an error?**

Answer: Because a peer agent, unlike a tool, can legitimately need clarification to produce a correct outcome. Modelling it as a state lets your product surface the question, pause budgets and clocks, and resume — instead of treating a reasonable question as a failure and retrying blindly.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether acceptance rate is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit discovery and the agent card — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: MCP versus A2A in one line?**
A: MCP connects agents to tools and data; A2A connects agents to other agents as opaque peers. Most systems need the first today and may need the second for cross-company workflows.

**Q: When delegate to an external agent rather than build?**
A: The capability is specialised, the provider holds data or licences you lack, volume is low or spiky, and you can write acceptance criteria that catch bad output cheaply.

**Q: How do you price a product built on delegated agents?**
A: Bundle remote fees with margin for verification and failure handling, cap per-task spend, and never let an unbounded remote task run against a fixed-price user plan.

**Q: Biggest risk in multi-vendor agent chains?**
A: Compounding opacity — nobody can reconstruct why the final artefact is wrong. Require task IDs, artefacts and status history at every hop for audit.

**Q: Is A2A ready for production dependence?**
A: The concepts — cards, task states, artefacts — are sound and worth designing around; treat any specific protocol version as replaceable and keep your delegation layer protocol-agnostic.

## Cheat sheet
- A2A: Agent Cards for discovery, tasks with states including input-required, artefacts as outputs.
- Tools are exact operations; peer agents are opaque outcome contracts.
- Verification and acceptance criteria are the product, not the transport.
- Carry lineage and depth limits to prevent delegation loops.
- Classify data before it crosses to another operator's agent.
- Design protocol-agnostic; the standard is still settling.

## Sources

- Anthropic, “Building Effective Agents” (engineering guide): https://www.anthropic.com/engineering/building-effective-agents
- Yao et al., “ReAct: Synergizing Reasoning and Acting in Language Models” (2022): https://arxiv.org/abs/2210.03629
- Model Context Protocol documentation: https://modelcontextprotocol.io/
