---
title: GitHub for builder projects (clean READMEs with architecture, evals, costs)
group: TRACK E — Interview and Career Execution
order: 275
---

# GitHub for builder projects (clean READMEs with architecture, evals, costs)

## Definition

GitHub for builder projects means using public repositories as evidence of hands-on AI product skill: working code or prototypes, documented in READMEs that explain the problem, architecture, evaluation results, and costs. For an AI PM, the repository is not judged as production engineering; it is judged as proof you can build, measure, and reason about trade-offs without waiting for a team.

## Intuition

A hiring manager will spend perhaps ninety seconds on a repository before deciding whether to dig deeper. The README is therefore the product: it must state what was built, why, how well it works, and what it costs, before any code is read. Repositories that open with installation instructions and no results signal a tutorial follower; repositories that open with an eval table and failure analysis signal a product thinker who builds.

## Diagram

<svg viewBox="0 0 650 180" width="100%" height="auto" role="img" aria-label="Flow diagram: Clean README to Architecture to Evals + costs to Reproducibility" style="max-width:650px;display:block;margin:1rem auto;color:inherit"><rect x="10" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="80" y="90" text-anchor="middle" fill="currentColor" font-size="13">Clean README</text><line x1="150" y1="90" x2="170" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="170,90 160,84 160,96" fill="currentColor"/><rect x="170" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="240" y="90" text-anchor="middle" fill="currentColor" font-size="13">Architecture</text><line x1="310" y1="90" x2="330" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="330,90 320,84 320,96" fill="currentColor"/><rect x="330" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="400" y="90" text-anchor="middle" fill="currentColor" font-size="13">Evals + costs</text><line x1="470" y1="90" x2="490" y2="90" stroke="currentColor" stroke-width="2"/><polygon points="490,90 480,84 480,96" fill="currentColor"/><rect x="490" y="55" width="140" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="560" y="90" text-anchor="middle" fill="currentColor" font-size="13">Reproducibility</text><text x="325" y="160" text-anchor="middle" fill="currentColor" font-size="12">Feedback: measure outcomes at each stage; failures route back for correction, not silently forward.</text></svg>

*Figure: Clean README → Architecture → Evals + costs → Reproducibility. Read the diagram as a control system, not a poster: each stage produces evidence the next stage depends on, and the feedback path — measurement, exception handling, correction — is where product quality is actually decided. When something breaks in production or in an interview case, locate the failing stage first; most root causes are stage-local (bad inputs, weak validation, missing feedback) rather than mysterious system-wide failures.*

## How it works

A README structure that serves both skimmers and probers:

```
# Project name - one-line outcome statement
Problem: user, pain, why AI (and why not rules alone)
Demo: screenshot/GIF or sample input-output pairs
Architecture: diagram or short list - model, retrieval, tools, storage
Evaluation: dataset size/source, metrics, baseline, results table
Cost & latency: per-task cost estimate, p50/p95 latency, model choices
Failure modes: 3 real examples, mitigations, known limits
Run it: setup steps, environment variables, sample data
Roadmap: next improvement and the eval that would prove it
```

Repository hygiene matters: meaningful commit history rather than one giant upload, no secrets or API keys ever committed, a licence file, issues or notes showing iteration, and pinned repositories on your profile limited to your best three to six. Code quality bar for a PM: readable, modular enough to explain, with prompts and eval scripts visible as first-class artefacts — prompt versions and golden sets are product decisions, so show them. Include the eval harness itself; a script that reproduces your results table is worth more than the table alone.

Choose projects that mirror target-role problems: document extraction, support drafting, transaction categorisation, eval tooling. Small and finished beats large and abandoned; archive or delete tutorial forks that dilute the profile.

## Deep dive: operating anatomy

Three structural points separate expert handling of this topic from surface familiarity. Each one changes what you would build, measure or say in a review.

**1.** GitHub READMEs are product documents: problem, architecture diagram, how to run, eval results, cost/latency, limitations and roadmap — readable in 3 minutes.

**2.** Eval tables with baselines and failure analysis signal production AI judgement more than model-name dropping.

**3.** Repository hygiene — no secrets, sensible structure, licences, issues — is itself assessed as engineering-adjacent credibility for AI PM roles.

A useful discipline is to state, for any proposal in this area, four things explicitly: who bears the risk if it goes wrong, what evidence would prove it is working, what the failure mode looks like for the worst-affected segment (not the average user), and what the exit or rollback path is. Proposals that cannot answer those four questions are not ready, however elegant the mechanism. In regulated financial contexts a fifth question applies: which rule, licence condition or supervisory expectation constrains the design, and who owns compliance with it. Naming the constraint early is faster than discovering it in review, and it signals the judgement senior stakeholders are actually assessing.

## Worked example

Hypothetical repository: "invoice-extractor — extracts payee, amount, and due date from invoice photos for small-business payments." README opens with results: 200 labelled invoices, field-level accuracy 94% amount, 91% payee, 88% due date; baseline rules-only parser 71% amount accuracy; cost roughly 0.01 per invoice at current API prices, labelled estimate; p95 latency 2.8 seconds. Architecture: image preprocessing, hosted vision model with structured output, validation rules (amount cross-check, date sanity), confidence threshold routing low-confidence fields to user confirmation. Failures: handwritten amounts, multi-currency invoices, rotated scans — each with an example and mitigation status. Roadmap: fine-tuned small model for cost reduction, gated on matching 94% amount accuracy on the same golden set. A reviewer now knows the problem, the quality, the cost, and the judgement — in one screen.

## Worked numerical: decision arithmetic

README audit: 5 builder repos. Scoring 0-2 each on problem clarity, architecture, run instructions, evals, costs/limitations. Scores: 9,7,6,5,4 of 10. Fixing the bottom two (add eval tables + architecture diagrams, 3 hours) raises portfolio average from 6.2 to 7.4 and removes the weakest first impressions.

| Item | Calculation |
|---|---|
| Repos audited | 5 |
| Average before | 6.2/10 |
| Fix cost | 3 hours for bottom two |
| Average after | 7.4/10 |

**Formula:** Repo quality = clarity + architecture + evals + honesty about limits. **Result:** Fix weakest links first; visitors sample randomly.

Recruiters and interviewers click one repo at random; the minimum quality matters more than the maximum.

Sensitivity: never commit API keys or employer code; one leaked secret outweighs every README virtue.

Note the method, because it transfers: state assumptions before arithmetic, keep units explicit, compute the decision-relevant quantity (net contribution, risk-adjusted return, conversion impact) rather than the vanity quantity, then stress the one assumption most likely to be wrong. In interviews, narrating that sequence earns more credit than the final number; in production, it is how pricing, threshold and roadmap decisions survive scrutiny from finance, risk and engineering partners who each distrust a different assumption.

## Comparisons & trade-offs

| Repository style | Signal | Weakness |
| --- | --- | --- |
| Tutorial fork, stock README | Learning activity | No original judgement shown |
| Demo app, no eval | Building energy | Toy; quality unknown |
| Project + eval table + failures | Product-grade thinking | Takes longer to document |
| Many half-finished repos | Breadth of interest | Abandonment pattern |
| Few finished, pinned, maintained | Focus and follow-through | Narrower visible range |

Trade-off: building time versus documentation time. A rough rule is one hour of README and eval write-up per four hours of building; undocumented work is invisible work. Also weigh public code against employer IP: never publish work code, data, or prompts from a job; rebuild personal versions from scratch if a concept overlaps.

## PM metrics & instrumentation

| Metric | Definition | Target / guardrail |
|---|---|---|
| README completeness | Audit score per repo | ≥7/10 all public repos |
| Eval presence | Results table with baseline | Every AI project |
| Secret hygiene | No credentials in history | Verified |
| Freshness | Updated within 6 months | Pinned repos current |

Instrument these before launch, not after the first incident. Concretely: define each metric's numerator, denominator, segment cuts and data owner in the spec; log the events needed to compute them at decision time (including the inputs to any automated decision, so outcomes can be audited and replayed); and build the dashboard view that shows the headline metric beside its guardrails, because a metric improving while its guardrail deteriorates is usually a warning, not a win. Review cadence should match decision cadence — daily for fraud, liquidity and operational risk; weekly for funnel and quality metrics; monthly or quarterly for portfolio, conduct and capability measures. Finally, pre-commit thresholds: the value at which you would pause, roll back or escalate, agreed while calm, prevents motivated reasoning when numbers move against a launched feature.

Segmentation is non-negotiable. Averages conceal concentrated harm and concentrated value: cut every metric by the dimensions along which risk and behaviour actually vary — customer segment, channel, geography, ticket size, tenure, vulnerability indicators where lawful and appropriate. If a segment is too small to measure, that is itself a finding about launch scope.

## Decision & experiment design

Frame the next decision in this area as an explicit bet: hypothesis, primary metric, guardrails, minimum detectable effect, duration and the decision each outcome triggers. Where randomised experiments are feasible and ethical, use them with pre-registered success criteria; where they are not — pricing changes with fairness duties, risk controls, regulatory deadlines — use phased rollouts, holdout geographies or segments, champion/challenger comparisons and before/after analysis with matched cohorts, and say plainly what causal confidence the design can and cannot support. Beware the three standard self-deceptions: peeking at results until significance appears, attributing seasonal or mix shifts to your change, and declaring victory on a proxy metric whose link to the real outcome was never validated. A short decision memo recording assumptions, alternatives rejected and reversal triggers is worth more than a long post-hoc justification.

## Failure modes & traps

- **Secrets committed:** API keys in history, even if later removed; rotate and scrub.
- **README as install manual** with no problem, results, or costs.
- **No eval:** accuracy claims with no dataset, baseline, or method.
- **Cherry-picked examples** only; failure cases absent, credibility lost.
- **Abandoned profile:** last commit years ago while claiming current builder skills.
- **Employer IP leakage:** copied code, prompts, or data from work projects.
- **Unrunnable project:** missing dependencies or sample data; reviewers give up.
- **Inflated claims** in README that the code and eval script do not support.

Two further traps apply across this whole domain. First, optimising the measured proxy while the real outcome rots: approval rate without fraud and complaint guardrails, alert volume without precision, application volume without conversion, engagement without primary-account behaviour. Every headline metric needs a named counter-metric owned by someone with authority to stop the line. Second, silent scope creep in automated decisions: a model, rule or process approved for one segment, ticket size or purpose gradually applied to others without revalidation. Periodic re-approval against current usage — not original intent — is the control.

## Interview answers

**Q: "Talk me through this repository's architecture."**
Model answer: user flow first, then model role, data flow, validation, and where human confirmation sits — matching the README diagram.

**Q: "How did you build your eval set?"**
Model answer: source, size, labelling process, edge-case inclusion, and how you avoided tuning on the test set.

**Q: "What would break first at 100x volume?"**
Model answer: cost per task, rate limits, latency tail, and the failure class that scales worst — with the mitigation order.

**Q: "Why this model and not a cheaper one?"**
Model answer: quality delta on your golden set versus cost delta, with the threshold at which you would switch.

**Q: "What did building this teach you that reading would not?"**
Model answer: a concrete lesson — for example, structured-output failures clustering on one field — and how it changed your product judgement.

**Model-answer structure for this topic.** Open with the definition in one sentence, then the mechanism (who does what, where risk and money sit), then a number (the worked arithmetic above, with assumptions stated), then the trade-off and failure mode, and close with how you would measure success. That five-part spine — definition, mechanism, number, trade-off, metric — answers most follow-ups before they are asked and signals senior structure. If pushed on an area you do not know, say what you know, reason from first principles visibly, and state what you would verify; calibrated honesty outscores fluent invention, especially in regulated domains where interviewers test for it deliberately.

## Practice

**Exercise 1 (numerical).** Recompute the worked numerical above with the key assumption changed by ±30% (volume, rate or conversion, whichever drives the result). State whether the decision flips, and at what threshold value it would flip. *Method:* solve for the break-even value of that assumption algebraically before substituting numbers; break-even thinking is the transferable skill.

**Exercise 2 (judgement).** What single addition most improves a builder repo?

*Worked solution:* An eval results table — quality vs baseline, cost, latency, known failures. It converts a demo into evidence of production judgement.

**Exercise 3 (design).** Draft a one-page spec for improving this area in a product you know: problem and segment, mechanism, primary metric and two guardrails from the table above, risks and compliance constraints, phased rollout with rollback trigger, and the decision memo you would write if results were ambiguous. Time-box to 45 minutes; review against the four questions in the deep-dive section (risk bearer, evidence, worst-affected segment, exit path).

## Cheat sheet

- README order: outcome, problem, demo, architecture, eval results, cost/latency, failures, run instructions.
- Show prompt versions and the eval harness as first-class artefacts.
- Pin three to six finished projects; archive diluting work.
- Never commit secrets or employer IP; check history, not just current files.
- One hour of documentation per four hours of building.
- Every claim in the README must be reproducible from the repo.
- Decision arithmetic: state assumptions, compute net/risk-adjusted value, stress the fragile assumption, know the break-even.
- Every headline metric needs a guardrail counter-metric with an owner empowered to pause or roll back.
- Segment before concluding: averages hide concentrated harm and value.
- Interview spine: definition → mechanism → number → trade-off/failure → metric.

## Sources

Primary and authoritative sources for verification and deeper reading (regulator, scheme, standards-body and employer publications; check for updates, as rules and guidance change):

- GitHub Docs — READMEs, repositories and profile guidance: https://docs.github.com/
- LinkedIn Help — profile and Page guidance: https://www.linkedin.com/help/linkedin
- Google re:Work — structured interviewing and hiring research: https://rework.withgoogle.com/
