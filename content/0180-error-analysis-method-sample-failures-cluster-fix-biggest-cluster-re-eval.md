---
title: Error analysis method (sample failures, cluster, fix biggest cluster, re-eval)
group: TRACK B — AI Product Management (core to frontier)
order: 180
---


# Error analysis method (sample failures, cluster, fix biggest cluster, re-eval)

## Definition
Error analysis is the disciplined loop for improving AI quality: sample real failures, label and cluster them by cause, quantify clusters by frequency and severity, fix the largest harm-weighted cluster, then re-evaluate to verify improvement without regressions. It is the engine that converts eval infrastructure into product progress, and the single highest-value habit in AI product work.

## Intuition
A doctor facing a ward of sick patients does not prescribe from the doorway; she examines cases, finds that most share one infection, treats that, and re-checks. Error analysis is clinical method for AI systems. The alternative — brainstorming improvements from intuition and shipping them — is prescribing by horoscope: occasionally right, never cumulative.


## How it works / Formal theory
Step one, sample: pull failures from production (negative feedback, escalations, low judge scores, overrides) plus a random sample to estimate base rates. Read them yourself; PMs who delegate all reading lose the pattern sense that makes prioritisation good. Step two, label and cluster: assign each failure a cause from the taxonomy, extending the taxonomy when reality demands. Cluster by cause, not symptom — "wrong amount" may be retrieval, arithmetic or stale data, each with a different fix.

Step three, quantify: rank clusters by harm-weighted frequency.

```
priority(cluster) = count x severity weight x fixability
fix the top cluster; resist fixing five at once
(one change at a time keeps attribution clean)
```

Step four, fix: the cheapest intervention that addresses the cause — data refresh, prompt clarification, tool addition, routing change, model swap, UX guardrail — in roughly that order of cost. Step five, re-eval: run the golden set and regression suite, check the target cluster shrank, check nothing else regressed, then monitor production to confirm the improvement survives real distribution. Add the sampled failures to the regression suite so the cluster cannot silently regrow.

Cadence: weekly error analysis on fresh samples for active products. Each cycle should produce a ranked cluster list, one or two shipped fixes, and verified movement. Over months, this compounds into quality that competitors cannot copy by buying the same model, because the knowledge is in your failure data.

## Worked example
Hypothetical: 300 sampled failures from a travel assistant cluster as: stale fare rules from an old document 31%, date arithmetic errors 22%, missing baggage policy for one airline 14%, tone issues 9%, other 24% spread thin. Severity weights put stale fares and date errors top. Fix one: corpus refresh with document expiry dates — cheap, no model change. Re-eval: stale-fare cluster falls to 4% of failures, overall quality up 5 points. Fix two: a date-calculator tool; arithmetic cluster falls to 6%. Two cycles, two causes, verified gains — while a competitor team debates model upgrades. Note the discipline: one fix at a time, measured, before the next.

Error analysis also produces organisational memory if its artefacts are kept: dated cluster rankings, fixes shipped, verified movements. Over quarters this record shows which causes recur, which fixes actually held, and where quality investment paid. It also protects new team members from re-proposing interventions that failed last year for documented reasons. Treat the error-analysis log as a product asset, reviewed in planning, not as meeting notes that evaporate.

## Comparisons & trade-offs
| Improvement approach | Evidence base | Attribution | Typical yield |
|---|---|---|---|
| Error analysis loop | Sampled real failures, clustered | Clean, one fix at a time | High, compounding |
| Intuition-driven tweaks | Anecdotes, demos | Murky | Random walk |
| Model upgrade first | Vendor benchmarks | Confounded | Sometimes; often expensive placebo |
| Prompt rewriting wholesale | Hope | None | Regressions included free |
| More data, unexamined | Volume | Unknown | Garbage in, confidently out |

## Failure modes & traps
- **Fixing symptoms:** clustering by surface error instead of cause; five fixes for one root.
- **Five changes at once:** improvement or regression unattributable; learning lost.
- **No re-eval:** fix assumed effective; production disagrees silently.
- **Sampling only complaints:** no base rate; loudest failure mistaken for largest.
- **PM never reads failures:** prioritisation delegated to dashboards; pattern sense never develops.
- **Clusters not added to regression suite:** fixed failures regrow with the next model change.

## Deep dive: the mechanisms that decide quality

Most summaries of error analysis method (sample failures, cluster, fix biggest cluster, re-eval) stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Sampling failures honestly

Sample from production failures and low-quality outputs across slices, enough to see structure — dozens to hundreds — rather than fixing the memorable anecdote from the last meeting.

The practical test for sampling failures honestly is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Clustering by cause

Group failures by mechanism, not surface symptom: retrieval miss, reasoning slip, missing disclosure, tool error. Cause clusters point at fixes; symptom clusters point at dashboards.

Judge clustering by cause by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Prioritising by frequency times severity

Fix the cluster with the largest harm reduction per effort, which is rarely the most visible or most recent. Quantify before committing the roadmap.

The practical test for prioritising by frequency times severity is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Re-evaluation and regression capture

After the fix, re-run the eval, confirm the cluster shrank without growing others, and add representative cases to the regression suite so the failure stays fixed.

Judge re-evaluation and regression capture by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

## Formalism and measurement

Error analysis becomes roadmap input when clusters are scored by harm frequency over effort, replacing anecdote-driven prioritisation.

$$
\text{Priority}_j = \frac{\text{frequency}_j \times \text{severity}_j}{\text{fix effort}_j}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: sampling 300 failures finds clusters: missing disclosure 90 cases severity 3, retrieval misses 70 severity 5, tone slips 80 severity 1, wrong figures 25 severity 20, other 35. Harm scores: disclosure 270, retrieval 350, tone 80, wrong figures 500. The smallest cluster by count — wrong figures — carries the largest harm and goes first, likely via deterministic calculation tools rather than prompt tweaks. Without clustering and severity weighting, the team would have fixed tone because it is visible and easy, while the harmful cluster persisted. This method, repeated on a cadence, is the engine of compounding AI quality.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Error analysis method (sample failures, cluster, fix biggest cluster, re-eval) flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Sample failures</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Cluster by</tspan><tspan x="237" dy="15">cause</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Fix biggest</tspan><tspan x="402" dy="15">cluster</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Re-evaluate</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is an error analysis cadence: sampling rule, clustering taxonomy, prioritisation score, and re-evaluation gate. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Cluster harm distribution | Frequency times severity by failure cluster | Early warning before users or auditors find the problem. |
| Fix verification rate | Clusters confirmed shrunk on re-evaluation | Early warning before users or auditors find the problem. |
| Recurrence rate | Fixed clusters reappearing in later samples | Early warning before users or auditors find the problem. |

The failure to design against first is this: the team fixes memorable anecdotes while the largest harm cluster compounds untouched. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects are where evaluation programmes quietly succeed or fail. A metric that becomes a target invites optimisation against its blind spots, so every headline number needs a paired counter-metric that would move if the team were gaming the first. Sampling choices are equally consequential: an eval set drawn only from easy, recent, English-language, high-volume traffic will certify a system that fails exactly the users with the least recourse. Judge and rubric drift mean last quarter's score is not automatically comparable to this quarter's, so versioning the instrument is as important as versioning the model. And evaluation has an opportunity cost — every hour of labelling spent re-confirming a stable slice is an hour not spent probing a new failure class — which is why mature teams budget eval effort by decision value: what launch, rollback, or investment decision will this measurement actually change?

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Why cluster by cause rather than symptom?**

Answer: Fixes attach to causes. Symptom clusters mix mechanisms needing different interventions, so effort disperses and re-evaluation cannot attribute improvement.

**Practice 2. A fix shrinks its cluster but grows another. Interpretation?**

Answer: Trade-off or displacement: the change altered behaviour globally. Compare severity-weighted totals and slice effects; ship only if total harm falls without breaching dimension floors.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether cluster harm distribution is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit sampling failures honestly — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: Walk me through improving a struggling AI feature.**
A: Sample failures plus a random base-rate sample, label and cluster by cause, rank harm-weighted, fix the top cluster with the cheapest causal intervention, re-eval, add cases to regression, repeat weekly.

**Q: Why one fix at a time?**
A: Attribution. Bundled changes cannot teach you what worked, and regressions hide inside improvements.

**Q: Largest cluster is hard; second is easy. Order?**
A: Harm-weighted priority with fixability factored in; shipping the easy win while scoping the hard one is legitimate if the ranking is explicit.

**Q: How many failures to sample?**
A: Enough for cluster proportions to stabilise — typically 200-400 for a major analysis, smaller weekly refreshes once the taxonomy is stable.

**Q: Error analysis versus A/B testing?**
A: Error analysis finds and fixes causes offline and in production samples; A/B tests verify user-level impact of changes. They sequence: analyse, fix, then test where stakes justify.

## Cheat sheet
- Sample failures, cluster by cause, rank harm-weighted, fix top, re-eval.
- Read failures personally; pattern sense is a PM asset.
- Cheapest causal fix first: data, prompt, tool, routing, model, UX.
- One change at a time for clean attribution.
- Add fixed failures to the regression suite permanently.
- Weekly cadence compounds into uncopyable quality.

## Sources

- OpenAI, “Working with evals” (developer documentation): https://platform.openai.com/docs/guides/evals
- Hamel Husain, “Your AI Product Needs Evals”: https://hamel.dev/blog/posts/evals/
- Zheng et al., “Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena” (2023): https://arxiv.org/abs/2303.16634
