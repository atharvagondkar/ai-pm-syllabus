---
title: Embedded vs standalone AI placement and the buy-vs-build matrix
group: TRACK B — AI Product Management (core to frontier)
order: 443
---
# Embedded vs standalone AI placement and the buy-vs-build matrix

> B9. AI strategy, economics and transformation [P0/L2]

## Definition

Placement is the decision about where an AI capability lives in the user's world: embedded inside an existing host workflow, where users already work, or as a standalone surface — a separate app, portal or chat — that users must deliberately visit. It is distinct from the buy-versus-build decision, though the two interact: you can embed a bought model or build a standalone product. Placement also includes where the model runs — vendor cloud, your cloud, or on device — with consequences for latency, data control and cost. General build-buy-partner coverage often misses placement, yet placement frequently decides adoption: the best capability in the wrong place loses to an adequate capability inside the flow of work.

## Intuition

Users do not adopt capabilities; they adopt habits, and habits live where work already happens. Embedding borrows the host's context, identity, data and distribution: the AI sees the document, ticket or patient record the user is looking at, and its output lands where the next action occurs. Standalone surfaces must earn a new habit, re-collect context, and justify a context switch every time, but they offer focus, a tailored experience and freedom from a host's constraints or roadmap. Think of spell-check inside the editor versus a separate proofreading website: the embedded version wins on friction even if the standalone tool is cleverer. The question is never which is better in general, but where this user's workflow, data and attention already are.

## How it works / Formal framework

Decide placement from workflow evidence: where the task starts, what context it needs, how often it occurs, what the output feeds into, and what switching would cost. Frequent, context-rich, in-flow tasks favour embedding; infrequent, exploratory or cross-system tasks may justify standalone.

Then score buy versus build on five criteria, each from evidence rather than preference. **Differentiation:** does this capability win customers, or is it table stakes? **Data:** do you hold proprietary data that makes a built version materially better, and may you legally use it? **Latency and reliability:** must it respond in milliseconds, offline, or under strict uptime? **Control:** how much do you need over behaviour, safety, versioning and audit? **Exit cost:** how painful is switching later, in data, integration and user habit?

```text
Score each criterion 1-5 for buy and for build.
Build only if: differentiation + data advantage are high
  AND total cost of ownership (build + run + maintain
      + eval + support) beats buy over the horizon
  AND you can staff it without starving the core product.
Embed if: task is frequent, context lives in the host,
  and output feeds the next in-host action.
```

Total cost of ownership must include the unglamorous tail: evaluation, monitoring, prompt and model updates, security review and support. Buying is not free of work either — integration, vendor management and exit planning remain — but the tail is usually shorter.

## Diagram

```text
                 User workflow (host)
   +------------------------------------------------+
   |  document / ticket / record                    |
   |        |                                       |
   |   [embedded AI] --> output in place            |
   +------------------------------------------------+
                     vs
   User leaves host --> [standalone AI surface]
                     --> copy context in,
                         copy result back
```

## Worked example

Hypothetical example: a firm wants AI summaries of customer calls for its sales team. Option A embeds summaries in the customer-relationship system where reps already log calls; Option B is a standalone call-intelligence portal. Workflow evidence shows, hypothetically, reps open the host system 30 times daily and would visit a portal perhaps twice weekly, and summaries matter most when preparing the next call inside the host. Placement: embedded. Buy versus build: transcription and summarisation are not differentiating, the firm holds no unique training data, latency needs are modest, control needs are moderate (retention and audit), and exit cost is manageable if summaries are stored in the host. Scoring favours buying the capability and embedding it. Hypothetical arithmetic: building might cost two engineers for six months plus ongoing maintenance, while buying costs a per-seat fee; at 200 seats the fee is hypothetically USD 8,000 monthly, far below build cost, and time-to-value is weeks rather than quarters. The matrix makes the reasoning auditable rather than vibes-based.

## Comparisons & trade-offs

| Choice | Adoption | Context access | Control | Cost profile |
|---|---|---|---|---|
| Embedded, bought | High, borrows habit | Rich, in-host | Vendor-dependent | Fees + integration |
| Embedded, built | High | Rich | Full | Build + maintenance tail |
| Standalone, bought | Must earn habit | Copied in manually | Vendor-dependent | Fees, low build |
| Standalone, built | Must earn habit | You design it | Full | Highest total cost |
| Hybrid: embed + deep link | High, with depth | Rich | Mixed | Moderate complexity |

## Failure modes & traps

The first trap is standalone-by-default because it demos well, while users quietly refuse the context switch. Second is embedding into a host you do not control, whose roadmap, pricing or API limits can strand you; assess host risk explicitly. Third is building for differentiation that customers do not perceive, while underinvesting in the workflow integration they do perceive. Fourth is ignoring exit cost until renewal, when data formats, fine-tuned artefacts and user habits make leaving expensive; negotiate export and deletion terms early. Fifth is latency and data-residency surprises: a bought cloud model may breach a customer's residency requirement or feel sluggish in-flow, pushing you towards a different run location. Finally, beware scoring matrices filled with asserted rather than evidenced numbers; every score should cite workflow observation, a quote, a benchmark or a contract clause.

## Interview follow-ups

1. **How do you choose embedded versus standalone?** From workflow evidence: task frequency, where context lives, where output is consumed, and switching cost; frequent in-flow tasks embed.
2. **When does building beat buying?** When differentiation and proprietary data advantage are real, control needs are high, and total cost of ownership over the horizon still wins.
3. **What hidden costs does building carry?** Evaluation, monitoring, model updates, security, support and the opportunity cost of engineers not working on the core product.
4. **How do you manage vendor exit risk?** Contractual export and deletion rights, storing outputs in your systems, abstraction layers, and periodic re-scoring of the matrix.
5. **Where should the model run?** Trade latency, data control, cost and reliability: on-device or private cloud for sensitive or latency-critical work, vendor cloud for speed and capability.

## Mastery check

- Score one use case on the buy-versus-build matrix — differentiation, data, latency, control, exit cost — and defend embed versus standalone with user-workflow evidence.
- Explain in 60 seconds why placement can matter more than model quality, with one example.
- State the conditions under which you would reverse your placement decision, and what evidence would trigger the reversal.

## Sources

- Manish Lad: https://www.linkedin.com/posts/manish-lad_in-the-last-few-years-i-have-been-spending-activity-7367889246851960833-67ve
