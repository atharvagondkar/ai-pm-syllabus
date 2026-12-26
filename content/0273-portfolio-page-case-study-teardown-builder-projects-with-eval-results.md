---
title: portfolio page (case study, teardown, builder projects with eval results)
group: TRACK E — Interview and Career Execution
order: 273
---
# portfolio page (case study, teardown, builder projects with eval results)

## Definition

A portfolio page is a single public page that collects your proof of work: one or two case studies of shipped product work, a teardown of an existing product, and builder projects with evaluation results. For AI PM candidates it answers the question CVs cannot — can this person actually do the work, and how do they think when the model is wrong?

## Intuition

Hiring managers are sceptical of claims and short on time. A portfolio converts assertion into inspection: the case study shows judgement on real constraints, the teardown shows product sense on a product you do not own, and the builder project shows hands-on fluency with models, prompts, and evals. Each artefact should be skimmable in three minutes and deep enough to survive thirty minutes of questioning, because anything published becomes interview material.

## Diagram

```text
Portfolio: positioning -> 1-2 case studies -> teardown
  -> builder projects with eval results, cost and latency
```

## How it works

Structure the page as an argument, not a gallery:

```
Header:    name, positioning line, contact, CV link
Case study 1-2: problem, your role, options, decision, metrics, lessons
Teardown:  product, segment, journey pains, 3 proposals with trade-offs
Builder project(s): what you built, architecture, eval set + results,
                    cost/latency, failure examples, what you would do next
Writing:   3-5 best posts, linked
Footer:    topics you can speak on, availability for community sessions
```

Case studies must separate your decisions from the team's, anonymise confidential details, and include the metric movement with its attribution method. Teardowns should pick a product in your target domain, walk a real journey with screenshots you took yourself, and propose changes with prioritisation logic — including one proposal you reject and why. Builder projects are where AI PM portfolios differentiate: show the eval, not just the demo. Report dataset size and construction, the metric (accuracy, acceptance rate, rubric score), baseline comparison, cost per task, latency, and three failure examples with your analysis. A small project with honest evals beats an impressive demo with no measurement, because it mirrors production work.

Keep the page fast, readable on mobile, and current. Date each artefact. Remove or archive work that no longer represents your level rather than letting it dilute the signal.

## Worked example (hypothetical)

Hypothetical builder project entry: "Dispute-letter drafter — given a transaction and a customer description, drafts a dispute summary for agent review. Built with a hosted LLM, retrieval over policy documents, structured output. Eval: 120 historical cases labelled by two reviewers; draft acceptance (sent with minor edits) 68%, major-edit 22%, reject 10%; average handle time in shadow test down from 11 to 7 minutes. Cost: roughly 0.04 per draft at current API pricing, labelled as an estimate. Failures: invented a policy clause in 3 of 120 cases — mitigated by citation-required output and a blocked-topics list; misread amounts when descriptions contained multiple transactions." That paragraph, with a link to the repo and eval table, tells a hiring manager more than any bullet about "AI strategy". The case study beside it shows the same thinking at organisational scale.

## Comparisons & trade-offs

| Artefact | Proves | Effort | Risk |
| --- | --- | --- | --- |
| Shipped-work case study | Judgement, impact, collaboration | Medium; confidentiality care | Over-claiming scope |
| Product teardown | Product sense, domain interest | Low-medium | Superficial feature lists |
| Builder project with evals | Hands-on AI fluency, measurement | Medium-high | Demo without eval reads as toy |
| Writing collection | Clarity, consistency, expertise | Ongoing | Volume over substance |
| Certificates list | Course completion | Low | Weak signal alone; keep minimal |

Trade-off: depth versus maintenance. Four strong, current artefacts outperform twelve stale ones. Budget a quarterly refresh — update metrics, replace the weakest item, check every link — or the portfolio begins arguing against you.

## Failure modes & traps

- **Demo without eval:** a slick video, no dataset, no failure analysis.
- **Confidential case studies:** employer metrics or customer details you had no right to publish.
- **Team outcomes as solo wins,** exposed by the first probing question.
- **Teardown as feature wishlist** with no segment, journey, or prioritisation.
- **Broken links, slow page, unreadable on mobile** — craft signals matter for PMs.
- **Undated, stale artefacts** implying your best work is years old.
- **Inflated metrics** that differ from CV or reference accounts.
- **No contact path** or positioning line; visitors cannot act on interest.

## Interview follow-ups

**Q: "Walk me through your builder project's eval."**
Model answer: dataset construction, labelling, metric definition, baseline, results, and the failure cluster you fixed first — in that order.

**Q: "What would you build next on this project?"**
Model answer: the improvement with the best quality-per-cost, what eval would prove it, and what you deliberately would not build.

**Q: "Your teardown criticises our competitor — what about our product?"**
Model answer: apply the same method live to their product, constructively, with segment and trade-offs; this is often the real test.

**Q: "Which case study are you least proud of?"**
Model answer: the one with the weakest outcome, what you learned, and what changed in your practice afterwards.

**Q: "How do you choose what goes on the portfolio?"**
Model answer: relevance to target roles, recency, and whether you can defend every number under questioning.

## Cheat sheet

- Page structure: positioning, case studies, teardown, builder projects, writing.
- Builder projects: architecture, eval set, results vs baseline, cost, latency, failures.
- Case studies: your decisions separated from team's; attribution method stated.
- Teardowns: segment, journey, prioritised proposals, one rejected idea.
- Date everything; quarterly refresh; remove diluting work.
- Publish only what you can defend for thirty minutes of probing.
