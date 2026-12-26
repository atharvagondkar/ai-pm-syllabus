---
title: Version attribution: prompt, model, tool, skill and harness versions on every trace
group: Latest — Dec 2026 update
order: 381
---
# Version attribution: prompt, model, tool, skill and harness versions on every trace

> L10. Telemetry & observability for PMs (2026)

## Definition
Version attribution is the practice of stamping every trace, eval result, and feedback signal with the exact versions that produced it: prompt template version, model name and version, tool schema versions, skill or instruction-pack versions, retrieval index version, harness/agent-framework version, and experiment cohort. It makes quality changes localisable — when scores move, you can prove which component changed — and makes results reproducible months later.

## Intuition
A lab notebook that does not record which reagent batch was used cannot explain why Tuesday's experiment differed. AI systems change through many small, frequent edits across prompts, models, and tools; without version stamps on every observation, every regression investigation starts from folklore.

## Diagram

```text
trace stamped: prompt vX + model vY + tool schema vZ
             + skill vA + index vB + harness vC + cohort
        |
   score moves --> localise which component changed
```

## How it works / Formal theory
Treat the deployed system as a version tuple and log it immutably on the root span of every trace:

```
version_tuple = (prompt_v, model_id+version, tool_schema_v, skill_v,
                 retrieval_index_v, harness_v, guardrail_v, experiment_arm)
attribution coverage = traces with complete tuple / all traces   # target ≥99%
regression localisation time = time from alert to implicated component
```

Prompts and skills live in version control with semantic versions and changelogs; model versions are pinned where the provider allows, and where it does not, the provider's returned model identifier is logged per call so silent upgrades are at least detectable. Tool schemas version independently because a renamed parameter breaks agents as surely as a model swap. Retrieval index versions matter: re-embedding a corpus or changing chunking alters answers with no prompt change at all. Analysis patterns this unlocks: quality by version tuple (did the regression start exactly at prompt v43?), bisecting changes when several shipped together, canary comparisons with clean cohort separation, and eval results that cite the tuple they measured. Deployment practice follows: change one component at a time where feasible; when bundling is unavoidable, the tuple still lets you segment production data by what each user actually received. Rollback becomes precise — revert the implicated component, not the whole feature. The PM requirement is coverage and discipline: no unversioned prompt edits in production consoles, no "quick tweak" bypassing the tuple, and dashboards that default to splitting by version after every release.

## Worked example
Hypothetical: task success drops from 87% to 81% on a Tuesday. Version-split dashboard shows the drop is confined to traces with retrieval_index_v18, shipped Monday evening; prompt and model versions are unchanged, and users still on index v17 (a staggered rollout) hold at 87%. The new index used larger chunks, diluting precise passages. Rollback of the index alone restores 86.5% within hours. Without attribution, the team would have spent days suspecting the model provider. Localisation time: 40 minutes, most of it confirming the split.

## Comparisons & trade-offs
| Practice | Localisation power | Overhead |
|---|---|---|
| No version stamps | Anecdote-driven debugging | Zero until the first incident |
| Model version only | Catches provider swaps | Blind to prompt/tool/index changes — the frequent ones |
| Full version tuple on traces | Bisect any component; clean canaries | Requires release discipline across teams |
| Tuple + one-change-at-a-time deploys | Fastest, unambiguous attribution | Slower release cadence for bundled work |

## Failure modes & traps
- **Console edits:** prompts tweaked directly in a vendor UI with no version bump; the tuple lies by omission.
- **Floating model aliases:** "latest" endpoints change behaviour silently; pin or log returned model IDs.
- **Partial coverage:** subagents or background jobs emit traces without the tuple, hiding exactly the paths that break.
- **Version without changelog:** knowing v43 shipped is useless without what changed in v43; link versions to diffs.
- **Eval–production mismatch:** eval results recorded without the tuple cannot be compared with production quality later.

Attribution also protects the team in vendor and customer conversations: when a provider disputes that their model changed, logged model identifiers and quality-by-version splits are evidence; when a customer reports a regression, the tuple shows exactly what their tenant received and when. Retention of version metadata should outlive trace content — even after payloads are deleted for privacy, the tuple and outcome labels preserve the ability to analyse historical quality. Treat the tuple as part of the product's audit record, with the same care as financial logs.

## Interview follow-ups
**Q: Quality regressed overnight, nobody deployed. First checks?** A: Version splits: provider model ID changes, retrieval index rebuilds, tool schema updates, guardrail changes — then input-mix drift if versions are clean.
**Q: What do you require from engineering before launch?** A: Complete version tuple on every trace with ≥99% coverage, pinned or logged model versions, prompt/skill versioning in source control, and version-split quality dashboards.
**Q: Several changes must ship together. How do you stay safe?** A: Stagger by cohort where possible, keep per-component rollback ready, and rely on tuple segmentation to isolate effects in production data.
**Q: Why version retrieval indexes?** A: Chunking, embedding model, or corpus changes alter answers as much as prompt edits; unattributed, they are invisible suspects.
**Q: How do you enforce discipline?** A: Make the tuple automatic in the harness, block unversioned production edits by process and permissions, and report attribution coverage as a quality metric.

## Cheat sheet
- Log the full tuple: prompt, model, tools, skills, index, harness, guardrails, cohort.
- Attribution coverage ≥99%; version-split dashboards after every release.
- Pin model versions or log returned IDs to catch silent provider changes.
- Link each version to its diff/changelog; keep per-component rollback.
- No unversioned production prompt edits — ever.
