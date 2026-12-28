---
title: NLP Tasks — Overview & Map
group: TRACK B — AI Product Management (core to frontier)
order: 103
---

# NLP Tasks — Overview & Map

NLP understanding tasks (classification, NER, extraction, sentiment) split from generation tasks (summarisation, translation), because output contracts and evaluation strictness differ fundamentally.

## The map

| Sub-topic | Dedicated page | One-line essence |
| --- | --- | --- |
| Classification, NER, Extraction & Sentiment | [Classification, NER, Extraction & Sentiment](0103a-nlp-classification-ner-extraction-sentiment.html) | Taxonomy, spans, grounding, aspect sentiment |
| Summarisation & Translation | [Summarisation & Translation](0103b-nlp-summarisation-and-translation.html) | Faithfulness, coverage, ROUGE/BLEU limits |

## Definition and intuition

Natural language processing tasks convert unstructured text into decisions, structured records, or new text. The useful product distinction is the **output contract**: what exactly must the system emit, and how will a downstream user or system know whether it is right?

**Classification** assigns one or more labels from a fixed taxonomy: is this support ticket about a failed payment, a card block, or a loan query; is this transaction narrative a salary credit or a refund? **Named entity recognition (NER)** finds spans of text and types them: person, organisation, account number, date, amount, merchant. **Extraction** goes further and assembles fields into a record, ideally grounded in source spans: from a KYC document or invoice, produce name, date of birth, and document number with evidence. **Sentiment analysis** estimates polarity, ideally by aspect: a review may praise a card's rewards while criticising its annual fee, and a single positive/negative label destroys that information. **Summarisation** compresses a document into a shorter text preserving what matters; **translation** renders meaning in another language.

The intuition for an AI PM is that understanding tasks have checkable outputs, while generation tasks have many acceptable outputs. A classifier either routed the ticket correctly or it did not. A summary can be fluent, plausible, and still omit the one clause that mattered, or invent a number that was never in the source. That difference drives architecture, evaluation, human review design, and risk: structured tasks can be validated automatically and fed into workflows; generated text needs faithfulness checks, citations or grounding, and often a human approver when consequences are material.

## Formal theory

Classification models estimate a probability distribution over labels. With input text $x$ encoded as a vector $h$, a linear head produces logits $z=Wh+b$, converted by softmax into probabilities:

$$P(y=k\mid x)=\frac{\exp(z_k)}{\sum_{j=1}^{K}\exp(z_j)}$$

Training minimises cross-entropy, $-\log P(y^{*}\mid x)$ for the true label $y^{*}$. For multi-label problems, independent sigmoids replace softmax. The decision threshold is a product choice: routing fraud alerts at probability $0.3$ catches more fraud but floods analysts, so thresholds are set from the relative cost of false positives and false negatives, not from a default $0.5$.

NER is usually sequence labelling: each token receives a tag such as B-PER, I-PER, or O (begin, inside, outside an entity). A token classifier predicts tags independently, while a conditional random field (CRF) scores whole tag sequences, penalising impossible transitions such as I-PER following O. Evaluation is span-level: a predicted entity counts only if boundaries and type both match, summarised by precision, recall, and $F_1=\frac{2PR}{P+R}$.

Extraction adds schema and grounding constraints: output fields must follow a declared structure, values should be copied or normalised from identifiable spans, and missing fields should be returned as null rather than guessed. Sentiment is classification with an aspect dimension: estimate $P(\text{polarity}\mid x, a)$ for aspect $a$, because overall polarity hides actionable detail.

Summarisation splits into **extractive** methods, which select source sentences, and **abstractive** methods, which generate new wording with a decoder that models:

$$P(y_1,\ldots,y_T\mid x)=\prod_{t=1}^{T} P(y_t\mid y_{<t}, x)$$

Translation uses the same conditional generation form with $x$ in the source language. Both are trained to maximise likelihood of reference outputs, which rewards fluency but does not directly guarantee faithfulness. Automatic metrics reflect that weakness: ROUGE measures n-gram overlap with a reference summary, BLEU measures n-gram precision against reference translations, and both correlate imperfectly with human judgement, especially for factual correctness, numbers, negation, and named entities. Modern evaluation therefore layers human rubrics (coverage, faithfulness, fluency, usefulness), targeted checks (numbers and entities preserved, no unsupported claims), and task outcomes (did the agent resolve the ticket faster, did the customer understand the disclosure?).

Architecture follows contract. Encoder models such as BERT read the whole input bidirectionally and suit classification, NER, and extraction. Decoder or encoder–decoder models suit summarisation and translation. Large language models can perform all of these via prompting, but the PM question remains: at your volume, latency, language mix, and error cost, does a prompted general model beat a fine-tuned smaller model with calibrated probabilities and predictable unit cost?

## Worked example (hypothetical)

Suppose a hypothetical payments company auto-routes 10,000 support tickets a day. A classifier for the "failed payment, money debited" category has precision $0.92$ and recall $0.85$ on a labelled test set where 20% of tickets truly belong to the category. True positives: $10{,}000\times0.20=2{,}000$ genuine cases, of which recall catches $2{,}000\times0.85=1{,}700$, missing $300$. Predicted positives are $1{,}700/0.92\approx1{,}848$, so false positives are about $148$. The $F_1$ score is $\frac{2\times0.92\times0.85}{0.92+0.85}=\frac{1.564}{1.77}\approx0.88$.

Now attach product economics. If correct auto-routing saves 4 minutes of agent triage per ticket at ₹6 per minute, true positives save $1{,}700\times4\times6=₹40{,}800$ per day. If each false positive costs 10 minutes of re-routing and customer delay valued at ₹150, false positives cost $148\times150=₹22{,}200$. If each missed case waits in a general queue and 2% escalate to a chargeback or complaint costing ₹2,000, expected escalation cost is $300\times0.02\times2{,}000=₹12{,}000$. Net daily value is roughly $40{,}800-22{,}200-12{,}000=₹6{,}600$ before model running costs. Lowering the threshold to raise recall to $0.93$ while precision falls to $0.84$ gives true positives $1{,}860$, predicted positives $1{,}860/0.84\approx2{,}214$, false positives $\approx354$, and missed cases $140$. Savings rise to $1{,}860\times24=₹44{,}640$, but false-positive cost rises to $354\times150=₹53{,}100$, already exceeding savings. The higher-recall operating point is worse for this cost structure, even though a dashboard showing only recall would celebrate it. Thresholds are business decisions expressed in probability units.

## Comparisons

| Task | Output contract | Typical evaluation | Main risk | Fintech example |
| --- | --- | --- | --- | --- |
| Classification | Label(s) from fixed taxonomy | Precision/recall per class, calibration | Taxonomy drift, threshold cost | Ticket routing, dispute reason codes |
| NER | Typed spans in source text | Span-level precision/recall/$F_1$ | Boundary errors, rare entity types | Extracting amounts, dates, merchants |
| Extraction | Structured record, grounded fields | Field accuracy, null handling, grounding rate | Hallucinated or ungrounded values | KYC documents, invoices, statements |
| Sentiment | Polarity, ideally per aspect | Per-aspect accuracy, human agreement | Sarcasm, mixed sentiment, domain slang | App reviews by feature, complaint themes |
| Summarisation | Shorter text, many valid forms | Faithfulness/coverage rubrics, ROUGE as weak proxy | Omission, invented facts or numbers | Call summaries, policy document digests |
| Translation | Equivalent text in target language | Human adequacy/fluency, BLEU as weak proxy | Numbers, negation, legal terms mistranslated | Disclosures and support replies in Indian languages |

## How to choose and sequence

Encoder vs decoder/hybrid bake-off at volume; structured outputs grounded/validated; generation judged faithfulness/coverage human rubrics.

Sequence by checkability and consequence. Start where labels or schemas make success measurable and errors recoverable: routing, tagging, extraction with validation and human review of low-confidence fields. Build the labelled evaluation set before scaling the model, including the messy cases: Hinglish text, abbreviations, scanned-document OCR errors, code-mixed complaints, and rare but expensive categories. Add generation where a human remains accountable for the output, such as agent-assist summaries with source links, before customer-facing autonomous text. For every task, define the fallback: below a confidence threshold, route to a human; if extraction cannot ground a field, return null; if a summary cannot be verified, show the source instead.

## Failure modes

- **Taxonomy rot:** labels designed for last year's product no longer match tickets; the classifier forces new issues into old buckets and reporting becomes fiction. Review "other" volume and label definitions quarterly.
- **Class imbalance:** a rare fraud or vulnerability category is swamped by common classes; overall accuracy looks excellent while the expensive class is missed. Report per-class metrics and cost-weighted errors.
- **Ungrounded extraction:** a generative extractor invents a plausible account number or date. Require span grounding, format validation, checksum checks where available, and nulls for absent fields.
- **Sentiment flattening:** overall polarity hides aspect-level problems, and sarcasm, negation, and domain phrases ("charge reversed", "limit enhanced") flip meaning that generic models miss.
- **Summary omission and invention:** fluent summaries drop conditions, fees, or deadlines, or add unsupported claims. In financial text, a dropped "subject to" can change the meaning of an offer.
- **Translation of numbers and negation:** small errors in amounts, dates, "not eligible", or interest terms create customer harm disproportionate to their frequency; evaluate these tokens explicitly.
- **Language and script inequity:** models perform worse on regional languages, transliteration, and code-mixing, so automation quality varies by customer segment unless evaluation is sliced by language.
- **Privacy leakage:** tickets and documents contain personal and financial data; prompts, logs, and training sets need redaction, retention limits, and access control by design.

## Interview follow-ups

**1. When would you fine-tune an encoder instead of prompting a large model for classification?**
At high volume with a stable taxonomy, a fine-tuned encoder is cheaper per call, faster, and gives calibrated probabilities for thresholding. Prompting wins for prototyping, rapidly changing labels, or low volume. Decide with a bake-off on your labelled set measuring per-class precision/recall, latency, and unit cost.

**2. How do you evaluate a summarisation feature for support agents?**
Human rubrics for faithfulness, coverage of key facts (amounts, dates, commitments), and usefulness, sampled continuously, plus outcome metrics such as handle time and repeat contacts. ROUGE alone cannot detect an invented refund promise.

**3. Extraction accuracy is 97%. Is that good enough for KYC?**
Field-level accuracy hides which fields fail and whether errors are detectable. A wrong date of birth caught by validation is different from a silently wrong document number. Require grounding, validation rules, confidence-based human review, and error rates by field and document type.

**4. How do you handle a new ticket category the taxonomy lacks?**
Monitor low-confidence and "other" rates, cluster unclassified tickets, and add labels through a governed taxonomy change with relabelled evaluation data. Do not let the model silently absorb the new category into the nearest old one.

**5. Sentiment scores improved after a release, but complaints rose. Why?**
The model may be misreading the language of dissatisfied users, the sample may have shifted to happier channels, or aspect-level anger (fees, failures) is diluted by praise elsewhere. Slice by aspect, channel, and language, and validate against human-labelled samples.

## Cheat sheet

- Classify the output contract first: label, span, record, polarity, or generated text.
- Classification: softmax probabilities, cross-entropy training, thresholds set by error costs.
- NER/extraction: span-level $F_1$, grounding, schema validation, null over guessing.
- Sentiment: aspect-level or it is decoration.
- Summarisation/translation: likelihood training rewards fluency; faithfulness needs separate checks.
- ROUGE/BLEU are weak proxies; human rubrics and task outcomes decide.
- Slice every metric by class, language, channel, and document type before believing it.

## Sources

- Hugging Face Transformers documentation: [https://huggingface.co/docs/transformers/](https://huggingface.co/docs/transformers/)
- Devlin et al., BERT (2019): [https://arxiv.org/abs/1810.04805](https://arxiv.org/abs/1810.04805)
- Vaswani et al., Attention Is All You Need (2017): [https://arxiv.org/abs/1706.03762](https://arxiv.org/abs/1706.03762)
