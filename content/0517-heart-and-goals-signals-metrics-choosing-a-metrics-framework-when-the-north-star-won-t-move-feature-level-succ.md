---
title: 'HEART and Goals–Signals–Metrics: choosing a metrics framework when the North Star won''t move — feature-level success, guardrails and when AARRR/funnel framing misleads'
group: Latest — Dec 2026 update
order: 517
---
# HEART and Goals–Signals–Metrics: choosing a metrics framework when the North Star won't move — feature-level success, guardrails and when AARRR/funnel framing misleads

> Metrics, analytics and experimentation · AI PM

## Definition

**HEART** is Google's user-centred metrics framework — **Happiness, Engagement, Adoption, Retention, Task success** — published by Rodden, Hutchinson and Fu at CHI 2010 for measuring user experience on large-scale web applications. **Goals–Signals–Metrics (GSM)** is the process that accompanies it: for each HEART category you actually use, state the **goal** (the user outcome you want), identify **signals** (observable user behaviour or attitudes that indicate the goal is being met), and only then define **metrics** (the tracked numbers derived from those signals). The order is the discipline. Teams that start from a dashboard and work backwards end up optimising whatever is instrumented; GSM forces the outcome to be named before the number exists. Two facts from the primary paper are routinely dropped in secondary summaries: not every HEART category is appropriate for every product or feature — selecting and skipping categories is part of the method — and HEART is a framework for user experience, not for revenue, cost, or business health, so it must be paired with business and guardrail metrics it does not itself supply.

> Evidence note: this lesson was triggered by a seed post by Malay Krishna, 2026-12-29, https://lnkd.in/p/ddwqPRnn, whose thesis is that frameworks will not make you a good PM but not knowing them makes you slower — a framework is a starting structure, not the answer. The seed's six frameworks are in an image, were not text-verifiable, and are **not reconstructed here**; nothing in this lesson is taught from that image, and the post's course/mentorship promotion is ignored. Framework-selection and counterpoint posts cited below are author claims, not norms. The method is taught from the Rodden et al. primary source. Hypothetical numbers are labelled.

## Intuition

Most features will never move the North Star detectably. A redesigned settings page, a faster export, an accessibility fix, a reliability improvement in a niche workflow — each matters to the users it touches, and each is invisible in a company-level metric diluted by every other surface, cohort and season. A PM who can only define success as North Star movement has two bad options: claim credit for noise, or declare the work unmeasurable and argue from vibes. HEART/GSM is the third option: define success at the level the feature actually operates — did the affected users complete the task more successfully, adopt the capability, come back to it, and report being happier — while guardrails prove the local win did not export damage elsewhere. The framework-choice question is therefore a decision-level question. Company strategy wants a North Star and an input tree. A feature launch wants HEART categories selected for that feature, built through GSM. An experiment readout wants a pre-registered primary metric, guardrails with veto power, and a decision rule. A growth diagnosis wants funnel or AARRR framing to localise where users leak. Using the company tool for the feature decision — or the funnel tool for a task-success problem — is the commonest metrics-framework error, and it produces precise answers to the wrong question.

## How it works / Formal framework

- **The five HEART categories, precisely.** **Happiness** is attitudinal: satisfaction, perceived ease, Net Promoter-style or in-product survey responses. It is the only category that directly asks users, which makes it slow, sample-biased and lagging — and sometimes the only honest signal for trust, delight or perceived quality. **Engagement** is behavioural intensity: frequency, depth or duration of use *for users who use the feature*, meaningful only when more use genuinely means more value (it misleads for efficiency tools, where success is less time spent). **Adoption** is new users of a feature or product in a period — the right lens for launches and discoverability. **Retention** is users still active after a defined interval — the right lens for habit and ongoing value, and the category that exposes novelty spikes. **Task success** is effectiveness, efficiency and error rate on a defined task: completion rate, time on task, abandonment, error and retry rates. For utility features this is usually the primary category.
- **GSM is applied per selected category, not once globally.** For Task success on an export feature: goal — users get a correct file out without help; signals — export completion, retries, support contacts about exports; metrics — completion rate per attempt, median time to completed export, export-related tickets per 1,000 exports. For Happiness on the same feature: goal — users trust the output; signal — post-export survey response; metric — percentage rating the export as meeting their need, with response rate reported beside it so a tiny self-selected sample cannot pose as a population. Writing the goal first exposes vanity metrics immediately: if no plausible goal sentence ends with the metric you proposed, the metric is decoration.
- **Selection is a feature of the method.** Rodden et al. state that not all categories apply to all products. A one-off migration tool has no meaningful Retention. A background sync improvement has no meaningful Engagement — more syncs is not more value. Forcing all five categories onto every feature produces five dashboards, four of them noise, and invites cherry-picking whichever moved. The defensible move is to name the two or three categories that carry the decision, state explicitly why the others are skipped, and record that reasoning before launch, not after results arrive.
- **Framework choice by decision level.** Company or product-line strategy: North Star plus input/driver tree, because the question is whether the whole system creates customer value that leads revenue — the Amplitude North Star Playbook scopes the framework exactly there and explicitly not as a roadmap or prioritisation method. Feature success: HEART×GSM, because the question is whether this capability helped its users, at a grain where the effect is detectable. Experiment readout: one primary metric (often a HEART-derived task-success or adoption metric), guardrails, and a pre-registered ship/no-ship rule; the framework's job is decision discipline, not exploration. Growth diagnosis: funnel/AARRR framing (Acquisition, Activation, Retention, Referral, Revenue) to localise leakage between stages. AARRR misleads when the problem is within-stage task quality — a funnel can show healthy conversion through a step users hate — and when stages are forced onto products with no referral or revenue event at feature level. Funnels answer *where*; HEART answers *how well for the user*; North Star answers *whether the system is winning*. Confusing the three is a category error, not a metrics disagreement.
- **Guardrails have veto power, or they are decoration.** HEART has no revenue, cost, trust or safety category. A feature can raise Engagement and Adoption while raising support cost, error severity, notification fatigue or churn in an adjacent cohort. Pair every HEART readout with guardrails chosen from the damage the feature could plausibly do: error and escalation rates, latency, cost per successful task, complaint and opt-out rates, retention of the broader product, and any regulated or trust metric the surface touches. Pre-register the guardrail thresholds and the rule: a primary-metric win with a guardrail breach is not a ship, it is a redesign brief.
- **Detectability is arithmetic, not optimism.** If a feature touches a small share of users, its maximum plausible North Star effect is bounded by that share, and usually sits far below the North Star's week-to-week noise. State the bound before launch; it converts "the North Star didn't move" from a post-hoc excuse into a predicted, irrelevant observation, and it justifies the feature-level primary metric.

$$ \text{max North Star lift} \;\le\; \text{share of North Star events the feature can touch} \times \text{relative improvement on those events} \qquad \text{task success rate} = \frac{\text{tasks completed without error or help}}{\text{tasks attempted}} $$

## Diagram

```text
Decision level            Framework                  Question it answers
company / product line -> North Star + input tree -> is the system creating value?
feature launch         -> HEART x GSM (selected)  -> did this help its users?
experiment readout     -> primary + guardrails    -> ship, iterate, or kill?
growth diagnosis       -> funnel / AARRR          -> where do users leak?

HEART: Happiness (survey, lagging) · Engagement (intensity, careful)
       Adoption (new users) · Retention (still here) · Task success
GSM per category:  Goal -> Signals -> Metrics   (outcome before number)
Always pair with:  guardrails with veto (cost, errors, trust, churn)
```

## Worked example

Hypothetical worked example (illustrative numbers only): a team ships one-click export of a report that previously required a five-step wizard. The product North Star is weekly reports shared, and exports touch a hypothetical 4% of sharing events, so even a 25% relative improvement on export-driven shares bounds North Star lift at about 1% — inside weekly noise. The team therefore pre-registers HEART×GSM. Selected categories: Task success (primary), Adoption, Happiness; Engagement skipped because faster export should reduce time in the flow, Retention skipped because export is episodic. Goals and metrics: Task success — goal, users get a correct file without help; metric, completion rate per attempt and median time to file. Adoption — goal, eligible users discover one-click export; metric, share of eligible accounts using it within 28 days. Happiness — goal, users trust the output; metric, post-export "met my need" rate with response rate reported. Guardrails: malformed-file rate, export-related support tickets per 1,000 exports, p95 export latency, infrastructure cost per successful export, and overall product retention. Hypothetical result after four weeks: completion rises from 71% to 93%, median time falls from 4.1 to 0.6 minutes, adoption reaches 38% of eligible accounts, happiness is 87% positive on a 6% response rate (reported as directional only), guardrails flat except cost per export up 12%, inside the pre-registered tolerance. The North Star moves 0.3%, statistically indistinguishable from zero — exactly as the detectability bound predicted, and correctly ignored. The ship decision rests on task success and adoption with guardrails intact. Every number here is invented; the transferable part is the sequence — bound the North Star claim, select HEART categories with reasons, build each through GSM, give guardrails veto power, and report survey lag and response bias instead of hiding them.

## Failure modes

- **North Star theatre:** claiming or demanding company-metric movement from a feature whose touch-share bounds the effect below noise; credit and blame both become fiction.
- **All-five HEART:** forcing every category onto every feature, then cherry-picking whichever moved; the primary paper explicitly permits — expects — skipping categories.
- **Metric-first GSM:** starting from instrumented numbers and inventing goals to justify them; the goal sentence is the audit, so write it first.
- **Happiness without lag or bias:** quoting a survey score with no response rate, sample definition or collection lag; attitudinal data is slow and self-selected by construction.
- **Engagement for efficiency tools:** celebrating more time or more sessions in a flow whose value is finishing sooner; intensity is not value.
- **Funnel/AARRR for task quality:** healthy stage conversion hiding a hated, error-prone step; funnels localise leakage, they do not measure user success.
- **Guardrails without veto:** listing counter-metrics that are never allowed to block a launch; a HEART win that exports cost, errors or distrust is not a win.
- **Framework as answer:** reciting HEART, AARRR or North Star definitions instead of choosing by decision level — the seed post's warning in metrics form: structure speeds the decision, it does not make it.

## Decision table

| Decision | Framework | Primary evidence | What blocks / vetoes |
|---|---|---|---|
| Company/product strategy | North Star + input tree | North Star movement with driver decomposition | Vanity metric; no customer-value link |
| Feature launch success | HEART×GSM, categories selected | Task success / adoption / retention as chosen, via GSM | Guardrail breach: errors, cost, trust, churn |
| Experiment readout | Pre-registered primary + guardrails | Primary metric vs decision rule | Guardrail veto; underpowered primary |
| Growth leakage diagnosis | Funnel / AARRR | Stage conversion and cohort drop-off | Within-stage quality invisible — add HEART |

## Sources

- Malay Krishna, 2026-12-29, https://lnkd.in/p/ddwqPRnn — seed trigger only: frameworks as starting structure, not the answer; the six frameworks are image-only, not reconstructed, and the course promotion is ignored.
- Primary: Rodden, Hutchinson & Fu (Google), "Measuring the User Experience on a Large Scale: User-Centered Metrics for Web Applications", CHI 2010, https://research.google/pubs/measuring-the-user-experience-on-a-large-scale-user-centered-metrics-for-web-applications/ — HEART categories, Goals–Signals–Metrics process, and the explicit point that not every category is always appropriate.
- Primary (vendor, for the framework as operating model): Amplitude, *The North Star Playbook* (Cutler & Scherschligt, 2019), https://amplitude.com/blog/introducing-north-star-playbook — North Star must represent customer value, be influenceable and lead revenue; scoped as not a roadmap and not a prioritisation method. The term predates Amplitude; attribution is contested.
- Creator evidence, author claims unverified: Aakash Gupta on framework selection by question, https://www.linkedin.com/posts/aagupta_knowing-20-product-management-frameworks-activity-7509457603996041216-QD2e (text widely copied; cite this instance); Sidhant Sushil on CIRCLES/RICE/HEART in real teams, https://www.linkedin.com/posts/sidhantsushil_productmanagement-metrics-productthinking-activity-7424416367652691968-laNa ; Himanshu Tripathi (slug-derived) on North Star misuse, https://www.linkedin.com/posts/himanshu-tripathi1011_productmanagement-productthinking-metrics-activity-7462434421552361473-55KZ .
