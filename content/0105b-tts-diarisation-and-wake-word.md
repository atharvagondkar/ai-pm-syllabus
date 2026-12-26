---
title: Speech: TTS, Speaker Diarisation & Wake Word — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 105.2
---

# Speech: TTS, Speaker Diarisation & Wake Word — Complete Deep Dive

Text-to-speech synthesises natural voice from text; speaker diarisation answers who spoke when in multi-speaker audio; wake-word detection listens always-on for trigger phrase with tiny on-device models. Together with ASR they compose voice agents, meeting transcription, accessibility, IVR and smart devices. Each carries distinct metrics and risks: TTS naturalness/intelligibility/voice cloning consent and deepfake misuse; diarisation error rate speaker attribution; wake-word false accepts/rejects privacy/battery. This lesson derives acoustic modelling/vocoder pipeline, neural TTS architectures, diarisation clustering, wake-word detection trade-offs, streaming latency, evaluation protocols, and governance consent/watermarking/privacy for synthetic voice.

This lesson is written to expert depth for an AI product manager: intuition first, then the formal core with derivations in KaTeX, a fully worked numerical example, runnable-style code, comparisons, failure modes, product decisions, interview questions with model answers, practice problems with solutions, and a cheat sheet. Read it actively — recompute every number, and for each formula ask what decision it changes, what assumption it hides, and what breaks when that assumption fails in production data.

## 1. Intuition and mental model

TTS reverse ASR: text normalisation, prosody/duration prediction, acoustic features mel spectrogram, vocoder waveform. Modern end-to-end models condition speaker embedding/style prompt, zero-shot voice cloning seconds reference audio — capability and misuse dual-use. Diarisation segments audio speaker turns, embeds segments, clusters identities; overlapping speech hardest. Wake word tiny keyword spotter always listening locally, trigger larger ASR/cloud only after detection — privacy/battery architecture. Voice interface quality chain latency/naturalness/turn-taking/interruption handling determines user trust.

<svg viewBox="0 0 640 170" width="100%" height="auto" role="img" aria-label="Flow diagram: Text / audio stream to Synthesise / segment speakers / detect phrase to Natural voice / who spoke when to Latency, privacy, consent" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="85" dy="0">Text / audio</tspan><tspan x="85" dy="16">stream</tspan></text>
<line x1="152" y1="80" x2="171" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="175" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="240" dy="0">Synthesise /</tspan><tspan x="240" dy="16">segment speakers</tspan><tspan x="240" dy="16">/ detect phrase</tspan></text>
<line x1="307" y1="80" x2="326" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="330" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="395" dy="0">Natural voice /</tspan><tspan x="395" dy="16">who spoke when</tspan></text>
<line x1="462" y1="80" x2="481" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="485" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="550" dy="0">Latency,</tspan><tspan x="550" dy="16">privacy, consent</tspan></text>
</svg>

*Figure 1: The working flow for TTS, diarisation and wake word — Text / audio stream → Synthesise / segment speakers / detect phrase → Natural voice / who spoke when → Latency, privacy, consent. Keep this chain in mind: most production failures are a break in one link, not a mysterious property of the model.*

## 2. Formal core and derivations

$$\text{Text}\to\text{phonemes/prosody}\to\text{mel spectrogram}\to\text{vocoder waveform}$$

Classical neural TTS pipeline Tacotron/FastSpeech + WaveNet/HiFi-GAN vocoder; end-to-end VITS/diffusion/codec language models modern.

$$\text{MOS}=\text{mean opinion score naturalness }1\text{-}5, \quad \text{intelligibility via ASR WER on synthesised speech}$$

TTS evaluation human MOS, pairwise preference, intelligibility, prosody/emotion appropriateness, latency first-audio chunk streaming.

$$\text{DER}=\frac{\text{missed speech}+\text{false alarm speech}+\text{speaker confusion}}{\text{total reference speech time}}$$

Diarisation error rate components; overlap handling, speaker count estimation, segment boundary collar tolerance stated evaluation.

$$\text{Wake word: false accepts/hour vs false rejects \% DET curve, on-device threshold}$$

Keyword spotting trade-off: sensitivity user convenience vs false activation privacy/battery/annoyance. Always-on local processing, cloud only post-trigger.

$$\text{Streaming TTS latency}=\text{text chunk}+\text{synthesis first chunk}+\text{network}+\text{playback buffer}$$

Voice agent perceived latency chain ASR endpoint+LLM first token+TTS first audio; sentence chunking streaming synthesis masks generation.

### Derivation / step-by-step reasoning

1. Text normalisation numbers/dates/abbreviations, grapheme-to-phoneme, prosody duration/pitch/energy prediction, acoustic model, vocoder phase reconstruction.
2. Speaker conditioning embedding/style tokens; zero-shot cloning reference encoder; consent verification/watermark/provenance synthetic audio detection arms race.
3. Diarisation: voice activity detection, speaker embedding x-vector/ECAPA segments, clustering agglomerative/spectral, overlap detection, ASR word alignment speaker attribution.
4. Wake word: small CNN/CRNN/Transformer keyword spotter mel features, personalised threshold, false accept testing noise/TV/similar phrases, on-device privacy architecture.
5. Evaluation: MOS/preference, intelligibility, DER components, wake FAR/FRR per hour/environment, latency p95, demographic/accent/language slices.

Notice what the derivation buys you as a PM. It tells you which quantities are estimated from data, which are chosen by you (thresholds, costs, hyperparameters, label definitions), and which are assumptions you are silently making about the world. In model reviews, separate those three buckets explicitly: arguments about data are settled with diagnostics, arguments about choices are settled with costs and strategy, and arguments about assumptions are settled with experiments or monitoring. Conflating them is how teams talk past each other for weeks.

## 3. Mechanism in depth

### TTS naturalness and prosody

Pitch rhythm emotion emphasis pauses determine trust/comprehension; flat robotic voice fatigue, over-expressive inappropriate context. SSML controls breaks/emphasis/pronunciation enterprise IVR.

**Product implication.** Voice persona brand/accessibility design, pronunciation dictionary names/terms.

**Watch out.** Naturalness demo sentences, production numbers/names/negation pronunciation errors.

### Voice cloning consent and misuse

Zero-shot cloning impersonation fraud, political deepfakes, consent/revocation, watermark/provenance, detection unreliable arms race. Voice authentication undermined synthetic voice.

**Product implication.** Consent verification, use policy, watermark/provenance, fraud controls not voice-only auth.

**Watch out.** Cloning feature launch without consent/abuse/fraud threat model.

### Diarisation speaker attribution

Meetings/calls who said what action items/compliance; overlap, similar voices, short turns, speaker count unknown. DER components diagnosis.

**Product implication.** Speaker-attributed transcript evaluation, correction UX naming speakers.

**Watch out.** Transcript words correct attribution wrong decisions/compliance harm.

### Wake word privacy/battery

Always-on microphone trust, local processing indicator, false activation recordings, battery/compute tiny model, similar phrase/TV false accepts.

**Product implication.** On-device architecture transparency, false accepts/hour environment testing, mute controls.

**Watch out.** Cloud always-streaming wake detection privacy/battery disaster.

### Streaming voice agent latency

Endpointing, ASR partial, LLM, TTS chunk, interruption/barge-in handling. Turn-taking naturalness latency distribution p95.

**Product implication.** End-to-end latency budget, interruption tests, filler/backchannel design.

**Watch out.** Component latencies optimised, conversation feel robotic delays/interruptions.

### Multilingual/accent TTS-diarisation

Voice quality, pronunciation, code-switching, speaker embedding demographic performance vary language/accent/age/gender.

**Product implication.** Language/accent slices MOS/DER/wake metrics representative speakers.

**Watch out.** English voice quality global launch assumption.

### Accessibility and inclusion

TTS screen readers, voice control disabilities, speech impairments ASR/wake adaptation, caption alternatives. Inclusive design expands market/compliance.

**Product implication.** Accessibility testing users disabilities, alternative input/output paths.

**Watch out.** Voice-only interface excludes speech/hearing disability users.

## 4. Worked numerical example

Wake word test 1,000 hours background TV/conversation false accepts5; genuine attempts500 false rejects25. Diarisation reference speech3600s missed120 false90 confusion180. TTS MOS4.3 intelligibility WER3%. Voice agent latency endpoint500 ASR200 LLM600 TTS first audio300 network100 ms.

1. Wake FAR $=5/1000=0.005$/hour (1 per200h), FRR $=25/500=5\\%$. Threshold lowering FRR2% FAR maybe0.05/hour trade-off privacy/annoyance vs convenience DET decision.
2. DER $=(120+90+180)/3600=390/3600=10.8\\%$; speaker confusion largest component clustering/embedding improvement priority, overlap segment analysis.
3. TTS MOS4.3 near human recording4.5 context dependent; intelligibility WER3% numbers/names slice separately pronunciation dictionary.
4. Voice latency sum1700ms before playback buffer — sluggish turn-taking. Streaming sentence chunking, faster endpoint, LLM first-token, TTS first-chunk parallelisation target <900ms perceived.

**Interpretation.** Speech output/segmentation/detection metrics operational: MOS/intelligibility, DER components, FAR/hour-FRR, end-to-end latency, consent/privacy governance.

Redo this calculation with the numbers changed by roughly twenty percent in each direction. If your decision flips under small perturbations, the honest output is not a point answer but a sensitivity statement: here is the range over which the decision holds, and here is the measurement that would narrow it. That habit — reporting the stability of a conclusion, not just the conclusion — is what separates expert product judgment from dashboard reading.

## 5. Code

```python
# Voice pipeline sketch: wake (on-device) -> ASR -> LLM -> streaming TTS
def voice_turn(audio_stream):
    if not wake_word_detector.on_device(audio_stream):  # local, private
        return None                                     # no cloud streaming
    transcript = streaming_asr(audio_stream)            # partials + endpoint
    reply_stream = llm_stream(transcript)               # sentence chunks
    for sentence in reply_stream:
        audio_chunk = tts_synthesise(sentence, voice=consented_voice)
        play(audio_chunk)                               # first-audio latency
# Diarisation offline: VAD -> speaker embeddings -> clustering -> ASR alignment.
# Evaluate MOS, DER, wake FAR/FRR, latency p95, slices, consent/watermark.
```

- Wake detection on-device, indicator/mute, false activation logging privacy-minimised.
- Voice cloning consent verification, watermark/provenance, abuse monitoring.
- Interruption/barge-in stops TTS playback, state management conversation.

Treat the code as a specification, not a demo. Every line encodes a decision a PM should be able to defend: what data is allowed in, what is held out, what metric is computed, and what would be logged in production so the same calculation can be repeated after launch. If a prototype cannot be re-run on next month's data with the same semantics, it is not evidence yet — it is an anecdote with syntax.

## 6. Comparisons and trade-offs

| Component | Metric | Latency | Risk |
|---|---|---|---|
| TTS | MOS, intelligibility, prosody | First-audio chunk | Cloning misuse, pronunciation |
| Diarisation | DER components | Offline/streaming lag | Attribution errors overlap |
| Wake word | FAR/hour vs FRR | Always-on local | Privacy false activation battery |
| Voice agent chain | Task success, turn latency | End-to-end p95 | Interruption, hallucination action |

Speech interface system quality chain plus consent/privacy governance. Component metrics slices, end-to-end latency/task success, synthetic voice safeguards launch gates.

### Diagnostics checklist

Before trusting any result on TTS, diarisation and wake word, run five diagnostics. First, slice performance by segment, time period and input source; aggregates conceal concentrated failure. Second, compare against the simplest credible baseline and state the improvement in business units, not only in metric points. Third, inspect the worst errors individually — twenty read failures teach more than a fourth decimal of aggregate score. Fourth, test sensitivity: perturb thresholds, costs, prevalence or horizon and report where the decision flips. Fifth, verify the production path end to end — feature freshness, latency, logging, fallback behaviour — because a correct model behind a broken pipeline is a broken product. Record all five in the launch review; absence of a diagnostic is itself a finding.

Record the comparison as a decision, not a preference: options considered, evidence for each, costs assumed, operating region or population where the choice holds, and the trigger that would reopen it. Future teams inherit the context that made the choice rational, and can tell whether changed conditions invalidate it or whether it still stands. This decision record — a short paragraph in the launch review — prevents both cargo-culting the choice into unsuitable settings and relitigating it from scratch every quarter. Where evidence is thin, say so explicitly and size the rollout to the uncertainty: shadow mode, canary, or limited segment first, with the measurement that will resolve the open question named in advance.

## 7. Failure modes and traps

**Voice cloning abuse.** Consent/watermark/policy/fraud controls absent.

**Wake false activation privacy.** Cloud streaming, FAR/hour untested environments.

**Diarisation attribution harm.** DER components/overlap correction UX ignored.

**Latency chain sluggish.** End-to-end budget streaming chunking interruption design.

**Accent/language slices hidden.** Representative MOS/DER/wake evaluation.

## 8. PM decisions, metrics and launch judgment

- Consent/watermark/abuse policy synthetic voice before launch.
- Wake on-device privacy architecture FAR/hour environment tests.
- DER component + speaker-attributed transcript quality gates.
- End-to-end voice latency/interruption budget p95.
- Language/accent/accessibility slice evaluation.
- Pronunciation dictionary names/numbers/terms maintenance.
- Voice data retention/minimisation/vendor governance.
- Test synthetic voice, diarisation and wake word with representative speakers, rooms, devices, accents, ages and speech disabilities before launch, because laboratory averages conceal exclusion and false activation patterns that determine trust in real homes and workplaces.

Frame the launch decision before seeing results: primary metric, guardrails, minimum improvement worth shipping, evaluation population, and rollback trigger. Pre-committing prevents the most common self-deception in AI products — searching across metrics, segments and thresholds until something looks good, then narrating that as the plan. If the result misses the bar, the options are improve, narrow the scope, add a human in the loop, or kill; quietly moving the bar is not on the list.

In a launch or interview setting, present TTS, diarisation and wake word as a decision package rather than a model description: the decision being changed, the population and period it applies to, the baseline policy it must beat, the primary metric in business units, guardrails by segment, operating constraints such as latency, capacity and review staffing, and the rollback trigger if realised performance diverges from the offline estimate. State the largest uncertainty explicitly and name the cheapest measurement that would reduce it, whether that is a labelled audit sample, a shadow deployment, a canary experiment or a slice analysis on recent data. This framing forces the technical material in this lesson — formulas, thresholds, curves and diagnostics — to connect to an accountable product choice, and it exposes missing evidence before users or revenue absorb the cost of discovering it.

Roll out in stages that generate evidence: shadow mode (score without acting, compare against current policy), canary (small traffic share, guardrails watched), then gradual ramp with pre-committed rollback triggers. At each stage, compare realised outcomes against the offline estimate and explain the gap before proceeding — the gap is where leakage, shift, workflow friction and user adaptation reveal themselves. Budget for the unglamorous assets that make this possible: decision logging with model version and inputs, label pipelines with maturity tracking, dashboards sliced by segment, and an owner for weekly quality review. Products fail less from weak algorithms than from missing feedback infrastructure, and that infrastructure is a PM deliverable as much as an engineering one.

## 9. Interview questions with model answers

**Q1. TTS pipeline stages?**

Text normalisation/phoneme/prosody, acoustic mel prediction, vocoder waveform; end-to-end codec/diffusion variants.

**Q2. DER components?**

Missed speech, false alarm speech, speaker confusion over reference speech time.

**Q3. Wake FAR/FRR trade-off?**

Threshold sensitivity convenience vs false activation privacy/battery; DET curve environment testing on-device.

**Q4. Voice cloning safeguards?**

Consent verification, policy, watermark/provenance, detection, fraud controls not voice-only authentication.

**Q5. Voice agent latency reduce?**

Streaming ASR partials, endpoint tuning, LLM first token, sentence-chunk TTS first audio, parallelisation, interruption handling.

## 10. Practice problems with solutions

**Problem 1.** False accepts12/600h FAR/hour?

**Solution.** 0.02/hour.

**Problem 2.** DER missed60 false30 confusion90 total1800?

**Solution.** 10%.

**Problem 3.** MOS4.2 vs human4.5 interpretation?

**Solution.** Near-human naturalness context/rater dependent, intelligibility/slices also.

**Problem 4.** Latency components sum400+300+200?

**Solution.** 900ms.

**Problem 5.** Diarisation overlap errors component?

**Solution.** Missed/confusion speech overlap handling.

## 11. Cheat sheet

| Concept | Rule / formula |
|---|---|
| TTS | Prosody→mel→vocoder, MOS/intelligibility |
| Cloning | Consent/watermark/abuse controls |
| Diarisation | DER missed/false/confusion |
| Wake | FAR/hour vs FRR on-device |
| Latency | End-to-end streaming first-audio |
| Privacy | Local wake, retention minimisation |

## 12. Mastery check

You have mastered TTS, diarisation and wake word when you can, without notes: state the mental model in two sentences; write and derive the core formulas; recompute the worked example and explain its sensitivity; read the code and name every leakage, evaluation and logging decision in it; choose between the compared approaches for a stated cost structure; diagnose each failure mode from observable symptoms; and defend a ship / no-ship decision with a primary metric, guardrails and a rollback trigger. If any item is shaky, redo the numbers rather than re-reading the prose — this material is learned by computing and deciding, not by highlighting.

Keep a short decision log for this topic in your product work: the framing chosen, alternatives rejected, evidence relied upon, costs and capacities assumed, guardrails set, and the date or trigger for revisiting the decision. Expert practice is not only reaching good answers once, but making reasoning inspectable so teams can update it when data, costs, regulation or user behaviour change. That habit compounds across models and launches, and it is often the visible difference between senior product judgment and enthusiastic model advocacy in reviews with engineering, risk and executive stakeholders.

## Sources

- Shen et al., Natural TTS Synthesis by Conditioning WaveNet / Tacotron 2 (2018): [https://arxiv.org/abs/1712.05884](https://arxiv.org/abs/1712.05884)
- Kim et al., VITS (2021): [https://arxiv.org/abs/2106.06103](https://arxiv.org/abs/2106.06103)
- Park et al., Speaker Diarisation review / pyannote: [https://github.com/pyannote/pyannote-audio](https://github.com/pyannote/pyannote-audio)
- Google Research, Keyword Spotting / Wake Word systems: [https://research.google/pubs/keyword-spotting/](https://research.google/pubs/keyword-spotting/)
