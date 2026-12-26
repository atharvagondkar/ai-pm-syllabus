---
title: output formatting and schema enforcement
group: TRACK B — AI Product Management (core to frontier)
order: 122
---
# Output formatting and schema enforcement

## Definition

Output formatting is specifying the exact shape of a model's reply — JSON fields, markdown structure, length limits, tone, citation style — and schema enforcement is the machinery that guarantees and verifies that shape: constrained decoding, parsers, validators, repair retries, and fallbacks. Formatting without enforcement is a request; enforcement without good format design is a straitjacket that degrades quality. The PM owns both: what shape downstream consumers (code, UI, humans) need, and what happens when the model inevitably deviates.

## Intuition

A newsroom style guide says headlines under 60 characters, dates in a fixed format, numbers spelled out under ten. Sub-editors enforce it. Your format spec is the style guide; validators are the sub-editors. Without sub-editors, every writer improvises and the printing press — your downstream code — jams at 2 a.m.

## How it works

Start from the consumer. Code needs strict schemas with enums and types. Humans need scannable structure: headings, bullets, tables, length discipline. Hybrid products need both: structured fields for the system plus a human-readable summary field, generated in the same call so they stay consistent, or rendered deterministically from the structured fields so they cannot diverge.

Enforcement layers, weakest to strongest: prompt instructions; few-shot examples of exact format; JSON mode; schema-constrained decoding; post-validation with repair. Repair strategies include re-prompting with the validation error ("field `due_date` must be ISO format, you returned 03/04/2026"), deterministic fixing (strip markdown fences, coerce types), and fallback to a simpler format or human queue. Cap retries and count them as a quality metric, because retry rate is format-failure rate in disguise.

Length and style are formats too. "Maximum 120 words, no bullet points, British spelling" needs checking: word counts and banned-phrase lists are deterministic validators; tone needs a classifier or judge. Streaming complicates enforcement — you cannot validate a half-arrived JSON object, so either buffer, stream a human field while holding structured fields, or design incremental parsing.

```
spec -> generate (constrained where possible) -> parse -> validate schema
     -> validate business/style rules -> accept | repair (<=2) | fallback
metrics: format-valid rate, repair rate, field accuracy, latency added by retries
```

Format choices affect quality, not just tidiness. Forcing JSON on a reasoning task can hurt accuracy versus reason-then-format; asking for the answer field first prevents reasoning from informing it; field order should mirror the thinking order — evidence before verdict, verdict before explanation.

## Diagram

```text
        [Format/schema specified]
            |
            v
        [Generate (JSON mode)]
            |
            v
        [Validate structure + rules]
            |
            v
        [Repair max N times]
            |
            v
        [Accept or fallback safely]
```

## Worked example

Hypothetical: a meeting-notes feature must return JSON with `decisions[]`, `action_items[]` (owner, task, due date), and `summary`. Version 1 prompt-only: 88% valid, owners often missing, dates in five formats. Adding schema-constrained decoding: 99.8% valid. Reordering fields so `evidence_quotes` precede `decisions` cuts invented decisions from 6% to 2% on the golden set, because the model grounds before concluding. A deterministic validator rejects due dates in the past and owners not in the attendee list, triggering one repair retry in 3% of cases. Hypothetical end state: format failures near zero, and remaining errors are semantic — which is where review effort belongs.

Format decisions also carry accessibility and localisation consequences. Tables that render beautifully on desktop may collapse on mobile; date and number formats inside structured fields should stay machine-canonical (ISO dates, decimal points) while display formatting happens in the UI layer per locale. Reading level, sentence length, and heading structure are format choices that determine whether answers work for screen readers and non-native speakers. Treat these as specifications with validators where possible — maximum sentence length, required heading order — rather than hoping the model remembers style guidance buried in a long system prompt.

## Comparisons & trade-offs

| Consumer | Format | Enforcement | Main risk |
|---|---|---|---|
| Code/API | Strict JSON schema, enums | Constrained decoding + validation | Semantic errors in valid shape |
| Human reader | Markdown, length/tone rules | Style validators, judge sampling | Verbosity, tone drift |
| Hybrid UI | Structured fields + rendered summary | Schema + deterministic rendering | Summary diverging from fields |
| Streaming chat | Prose with light structure | Buffering, post-checks | Unscreened partial output |

## Failure modes & traps

- Specifying format in prose the model must interpret ("respond nicely structured") instead of showing an example or schema.
- Answer field first, reasoning after — the model commits before thinking.
- Validating syntax but not business rules, so impossible dates and unknown owners sail through.
- Repair loops with no cap, turning one bad input into five paid calls.
- Format so rigid it forbids caveats, forcing false certainty into a `confidence: high` field.
- Changing the schema without versioning, breaking downstream parsers silently.

## Interview follow-ups

**Q1. How do you guarantee format?** Layered: examples, constrained decoding where available, then parse-and-validate in my code with capped repair and a defined fallback. No single layer is trusted.

**Q2. Does format affect accuracy?** Yes — field order, reasoning space, and rigidity all move quality, so format changes go through the same golden-set eval as prompt changes.

**Q3. How do you handle streaming plus structure?** Stream the human-facing text, hold structured fields until complete, or render UI from validated fields after generation.

**Q4. What metrics prove enforcement works?** Format-valid rate, repair/retry rate, field-level accuracy, and downstream error rate — not anecdotes.

**Q5. When is free text the right format?** When a human is the only consumer and nuance matters more than parseability, with length and tone still specified and sampled for quality.

## Cheat sheet

- Design format from the consumer: code, human, or hybrid.
- Enforce in layers; validate semantics, not just syntax.
- Field order = thinking order: evidence, then verdict.
- Cap repair retries; track retry rate as a failure metric.
- Version schemas like APIs.
