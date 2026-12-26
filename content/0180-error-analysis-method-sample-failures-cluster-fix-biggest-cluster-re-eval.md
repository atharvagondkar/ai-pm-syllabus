---
title: error analysis method (sample failures, cluster, fix biggest cluster, re-eval)
group: TRACK B — AI Product Management (core to frontier)
order: 180
---

# Error analysis method (sample failures, cluster, fix biggest cluster, re-eval)

## Definition
Error analysis is the disciplined loop for improving AI quality: sample real failures, label and cluster them by cause, quantify clusters by frequency and severity, fix the largest harm-weighted cluster, then re-evaluate to verify improvement without regressions. It is the engine that converts eval infrastructure into product progress, and the single highest-value habit in AI product work.

## Intuition
A doctor facing a ward of sick patients does not prescribe from the doorway; she examines cases, finds that most share one infection, treats that, and re-checks. Error analysis is clinical method for AI systems. The alternative — brainstorming improvements from intuition and shipping them — is prescribing by horoscope: occasionally right, never cumulative.

## Diagram

```text
Sample failures -> cluster by cause -> rank count x severity x fixability
  -> fix top cluster only -> re-eval -> repeat (clean attribution)
```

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

## Interview follow-ups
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
