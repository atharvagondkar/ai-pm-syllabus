---
title: computer vision tasks (classification, detection, OCR/document AI, face/liveness for KYC
group: TRACK B — AI Product Management (core to frontier)
order: 104
---
# computer vision tasks (classification, detection, OCR/document AI, face/liveness for KYC

> B2. Deep learning, NLP, vision, speech foundations [P1/L1–L2]

## Definition

Computer vision tasks: image classification (one label per image), object detection (locate and label instances with bounding boxes), segmentation (pixel-level masks), OCR (optical character recognition: text from images), document AI (layout understanding plus field extraction from forms/invoices/IDs), face recognition/matching (compare face embeddings for identity verification), and liveness detection (confirm a real, present human rather than a photo, screen replay, mask or deepfake; passive or active challenge-response). In fintech KYC, these combine: capture ID document, extract fields via OCR, match selfie to ID photo, verify liveness, screen against watchlists.

## Intuition

Vision models turn pixels into decisions, and their errors are demographic, environmental and adversarial in ways text models are not: lighting, camera quality, skin tone, age, disability, document wear. A KYC flow that works for flagship-phone users in bright offices and fails for budget-phone users in dim rooms is an exclusion machine. Attackers also adapt: printed photos, screen replays, injected video feeds and generative deepfakes probe liveness continuously. PM work here is threshold policy, fallback design and fairness measurement as much as model accuracy.

## How it works

Architectures: CNNs historically, vision transformers (ViT) and multimodal LLMs now; document AI adds layout tokens (position-aware transformers) or vision-LLM structured extraction. Metrics: classification accuracy/F1; detection mAP (mean average precision across IoU thresholds); OCR character/word error rate; extraction field accuracy; face matching false accept rate (FAR) vs false reject rate (FRR) across thresholds — the operating point is a security-vs-friction policy decision. Liveness: presentation attack detection error rates (APCER/BPCER in ISO 30107 terms), tested against attack species.

KYC pipeline design: image quality checks at capture (blur, glare, framing) with real-time guidance — cheapest accuracy available; document authenticity checks (templates, hologram/MRZ checksum validation); OCR extraction with validation against checksums and formats; face match threshold tuned by risk tier; liveness passive first, active challenge on suspicion; manual review queue for borderline cases; audit trail and consent/retention compliance for biometric data (special-category data under GDPR-style regimes; India's DPDP and sectoral KYC rules impose purpose and retention limits).

Fairness: measure FAR/FRR and completion rates by demographic slices and device tiers; published research (NIST face recognition evaluations) shows demographic differentials in many algorithms — vendor claims require your own sliced evaluation on representative data.

## Diagram

```text
        [Image/document capture]
            |
            v
        [Quality checks at capture]
            |
            v
        [Classify/detect/OCR extract]
            |
            v
        [Face match + liveness (KYC)]
            |
            v
        [Human review on low confidence]
```

## Worked example (hypothetical)

Hypothetical: digital onboarding, 500,000 KYC attempts/month. Baseline vendor flow: completion 71%, face-match FRR 6.2% (genuine users rejected), manual review 18% of attempts. Improvements: capture guidance (quality checks before submission) lifts usable-image rate; threshold retuning by risk tier; passive liveness replacing head-turn challenges for low-risk cases. Results (hypothetical): completion 82%, FRR 3.1% at unchanged FAR target 0.01%, manual review 9%. Economics: 11 points of completion on 500,000 attempts = 55,000 more onboarded users/month; review cost halves. Slice check: completion gap between flagship and budget devices narrows from 14 to 6 points — tracked as a guardrail, because aggregate completion hid exclusion.

## Comparisons & trade-offs

| Task | Output | Metric | Product risk |
|---|---|---|---|
| Classification | Image label | Accuracy/F1 | Shortcut features, bias |
| Detection | Boxes + labels | mAP | Missed small/occluded objects |
| OCR | Text | CER/WER | Handwriting, scripts, glare |
| Document AI | Structured fields | Field accuracy | Silent wrong values |
| Face match | Similarity score | FAR vs FRR | Demographic differentials, spoofing |
| Liveness | Live/not decision | APCER/BPCER | Deepfake/replay attacks evolve |

## Failure modes & traps

- Thresholds set on vendor benchmarks, not your population/devices.
- No manual-review or assisted fallback: model rejects become customer exclusion.
- Biometric data retained beyond purpose/consent; breach impact is permanent (faces cannot be reissued).
- Liveness tested only against photos while attackers use injection and deepfakes.
- Capture UX neglected: guidance at capture beats model upgrades.
- Aggregate accuracy hiding demographic/device slice failures.

## Interview follow-ups

**Q: How do you set a face-match threshold for KYC?** A: From FAR/FRR trade-off priced by risk: false accepts enable fraud/regulatory breach, false rejects cost onboarding completion and exclusion. Set by risk tier, validate on representative sliced data, pair with liveness and manual review for borderline scores.

**Q: Passive vs active liveness?** A: Passive (single selfie, texture/depth cues) minimises friction; active challenges (turn head, read digits) raise attack cost but hurt completion and accessibility. Layer them: passive default, active step-up on risk signals.

**Q: How do you evaluate a document AI vendor?** A: Golden set of your documents (languages, wear, capture conditions), field-level accuracy, straight-through rate, latency, data-retention terms, and sliced performance. Demo documents prove nothing.

**Q: Fairness in vision products?** A: Measure error and completion by demographic and device slices, publish internally, set guardrail gaps, and design fallbacks so model weakness does not become exclusion. NIST-style differentials are the prior; your data is the verdict.

Operationally, vision KYC needs vendor/model redundancy and graceful degradation: if face-match or liveness services time out, queue for manual review rather than failing onboarding outright, and monitor completion by hour to catch silent vendor degradation. Document coverage must match your market — regional IDs, languages and scripts, worn documents — validated on golden sets you own. Attack monitoring (presentation-attack attempts, injection signals, velocity of attempts per device) belongs on the same dashboard as completion, because fraud pressure and user friction are two sides of one system.

## Cheat sheet

- KYC stack: capture quality → document OCR/authenticity → face match → liveness → review queue.
- FAR vs FRR threshold is security policy, priced explicitly.
- Capture guidance is the cheapest accuracy; fallbacks prevent exclusion.
- Biometrics = special-category data: consent, minimisation, retention limits.
- Slice metrics by demographics and device tier, always.
