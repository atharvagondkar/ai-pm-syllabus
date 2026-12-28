---
title: Computer Vision Tasks — Overview & Map
group: TRACK B — AI Product Management (core to frontier)
order: 104
---

# Computer Vision Tasks — Overview & Map

Vision split into classification/detection/segmentation, OCR/document AI, and face recognition/liveness for KYC — different outputs, metrics, risks and governance. This hub page is the synthesis layer: it explains how the three families relate, how to choose the coarsest task that still supports the product decision, and how an AI product manager should evaluate a vision system end to end rather than admiring a single benchmark number. The dedicated sub-pages go deep on each family; read this page first to know which depth you actually need.

## Definition and intuition

Computer vision is the discipline of turning pixels into decisions. Formally, an image is a tensor $x \in \mathbb{R}^{H \times W \times C}$ of height, width and colour channels, and a vision model is a learned function $f_\theta(x)$ whose output type defines the task. That output type — not the neural network architecture — is what the product manager must choose first, because it determines what can be measured, what errors cost, what data must be labelled, and what governance applies.

The intuition is a ladder of granularity. Classification answers "what is in this image?" with one label for the whole frame. Detection answers "what is where?" with labelled bounding boxes. Segmentation answers "which pixels belong to what?" with a mask per object or class. OCR and document AI answer "what does this document say, and which fields matter?" by combining text recognition with layout understanding. Face recognition and liveness answer "is this the same person, and are they physically present?" — a biometric identity question, not merely a labelling question. Each rung up the ladder buys information and pays for it in annotation cost, latency, failure surface and, in the biometric case, legal exposure.

## The map

| Sub-topic | Dedicated page | One-line essence |
| --- | --- | --- |
| Classification, Detection & Segmentation | [Classification, Detection & Segmentation](0104a-computer-vision-classification-detection-segmentation.html) | IoU/mAP/Dice, slices, edge economics |
| OCR & Document AI | [OCR & Document AI](0104b-ocr-and-document-ai.html) | Layout, fields/tables, STP economics |
| Face, Liveness & KYC | [Face, Liveness & KYC](0104c-face-recognition-liveness-kyc.html) | FAR/FRR, PAD attacks, demographic/privacy governance |

## Formal theory: outputs, losses and metrics

**Classification.** The model outputs a probability distribution over $K$ classes via the softmax, $p_k = \exp(z_k) / \sum_{j=1}^{K} \exp(z_j)$, trained with cross-entropy loss $\mathcal{L} = -\sum_k y_k \log p_k$. Evaluation goes beyond accuracy: per-class precision and recall, confusion matrices, and calibration matter because a 0.9 confidence that is right only 70% of the time will mislead any downstream auto-approval rule. Top-1 versus top-5 accuracy matters when a human picks from a shortlist, as in cheque-amount suggestions.

**Detection.** Each prediction is a box $b = (x_{min}, y_{min}, x_{max}, y_{max})$, a class and a confidence score. A predicted box counts as correct when its Intersection over Union with a ground-truth box clears a threshold, conventionally 0.5:

$$ \mathrm{IoU}(A, B) = \frac{|A \cap B|}{|A \cup B|} $$

Sweeping the confidence threshold traces a precision–recall curve per class; its area is Average Precision, and mean AP averages over classes, $\mathrm{mAP} = \frac{1}{K}\sum_k \mathrm{AP}_k$.

**Segmentation.** Semantic segmentation labels every pixel; instance segmentation separates individual objects of the same class. The standard overlap metric is the Dice coefficient, $\mathrm{Dice} = \frac{2|A \cap B|}{|A| + |B|}$, which relates to IoU by $\mathrm{Dice} = \frac{2\,\mathrm{IoU}}{1 + \mathrm{IoU}}$. Dice is forgiving for large regions and harsh for thin structures, so a damaged-card or signature-region product should report per-size slices, not one global score.

**OCR and document AI.** Character Error Rate, $\mathrm{CER} = \frac{S + D + I}{N}$, counts substitutions, deletions and insertions over reference characters. But products rarely sell characters; they sell fields. Field-level exact-match accuracy, table cell accuracy, and straight-through processing (STP) rate — the share of documents needing zero human touch — are the metrics that map to operations cost. A document model also predicts layout: reading order, key–value pairing, and table structure, so a perfect transcript with fields attached to the wrong keys is still a failed extraction.

**Face recognition and liveness.** Verification compares two face embeddings $u$ and $v$ by cosine similarity $s = \frac{u \cdot v}{\lVert u \rVert \, \lVert v \rVert}$ and accepts when $s \geq \tau$. Two error rates trade off as $\tau$ moves: the False Accept Rate, $\mathrm{FAR}(\tau) = P(s \geq \tau \mid \text{impostor})$, and the False Reject Rate, $\mathrm{FRR}(\tau) = P(s < \tau \mid \text{genuine})$. Liveness, or presentation attack detection (PAD), is a separate classifier deciding whether the capture is a live person or a photo, screen replay, mask or injected video. Conflating the two is a classic KYC design error: a perfect face match against a printed photograph is a fraud success, not a verification success.

## Worked example (hypothetical)

Consider a hypothetical digital bank onboarding 100,000 applicants per month, where each applicant uploads an ID document and a selfie. Suppose document AI extracts all required fields correctly with no human touch for 82% of documents (STP = 82%), and the remaining 18% go to manual review costing a hypothetical \$1.20 per document. Monthly review cost is $100{,}000 \times 0.18 \times \$1.20 = \$21{,}600$. A vendor upgrade lifts STP to 90%, so review cost falls to $100{,}000 \times 0.10 \times \$1.20 = \$12{,}000$, saving \$9,600 per month. If the upgrade costs \$0.05 more per document, that is $100{,}000 \times \$0.05 = \$5{,}000$ extra, for a net saving of \$4,600 per month — worth buying on cost alone, before counting faster activation.

Now the selfie step. Suppose the face-match threshold is set so $\mathrm{FRR} = 2\%$ and $\mathrm{FAR} = 0.01\%$ on the vendor's benchmark. Of 100,000 genuine applicants, $100{,}000 \times 0.02 = 2{,}000$ are falsely rejected and must retry or visit a branch; if half abandon, that is 1,000 lost accounts monthly. Meanwhile, if fraudsters submit 5,000 impostor attempts, expected false accepts are $5{,}000 \times 0.0001 = 0.5$ per month. Tightening $\tau$ to halve FAR to 0.005% might raise FRR to 3.5%, costing an extra 750 abandoned accounts to prevent 0.25 fraud accounts. Unless one fraud account costs more than roughly 3,000 genuine accounts in losses and regulatory exposure, the tighter threshold destroys value. The arithmetic, not the benchmark leaderboard, should set $\tau$ — and it must be rerun per demographic and device slice, because an average FRR of 2% can hide 8% for users with low-end cameras in poor lighting.

## Comparison: choosing the task family

| Dimension | Classification | Detection / Segmentation | OCR / Document AI | Face + Liveness |
| --- | --- | --- | --- | --- |
| Output | One label + confidence | Boxes or pixel masks | Fields, tables, reading order | Match score + live/not-live |
| Headline metric | Per-class P/R, calibration | mAP, IoU, Dice | Field accuracy, STP rate | FAR, FRR, PAD error rates |
| Labelling cost | Lowest | High (boxes/masks) | Medium (field annotation) | High (identity-labelled, consented) |
| Typical fintech use | Document-type routing, cheque vs photo | Signature region, card damage, storefront audit | ID, statements, invoices, tax forms | eKYC onboarding, account recovery |
| Dominant risk | Confusable classes, drift | Small/occluded objects, duplicates | Layout shift, field mis-pairing | Spoofing, demographic bias, privacy law |
| Human fallback | Shortlist picker | Box correction UI | Field-level review queue | Retry, agent video KYC, branch |

## How to choose and sequence

Coarsest granularity decision needs; condition/class/demographic slices; document STP total cost; biometric privacy/fairness gates. In practice: start from the decision, not the image. If the product only routes a document to the right queue, classification suffices and detection is waste. If money moves on extracted values, budget for field-level evaluation and a review queue from day one, because STP below 100% is a staffing plan, not an embarrassment. If identity is asserted, treat liveness, demographic error slices, template storage, consent and retention as launch gates owned jointly with compliance, not as model-quality follow-ups. Sequence cheapest-first: routing classification, then extraction with human review, then automation thresholds raised only as slice-level metrics earn it.

## Failure modes

- **Benchmark–reality gap:** mAP or FAR quoted on curated datasets collapses under motion blur, glare, cracked screens, low light and regional document variants. Mitigation: build an evaluation set from your own funnel, sliced by device, geography and document version.
- **Silent slice failure:** aggregate accuracy hides a failing subgroup — a new ID design, one script or language in OCR, one demographic in face matching. Mitigation: slice dashboards with alerting thresholds per slice, not global averages.
- **Threshold without economics:** copying a vendor's default $\tau$ imports their cost assumptions. Mitigation: set thresholds from your fraud loss, review cost and abandonment data, as in the worked example.
- **Spoofing and injection:** PAD tested only against printed photos fails against screen replay, deepfake video or virtual-camera injection. Mitigation: test against the attack species in ISO/IEC 30107 terms and add device attestation.
- **Layout and template drift:** issuers redesign documents; field positions move and extraction silently degrades. Mitigation: monitor per-template STP and field confidence, with rapid re-annotation.
- **Privacy and consent debt:** storing face templates or document images beyond purpose invites regulatory action. Mitigation: data minimisation, retention limits, and template protection designed before launch.

## Interview follow-ups

**1. When would you choose detection over classification for a payments product?** When location changes the decision: locating a signature or amount region on a cheque, verifying a merchant storefront photo contains signage, or cropping an ID before OCR. If only the category matters, classification is cheaper to label, faster to run and easier to calibrate.

**2. A vendor claims 99% OCR accuracy. What do you ask?** Character or field accuracy? On whose documents, which languages and templates? What is STP rate and the cost of the residual review queue? A 99% character accuracy on a 500-character document still implies roughly five wrong characters per document, which can break account numbers and names.

**3. How do you set a face-match threshold?** From cost asymmetry: expected fraud loss at each FAR versus abandonment and support cost at each FRR, measured on our population and sliced demographically. The equal-error point where FAR equals FRR is a benchmark curiosity, not a product optimum.

**4. Why report mAP at multiple IoU thresholds?** IoU 0.5 accepts sloppy boxes; averaging to 0.95 rewards precise localisation, which matters when boxes feed cropping, measurement or masking. The gap between mAP@0.5 and COCO mAP tells you how much of the score is loose localisation.

## Cheat sheet

- Choose output type first: label, boxes/masks, fields, or identity score; granularity drives cost and governance.
- Classification: softmax, cross-entropy, per-class precision/recall, calibration.
- Detection: IoU $\geq 0.5$ to count a hit; mAP summarises the precision–recall curve; NMS removes duplicates.
- Segmentation: Dice $= 2|A \cap B| / (|A| + |B|)$; report small-object slices.
- Document AI: field accuracy and STP rate beat character accuracy for operations cost.
- Face: FAR/FRR trade off through $\tau$; liveness (PAD) is a separate anti-spoofing decision.
- Always slice by device, document version, language and demographic; averages hide launch blockers.
- Set thresholds from fraud, review and abandonment economics — never from vendor defaults.

## Sources

- Lin et al., COCO (2014): [https://arxiv.org/abs/1405.0312](https://arxiv.org/abs/1405.0312)
- NIST Face Recognition Vendor Test: [https://www.nist.gov/programs-projects/face-recognition-vendor-test-frvt](https://www.nist.gov/programs-projects/face-recognition-vendor-test-frvt)
- He et al., Mask R-CNN (2017): [https://arxiv.org/abs/1703.06870](https://arxiv.org/abs/1703.06870)
- Xu et al., LayoutLM (2019): [https://arxiv.org/abs/1912.13318](https://arxiv.org/abs/1912.13318)
