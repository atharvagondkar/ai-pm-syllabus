---
title: speech (ASR, TTS, speaker diarisation, wake word)
group: TRACK B — AI Product Management (core to frontier)
order: 105
---
# speech (ASR, TTS, speaker diarisation, wake word)

> B2. Deep learning, NLP, vision, speech foundations [P1/L1–L2]

## Definition

Speech technologies: automatic speech recognition (ASR) converts audio to text; text-to-speech (TTS) converts text to spoken audio; speaker diarisation segments audio by who spoke when; wake-word detection listens continuously for a trigger phrase on-device; adjacent tasks include speaker identification/verification (voice biometrics), language identification, and speech-to-speech translation. Modern ASR (Whisper-style encoder–decoder transformers, streaming conformer models) and neural TTS have made voice a viable product interface, with quality varying sharply by language, accent, noise and domain vocabulary.

## Intuition

Voice is the most natural interface and the least forgiving: users cannot skim audio, errors are public and embarrassing, and latency beyond roughly a second feels broken in conversation. ASR word error rate (WER) of 5% sounds excellent until the errors concentrate on numbers, names and negations — exactly the words that carry meaning in banking ("transfer fifteen thousand" vs "fifty thousand"). Product design for voice is error management: confirmation of critical slots, graceful repair, and knowing which tasks should never be voice-only.

## How it works

ASR pipeline: audio features (mel spectrogram) → acoustic/encoder model → decoder with language model; streaming variants emit partial transcripts with latency/accuracy trade-offs. Metrics: WER = (substitutions + deletions + insertions)/reference words; measure per language/accent/noise slice and on domain entities separately. Custom vocabulary/boosting for product names, payee names, financial terms. TTS: neural vocoders and increasingly LLM-based synthesis; metrics include mean opinion score (MOS) for naturalness, intelligibility tests, and latency to first audio; voice cloning raises consent and fraud issues requiring watermarking/detection and policy controls. Diarisation: segmentation plus speaker embedding clustering; metric diarisation error rate; powers meeting notes and call analytics. Wake word: tiny always-on on-device model, false-accept/false-reject trade-off, privacy by design (audio leaves device only after trigger).

Voice agent stack: wake word or push-to-talk → streaming ASR → LLM dialogue with tools → streaming TTS, with barge-in (user interruption), turn-taking and endpointing (detecting when user finished speaking) as first-class design problems. Telephony constraints: 8kHz narrowband audio, background noise, code-switching (Hinglish), and call-recording consent.

## Diagram

```text
        [Audio in: wake word / ASR]
            |
            v
        [Text + intent understood]
            |
            v
        [Response generated]
            |
            v
        [TTS speaks reply]
            |
            v
        [Diarisation: who spoke when]
```

## Worked example (hypothetical)

Hypothetical: voice banking assistant for balance, last transactions and bill payment, in English and Hindi. ASR evaluation on 2,000 recorded calls: WER 6.8% English, 11.4% Hindi, but amount-entity accuracy only 91% — unacceptable for payments. Design response: voice initiates, screen confirms — amounts and payees are read back and confirmed by tap or explicit yes; payments above a limit require app authentication. Streaming ASR partials plus endpointing tuned to 600ms silence keeps response latency ~1.1s. Hypothetical outcome: task completion 78% for enquiry tasks, payment errors near zero due to confirmation, call-centre deflection 12% of balance enquiries. The PM lesson: WER was never the metric; completed tasks without costly errors was.

## Comparisons & trade-offs

| Component | Metric | Key trade-off |
|---|---|---|
| ASR (batch) | WER | Accuracy vs turnaround |
| ASR (streaming) | WER + latency | Partial results, endpointing errors |
| TTS | MOS, intelligibility | Naturalness vs latency/cost |
| Diarisation | DER | Speaker count errors in overlap |
| Wake word | False accept/reject | Convenience vs privacy/battery |
| Voice biometrics | FAR/FRR | Security vs replay/deepfake risk |

## Failure modes & traps

- Reporting aggregate WER while entity accuracy (amounts, names) is unsafe.
- Voice-only confirmation for irreversible money movement.
- Ignoring accents, code-switching and noisy environments in evaluation sets.
- Latency: multi-second pauses kill conversational trust; stream everything.
- Voice cloning/deepfake fraud against voice biometrics without liveness/challenge design.
- Recording consent and retention ignored in call analytics.

## Interview follow-ups

**Q: How do you evaluate ASR for a banking product?** A: WER by language/accent/noise slice, entity accuracy for amounts/names/dates, task completion in end-to-end tests, and latency. Golden sets from real (consented) calls, refreshed as vocabulary and user mix change.

**Q: Where does voice fit vs chat/app?** A: Hands-busy, accessibility, low-literacy and quick enquiry tasks favour voice; complex, visual or high-value confirmation tasks favour screens. Hybrid voice-initiate/screen-confirm captures both.

**Q: Biggest voice UX risks?** A: Error recovery, turn-taking/interruption, latency, and privacy in shared spaces. Design repair flows ("Did you mean fifteen or fifty thousand?") as carefully as happy paths.

**Q: Voice biometrics for authentication?** A: Convenient but attackable via recordings and synthesis; use as one factor with liveness/challenge phrases and risk signals, never sole factor for high-value actions, with clear consent and template protection.

A note on build-versus-buy and deployment shape: ASR/TTS APIs charge per minute of audio or per character and improve continuously, which suits most products; on-device models suit privacy, offline use and wake-word duties but lag in language coverage. Call-centre deployments add telephony integration, recording-consent announcements, and analytics over diarised transcripts — talk-ratio, silence, compliance phrases — which often deliver value before any customer-facing voice agent does. Budget evaluation data collection (consented, transcribed, sliced by accent and noise) as a first-class workstream; without it, vendor WER claims cannot be verified for your callers.

Accessibility is a genuine strength of speech interfaces — for low-literacy users, visually impaired users, and hands-busy contexts, voice may be the only viable channel — provided error recovery and confirmation are designed for those users first rather than added later.

## Cheat sheet

- WER hides entity errors; measure amounts/names accuracy separately.
- Confirm critical slots; voice-initiate, screen-confirm for money.
- Streaming ASR/TTS + endpointing + barge-in = conversational latency budget ~1s.
- Evaluate per language/accent/noise; code-switching is normal, not edge case.
- Wake word on-device; cloning needs consent, watermarking, fraud controls.
