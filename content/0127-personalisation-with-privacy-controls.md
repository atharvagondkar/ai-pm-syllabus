---
title: personalisation with privacy controls
group: TRACK B — AI Product Management (core to frontier)
order: 127
---
# Personalisation with privacy controls

## Definition

Personalisation adapts an AI product's behaviour to an individual — tone, format, recommendations, defaults, remembered preferences — using data about that person. Privacy controls are the mechanisms that keep that adaptation legitimate: consent, purpose limitation, data minimisation, transparency about what is used and why, user controls to view, correct, export, and delete, and technical safeguards such as on-device processing, aggregation, and access control. The PM task is to capture personalisation value without crossing into surveillance that users would reject if they saw it clearly.

## Intuition

A barista who remembers your usual order is delightful. A barista who mentions your home address, your medical appointment overheard last week, and your companion's name is alarming — even if every fact is accurate. The difference is not accuracy; it is whether the knowledge was given for this purpose, whether you can see and correct it, and whether its use feels proportionate. Personalisation design is mostly drawing that line, feature by feature.

## How it works

Personalisation signals form a sensitivity ladder: explicit preferences the user set; behaviour within the product (clicks, purchases, edits); inferred attributes (interests, price sensitivity, life stage); and cross-context data (location history, other apps, third-party brokers). Value and risk both rise up the ladder, and consent requirements tighten — regulations such as GDPR and Singapore's PDPA require lawful basis, purpose limitation, and rights to access and erasure, with stricter rules for sensitive categories.

Design patterns that work: ask explicitly and explain the benefit ("Remember your report format?"); personalise from in-product behaviour by default, cross-context only with clear opt-in; show the basis ("Because you saved three vegetarian recipes") with a way to dismiss or correct; keep a profile page listing stored facts with delete controls; expire stale inferences; and prefer on-device or aggregated processing where feasible so raw data never centralises.

```
value test:  does this signal measurably improve the user's outcome?
legitimacy:  given for this purpose? visible? correctable? deletable? proportionate?
metrics:     task success / retention lift vs opt-out rate, correction rate, complaints
```

Evaluation must include the negative space: opt-out and deletion rates, "creepiness" complaints, correction frequency, and performance for users who decline personalisation — the non-personalised path must remain good, not a punishment. Cold start matters too: new users get sensible defaults and progressive profiling (ask one useful thing at the moment it helps) rather than an interrogation form.

## Diagram

```text
        [Signals collected with consent]
            |
            v
        [Personalise within controls]
            |
            v
        [User views/edits/deletes]
            |
            v
        [Sensitive inferences blocked]
            |
            v
        [Trust + relevance measured]
```

## Worked example

Hypothetical: a budgeting assistant personalises insights using transaction categories. Version 1 infers life events ("new baby") from purchases and congratulates users; engagement rises 2% but complaints spike and opt-outs triple — inferences about sensitive life events feel like surveillance even when right, and devastating when wrong. Version 2 restricts personalisation to explicit goals and in-product behaviour, labels every insight with its basis, adds a profile page with per-fact delete, and drops life-event inference entirely. Engagement lift holds at 1.6%, opt-outs return to baseline, and trust scores rise. Hypothetical numbers; the lesson — legitimacy is a product metric, not a legal afterthought — is general.

Personalisation quality depends on feedback design. Every personalised element should offer a lightweight correction — dismiss, "show less like this", edit the underlying preference — and those corrections must actually change future behaviour visibly, or users learn that controls are theatre. Cold-start design matters equally: sensible defaults, progressive profiling at moments of clear benefit, and no penalty for declining. Teams should also audit personalisation outcomes across user groups, because models trained on majority behaviour can systematically serve minority languages, regions, or accessibility needs worse while average metrics improve.

Trust is cumulative and fragile: one visibly wrong inference can undo months of helpful personalisation, which is why conservative defaults and fast correction paths outperform maximal data use.

## Comparisons & trade-offs

| Signal source | Value | Risk | Default stance |
|---|---|---|---|
| Explicit preferences | High, accurate | Low | Ask, store, show |
| In-product behaviour | High | Medium (inference errors) | Use with transparency |
| Inferred attributes | Medium | High (sensitive, wrong) | Label, expire, allow correction |
| Cross-context/third-party | Medium | Very high | Explicit opt-in only, or never |

## Failure modes & traps

- Inferring sensitive attributes (health, pregnancy, beliefs, finances) and acting on them visibly.
- Personalisation users cannot see, correct, or switch off.
- Consent bundled into terms nobody reads, for purposes never explained.
- Deletion that removes the UI row but not embeddings, backups, or derived profiles.
- Degrading the non-personalised experience to coerce opt-in.
- Shared-device leakage: one household member's personalisation revealing another's activity.

## Interview follow-ups

**Q1. How do you decide what to personalise?** Value test plus legitimacy test: measurable user benefit, given for this purpose, visible, correctable, deletable, proportionate.

**Q2. Explicit versus inferred signals?** Explicit first; in-product behaviour with transparency; sensitive inferences avoided or heavily controlled with expiry and correction.

**Q3. What controls do users get?** Profile page with view/edit/delete/export, pause personalisation, per-purpose consent, and explanations with dismiss options.

**Q4. How do you measure success?** Outcome lift alongside opt-out, correction, and complaint rates, plus quality of the non-personalised path.

**Q5. How do regulations shape design?** Lawful basis, purpose limitation, minimisation, retention limits, and erasure that reaches derived data — designed in, not bolted on.

## Cheat sheet

- Sensitivity ladder: explicit > in-product > inferred > cross-context.
- Every personalised output: basis shown, correctable, dismissible.
- Profile page: view, edit, delete, export, pause.
- Measure opt-outs/corrections/complaints beside engagement lift.
- Non-personalised path stays genuinely good.
