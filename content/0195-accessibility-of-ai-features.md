---
title: accessibility of AI features
group: TRACK B — AI Product Management (core to frontier)
order: 195
---
# accessibility of AI features

> B8. AI UX and human–AI interaction [P0/L2]

## Definition
Accessibility of AI features means people with disabilities can perceive, operate and understand AI functionality equivalently: screen-reader-compatible chat, keyboard operability, captions and transcripts for voice, text alternatives for generated images, and cognitive accessibility in language and pacing. The reference standard is WCAG 2.2 (levels A/AA as the usual bar), applied to AI-specific surfaces that generic checklists miss.

## Intuition
AI features introduce new barriers: streaming text that screen readers announce chaotically, canvas-based chat with no semantics, voice-only agents excluding deaf users, generated images without alt text, and unpredictable output that punishes users who rely on consistency. Accessibility here is not compliance decoration; AI is often marketed as an assistive technology, so excluding disabled users from it is both a product failure and an irony regulators notice.

## Diagram

```text
Same task via screen reader / voice / keyboard / captions
  -> same outcome, not a lagging 'accessible version'
```

## How it works / Formal theory
Apply WCAG's four principles — perceivable, operable, understandable, robust — to AI specifics. **Streaming output**: use aria-live politely with throttled announcements, or announce completion with a summary; never announce token by token. Provide stop/pause for generation and for auto-playing audio. **Chat semantics**: proper roles, labelled input, message history navigable by heading or list, focus management when responses arrive. **Voice features**: full text alternative for every voice flow, captions/transcripts, visual turn indicators; never voice-only for essential tasks. **Generated media**: alt text for images (AI-generated alt text itself needs accuracy checks), captions for video, transcripts for audio. **Cognitive access**: plain-language mode, consistent placement of controls, no time limits on reading responses, ability to re-read and copy. **Input alternatives**: voice input helps motor-impaired users; switch and keyboard access must reach every AI control including feedback and approval buttons. Test with actual assistive technology — NVDA/JAWS, VoiceOver, TalkBack — and with disabled users, because automated checkers catch perhaps a third of issues. Legal context: ADA (US), European Accessibility Act, and India's RPwD Act all increasingly cover digital services; procurement in banking and government will ask for a VPAT/ACR.

```
accessible AI = same task, same outcome, via the user's modality
a separate "accessible version" that lags features is segregation, not access
```

## Worked example (hypothetical)
Hypothetical: a bank's AI chat launches with streaming responses. Screen-reader testing shows each token chunk announced, making answers unusable; approval buttons in agent flows are unreachable by keyboard; voice agent has no transcript. Fixes: aria-live set to announce only completed responses with a "response ready" cue, focus moves predictably, all controls keyboard-operable with visible focus, transcripts and text chat offered as equal paths. Hypothetical result: task completion for screen-reader users rises from 31% to 86% in moderated testing, and the same fixes reduce complaints from sighted keyboard users.

## Comparisons & trade-offs
| Barrier | Typical AI cause | Fix |
|---|---|---|
| Screen reader chaos | Token streaming into live region | Announce on completion, summarise |
| Keyboard traps | Canvas/custom chat widgets | Semantic HTML, focus management |
| Deaf exclusion | Voice-only agent | Text parity, captions, transcripts |
| Blind exclusion | Image answers, no alt text | Alt text, data tables for charts |
| Cognitive overload | Dense, shifting output | Plain language, stable layout, no timers |

## Failure modes & traps
- **Alt text hallucination**: generated descriptions that invent content — worse than none for decision-making images; flag uncertainty.
- **Accessibility as launch blocker discovered late**: retrofitting chat semantics after build costs multiples of designing them in.
- **Testing only with checkers**: automated scans miss focus order, announcement behaviour and task completion.
- **AI overlay widgets**: third-party "accessibility overlays" that promise compliance and deliver lawsuits; fix the product instead.
- **Feature lag**: the accessible path missing new AI capabilities, forcing disabled users onto inferior service.

## Interview follow-ups
**Q: How do you prioritise accessibility work?** A: By task criticality and barrier severity: essential journeys (payments, support, approvals) first, tested with assistive tech and disabled users, tracked as defects not enhancements.
**Q: Streaming vs screen readers — solution?** A: Buffer announcements: polite live region updated on completion or at sentence boundaries, with user control; visual streaming can continue independently.
**Q: Does AI help accessibility?** A: Yes — captions, alt text, summarisation, voice control — but outputs need quality checks, and AI assistance must not become the excuse for an inaccessible base product.
**Q: How do you prove compliance?** A: WCAG 2.2 AA audit, VPAT/ACR for enterprise sales, and task-completion metrics for assistive-tech users in release criteria.

## Cheat sheet
- WCAG 2.2 AA applied to AI surfaces: streaming, voice, generated media, approvals.
- Announce completed responses, not tokens; manage focus predictably.
- Text parity for voice, transcripts/captions, alt text with accuracy checks.
- Every AI control keyboard-operable, including feedback and stop.
- Test with real assistive tech and disabled users; checkers alone are insufficient.

## Metrics and rollout
Add accessibility to release gates: keyboard-only task completion, screen-reader task completion, caption accuracy, and defect counts by severity, reported alongside quality metrics. Recruit disabled users into research panels permanently rather than one-off audits. Roll out fixes in the shared design system so every AI surface inherits them, and publish an accessibility statement with a feedback channel that actually gets answered. In regulated and enterprise markets, accessibility conformance is a sales requirement; treat the VPAT as a product artefact with an owner and a refresh cadence.
