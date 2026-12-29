---
title: 'PM to AI PM transition roadmap: the 18-step, three-tier sequence — prerequisites, order and exit criteria'
group: Latest — Dec 2026 update
order: 497
---
# PM to AI PM transition roadmap: the 18-step, three-tier sequence — prerequisites, order and exit criteria

> E. Interview and Career Execution

## Definition

A transition roadmap is a sequencing layer over topics that already exist: it says what to learn in what order, what each step presupposes, and what observable artefact proves a tier is done. The seed model (Nikita Chepuri, 2026-12-22, author-curated and unverified as hiring fact) is 18 steps in three tiers. Tier 1 Basic: how ML works, data literacy and SQL, asking whether ML is even the right solution, AI UX, PRDs, success metrics and basic model evaluation. Tier 2 Intermediate: prompting, RAG, fine-tuning, cost, guardrails and drift, with prompt versus retrieve versus fine-tune framed as a budget-and-timeline decision. Tier 3 Advanced: agent workflows, infrastructure, build versus buy, governance, ROI and leading AI teams. The individual 18 steps sit in a carousel image, not public text, so they are not reconstructed here; the tier structure and entry-point diagnostic are the usable content. Every ingredient already has deep lessons in this syllabus — the genuine gap this page fills is order, prerequisites and exit criteria, which a flat topic list cannot express.

> Evidence note: built from public LinkedIn posts paraphrased 2026-12-29. Author claims, timelines and statistics are unverified starting points, not authority; slug-derived names are labelled. Worked examples use hypothetical numbers, labelled as such, unless a source is named.

## Intuition

Most failed transitions are sequencing failures, not effort failures. A PM learns agents before evals and produces demos nobody can measure; or studies model internals for months while target roles needed metrics, cost and product judgment. Prerequisites are the logic: metrics and evaluation before RAG tuning, because without a bar you cannot tell improvement from variance; guardrails and unit cost before agents, because autonomy multiplies both; data fluency before ROI claims, because unattributed numbers collapse under finance questioning. Entry point matters as much as order: new to AI start at Basic, an experienced PM starts mid-Basic, and someone already shipping AI features should audit cost, safety and drift first — the seed's most useful idea. Treat every published roadmap, including this one, as a hypothesis to adapt after a diagnostic, not a curriculum to obey.

## How it works / Formal framework

- **Tier 1 Basic: judge before you build.** ML/LLM fluency at PM depth, data literacy and SQL, when not to use ML, AI UX, AI PRDs, success metrics, basic evaluation. Exit: define a success metric and eval bar for a real use case and defend when ML is the wrong tool.
- **Tier 2 Intermediate: build measurably.** Prompting, then RAG, then fine-tuning only with evidence — each escalation changes budget, timeline and failure modes. Cost, guardrails and drift belong in the same tier. Exit: shipped build with pre-written eval criteria, failure log and cost-at-scale model.
- **Tier 3 Advanced: autonomy and accountability.** Agent workflows, infrastructure trade-offs, build versus buy, governance, ROI, leading AI teams. These presuppose Intermediate measurement. Exit: agent/governance/ROI case with gates and shutdown criteria.
- **Sequencing disputes are decisions.** SQL first versus intermediate versus late; evals before prompting versus prompting early; build-first versus foundations-first; RAG before fine-tuning. Sources disagree — decide from target job descriptions and your diagnostic, and be able to defend the trade-off.
- **Entry routing beats step one.** New to AI: Basic from the start, do not skip data/SQL. Already a PM: mid-Basic, doubling metrics/evals. Already shipping: audit cost, safety and drift before new building. Same map, different starting coordinates.

The quantitative spine is:

$$\text{tier done} \iff \text{artefact passes pre-set bar} \qquad \text{escalation: prompt} \rightarrow \text{retrieve} \rightarrow \text{fine-tune}$$

A tier is complete when an artefact passes a bar set in advance, not when courses finish. The escalation ladder prices each step: prompting is cheapest and most reversible, retrieval adds data infrastructure, fine-tuning adds training data, evaluation burden and lock-in — climb only when the lower rung measurably fails.

## Diagram

```text
Diagnose: role type + evidence tests
        |
        v
Tier 1 Basic: metrics, evals, data, AI UX
        |
        v
Tier 2 Intermediate: prompt/RAG, cost, guardrails, drift
        |
        v
Tier 3 Advanced: agents, governance, ROI, leading
        |
        v
Proof artefact gates every tier exit
```

## Worked example

Hypothetical worked example (illustrative only). A PM with strong discovery skills but no eval experience wants Applied AI PM roles. Diagnostic evidence tests: SQL passes, eval-bar definition fails, cost model absent. Sequence: Basic compressed to metrics/evaluation and AI PRD work (skipping known discovery), artefact an eval teardown with a 50-query golden set. Intermediate: prompting then RAG build shipped to internal users, failure log, cost modelled at 10,000 users, before/after pass rate stated. Advanced-lite: build-versus-buy and governance case for the same product. SQL dispute resolved by evidence: already fluent, so hours move to evals. Total elapsed time is whatever the artefacts take; author timelines such as 90 days are claims to plan against, not promises. The interview story writes itself from the artefacts, in that order.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Three-tier prerequisite sequence | Order defended by dependencies; proof gates; entry routing | Requires honest diagnostic first | Most PM-to-AI transitions |
| Tools-first / build-first | Motivating, surfaces gaps fast, portfolio surface | Unmeasured demos; eval/cost debt | Already-technical PMs who add measurement |
| Course/certificate collection | Structured, legible to HR filters | Completion mistaken for capability | Only as supplement to artefacts |
| Copy one creator roadmap verbatim | Zero planning effort | Their entry point and role type may not be yours; steps may be image-only | Never without adaptation |

Ask of any roadmap: what are the prerequisites, what artefact exits each tier, where do I enter given my background, and which sequencing disputes did the author decide silently? A roadmap that cannot answer is a topic list with numbers.

## Failure modes & traps

- Reconstructing the seed's 18 individual steps from the tier summary; they are in an image, not public text.
- Agents and fine-tuning before metrics/evals, producing unmeasured demos.
- Treating author timelines and coaching claims as guarantees.
- Starting at step one regardless of background, wasting transferable skill.
- Confusing product roadmapping lessons with this learning-sequence map; they are different disciplines.

## Interview follow-ups

**1. Why evals before RAG tuning?**
Without a golden set and bar, retrieval changes cannot be distinguished from variance; evals are the instrument every later tier reads.

**2. Where does SQL belong?**
Sources disagree: first, intermediate, or late. Decide from target job descriptions, team analytics support and your diagnostic; defend the trade-off.

**3. What exits Tier 2?**
A shipped build with pre-written eval criteria, failure log, guardrail evidence and cost per successful outcome at scale.

**4. Build-first or foundations-first?**
Build-first motivates and reveals gaps; foundations-first prevents unmeasured demos. Hybrid: tiny build inside Basic, measured build in Intermediate.

**5. How do you adapt this for Core AI PM?**
Re-weight toward model/infrastructure depth and technical rounds, extend the timeline honestly, keep the same proof-gate logic.

## Mastery check

- Draw the three tiers with prerequisites and exit artefacts from memory.
- Defend SQL timing, evals-versus-prompting and prompt-RAG-fine-tune escalation as decisions.
- Route three different backgrounds to entry points on the same map.
- State what you deliberately skip and why.

## Sources

- Nikita Chepuri, 2026-12-22, seed post: PM to AI PM 18 steps in 3 tiers with entry-point diagnostic — https://lnkd.in/p/d-tKCHGw (author-curated model, unverified; individual steps in carousel image, not reconstructed)
- Pawel Huryn, 2026-10-15, most PMs learn AI in the wrong order, tools last; workspace-agent vs product-agent fork — https://www.linkedin.com/posts/pawel-huryn_most-pms-are-learning-ai-in-the-wrong-order-activity-7516568501697032193-no_O (author claims unverified)
- Jyothi Nookula, 2026-05-19, sequencing order: probabilistic thinking, when not to use AI, RAG not fine-tuning first — https://www.linkedin.com/posts/jyothinookula_most-pms-are-approaching-ai-the-wrong-way-activity-7462517438614556673-m3A4 (author claims unverified)
- Akhil Yash Tiwari, approx Dec 2026, 12 steps 3 tiers, SQL at intermediate step 6 — https://www.linkedin.com/posts/akhil-yash_you-dont-need-a-new-degree-to-become-an-activity-7533145691284459520-yU18 (author claims unverified; date approximate)
- Re-verify vendor benchmarks against the primary report before quoting them; treat reported numbers as vendor-/author-reported until replicated on your own accounts.
