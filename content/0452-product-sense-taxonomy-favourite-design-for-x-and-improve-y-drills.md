---
title: Product-sense taxonomy: favourite, design-for-X and improve-Y drills
group: TRACK E — Interview and Career Execution
order: 452
---
# Product-sense taxonomy: favourite, design-for-X and improve-Y drills

> E2. Case and loop craft [P0/L2–L3]

## Definition

Product sense is the ability to understand users, identify worthwhile problems, and make prioritised product judgements under ambiguity. In interviews it is tested through a small family of question types, and recognising the type quickly is itself a skill. The taxonomy in this lesson covers three recurring forms. Favourite or least-favourite product questions ask you to analyse a product you know well and explain what makes it succeed or fail. Design-for-X questions ask you to design for a constrained or specific user, such as travellers, small merchants, or people with low vision. Improve-Y questions ask you to improve an existing surface or metric, such as onboarding, search, or retention.

Each type looks open-ended but screens for the same underlying moves: diagnose before solving, segment users, set goals and metrics, generate options, prioritise with explicit criteria, and name trade-offs and risks. The taxonomy matters because the emphasis differs. Favourite-product questions screen for taste and analytical depth about why something works. Design-for-X screens for empathy under constraint and problem framing. Improve-Y screens for diagnostic discipline: finding what is actually broken before proposing features.

## Intuition

Interviewers are not collecting feature ideas; they are watching how you think when the problem is underspecified, which is the daily condition of product work. A candidate who leaps to solutions reveals they will build before understanding. A candidate who asks clarifying questions, segments, and prioritises reveals they can be trusted with a roadmap. The question type is a lens: each one makes a different weakness visible.

Think of the three types as three camera angles on the same judgement. Favourite-product questions show whether you can reverse-engineer success into user insight, business model, and design choices rather than reciting praise. Design-for-X shows whether constraints make you more creative and specific or merely generic with a persona label attached. Improve-Y shows whether you can resist the obvious fix, decompose a funnel or experience, and find the segment and moment where improvement compounds. Preparing one structure and applying it blindly to all three is the commonest preparation error.

## How it works / Formal framework

Use a shared spine, then adjust emphasis by type. The spine is: clarify scope and goal, segment users, diagnose pains or breakdowns, set the success metric and guardrails, generate solution options, prioritise, and close with risks and measurement. What changes is where you spend time.

```text
Shared spine:
  clarify -> segment -> diagnose -> goal + metric
  -> options -> prioritise -> trade-offs -> measure

Favourite product: weight diagnosis of WHY it works
                   (user, model, design, moat)
Design for X:      weight segment + constraints
                   (context, abilities, environment)
Improve Y:         weight decomposition
                   (funnel, segment, moment of failure)

Scoring lens: diagnosis quality, metrics thinking,
              prioritisation clarity. Features are cheap.
```

For favourite or least-favourite, choose a product you genuinely use and can discuss in detail, ideally with an interesting business model or a flaw you can analyse constructively. Structure around who it serves, the core job, why the experience works, how it makes money, what threatens it, and what you would change. For design-for-X, interrogate the constraint: what is different about this user's context, abilities, incentives, and environment, and what do existing products get wrong for them? Design from those specifics, not from a generic feature list with the segment name pasted in. For improve-Y, decompose first: which users, which step, which moment, and how do you know? Set a goal metric, propose options across quick wins and structural fixes, and prioritise by impact, confidence, and effort while naming guardrails.

Practise aloud, timed, scoring diagnosis, metrics, and prioritisation.

## Diagram

```text
              PRODUCT-SENSE QUESTIONS
                        |
        +---------------+---------------+
        |               |               |
   Favourite /     Design for X    Improve Y
   least-favourite  (constrained    (existing
                    user)           surface)
        |               |               |
   Why does it     What is truly   What is actually
   work or fail?   different here? broken, for whom?
        |               |               |
        +---------------+---------------+
                        |
        diagnose -> metric -> prioritise
              -> trade-offs -> measure
```

## Worked example

Consider three hypothetical drills, each answered in outline. All figures are illustrative. First, favourite product: a candidate chooses a music-streaming app. Rather than listing features, she explains the core job, effortless discovery without decision fatigue; the design choices that serve it, such as a strong default playlist; the business model, subscription conversion from free listening; and the threat, that recommendation quality is now table stakes. Her proposed change targets a specific segment, lapsed listeners, with a measurable goal.

Second, design for X: design a payments experience for small shopkeepers with intermittent connectivity. The constraint drives everything: transactions must queue safely offline, status must be unambiguous, and reconciliation at day end must match cash habits. She segments by shop size and digital confidence, prioritises trust and clarity over features, and defines success as completed transactions per day with failed-transaction disputes as the guardrail.

Third, improve Y: improve onboarding completion for a hypothetical finance app where completion is 35 per cent. She decomposes by step and segment before proposing anything, and hypothesises that document upload is the cliff for first-time smartphone users, while returning users drop at a later verification step. If a hypothetical 10,000 users start weekly and the upload step loses 3,000 of them, fixing half that loss adds roughly 1,500 completions, which sizes the prize. She proposes guided capture and save-and-resume for the first segment, clearer status for the second, prioritises by impact and effort, and names fraud approval rate as the guardrail that must not worsen. Notice that in all three, the feature arrives last and the diagnosis does the work.

## Comparisons & trade-offs

| Type | Screens for | Time should go to | Classic weak answer | Preparation |
|---|---|---|---|---|
| Favourite product | Taste, reverse-engineering | Why it works: user, model, moat | Feature tour and praise | Deep-dive two products you use |
| Least favourite | Constructive critique | Diagnosis and fixable causes | Complaints without structure | Analyse one flawed product fairly |
| Design for X | Empathy under constraint | Segment specifics, context | Generic app plus persona label | Practise constrained segments |
| Improve Y | Diagnostic discipline | Decomposition, metric, prioritisation | Instant feature suggestions | Funnel and metric drills |

The trade-off in every answer is breadth versus depth within a fixed clock. Covering the whole spine shallowly signals structure but no insight; going deep on one segment or step signals judgement but risks missing the metric or trade-off. A reliable allocation is to move briskly through clarification and segmentation, spend the bulk of time on diagnosis and prioritisation, and always reserve the final minutes for metrics, guardrails, and risks, because interviewers weight the close heavily.

## Failure modes & traps

The first trap is solutioneering: proposing features within the first minute, before any diagnosis. The second is the unsegmented user, designing for everyone and therefore for nobody in particular. The third is metric decoration, naming a metric at the end that played no role in prioritising options. Interviewers notice all three immediately.

Type-specific traps include choosing a product you barely use, stereotyping the constrained user, or proposing a fashionable fix without decomposition. Failing to prioritise reads as an absence of judgement.

## Interview follow-ups

**1. Why did you pick that segment over others?**
Give sizing, pain intensity, and strategic fit reasons, and state what evidence would make you switch segments.

**2. How would you measure success in the first month?**
Name the primary metric with a precise definition, a guardrail, and the segment-level cut you would watch, plus what result would make you stop.

**3. What would you deliberately not build?**
Name the tempting feature you are excluding, why it loses on impact or risk, and what would have to change to revisit it.

**4. How does this product make money, and does your idea help?**
Connect the proposal to the business model honestly, including where user value and revenue tension exists and how you would handle it.

**5. What is the biggest risk in your proposal?**
Name a specific failure mode, its early-warning signal, and your mitigation or rollback, rather than offering generic execution risk.

## Mastery check

- Drill one question of each type aloud, timed, and score diagnosis, metrics, and prioritisation.
- Prepare two favourite-product deep dives covering user, job, model, moat, and one change.
- Practise design-for-X with three genuinely different constraints and segment specifics.
- Decompose one improvement problem by step and segment before proposing any solution.
- Close every drill with metric, guardrail, trade-off, and biggest risk, unprompted.

## Sources

- Malay Krishna, LinkedIn post on product-sense questions from a PM hiring manager: https://www.linkedin.com/posts/malay-krishna_as-a-pm-hiring-manager-who-has-taken-over-activity-7526960059738816512-8kmA
