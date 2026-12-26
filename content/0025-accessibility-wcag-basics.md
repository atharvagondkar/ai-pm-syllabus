---
title: accessibility (WCAG basics)
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 25
---
# accessibility (WCAG basics)

> A2. Product sense, design and UX [P0/L2]

## Definition

Accessibility is designing products usable by people with disabilities — visual, auditory, motor, cognitive — and, as a side effect, by everyone in difficult contexts (bright sunlight, one hand occupied, noisy street). The Web Content Accessibility Guidelines (WCAG), from the W3C, are the standard: version 2.1/2.2, organised under four principles — Perceivable, Operable, Understandable, Robust (POUR) — with conformance levels A (minimum), AA (the usual legal and procurement target) and AAA (enhanced, rarely required wholesale). Laws and policies referencing WCAG AA include the US ADA/Section 508, EU accessibility directives, and India's Rights of Persons with Disabilities framework and GIGW guidelines for government sites.

For a PM, accessibility is scope, acceptance criteria and market size — roughly 15% of the world's population lives with significant disability (WHO estimate) — not a design nicety to bolt on before launch.

## Intuition

Curb cuts were built for wheelchairs and now serve suitcases, prams and delivery carts. Captions serve deaf viewers and everyone watching muted video on a train. Accessibility features routinely become mainstream conveniences; the reverse never happens. Retrofitting a building with ramps costs multiples of designing them in — software is identical.

## How it works / Formal theory

AA essentials a PM should be able to check:

- **Perceivable:** text alternatives for images; captions for video; colour contrast at least 4.5:1 for normal text, 3:1 for large text and UI components; content survives 200% zoom and reflow at 320px width; information never conveyed by colour alone (add icons/text to red/green status).
- **Operable:** everything keyboard-operable with visible focus indicator and logical focus order; no keyboard traps; touch targets at least 24×24 CSS px in WCAG 2.2 AA, subject to spacing/equivalent-control exceptions (Apple HIG uses ~44pt, Material ~48dp — verify current platform guidance; W3C WCAG 2.2: https://www.w3.org/TR/WCAG22/); enough time — warn before session timeouts and allow extension; no content flashing more than 3 times per second.
- **Understandable:** plain language, consistent navigation and labels, form errors identified in text with suggestions, labels and instructions for every input.
- **Robust:** semantic HTML/native components, correct names/roles/values so screen readers (VoiceOver, TalkBack, NVDA, JAWS) announce correctly; status messages announced without stealing focus.

```text
Contrast AA: normal text >= 4.5:1 | large text/UI >= 3:1
Target size: WCAG 2.2 AA >= 24x24 CSS px (exceptions apply); ~44pt iOS / 48dp Android
Testing mix: automated tools catch ~30-40% of issues;
  keyboard pass + screen-reader pass + zoom pass catch the rest
```

Process: accessibility in design system components (built once, inherited everywhere), acceptance criteria per story, automated checks in CI, manual keyboard/screen-reader passes per release, and periodic audits with disabled users — the only test that fully counts.

## Diagram

```text
+--------------------------------+
| Perceivable: contrast/captions |
  +----------------------------+
  | Operable: keyboard/targets |
    +-------------------------------+
    | Understandable: labels/errors |
      +----------------------+
      | Robust: semantics/AT |
        +-----------------------------+
        | WCAG AA in acceptance tests |
        +-----------------------------+
```

## Worked example

Hypothetical: a payments app audit finds checkout success text in light green on white (contrast 2.1:1), icon-only buttons with no screen-reader labels, a 4-minute session timeout that silently logs out mid-payment, and error states shown only by red borders. Fixes: design-token colour darkened to 4.6:1, labels added via components, timeout warning with extend option, errors gain icons plus text ("Account number must be 9–18 digits"). Because fixes land in the design system, 40+ screens inherit them. Screen-reader task testing with 4 blind users then reveals the OTP field announces as six separate boxes — fixed with a single labelled input. Completion among assistive-technology users, previously unmeasured, is now tracked; overall checkout completion also rises 2 points from clearer errors (hypothetical).

## Comparisons & trade-offs

| Level | Meaning | Typical use |
|---|---|---|
| A | Minimum barriers removed | Floor, not a target |
| AA | Standard legal/procurement bar | Aim here for all core flows |
| AAA | Enhanced (7:1 contrast, sign language etc.) | Select content, rarely whole product |

| Approach | Cost profile | Quality |
|---|---|---|
| Built into design system + criteria | Small, continuous | High, consistent |
| Pre-launch audit and retrofit | Large, spiky, delays | Patchy, regresses |
| Overlay widgets | Cheap subscription | Widely criticised, legal risk remains |

Trade-off: some AAA criteria conflict with other needs (e.g. very high contrast for all text); AA plus targeted enhancements is the pragmatic portfolio.

## Failure modes & traps

- Colour-only meaning: red/green status with no text or icon, invisible to colour-blind users (~8% of men).
- Placeholder-as-label forms; screen readers and memory both fail.
- Keyboard traps in modals, invisible focus, focus order that jumps around the page.
- Tiny tap targets and gesture-only actions with no alternative.
- Automated-tool-only testing declaring victory; tools cannot judge alt-text quality or focus logic.
- Accessibility as a launch-week ticket, guaranteeing retrofit cost and delay.

## Interview follow-ups

**Q1: What standard do you target and why?** A: WCAG 2.1/2.2 AA for core flows — the legal and procurement norm — with AAA where cheap, built into the design system and acceptance criteria.

**Q2: How do you test accessibility?** A: Automated checks in CI, keyboard-only pass, screen-reader pass (VoiceOver/TalkBack), 200% zoom, contrast checks, and periodic testing with disabled users. Tools alone catch a minority of issues.

**Q3: Design wants light-grey text for elegance. Response?** A: Show the 4.5:1 requirement and who is excluded, offer compliant shades that keep the hierarchy, and record the decision. Elegance that excludes is a bug.

**Q4: Business case beyond compliance?** A: Larger addressable market, better SEO and usability for everyone, fewer support contacts, procurement eligibility for enterprise and government deals.

**Q5: Where does accessibility live in your process?** A: Design-system components, story acceptance criteria, CI checks, release checklist — continuous, not a phase.

## Cheat sheet

- WCAG POUR principles; AA is the target; contrast 4.5:1 text, 3:1 large/UI.
- Keyboard operable, visible focus, labelled inputs, text errors, no colour-only meaning.
- Targets ≥24 CSS px (WCAG 2.2 AA, exceptions apply), ~44pt iOS / 48dp Android guidance; warn before timeouts.
- Build into design system; test with tools + keyboard + screen reader + real users.
