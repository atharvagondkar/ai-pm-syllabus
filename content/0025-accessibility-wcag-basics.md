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

## Visual diagram

<svg viewBox="0 0 720 170" width="100%" height="auto" role="img" aria-label="accessibility (WCAG basics) diagram" style="max-width:720px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="77" y="76" text-anchor="middle" fill="currentColor" font-size="14">Perceivable</text>
<text x="77" y="96" text-anchor="middle" fill="currentColor" font-size="14">see/hear</text>
<line x1="137" y1="81" x2="159" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="162" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="218" y="76" text-anchor="middle" fill="currentColor" font-size="14">Operable</text>
<text x="218" y="96" text-anchor="middle" fill="currentColor" font-size="14">navigate</text>
<line x1="278" y1="81" x2="300" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="303" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="360" y="76" text-anchor="middle" fill="currentColor" font-size="14">Understandable</text>
<text x="360" y="96" text-anchor="middle" fill="currentColor" font-size="14">clear</text>
<line x1="420" y1="81" x2="442" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="445" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="502" y="76" text-anchor="middle" fill="currentColor" font-size="14">Robust</text>
<text x="502" y="96" text-anchor="middle" fill="currentColor" font-size="14">assistive tech</text>
<line x1="561" y1="81" x2="583" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="586" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="643" y="76" text-anchor="middle" fill="currentColor" font-size="14">Test</text>
<text x="643" y="96" text-anchor="middle" fill="currentColor" font-size="14">with users</text>
</svg>

*Figure: accessibility (WCAG basics) — flow from left to right; each stage feeds evidence into the next.*

## Expert deep dive

WCAG organises accessibility under four principles — Perceivable, Operable, Understandable, Robust (POUR) — with A, AA and AAA conformance levels; AA is the usual legal and product target (and the level referenced by most regulations, including India's RPwD Act framework and the European Accessibility Act). Concrete AA requirements PMs should know: text contrast 4.5:1 (3:1 large text), focus visible and logical tab order, full keyboard operability, labels and instructions for inputs, error identification in text (not colour alone), alt text for meaningful images, captions for video, target sizes, and no content that flashes dangerously. WCAG 2.2 adds criteria such as target size minimum and dragging alternatives.

Accessibility is market access, not charity: roughly one in six people globally lives with significant disability (WHO), plus situational impairments — bright sunlight, one-handed use, noisy environments, ageing vision. In finance, inaccessible flows exclude users from essential services and create regulatory and reputational risk. Retrofitting costs multiples of building accessibly via design-system components with correct semantics from the start.

PM responsibilities: put AA in acceptance criteria, test with keyboard and screen reader (VoiceOver/TalkBack/NVDA), include disabled users in research, and never accept 'we will fix accessibility later' without a dated plan — later rarely comes.

## Second worked example (numerical)

Contrast arithmetic: contrast ratio $$= \frac{L_1 + 0.05}{L_2 + 0.05}$$ where L is relative luminance. Mid-grey text (#777777) on white gives ~4.48:1 — just under AA's 4.5:1 for normal text; #767676 gives ~4.54:1 and passes. The lesson: near-miss greys beloved of visual design fail measurably, and automated checkers catch this class instantly — run them in CI rather than debating taste. Market sizing: if 15% of your addressable users face vision/motor/cognitive barriers and your flow excludes half of them, you have capped growth by ~7.5% before competitors do anything.

## PM metrics and decisions

**Metrics and decisions:** WCAG AA audit pass rate, automated checker violations in CI, keyboard/screen-reader task completion, accessibility support complaints. Decision: AA in definition-of-done; design-system components carry accessibility so product teams inherit it.

## Practice questions with solutions

**P1. Design proposes light grey text for elegance. Response?**

Solution: Show the contrast ratio against AA 4.5:1, offer darker alternatives that keep hierarchy, and record accessibility as acceptance criteria, not preference.

**P2. How do you test accessibility without a specialist team?**

Solution: Keyboard-only flow completion, screen-reader pass, automated checkers (axe/Lighthouse), zoom to 200%, and recruit disabled users for research.

**P3. Is AA legally required for your product?**

Solution: Depends on jurisdiction and sector — EU Accessibility Act, ADA case law in the US, RPwD in India; treat AA as baseline and get legal advice for specifics.

## Advanced nuance and decision checklist

Advanced nuance: cognitive accessibility is underweighted — plain language, consistent navigation, forgiving error recovery and enough time to complete tasks help everyone, including stressed users moving money. Accessibility overlaps with localisation and low-end-device performance: the same discipline of designing for constraints. Include accessibility in vendor/partner evaluation; an inaccessible KYC SDK blocks your compliance. Checklist: AA criteria in definition-of-done, automated checks in CI, keyboard/screen-reader testing, disabled users in research, vendor accessibility verified. Accessibility debt, like technical debt, compounds — pay it in components, not patches.

## Worked decision scenario

Scenario: a payments flow fails keyboard navigation at the OTP step, excluding motor-impaired users at the final moment. Fix in the design-system OTP component propagates to every flow using it. Accessibility in components is leverage: one fix, everywhere. PM acceptance criteria including keyboard and screen-reader completion would have caught it before release.

## Cheat sheet

- WCAG POUR principles; AA is the target; contrast 4.5:1 text, 3:1 large/UI.
- Keyboard operable, visible focus, labelled inputs, text errors, no colour-only meaning.
- Targets ≥24 CSS px (WCAG 2.2 AA, exceptions apply), ~44pt iOS / 48dp Android guidance; warn before timeouts.
- Build into design system; test with tools + keyboard + screen reader + real users.

## Sources

- [W3C — Web Content Accessibility Guidelines 2.2](https://www.w3.org/TR/WCAG22/)
- [W3C Web Accessibility Initiative — POUR principles](https://www.w3.org/WAI/)
- [GOV.UK — accessibility requirements for services](https://www.gov.uk/service-manual/helping-people-to-use-your-service/making-your-service-accessible-an-introduction)
