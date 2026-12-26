---
title: Personalisation controls and memory transparency
group: TRACK B — AI Product Management (core to frontier)
order: 192
---

# personalisation controls and memory transparency

> B8. AI UX and human–AI interaction [P0/L2]

## Definition
Personalisation controls and memory transparency let users see what an AI system remembers about them, correct or delete it, and decide whether personalisation is on at all. Memory here means stored facts, preferences and past interactions injected into future context — distinct from model training. Transparency means the user can inspect that store in plain language, not guess why the assistant suddenly knows their dog's name.

## Intuition
Memory creates the "how did it know that?" moment, which reads as either magic or surveillance depending on whether the user remembers granting it. The same recalled preference delights when expected and alarms when surprising. Controls convert memory from something done to the user into something the user curates — and curation also improves quality, because stale or wrong memories are a leading cause of confidently wrong personalised answers.


## How it works / Formal theory
Separate memory into types with different rules: **profile facts** (name, role, location), **preferences** (tone, format, dietary), **episodic history** (past conversations, documents), and **inferred traits** (likely interests, risk appetite). Inferred traits need the strongest controls because users never stated them. The control surface needs: a readable memory list with source and date ("You told me on 3 May…"), edit and delete per item, pause/forget-all, per-context scoping (work vs personal, per workspace), and a clear statement of whether memory trains shared models — it should not, by default. In-product, signal memory use at the moment it matters: "Using your saved preference for concise summaries — change" with a one-tap path to the control. Technically, memory is retrieval: stored items are embedded or keyed and injected into context, so deletion must remove them from the store, indexes and caches, and propagate to backups on a defined schedule. Consent must be granular and revocable; a single buried toggle fails both ethics and, in many jurisdictions, law.

```
memory value = relevance × accuracy × user awareness
if awareness ≈ 0, even accurate memory feels like surveillance
```

## Worked example (hypothetical)
Hypothetical: a finance assistant remembers "prefers SGD, monthly summaries, risk-averse". A user later asks about a leveraged product; the assistant, using stale memory, frames the answer around capital preservation and omits the product's upside the user actually asked about. With transparency, the answer carries a chip: "Personalised using 3 saved preferences" expanding to the list, where the user updates risk preference in one tap. Hypothetical test result: users shown the chip rate trust 4.4/5 versus 3.6/5 without, and correction rate triples — corrections that improve every future answer.

## Comparisons & trade-offs
| Approach | User control | Quality effect | Risk |
|---|---|---|---|
| No memory | Total | Generic answers, repetition | Feels dumb |
| Silent memory | None | Relevant but surprising | Surveillance feeling, stale facts |
| Memory + view/edit/delete | High | Improves via corrections | Build and deletion-propagation cost |
| Session-only memory | Medium | Within-task continuity | No long-term benefit |
| Inferred-trait personalisation | Low unless exposed | High relevance | Wrong inferences, sensitive traits |

## Failure modes & traps
- **Creepy recall**: surfacing a sensitive fact (health, finances, location) in an unrelated context or on a shared screen.
- **Stale memory**: old job, old address, old preference silently steering answers; add expiry and confirmation for volatile facts.
- **Delete that doesn't**: item removed from UI but still in vector index or logs used for retrieval. Test deletion end-to-end.
- **Cross-context leakage**: work memory appearing in a personal workspace, or one family member's facts in another's session.
- **Consent theatre**: controls exist but are buried five menus deep; regulators and users judge findability, not existence.

## Deep dive: the mechanisms that decide quality

Most summaries of personalisation controls and memory transparency stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Memory transparency

Users should be able to see what the system remembers about them, where it came from, and how it affects responses. Invisible memory feels like surveillance when discovered.

Operationally, memory transparency should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Controls that work

Edit, delete, pause, and scope controls must actually change behaviour, promptly and verifiably. Decorative controls are worse than none when users test them.

The practical test for controls that work is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Consent and purpose limitation

Memory collected for one purpose should not silently serve another; consent, retention, and sharing boundaries need product expression, not only policy text.

Operationally, consent and purpose limitation should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Personalisation quality

Stale or wrong memories degrade answers confidently. Freshness, provenance, and conflict handling — which memory wins — are quality mechanisms, not metadata niceties.

Operationally, personalisation quality should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

## Formalism and measurement

Personalisation nets positive only when relevance gains exceed the costs of wrong memories and opaque operation — both of which controls and transparency reduce.

$$
\text{Personalisation value} = \text{relevance gain} - \text{error cost from wrong memory} - \text{trust cost of opacity}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: an assistant remembers client preferences, saving users an estimated 4 minutes per session across 50,000 monthly sessions. But 3% of memories are stale or wrong, causing rework averaging 20 minutes when they surface, and opacity complaints drive 0.5% of users to disable personalisation monthly. Adding a memory viewer with edit/delete, provenance labels, and freshness prompts cuts wrong-memory surfacing by half in testing and halves disable rate. The feature's value was never in doubt; its net value depended on control surfaces that many roadmaps treat as settings-page afterthoughts.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Personalisation controls and memory transparency flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Memory stored</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">User can</tspan><tspan x="237" dy="15">inspect</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Controls</tspan><tspan x="402" dy="15">offered</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Memory</tspan><tspan x="567" dy="15">corrected</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a memory transparency surface: viewer, provenance, edit/delete/pause controls, and retention policy in product copy. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Memory correction rate | Memories edited or deleted by users | Early warning before users or auditors find the problem. |
| Wrong-memory incident rate | Answers degraded by stale or incorrect memory | Early warning before users or auditors find the problem. |
| Control usage and disable rate | Inspection, editing, and opt-out behaviour | Early warning before users or auditors find the problem. |

The failure to design against first is this: users discover invisible memory through a wrong or creepy answer, and trust damage exceeds personalisation gains. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects in AI user experience are mostly about learned behaviour. Users calibrate how much to check based on the last several outcomes they saw, not on your stated accuracy, so a run of fluent successes silently trains over-reliance right before the consequential failure. Copy, defaults, and ordering all teach a mental model of what the system is; if that model is wrong, users will ask for things outside the capability envelope and blame themselves or the product when it fails. Accessibility and language coverage are not polish here — an AI feature that only works well for fast typists writing standard English redistributes its benefits toward already-advantaged users. Finally, every feedback control you ship creates an expectation that feedback changes something; collecting signals you never act on, or never acknowledge, teaches users that the product does not listen, which is worse than not asking.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Why show provenance for memories?**

Answer: Because 'you told me on 3 March' versus 'inferred from behaviour' carry different trust and correction paths. Provenance lets users fix the right thing and judge the system fairly.

**Practice 2. Delete control exists but behaviour does not change. Severity?**

Answer: High: it is a broken promise with privacy and regulatory dimensions. Verify deletion propagates to indexes, caches, and derived profiles, and test it like a feature.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether memory correction rate is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit memory transparency — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
**Q: Should memory be on by default?** A: For low-sensitivity preferences with clear signalling, opt-out can work; for inferred or sensitive traits, opt-in. Default follows sensitivity and surprise, not growth targets.
**Q: How do you handle wrong memories?** A: Show provenance, make correction one tap at point of use, expire volatile facts, and let corrections override inference permanently.
**Q: Memory vs training — what do you tell users?** A: Plainly: "Saved memories personalise your answers; they are not used to train shared models" — if true. If training use exists, separate consent.
**Q: How do you measure control quality?** A: Findability in usability tests, correction and deletion completion rates, personalisation-off rate, and complaints mentioning unexpected recall.

## Cheat sheet
- Types: profile facts, preferences, episodic history, inferred traits — controls scale with inference.
- Show source and date per memory; edit/delete per item; pause and forget-all.
- Signal memory use in context with a path to controls.
- Deletion must propagate to indexes and caches, not just UI.
- Scope memory by workspace/context; expire volatile facts.

## Metrics and rollout
Track memory-item correction rate, deletion completion, opt-out rate, and personalised-answer acceptance versus generic. A high opt-out rate after a memory launch usually indicates surprise, not dislike of relevance — fix signalling before removing capability. Roll out in stages: explicit preferences first, then episodic recall with provenance, then inferred traits only with explicit opt-in and sensitive-category exclusions. Publish a plain-language memory policy and test that users can find controls unaided; if findability fails in testing, it fails in production and possibly in a regulatory review.

## Edge cases to design for
Shared devices and family accounts need profile separation so one person's memory never surfaces in another's session. Enterprise deployments need admin policy: memory off by default, retention caps, and exclusion of sensitive categories such as health, politics and precise location from inference altogether. Children and vulnerable users warrant stricter defaults and simpler controls. When memory conflicts with current instructions — saved preference says concise, user now asks for detail — the present instruction wins and the system may offer to update the preference. These edge cases are where memory products earn or lose trust, so test them explicitly rather than discovering them in complaints.

## Sources

- Microsoft, Human-AI eXperience (HAX) Toolkit: https://www.microsoft.com/en-us/haxtoolkit/
- Google PAIR, People + AI Guidebook: https://pair.withgoogle.com/guidebook/
- Amershi et al., “Guidelines for Human-AI Interaction” (CHI 2019): https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/
