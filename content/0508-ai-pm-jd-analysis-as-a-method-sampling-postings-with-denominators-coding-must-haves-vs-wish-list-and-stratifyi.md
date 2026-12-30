---
title: 'AI PM JD analysis as a method: sampling postings with denominators, coding must-haves vs wish-list, and stratifying by role family before deciding what to learn'
group: TRACK E — Interview and Career Execution
order: 508
---

# AI PM JD analysis as a method: sampling postings with denominators, coding must-haves vs wish-list, and stratifying by role family before deciding what to learn

> AI PM 2027 JD sweep · AI PM

> Evidence note: seed post by Diana Mag-Jean, 2026-12-24 (8-company author sample, no JD count given; claims author-claimed/unverified, hedged 'some roles' wording preserved). Counted-census figures are from the EquationX study as reported in the sweep dossier. Hypothetical numbers are labelled.


## Definition

JD analysis is the disciplined conversion of job postings into preparation decisions: a defined sampling frame, role-family stratification before any counting, written coding rules that separate gates from signals and boilerplate, and results reported as x/N per stratum with dates. It exists because the alternative — quoting creator percentages from unstratified, author-claimed samples of 20, 50+, ~250 or 100+ postings, or a seed post that gives no N at all — produces confident claims ("AI PMs must now prototype and code") that collapse role families whose bars differ sharply.

## Intuition

Think of postings as survey responses from hiring teams, each answering a slightly different question. A frontier-lab core PM posting, a platform/API posting and a forward-deployed posting are not three votes on one job; they are three jobs sharing two words in the title. Pooling them is like averaging the salary of interns and principals and calling it the market rate: arithmetically valid, decisionally useless. Stratify first, and the same data becomes a map of where each skill is a gate, a differentiator, or absent.

## How it works / Formal framework

- **Sampling frame, written down.** Title variants (many AI PM roles are titled plain "Product Manager" with AI in the body — searching only "AI Product Manager" biases the sample), company types, locations, level bands, date window, and dedupe rules for reposts of the same role. The frame is part of the result; a percentage without it cannot be checked or refreshed.
- **Stratify by role family before counting.** Core/model, platform/API/infra, applied/vertical, consumer/core-experience, forward-deployed/builder. The sweep's primary-JD sample showed the split plainly: eval ownership and researcher partnership at labs, tool-use/golden-datasets/judges in platform roles, named Python/SQL and regression gates in forward-deployed roles, shipped-code expectations in infrastructure-adjacent roles.
- **Coding rules written before counting.** Gate: minimum-qualifications section, repeated, tied to the actual work. Signal: preferred section, or template boilerplate every PM posting at that company carries. Passing mention: named once, or asked of the team rather than the PM. The counted census of 33 frontier-lab PM postings (Anthropic, OpenAI, Google DeepMind, 2026-11-10) is the calibration example: technical depth 24/33, evals 14/33 (16 with passing mentions), building prototypes yourself 3/33, SQL/Python 0/33. Note how the eval count moves with the coding rule — that movement is information, not noise.
- **Wish-list detection.** Requirements contradicting the stated level (2+ years plus principal scope), laundry lists no single hire satisfies, and boilerplate copied across unrelated roles get discounted explicitly, with the discounted lines named. Preparing against a wish-list is the most expensive reading error.
- **Conversion to decisions.** Each coded skill lands in one bucket for your target family: learn now, prove with an artefact, awareness only, or ignore. The table is date-stamped and refreshed on a cadence, because postings close and company templates get rewritten — a template change is a stronger signal than one team's posting.

$$ \text{claim} = \frac{x}{N} \;\text{per stratum, with frame + date + coding rule} \qquad \text{pooled } \% \text{ across families} = \text{not a preparation input} $$

## Diagram

```text
Define frame (title variants, company types, level, location, dates)
        |
        v
Collect + dedupe reposts ----> stratify by role family
        |                       core | platform | applied | consumer | fwd-deployed
        v
Code each requirement (rules written first): gate / signal / passing mention
        |
        v
Report x/N per stratum + date  --->  wish-list lines discounted, named
        |
        v
Decide per target family: learn now / prove / awareness / ignore  (refresh cadence)
```

## Worked example

Hypothetical numbers, labelled as such: 30 postings coded, 10 per family across core, platform and forward-deployed. Python/SQL named as a gate in 0/10 core, 1/10 platform, 8/10 forward-deployed; eval ownership a gate in 9/10, 9/10, 7/10; independent prototyping in 2/10, 5/10, 9/10. The pooled statement "Python/SQL in 30% of AI PM jobs" is true and useless; the stratified table tells a core-targeting candidate to build an eval story and a forward-deployed candidate to ship a guarded build. Numbers invented; stratify-before-counting is the lesson.

## Artefact: the coded table

The deliverable is one table per stratum: rows are skills/artefacts, columns are gate count, signal count, passing-mention count, N, and the decision bucket — plus a header recording frame, date window, title variants and coding rules. Anyone reading it can re-run the sample next quarter and diff the tables; that diff, not any single percentage, is the trend signal. Keep the raw posting list with URLs and dates read, because postings close and an unrecoverable sample cannot be audited.

## Comparisons & trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Creator JD percentages | Quick prior on which families exist | Author-claimed, unstratified, undated; your family may be a small slice |
| Own coded sample, stratified | Decisions match your target segment | Costs hours; small N per stratum needs honest uncertainty |
| Single dream posting | Exact team, exact bar | One team's text on one date; wish-list and boilerplate undiscounted |
| Recruiter/hiring-manager conversation | Ground truth on gates | Access is scarce; answers are also a sample of one |

## Traps

- Quoting a pooled percentage across role families as if it described your target role.
- Treating preferred-section and boilerplate lines as gates.
- Citing a creator's sample size or percentages as verified fact.
- Searching only the exact title "AI Product Manager" and biasing the frame.
- Reading one posting as company policy.

## Follow-ups

**1. How many postings before a percentage means anything?** Enough per stratum that one repost cannot swing it; report x/N with frame and date, and treat small-N percentages as directional.

**2. Where does "hands-on" hide when code is not named?** In artefact language: working prototypes, AI-tool-built artifacts as a minimum qualification, eval ownership. Code the artefact demanded, not just the tool named.

**3. Same company, two opposite bars — which is real?** Both. Family and team set the bar, not the logo; stratify by family first, company second.

**4. How do you handle a posting that contradicts its own level?** Flag it as wish-list evidence, discount the inflated lines, prepare against level-consistent gates, and ask the recruiter what scope the hire will own.

**5. When do you refresh?** On a cadence for active targets, and immediately when a company template changes; every table carries its sample date so staleness is visible.

## Mastery check

Sample 30 current postings for one target family, code them with written rules, report every skill as x/30 with stratum, date and title variants named — then state which three claims from a creator post your sample supports, weakens, or cannot judge.

## Sources

- Seed post, Diana Mag-Jean, 2026-12-24 — https://lnkd.in/p/d5XvhYWV (author sample, no N; author-claimed/unverified)
- EquationX Learn, counted census of 33 lab PM postings, 2026-11-10 — https://learn.equationx.ai/guides/ai-lab-pm-skills
- Ilyas F, 50+ JD analysis, core vs applied split — https://www.linkedin.com/posts/ilyasf_i-analyzed-50-ai-pm-job-descriptions-and-activity-7422571793867030529-mT4x (author-claimed/unverified)
- Darsh Dave, 20-role JD analysis — https://www.linkedin.com/posts/darsh-dave_aiproductmanager-productmanagement-ai-activity-7455186631294312448-kO0O (author-claimed/unverified)

