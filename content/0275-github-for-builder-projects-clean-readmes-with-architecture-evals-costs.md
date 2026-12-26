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

```text
GitHub README: problem -> demo -> architecture -> evaluation table
  -> cost/latency -> limitations; clean repo = builder credibility
```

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

## Worked example (hypothetical)

Hypothetical repository: "invoice-extractor — extracts payee, amount, and due date from invoice photos for small-business payments." README opens with results: 200 labelled invoices, field-level accuracy 94% amount, 91% payee, 88% due date; baseline rules-only parser 71% amount accuracy; cost roughly 0.01 per invoice at current API prices, labelled estimate; p95 latency 2.8 seconds. Architecture: image preprocessing, hosted vision model with structured output, validation rules (amount cross-check, date sanity), confidence threshold routing low-confidence fields to user confirmation. Failures: handwritten amounts, multi-currency invoices, rotated scans — each with an example and mitigation status. Roadmap: fine-tuned small model for cost reduction, gated on matching 94% amount accuracy on the same golden set. A reviewer now knows the problem, the quality, the cost, and the judgement — in one screen.

## Comparisons & trade-offs

| Repository style | Signal | Weakness |
| --- | --- | --- |
| Tutorial fork, stock README | Learning activity | No original judgement shown |
| Demo app, no eval | Building energy | Toy; quality unknown |
| Project + eval table + failures | Product-grade thinking | Takes longer to document |
| Many half-finished repos | Breadth of interest | Abandonment pattern |
| Few finished, pinned, maintained | Focus and follow-through | Narrower visible range |

Trade-off: building time versus documentation time. A rough rule is one hour of README and eval write-up per four hours of building; undocumented work is invisible work. Also weigh public code against employer IP: never publish work code, data, or prompts from a job; rebuild personal versions from scratch if a concept overlaps.

## Failure modes & traps

- **Secrets committed:** API keys in history, even if later removed; rotate and scrub.
- **README as install manual** with no problem, results, or costs.
- **No eval:** accuracy claims with no dataset, baseline, or method.
- **Cherry-picked examples** only; failure cases absent, credibility lost.
- **Abandoned profile:** last commit years ago while claiming current builder skills.
- **Employer IP leakage:** copied code, prompts, or data from work projects.
- **Unrunnable project:** missing dependencies or sample data; reviewers give up.
- **Inflated claims** in README that the code and eval script do not support.

## Interview follow-ups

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

## Cheat sheet

- README order: outcome, problem, demo, architecture, eval results, cost/latency, failures, run instructions.
- Show prompt versions and the eval harness as first-class artefacts.
- Pin three to six finished projects; archive diluting work.
- Never commit secrets or employer IP; check history, not just current files.
- One hour of documentation per four hours of building.
- Every claim in the README must be reproducible from the repo.
