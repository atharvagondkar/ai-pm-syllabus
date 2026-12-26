---
title: personalisation controls and memory transparency
group: TRACK B — AI Product Management (core to frontier)
order: 192
---
# personalisation controls and memory transparency

> B8. AI UX and human–AI interaction [P0/L2]

## Definition
Personalisation controls and memory transparency let users see what an AI system remembers about them, correct or delete it, and decide whether personalisation is on at all. Memory here means stored facts, preferences and past interactions injected into future context — distinct from model training. Transparency means the user can inspect that store in plain language, not guess why the assistant suddenly knows their dog's name.

## Intuition
Memory creates the "how did it know that?" moment, which reads as either magic or surveillance depending on whether the user remembers granting it. The same recalled preference delights when expected and alarms when surprising. Controls convert memory from something done to the user into something the user curates — and curation also improves quality, because stale or wrong memories are a leading cause of confidently wrong personalised answers.

## Diagram

```text
Stored memory/preferences -> visible list user can view/edit/delete
  -> used in answers with attribution ('based on your saved X')
```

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

## Interview follow-ups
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
