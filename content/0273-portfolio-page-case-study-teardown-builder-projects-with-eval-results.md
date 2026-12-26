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

<svg viewBox="0 0 650 180" width="100%" height="auto" role="img" aria-label="Flow diagram: Case study to Teardown to Builder project to Eval results" style="max-width:650px;display:block;margin:1rem auto;color:inherit"><rect x="10" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="80" y="90" text-anchor="middle" fill="currentColor" font-size="13">Case study</text><line x1="150" y1="90" x2="170" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="170,90 160,84 160,96" fill="currentColor"/><rect x="170" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="240" y="90" text-anchor="middle" fill="currentColor" font-size="13">Teardown</text><line x1="310" y1="90" x2="330" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="330,90 320,84 320,96" fill="currentColor"/><rect x="330" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="400" y="90" text-anchor="middle" fill="currentColor" font-size="13">Builder project</text><line x1="470" y1="90" x2="490" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="490,90 480,84 480,96" fill="currentColor"/><rect x="490" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="560" y="90" text-anchor="middle" fill="currentColor" font-size="13">Eval results</text><text x="325" y="160" text-anchor="middle" fill="currentColor" font-size="12">Feedback: measure outcomes at each stage; failures route back for correction, not silently forward.</text></svg>

*Figure: Case study → Teardown → Builder project → Eval results. Read the diagram as a control system, not a poster: each stage produces evidence the next stage depends on, and the feedback path — measurement, exception handling, correction — is where product quality is actually decided. When something breaks in production or in an interview case, locate the failing stage first; most root causes are stage-local (bad inputs, weak validation, missing feedback) rather than mysterious system-wide failures.*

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

## Deep dive: operating anatomy

Three structural points separate expert handling of this topic from surface familiarity. Each one changes what you would build, measure or say in a review.

**1.** A portfolio page converts claims into inspectable evidence: one deep case study, one product teardown, builder projects with architecture, evals and costs.

**2.** Eval results separate AI PM portfolios from slideware: golden sets, quality metrics, cost/latency and failure analysis show production judgement.

**3.** Write for skimmers: conclusion-first summaries, diagrams, numbers up front, depth below for those who dig.

A useful discipline is to state, for any proposal in this area, four things explicitly: who bears the risk if it goes wrong, what evidence would prove it is working, what the failure mode looks like for the worst-affected segment (not the average user), and what the exit or rollback path is. Proposals that cannot answer those four questions are not ready, however elegant the mechanism. In regulated financial contexts a fifth question applies: which rule, licence condition or supervisory expectation constrains the design, and who owns compliance with it. Naming the constraint early is faster than discovering it in review, and it signals the judgement senior stakeholders are actually assessing.

## Worked example

Hypothetical builder project entry: "Dispute-letter drafter — given a transaction and a customer description, drafts a dispute summary for agent review. Built with a hosted LLM, retrieval over policy documents, structured output. Eval: 120 historical cases labelled by two reviewers; draft acceptance (sent with minor edits) 68%, major-edit 22%, reject 10%; average handle time in shadow test down from 11 to 7 minutes. Cost: roughly 0.04 per draft at current API pricing, labelled as an estimate. Failures: invented a policy clause in 3 of 120 cases — mitigated by citation-required output and a blocked-topics list; misread amounts when descriptions contained multiple transactions." That paragraph, with a link to the repo and eval table, tells a hiring manager more than any bullet about "AI strategy". The case study beside it shows the same thinking at organisational scale.

## Worked numerical: decision arithmetic

Portfolio build plan: case study (problem, options, decision, outcome numbers) 6 hours; teardown of a payments/AI product 4 hours; builder project write-up with eval table 3 hours; page assembly 2 hours. Total 15 hours over 2 weeks. Success metric: portfolio link click-through from applications and interviewer references to it.

| Item | Calculation |
|---|---|
| Total build | 15 hours |
| Artefacts | 3, each with numbers |
| Eval table | Quality, cost, latency, failure modes |
| Maintenance | Quarterly refresh, 1 hour |

**Formula:** Portfolio value = evidence depth × skimmability. **Result:** Three strong artefacts beat ten thin ones.

Interviewers reference portfolios they can skim in 3 minutes and probe for 30; design for both.

Sensitivity: confidential employer material must be anonymised or omitted; a portfolio that leaks is a negative signal.

Note the method, because it transfers: state assumptions before arithmetic, keep units explicit, compute the decision-relevant quantity (net contribution, risk-adjusted return, conversion impact) rather than the vanity quantity, then stress the one assumption most likely to be wrong. In interviews, narrating that sequence earns more credit than the final number; in production, it is how pricing, threshold and roadmap decisions survive scrutiny from finance, risk and engineering partners who each distrust a different assumption.

## Comparisons & trade-offs

| Artefact | Proves | Effort | Risk |
| --- | --- | --- | --- |
| Shipped-work case study | Judgement, impact, collaboration | Medium; confidentiality care | Over-claiming scope |
| Product teardown | Product sense, domain interest | Low-medium | Superficial feature lists |
| Builder project with evals | Hands-on AI fluency, measurement | Medium-high | Demo without eval reads as toy |
| Writing collection | Clarity, consistency, expertise | Ongoing | Volume over substance |
| Certificates list | Course completion | Low | Weak signal alone; keep minimal |

Trade-off: depth versus maintenance. Four strong, current artefacts outperform twelve stale ones. Budget a quarterly refresh — update metrics, replace the weakest item, check every link — or the portfolio begins arguing against you.

## PM metrics & instrumentation

| Metric | Definition | Target / guardrail |
|---|---|---|
| Artefact count/depth | Deep pieces with numbers | ≥3 |
| Eval presence | Builder projects show evals/costs | 100% |
| Skim test | Value clear in 3 minutes | Peer-tested |
| Referral rate | Interviewers citing portfolio | Tracked |

Instrument these before launch, not after the first incident. Concretely: define each metric's numerator, denominator, segment cuts and data owner in the spec; log the events needed to compute them at decision time (including the inputs to any automated decision, so outcomes can be audited and replayed); and build the dashboard view that shows the headline metric beside its guardrails, because a metric improving while its guardrail deteriorates is usually a warning, not a win. Review cadence should match decision cadence — daily for fraud, liquidity and operational risk; weekly for funnel and quality metrics; monthly or quarterly for portfolio, conduct and capability measures. Finally, pre-commit thresholds: the value at which you would pause, roll back or escalate, agreed while calm, prevents motivated reasoning when numbers move against a launched feature.

Segmentation is non-negotiable. Averages conceal concentrated harm and concentrated value: cut every metric by the dimensions along which risk and behaviour actually vary — customer segment, channel, geography, ticket size, tenure, vulnerability indicators where lawful and appropriate. If a segment is too small to measure, that is itself a finding about launch scope.

## Decision & experiment design

Frame the next decision in this area as an explicit bet: hypothesis, primary metric, guardrails, minimum detectable effect, duration and the decision each outcome triggers. Where randomised experiments are feasible and ethical, use them with pre-registered success criteria; where they are not — pricing changes with fairness duties, risk controls, regulatory deadlines — use phased rollouts, holdout geographies or segments, champion/challenger comparisons and before/after analysis with matched cohorts, and say plainly what causal confidence the design can and cannot support. Beware the three standard self-deceptions: peeking at results until significance appears, attributing seasonal or mix shifts to your change, and declaring victory on a proxy metric whose link to the real outcome was never validated. A short decision memo recording assumptions, alternatives rejected and reversal triggers is worth more than a long post-hoc justification.

## Failure modes & traps

- **Demo without eval:** a slick video, no dataset, no failure analysis.
- **Confidential case studies:** employer metrics or customer details you had no right to publish.
- **Team outcomes as solo wins,** exposed by the first probing question.
- **Teardown as feature wishlist** with no segment, journey, or prioritisation.
- **Broken links, slow page, unreadable on mobile** — craft signals matter for PMs.
- **Undated, stale artefacts** implying your best work is years old.
- **Inflated metrics** that differ from CV or reference accounts.
- **No contact path** or positioning line; visitors cannot act on interest.

Two further traps apply across this whole domain. First, optimising the measured proxy while the real outcome rots: approval rate without fraud and complaint guardrails, alert volume without precision, application volume without conversion, engagement without primary-account behaviour. Every headline metric needs a named counter-metric owned by someone with authority to stop the line. Second, silent scope creep in automated decisions: a model, rule or process approved for one segment, ticket size or purpose gradually applied to others without revalidation. Periodic re-approval against current usage — not original intent — is the control.

## Interview answers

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

**Model-answer structure for this topic.** Open with the definition in one sentence, then the mechanism (who does what, where risk and money sit), then a number (the worked arithmetic above, with assumptions stated), then the trade-off and failure mode, and close with how you would measure success. That five-part spine — definition, mechanism, number, trade-off, metric — answers most follow-ups before they are asked and signals senior structure. If pushed on an area you do not know, say what you know, reason from first principles visibly, and state what you would verify; calibrated honesty outscores fluent invention, especially in regulated domains where interviewers test for it deliberately.

## Practice

**Exercise 1 (numerical).** Recompute the worked numerical above with the key assumption changed by ±30% (volume, rate or conversion, whichever drives the result). State whether the decision flips, and at what threshold value it would flip. *Method:* solve for the break-even value of that assumption algebraically before substituting numbers; break-even thinking is the transferable skill.

**Exercise 2 (judgement).** No permission to share work projects. Portfolio options?

*Worked solution:* Anonymised case studies focused on your decisions, public teardowns, and builder projects you own outright. Judgement is displayable without confidential data.

**Exercise 3 (design).** Draft a one-page spec for improving this area in a product you know: problem and segment, mechanism, primary metric and two guardrails from the table above, risks and compliance constraints, phased rollout with rollback trigger, and the decision memo you would write if results were ambiguous. Time-box to 45 minutes; review against the four questions in the deep-dive section (risk bearer, evidence, worst-affected segment, exit path).

## Cheat sheet

- Page structure: positioning, case studies, teardown, builder projects, writing.
- Builder projects: architecture, eval set, results vs baseline, cost, latency, failures.
- Case studies: your decisions separated from team's; attribution method stated.
- Teardowns: segment, journey, prioritised proposals, one rejected idea.
- Date everything; quarterly refresh; remove diluting work.
- Publish only what you can defend for thirty minutes of probing.
- Decision arithmetic: state assumptions, compute net/risk-adjusted value, stress the fragile assumption, know the break-even.
- Every headline metric needs a guardrail counter-metric with an owner empowered to pause or roll back.
- Segment before concluding: averages hide concentrated harm and value.
- Interview spine: definition → mechanism → number → trade-off/failure → metric.

## Sources

Primary and authoritative sources for verification and deeper reading (regulator, scheme, standards-body and employer publications; check for updates, as rules and guidance change):

- GitHub Docs — READMEs, repositories and profile guidance: https://docs.github.com/
- LinkedIn Help — profile and Page guidance: https://www.linkedin.com/help/linkedin
- Google re:Work — structured interviewing and hiring research: https://rework.withgoogle.com/
