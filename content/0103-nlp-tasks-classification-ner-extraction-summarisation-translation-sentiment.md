---
title: NLP tasks (classification, NER, extraction, summarisation, translation, sentiment)
group: TRACK B — AI Product Management (core to frontier)
order: 103
---
# NLP tasks (classification, NER, extraction, summarisation, translation, sentiment)

> B2. Deep learning, NLP, vision, speech foundations [P1/L1–L2]

## Definition

Core NLP tasks: text classification (assign labels: intent, topic, toxicity), named entity recognition (NER: find spans like person, organisation, amount, date and type them), information extraction (structured fields/relations from unstructured text: invoice number, due date, counterparty), summarisation (condense while preserving key content; extractive selects sentences, abstractive generates new text), translation (meaning-preserving conversion between languages), and sentiment analysis (polarity/emotion, ideally aspect-based: sentiment toward price vs service). Modern LLMs perform all of these via prompting; dedicated encoder/seq2seq models still win on cost, latency and consistency at volume.

## Intuition

These tasks convert unstructured language — where most business information lives — into structured signals systems can act on. The PM distinction that matters is error cost asymmetry per task: a misclassified ticket costs a reroute; a mis-extracted payment amount costs money; a summary that omits a liability clause costs legal exposure; a mistranslated disclosure costs compliance. Task choice follows the downstream action: if a system will act on the output, prefer structured extraction with validation over free-text generation.

## How it works

Classification: fine-tuned encoders or LLM prompting; metrics precision/recall/F1 per class, confusion analysis; watch label taxonomy design (overlapping intents destroy agreement). NER/extraction: sequence labelling (BIO tagging) with encoders, or LLM structured output with JSON schema; metrics span-level precision/recall/F1, field-level exact-match accuracy; validate extracted values in code (formats, ranges, checksums) and route low-confidence fields to human review. Summarisation: abstractive LLMs with length/audience controls; evaluation via rubric (coverage, faithfulness, conciseness) and human/LLM judging; faithfulness — no invented facts — is the hard metric. Translation: neural MT or LLM; BLEU/chrF for regression tracking, human evaluation for quality; domain glossaries and do-not-translate lists for product/legal terms. Sentiment: aspect-based extraction beats document polarity; sarcasm, mixed sentiment and domain slang limit accuracy; calibrate against human-labelled samples per domain.

Cross-cutting: multilingual performance varies sharply by language resource level — test per language, not in aggregate. Privacy: text often contains PII; redaction before API calls, retention terms, regional processing. Human-in-the-loop design: confidence thresholds, review queues, correction capture feeding evaluation sets.

## Diagram

```text
[Text input]
  +-- [Classify / extract entities]
  +-- [Summarise / translate]
  +-- [Sentiment / intent routing]
  +-- [Evaluate per task + slice]
```

## Worked example (hypothetical)

Hypothetical: accounts-payable automation extracting vendor, invoice number, amount, tax, due date from emailed invoices. Pipeline: OCR/document parsing → LLM structured extraction with schema → code validation (amount arithmetic, date sanity, vendor master match) → human review for low-confidence or validation-failed fields. Golden set: 1,200 invoices with verified fields. Field accuracy: vendor 98.7%, amount 97.9%, due date 96.4%. Straight-through processing (no human touch) 81% of invoices; review queue handles the rest at ~40 seconds each. Hypothetical economics: manual processing ₹180/invoice → blended ₹52/invoice. The PM insight: value came from validation + review routing design, not raw extraction accuracy; chasing 99.9% model accuracy would cost more than the review queue.

## Comparisons & trade-offs

| Task | Output | Key metric | Main risk |
|---|---|---|---|
| Classification | Label | Per-class F1 | Taxonomy overlap, drift |
| NER | Typed spans | Span F1 | Boundary errors, rare entities |
| Extraction | Structured fields | Field exact-match | Silent wrong values acted upon |
| Summarisation | Condensed text | Faithfulness rubric | Omission/invention of key facts |
| Translation | Target-language text | chrF + human eval | Legal/nuance mistranslation |
| Sentiment | Polarity/aspect scores | Accuracy vs human labels | Sarcasm, domain shift |

## Failure modes & traps

- Acting on extracted values without validation or confidence routing.
- Summaries evaluated for fluency while faithfulness goes unmeasured.
- Aggregate multilingual metrics hiding a failing language.
- Sentiment dashboards driving decisions despite 70% accuracy on domain text.
- Label taxonomies designed in a workshop, never tested for annotator agreement.
- Sending PII-laden text to external APIs without redaction/retention review.

## Interview follow-ups

**Q: LLM prompting vs fine-tuned models for extraction?** A: Prompting for speed and flexibility, structured outputs plus validation; fine-tuned encoders/small models when volume, latency or consistency demands. Either way, field-level golden sets and human review routing decide production readiness.

**Q: How do you evaluate summarisation?** A: Rubric-based human/LLM judging on coverage, faithfulness and conciseness over a representative golden set, plus targeted tests: numbers preserved, negations preserved, no invented entities. ROUGE-style overlap is a weak proxy.

**Q: Sentiment analysis for product decisions — caveats?** A: Aspect-based over global polarity, domain calibration, trend over absolute values, and triangulation with behavioural metrics. Sentiment is a signal, not a verdict.

**Q: How do you handle low-resource languages?** A: Per-language evaluation, multilingual models with proven coverage, human review for high-stakes content, and honest product scoping — launching a language at 80% quality with disclosure beats pretending parity.

Sequencing advice for a PM building NLP capability: start where structured output meets a clear action — classification for routing, extraction for operations — because value and evaluation are unambiguous. Summarisation and sentiment feel impressive in demos but need rubric evaluation and careful UX before they earn trust in workflows. Across all tasks, maintain versioned golden sets with per-class and per-language slices, refresh them as product language drifts, and track human-review overturn rates as the live quality signal. That evaluation infrastructure, reused across tasks, is worth more than any single model choice.

## Cheat sheet

- Structure outputs (schema + validation) whenever systems act on them.
- Extraction: field accuracy + straight-through rate + review cost = the economics.
- Summarisation's hard metric is faithfulness, not fluency.
- Evaluate per language and per class; aggregates hide failures.
- Confidence routing to humans is a feature, not an admission of defeat.
