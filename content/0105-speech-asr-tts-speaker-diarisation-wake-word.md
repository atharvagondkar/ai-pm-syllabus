---
title: Speech: ASR, TTS, Diarisation & Wake Word — Overview & Map
group: TRACK B — AI Product Management (core to frontier)
order: 105
---

# Speech: ASR, TTS, Diarisation & Wake Word — Overview & Map

Speech split into recognition (ASR) and synthesis/segmentation/detection (TTS, diarisation, wake word), composing voice agents and meeting intelligence. This hub synthesises the four capabilities as one product system: how audio becomes text, text becomes voice, overlapping speakers are separated, and an always-listening trigger stays private and cheap — plus the metrics, latency budgets, and consent obligations that decide whether a voice feature ships.

## The map

| Sub-topic | Dedicated page | One-line essence |
| --- | --- | --- |
| Speech Recognition (ASR) | [Speech Recognition (ASR)](0105a-speech-asr.html) | WER slices, streaming latency, hallucination guards |
| TTS, Diarisation & Wake Word | [TTS, Diarisation & Wake Word](0105b-tts-diarisation-and-wake-word.html) | MOS, DER, FAR/FRR, cloning consent |

## Definitions

**Automatic speech recognition (ASR)** maps an audio waveform to text. Modern systems encode acoustic frames — typically log-mel spectrogram features computed every 10 milliseconds — into representations, then decode token sequences, often with attention or transducer architectures trained on large transcribed corpora. **Text-to-speech (TTS)** is the inverse: it maps text, plus speaker and prosody conditioning, to a waveform, usually via an acoustic model predicting spectrogram or codec tokens and a vocoder rendering audio. **Speaker diarisation** answers "who spoke when": it segments audio into speaker-homogeneous regions and clusters them by voice characteristics, without necessarily knowing names. **Wake-word detection** is a tiny always-on classifier listening for a trigger phrase, gating expensive downstream processing so devices can idle at low power while preserving privacy. Composed, they form voice agents: wake word opens the gate, ASR transcribes, a dialogue or LLM layer reasons, TTS replies, and diarisation attributes turns in multi-party settings such as support calls and meetings.

## Intuition

Speech is a compressed, noisy, deeply personal signal. The same sentence varies with accent, speed, emotion, microphone, room echo, and background traffic, yet humans recover meaning effortlessly using context. Machines must learn that invariance from data, which is why representation matters: raw waveforms at 16,000 samples per second are unwieldy, so models work with spectrogram frames or learned neural codec tokens that preserve phonetic content while discarding some nuisance variation. Language context is the other half of recognition. Acoustics alone cannot distinguish "recognise speech" from "wreck a nice beach"; a language model prior resolves ambiguity toward plausible word sequences. That prior is a blessing and a hazard: it fixes mumbled common words but can overwrite rare names, account numbers, and code-switched phrases with fluent inventions. In Indian fintech support, where callers mix Hindi, English, and regional languages mid-sentence and read out long numeric identifiers, entity accuracy matters more than average word accuracy — a transcript that is 95 percent correct but garbles the account number is operationally wrong.

## Formal theory and metrics

Classical ASR framed decoding as finding the word sequence maximising a posterior, combining an acoustic model and language model:

$$\hat{W} = \arg\max_W P(X \mid W)\,P(W)^{\alpha}$$

where $X$ is the audio, $W$ the word sequence, and $\alpha$ weights language-model influence. End-to-end neural models learn this joint mapping directly with CTC, attention encoder–decoder, or RNN-transducer losses; transducers suit streaming because they emit tokens incrementally without waiting for the full utterance. Quality is measured by word error rate, where $S$, $D$, and $I$ count substitutions, deletions, and insertions against a reference of $N$ words:

$$\mathrm{WER} = \frac{S + D + I}{N}$$

Character error rate is the analogue for languages and scripts where word boundaries are ambiguous. WER must be sliced by accent, language, noise, channel, and entity type, and complemented by semantic measures: intent accuracy, slot or entity F1, and downstream task success. For TTS, mean opinion score (MOS) captures human-rated naturalness on a five-point scale, while intelligibility is tested by running ASR over synthesised speech and measuring WER, and speaker similarity by embedding cosine distance for cloned voices. Diarisation error rate decomposes into missed speech, false-alarm speech, and speaker confusion, each as a fraction of total reference speech time:

$$\mathrm{DER} = \frac{T_{\text{miss}} + T_{\text{false alarm}} + T_{\text{confusion}}}{T_{\text{total}}}$$

Wake-word systems trade false accepts against false rejects: $\mathrm{FAR}$ is spurious activations per hour of ambient audio, $\mathrm{FRR}$ is the share of genuine attempts missed. The operating point is a product choice — a bedside device tolerates different errors than a banking app authorising payments by voice.

Latency decomposes across the pipeline: endpointing delay while deciding the user finished speaking, ASR streaming lag, LLM time to first token, TTS time to first audio, and network round trips. Perceived responsiveness is governed by time to first audible response and by barge-in handling — whether the user can interrupt — more than by total completion time. Streaming everywhere, partial transcripts, speculative generation, and sentence-level TTS chunking are the standard tools for hiding model latency.

## Worked example (hypothetical)

Suppose a hypothetical support-call ASR evaluation uses a reference transcript of $N = 200$ words. The system produces $S = 8$ substitutions, $D = 4$ deletions, and $I = 2$ insertions. Then $\mathrm{WER} = (8 + 4 + 2)/200 = 14/200 = 0.07$, or 7 percent. Now slice it: among $20$ entity tokens — names, amounts, account fragments — $5$ are wrong, an entity error rate of $5/20 = 25$ percent. The headline 7 percent looks shippable; the entity slice says automated account lookup will fail one call in four. Suppose diarisation on the same call has $600$ seconds of reference speech, with $18$ seconds missed, $12$ seconds false alarm, and $30$ seconds attributed to the wrong speaker. Then $\mathrm{DER} = (18 + 12 + 30)/600 = 60/600 = 0.10$, or 10 percent, dominated by speaker confusion — summaries will misattribute commitments even if words are right. Finally, a wake-word model with a hypothetical false-accept rate of $0.5$ per hour across $10{,}000$ deployed devices running $24$ hours generates $0.5 \times 10{,}000 \times 24 = 120{,}000$ spurious activations daily, each a privacy incident in miniature and a cloud-cost line item. Small rates multiply by fleet size and hours; PMs must convert rates into absolute operational counts before approving thresholds.

## Capabilities compared

| Capability | Input → output | Headline metric | Binding constraint |
| --- | --- | --- | --- |
| ASR | Audio → text | WER / entity F1 | Accent, noise, code-switching, streaming lag |
| TTS | Text → audio | MOS, intelligibility WER | Naturalness, prosody, time to first audio |
| Diarisation | Audio → speaker segments | DER | Overlap, similar voices, short turns |
| Wake word | Audio stream → trigger | FAR vs FRR | Power, privacy, false activations at fleet scale |

Build-versus-buy differs per row. ASR and TTS foundation models are strong and commoditising, so differentiation usually lies in domain adaptation — vocabularies, entity handling, language coverage — and in orchestration, guardrails, and workflow integration rather than training from scratch. Diarisation quality varies sharply with meeting conditions and is worth benchmarking on your own recordings. Wake-word models must run on-device, making model size, power draw, and update mechanisms first-order constraints.

## Product and governance considerations

Voice data is biometric and content-rich: recordings reveal identity, health, emotion, location, and financial details. Consent for recording, retention limits, redaction of sensitive entities in transcripts, access controls, and regional data-residency rules belong in the design, not in a post-launch review. Voice cloning intensifies this: synthesised speech in a real person's voice requires explicit consent, provenance marking or watermarking, abuse monitoring, and a refusal path for impersonation requests, because the same capability that gives a bank a consistent brand voice enables fraud calls impersonating executives or family members. Speaker verification — matching a voiceprint to an enrolled identity — is a separate capability from diarisation and carries its own false-accept economics when used for authentication; liveness and anti-spoofing checks are mandatory because TTS and recordings can replay a voice. Evaluation sets must represent the actual user base across languages, accents, ages, and acoustic environments, or headline metrics will conceal exclusion of exactly the users voice interfaces promise to include: low-literacy users, elderly customers, and speakers of under-resourced languages.

## Failure modes

- **Hallucinated transcripts:** ASR invents fluent text during silence, music, or noise; voice-activity detection, confidence gating, and no-speech thresholds mitigate.
- **Entity corruption:** names, numbers, and amounts substituted with plausible alternatives, breaking downstream automation.
- **Code-switching collapse:** mixed-language speech forced into one language's vocabulary and script.
- **Speaker confusion:** overlapping or similar voices merged or swapped, corrupting attribution and summaries.
- **Wake-word false accepts:** televisions, conversations, or similar phrases trigger recording, eroding trust.
- **Cloning misuse and spoofing:** synthetic voices used for impersonation, social engineering, or defeating voice authentication.
- **Latency and barge-in failure:** slow first response or inability to interrupt makes agents feel broken regardless of accuracy.
- **Privacy leakage:** transcripts retaining card numbers or credentials, recordings retained beyond consent.

## How to choose and sequence

Evaluate slices accent/language/noise/entity, end-to-end latency, synthetic-voice consent/watermark, voice privacy governance. Sequence by risk: first measure ASR entity accuracy and diarisation on representative real recordings; then prototype the full loop and budget latency stage by stage; then set wake-word and verification thresholds from absolute fleet-level error counts; and gate launch on consent, retention, redaction, and abuse-response design. A narrow, reliable voice flow — balance enquiry, card block, appointment booking — beats a broad agent that mishears account numbers.

## Interview follow-ups

**1. WER is 7 percent; is the ASR ready for banking support?** Not on that evidence alone. Check entity error rate, slice performance by language and noise, confidence calibration, and downstream task success. Errors concentrated in amounts and identifiers are disqualifying even at low average WER.

**2. How do you cut voice-agent latency?** Stream ASR partials, endpoint aggressively but adaptively, start LLM generation early, chunk TTS by sentence, co-locate services, and support barge-in. Measure time to first audio at p50 and p95, not just total duration.

**3. Diarisation versus speaker identification?** Diarisation clusters segments by anonymous speaker; identification matches a segment to an enrolled identity. The latter is biometric authentication with stricter consent, security, and error-cost requirements.

**4. How do you set a wake-word threshold?** From the FAR/FRR trade-off converted to absolute counts at fleet scale, weighed against missed-activation frustration and privacy cost, validated on ambient audio from real environments rather than clean lab recordings.

**5. What guardrails does voice cloning need?** Verified consent from the voice owner, watermarking or provenance, usage logging, impersonation refusal, rate limits, and a takedown and incident process — designed before launch, not after misuse.

## Cheat sheet

- ASR: WER $=(S+D+I)/N$, always sliced; entity accuracy decides automation viability.
- TTS: MOS for naturalness, ASR-WER for intelligibility, similarity scores for clones.
- Diarisation: DER splits into miss, false alarm, and confusion; overlap is the hard case.
- Wake word: FAR versus FRR, converted to absolute activations across fleet and hours.
- Latency is a pipeline budget; time to first audio and barge-in shape perceived quality.
- Consent, retention, redaction, watermarking, and anti-spoofing are launch gates, not extras.

## Sources

- Radford et al., Whisper (2022): [https://arxiv.org/abs/2212.04356](https://arxiv.org/abs/2212.04356)
- Kim et al., VITS (2021): [https://arxiv.org/abs/2106.06103](https://arxiv.org/abs/2106.06103)
- Graves, Sequence Transduction with Recurrent Neural Networks (2012): [https://arxiv.org/abs/1211.3711](https://arxiv.org/abs/1211.3711)
