---
title: localisation/internationalisation (language, currency, date, RTL awareness)
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 26
---
# localisation/internationalisation (language, currency, date, RTL awareness)

> A2. Product sense, design and UX [P0/L2]

## Definition

Internationalisation (i18n) is engineering a product so it *can* adapt to different languages and regions without code changes: externalised strings, Unicode, locale-aware formatting. Localisation (l10n) is the actual adaptation for a specific locale: translation, currency, date/number formats, imagery, legal terms, payment methods, support. The abbreviations count the letters between first and last (i + 18 + n). A locale is language plus region — en-IN, hi-IN, ar-AE, pt-BR — because formats and vocabulary differ within one language.

For fintech, localisation is deeper than translation: currency and rounding rules, tax fields, identity documents, address formats, banking rails, disclosures and grievance processes all vary by jurisdiction.

## Intuition

i18n is building a house with plumbing and wiring that accept any country's fixtures; l10n is fitting the actual fixtures for one country. Teams that hard-code strings, dates and currency symbols pour concrete over the pipes — every new market becomes demolition. Teams that internationalise early pay a modest upfront tax and then enter markets by configuration and translation.

## How it works / Formal theory

Core mechanics:

- **Strings:** externalise all user-facing text into resource files with keys; never concatenate sentence fragments (word order differs); use ICU MessageFormat for plurals and gender — English has 2 cardinal plural categories, Arabic has 6, Russian has 4 (one/few/many/other) per Unicode CLDR (https://www.unicode.org/reports/tr35/tr35-59/tr35-numbers.html). Budget text expansion: German/Finnish run ~30% longer than English; buttons and tables must flex.
- **Formatting:** dates (03/04/2026 is 3 April in India/UK, March 4 in the US — use unambiguous formats in finance), numbers (Indian digit grouping 1,00,000 vs 100,000), currency placement and symbols (₹1,000 vs 1,000 €), decimals, time zones, calendars, units, name and address order, phone formats. Libraries: ICU/CLDR data underlies platform formatters; use them, never hand-roll.
- **RTL:** Arabic, Hebrew, Urdu and Persian read right-to-left; layouts mirror (navigation, progress, icons with direction), while numbers, charts and media controls often do not. Use logical CSS properties (margin-inline-start) instead of left/right.
- **Fonts and scripts:** Devanagari, Tamil, Bengali etc. need font support, line-height headroom and correct shaping; test with real text, not transliteration.
- **Pseudo-localisation:** automatically transform strings (accented, lengthened) in development to catch hard-coding and truncation before translators are involved.

```text
Expansion budget: +30% for many European languages; CJK often shorter
Plural forms (CLDR cardinal): en=2, ru=4, ar=6  -> ICU MessageFormat, not if/else
Money: store minor units + currency code (ISO 4217); format per locale
Dates in finance: show month names (03 Apr 2026) to kill ambiguity
```

Market-entry localisation beyond language: payment methods (UPI in India, Pix in Brazil, iDEAL/Wero in Netherlands — verify current scheme status), KYC documents, tax IDs, consumer-protection disclosures, support hours and channels, and pricing psychology per market.

## Diagram

```text
        [i18n: externalise strings]
            |
            v
        [ICU plurals + formatters]
            |
            v
        [RTL + layout flex]
            |
            v
        [Pseudo-localise in CI]
            |
            v
        [l10n per market + payments]
```

## Worked example

Hypothetical: a B2B invoicing product expands from India to UAE and Germany. i18n audit finds 340 hard-coded strings, dates formatted MM/DD/YYYY, amounts with commas assumed Western grouping, and a fixed-width sidebar. Fixes before translation: string externalisation with ICU plurals, locale formatters, flexible layout, pseudo-localisation in CI. Localisation then: ar-AE with full RTL mirroring (navigation flips, invoice tables keep numeric alignment), de-DE with 30% longer labels accommodated, EUR formatting 1.234,56 €, German tax fields and Impressum requirements, UAE VAT fields and Arabic-English bilingual invoices. Launch slips by two weeks for the audit but the second and third markets each take under a month; a competitor's literal translation with broken RTL and US dates loses the first enterprise deal on trust (hypothetical).

## Comparisons & trade-offs

| Approach | Speed to first market | Cost per added market | Risk |
|---|---|---|---|
| Hard-code, translate later | Fastest | High, rework each time | Truncation, format bugs, trust loss |
| i18n from start, localise selectively | Slightly slower | Low, mostly translation/legal | Upfront discipline needed |
| Machine translation only | Very fast | Very low | Tone/legal errors, especially finance |
| Full local team + product adaptation | Slowest | Highest | Over-investment before PMF in market |

Trade-off: localise depth follows market value — language and formats for entry, deep adaptation (payments, support, compliance) as revenue justifies.

## Failure modes & traps

- Concatenated strings that cannot be reordered grammatically in other languages.
- Ambiguous dates and number formats in financial documents — a correctness bug, not a cosmetic one.
- Flags as language selectors (languages span countries; flags offend and confuse).
- RTL treated as text alignment only, leaving navigation, progress bars and icons unmirrored.
- Translating marketing while leaving errors, emails and legal terms in English.
- Assuming one language per country (India, Switzerland, Canada) or one format per language (en-US vs en-IN grouping).
- Currency conversion without rounding/tax rules, producing invoices that do not reconcile.

## Interview follow-ups

**Q1: i18n vs l10n?** A: i18n is the engineering readiness — externalised strings, Unicode, locale formatters, flexible layouts. l10n is adapting content, formats, payments and legal for a specific locale.

**Q2: How do you enter a new language market?** A: Audit i18n readiness, pseudo-localise, translate with context screenshots, adapt formats/payments/legal, test with native users including RTL if relevant, and instrument adoption by locale.

**Q3: What breaks first in localisation?** A: Hard-coded strings, concatenated sentences, fixed-width UI under text expansion, date/number assumptions, and plural rules. ICU MessageFormat and CLDR formatters prevent most.

**Q4: RTL specifics?** A: Mirror layout and directional icons, keep numbers/charts/media controls unmirrored, use logical properties, test with real Arabic/Hebrew content and mixed-direction text like emails and amounts.

**Q5: Fintech localisation beyond language?** A: Currency and rounding, tax/KYC fields, payment rails, disclosures, grievance process, data residency — regulated substance, not just words.

## Cheat sheet

- i18n = readiness; l10n = per-locale adaptation; locale = language + region.
- Externalise strings, ICU plurals, CLDR formats, +30% expansion budget.
- Unambiguous finance dates (03 Apr 2026); Indian grouping 1,00,000.
- RTL mirrors layout, not numbers; localise payments/legal, not only text.
