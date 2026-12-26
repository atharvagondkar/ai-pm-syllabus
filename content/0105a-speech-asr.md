---
title: Speech Recognition (ASR) — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 105.1
---

# Speech Recognition (ASR) — Complete Deep Dive

Automatic speech recognition converts audio to text: voice assistants, call transcription, dictation, meeting notes, voice agents, accessibility captions. Modern ASR encoder-decoder/CTC/RNN-T/Transformer models (Whisper family) handle accents, noise, code-switching with varying robustness; streaming latency vs accuracy trade-offs, diarisation who-spoke-when companion lesson. Evaluation word error rate hides critical errors numbers/names/negation, demographic/accent differentials, domain vocabulary. This lesson derives acoustic features, CTC/attention decoding, language model fusion, streaming architectures, WER and downstream task metrics, data/annotation, privacy of voice recordings, and product design confidence/correction workflows.

This lesson is written to expert depth for an AI product manager: intuition first, then the formal core with derivations in KaTeX, a fully worked numerical example, runnable-style code, comparisons, failure modes, product decisions, interview questions with model answers, practice problems with solutions, and a cheat sheet. Read it actively — recompute every number, and for each formula ask what decision it changes, what assumption it hides, and what breaks when that assumption fails in production data.

## 1. Intuition and mental model

Speech is variable: same words different speakers, accents, speed, microphones, noise, reverberation. ASR model maps acoustic patterns to token sequences using language priors to disambiguate homophones/context. Streaming ASR emits partial transcripts low latency revising as context arrives; offline ASR uses full audio bidirectional accuracy. Product quality judged downstream: command executed, ticket summary correct, caption readable, names/numbers exact — WER average can hide catastrophic entity errors. Voice data sensitive biometric/content privacy governance essential.

<svg viewBox="0 0 640 170" width="100%" height="auto" role="img" aria-label="Flow diagram: Audio waveform to Acoustic features / encoder to Tokens + language model to Transcript + confidence" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="85" dy="0">Audio waveform</tspan></text>
<line x1="152" y1="80" x2="171" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="175" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="240" dy="0">Acoustic</tspan><tspan x="240" dy="16">features /</tspan><tspan x="240" dy="16">encoder</tspan></text>
<line x1="307" y1="80" x2="326" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="330" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="395" dy="0">Tokens +</tspan><tspan x="395" dy="16">language model</tspan></text>
<line x1="462" y1="80" x2="481" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="485" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="550" dy="0">Transcript +</tspan><tspan x="550" dy="16">confidence</tspan></text>
</svg>

*Figure 1: The working flow for speech recognition ASR — Audio waveform → Acoustic features / encoder → Tokens + language model → Transcript + confidence. Keep this chain in mind: most production failures are a break in one link, not a mysterious property of the model.*

## 2. Formal core and derivations

$$\text{WER}=\frac{S+D+I}{N_{words}}$$

Substitutions/deletions/insertions edit distance reference words. CER character variant; entity/number error rates task-critical slices.

$$\mathcal{L}_{CTC}=-\log\sum_{\pi\in\mathcal{B}^{-1}(y)}\prod_t P(\pi_t\mid x)$$

Connectionist temporal classification: align frames to tokens blank/repeat collapse, sum alignments. Streaming-friendly, conditional independence assumptions.

$$P(y\mid x)=\prod_t P(y_t\mid y_{<t},x) \quad\text{(attention encoder-decoder / Whisper)}$$

Seq2seq ASR decoder language modelling integrated; strong accuracy, hallucination in silence/noise, streaming adaptation chunked attention.

$$\text{RNN-T: joint acoustic + prediction network, streaming transducer}$$

Transducer emits tokens frame-synchronous streaming low latency, on-device assistants. Latency-accuracy trade-off chunk size/lookahead.

$$\text{Real-time factor}=\frac{\text{processing time}}{\text{audio duration}}, \quad \text{latency}= \text{chunk}+\text{compute}+\text{network}$$

Streaming metrics RTF<1 necessary, partial/final latency user experience, endpointing silence detection turn-taking voice agents.

### Derivation / step-by-step reasoning

1. Features: waveform → mel spectrogram/log-mel frames 10ms hop; self-supervised audio encoders wav2vec/HuBERT representations transfer low-resource languages.
2. Architectures: CTC encoder, RNN-T streaming, attention encoder-decoder offline, Conformer convolution+attention local/global acoustic modelling.
3. Decoding: beam search, language model fusion/shallow fusion, vocabulary/domain biasing names/terms, punctuation/casing/inverse text normalisation numbers/dates.
4. Evaluation: WER/CER slices accent/language/noise/device/domain, entity/number accuracy, latency/RTF, downstream task success, hallucination silence/music.
5. Data: transcribed speech hours, accent/demographic representation, noise augmentation, synthetic speech, privacy consent/retention voice recordings.

Notice what the derivation buys you as a PM. It tells you which quantities are estimated from data, which are chosen by you (thresholds, costs, hyperparameters, label definitions), and which are assumptions you are silently making about the world. In model reviews, separate those three buckets explicitly: arguments about data are settled with diagnostics, arguments about choices are settled with costs and strategy, and arguments about assumptions are settled with experiments or monitoring. Conflating them is how teams talk past each other for weeks.

## 3. Mechanism in depth

### Streaming vs offline ASR

Streaming partials low latency, less context accuracy; offline full context, diarisation/punctuation quality. Voice agent turn latency budget endpointing+ASR+LLM+TTS chain.

**Product implication.** Latency budget end-to-end conversation, partial stability/revision UX.

**Watch out.** Offline Whisper accuracy claimed streaming product different model/chunking.

### Accent, language, code-switching

Performance differentials accent/dialect/language/code-switch Hinglish etc. Training representation, language ID, multilingual models, domain vocabulary biasing.

**Product implication.** Slice WER/task metrics accent/language/device; representative test sets.

**Watch out.** Aggregate English WER global voice launch.

### Noise, far-field, overlapping speech

Background noise, reverberation, multiple speakers, interruptions. Beamforming, noise suppression, diarisation, separation. Meeting/call conditions differ clean dictation.

**Product implication.** Condition slices SNR/distance/overlap; capture hardware guidance.

**Watch out.** Clean benchmark, call-centre noise production collapse.

### Hallucination and silence

Seq2seq ASR invents text silence/music/noise, repeats loops. Voice activity detection, confidence/no-speech probability, segment filtering.

**Product implication.** Silence/noise test suite, hallucination rate metric.

**Watch out.** Transcript invented during hold music, downstream summary/action false.

### Domain vocabulary and entities

Names, product terms, medical/financial vocabulary, numbers/IDs exactness. Context biasing, custom vocabulary, post-correction, spelling confirmation workflows.

**Product implication.** Entity/number error rate launch gate task-critical.

**Watch out.** WER low, account numbers/names wrong transactions fail.

### Privacy and voice biometrics

Recordings content+voiceprint sensitive, consent, retention, vendor processing, on-device ASR privacy/latency. Employee/customer call recording regulation.

**Product implication.** Retention/minimisation/access/vendor terms, on-device option evaluation.

**Watch out.** Indefinite call recording storage convenience liability.

## 4. Worked numerical example

Reference 20 words, ASR substitutions2 deletions1 insertions1. Streaming chunk320ms compute120ms network80ms endpoint silence600ms. Entity numbers 100, errors6.

1. WER $=(2+1+1)/20=20\\%$ sentence; corpus WER aggregate counts. Entity error 6% task-critical despite overall WER maybe 8% — slice metrics gate.
2. Turn latency approx endpoint600+chunk/compute/network pipeline overlapped; perceived response delay budget voice agent <800ms target design, partial transcripts mask latency.
3. Accent slice WER: native8%, regional accent16%, code-switch24% aggregate11% hides inclusion/quality gap; data/model/biasing investment targeted.
4. Silence hallucination: 2% silent segments invented phrases; VAD/no-speech filtering + confidence gate before downstream summary/action.

**Interpretation.** ASR product quality WER slices + entity exactness + latency + hallucination + downstream task success. Aggregate WER benchmark entry ticket only.

Redo this calculation with the numbers changed by roughly twenty percent in each direction. If your decision flips under small perturbations, the honest output is not a point answer but a sensitivity statement: here is the range over which the decision holds, and here is the measurement that would narrow it. That habit — reporting the stability of a conclusion, not just the conclusion — is what separates expert product judgment from dashboard reading.

## 5. Code

```python
# ASR pipeline sketch: VAD -> streaming/offline model -> normalisation
def transcribe(audio, streaming=False):
    segments = voice_activity_detect(audio)       # silence/hallucination guard
    results = []
    for seg in segments:
        out = asr_model.transcribe(seg, language="auto",
                                   vocabulary_bias=domain_terms)
        results.append(normalise_numbers_dates(out))  # inverse text norm
    return join_with_timestamps_confidence(results)
# Evaluate WER/CER + entity/number accuracy slices accent/noise/device,
# latency p95, RTF, silence hallucination rate, downstream task success.
```

- Language ID/code-switch handling explicit; forced wrong language catastrophic WER.
- Punctuation/casing/inverse normalisation evaluated downstream readability/actions.
- Confidence/no-speech outputs used routing/filtering, calibration checked.

Treat the code as a specification, not a demo. Every line encodes a decision a PM should be able to defend: what data is allowed in, what is held out, what metric is computed, and what would be logged in production so the same calculation can be repeated after launch. If a prototype cannot be re-run on next month's data with the same semantics, it is not evidence yet — it is an anecdote with syntax.

## 6. Comparisons and trade-offs

| Architecture | Streaming | Strength | Weakness |
|---|---|---|---|
| CTC encoder | Yes chunked | Simple, fast | Conditional independence, LM fusion needed |
| RNN-T transducer | Yes native | Low latency on-device | Training complexity |
| Attention enc-dec (Whisper) | Chunked adaptation | Accuracy, multilingual | Hallucination silence, latency |
| Conformer | Variants | Local+global acoustics | Compute |
| Self-supervised encoder+head | Depends | Low-resource transfer | Fine-tune data still needed |

Choose ASR streaming/offline, language/accent slices, entity exactness, hallucination guards, privacy architecture. Downstream task success final metric.

### Diagnostics checklist

Before trusting any result on speech recognition ASR, run five diagnostics. First, slice performance by segment, time period and input source; aggregates conceal concentrated failure. Second, compare against the simplest credible baseline and state the improvement in business units, not only in metric points. Third, inspect the worst errors individually — twenty read failures teach more than a fourth decimal of aggregate score. Fourth, test sensitivity: perturb thresholds, costs, prevalence or horizon and report where the decision flips. Fifth, verify the production path end to end — feature freshness, latency, logging, fallback behaviour — because a correct model behind a broken pipeline is a broken product. Record all five in the launch review; absence of a diagnostic is itself a finding.

Record the comparison as a decision, not a preference: options considered, evidence for each, costs assumed, operating region or population where the choice holds, and the trigger that would reopen it. Future teams inherit the context that made the choice rational, and can tell whether changed conditions invalidate it or whether it still stands. This decision record — a short paragraph in the launch review — prevents both cargo-culting the choice into unsuitable settings and relitigating it from scratch every quarter. Where evidence is thin, say so explicitly and size the rollout to the uncertainty: shadow mode, canary, or limited segment first, with the measurement that will resolve the open question named in advance.

## 7. Failure modes and traps

**Aggregate WER hiding slices.** Accent/language/noise/entity slices gates.

**Silence hallucination.** VAD/no-speech/confidence filtering tests.

**Entity/number errors.** Domain biasing, exact metrics, confirmation workflow.

**Latency chain ignored.** Endpoint+ASR+LLM+TTS budget p95.

**Voice privacy neglect.** Consent/retention/vendor/on-device governance.

**Partial transcript instability.** Streaming partials revise words users already read or acted on; stability, endpointing and UI treatment of revisions must be designed and measured.

**Vendor model silent change.** ASR version updates shift WER, latency and entity handling; pinned versions and regression gates prevent surprise in production.

## 8. PM decisions, metrics and launch judgment

- WER+entity+latency+hallucination+task success evaluation suite slices.
- Streaming latency budget conversation end-to-end.
- Domain vocabulary/names/numbers biasing and confirmation UX.
- Representative accent/language/noise test data investment.
- Voice recording privacy/retention/vendor governance.
- Design correction and confirmation UX for high-impact fields: read back names, numbers, amounts and negations, offer tap-to-edit alternatives, and measure correction burden by accent and language so automation does not shift effort onto users the model serves worst.
- Maintain a production-like speech evaluation set refreshed from consented samples across devices, rooms, accents, languages, noise and overlapping speech, because clean benchmark audio systematically overstates field transcription quality in real calls and rooms.
- Contract vendor ASR on slice metrics, latency, data retention and model-change notification rather than headline WER, with regression tests before version upgrades reach customers.

Frame the launch decision before seeing results: primary metric, guardrails, minimum improvement worth shipping, evaluation population, and rollback trigger. Pre-committing prevents the most common self-deception in AI products — searching across metrics, segments and thresholds until something looks good, then narrating that as the plan. If the result misses the bar, the options are improve, narrow the scope, add a human in the loop, or kill; quietly moving the bar is not on the list.

In a launch or interview setting, present speech recognition ASR as a decision package rather than a model description: the decision being changed, the population and period it applies to, the baseline policy it must beat, the primary metric in business units, guardrails by segment, operating constraints such as latency, capacity and review staffing, and the rollback trigger if realised performance diverges from the offline estimate. State the largest uncertainty explicitly and name the cheapest measurement that would reduce it, whether that is a labelled audit sample, a shadow deployment, a canary experiment or a slice analysis on recent data. This framing forces the technical material in this lesson — formulas, thresholds, curves and diagnostics — to connect to an accountable product choice, and it exposes missing evidence before users or revenue absorb the cost of discovering it.

Roll out in stages that generate evidence: shadow mode (score without acting, compare against current policy), canary (small traffic share, guardrails watched), then gradual ramp with pre-committed rollback triggers. At each stage, compare realised outcomes against the offline estimate and explain the gap before proceeding — the gap is where leakage, shift, workflow friction and user adaptation reveal themselves. Budget for the unglamorous assets that make this possible: decision logging with model version and inputs, label pipelines with maturity tracking, dashboards sliced by segment, and an owner for weekly quality review. Products fail less from weak algorithms than from missing feedback infrastructure, and that infrastructure is a PM deliverable as much as an engineering one.

## 9. Interview questions with model answers

**Q1. WER calculation/limits?**

Edit errors/words; hides entity/negation criticality, accent slices, semantic equivalence. Slice/task metrics supplement.

**Q2. CTC vs attention ASR?**

CTC frame alignment streaming simple; attention seq2seq accuracy/language integration hallucination/latency trade-offs.

**Q3. Streaming latency components?**

Chunk/lookahead, endpoint silence, compute, network, downstream LLM/TTS. Partial transcripts UX.

**Q4. Hallucination in silence mitigation?**

VAD, no-speech probability, confidence filtering, silence test suite.

**Q5. Accent differential mitigation?**

Representative data, multilingual/self-supervised transfer, domain biasing, slice monitoring, alternative input.

**Q6. Diarisation interaction with ASR?**

Who-spoke-when errors misattribute statements even with perfect words; meeting and call products must evaluate diarisation error and speaker-attributed transcript quality jointly, covered in the next lesson in full detail.

## 10. Practice problems with solutions

**Problem 1.** S3 D1 I1 N50 WER?

**Solution.** 10%.

**Problem 2.** RTF processing30s audio60s?

**Solution.** 0.5 real-time capable throughput.

**Problem 3.** Entity errors 8/200 rate?

**Solution.** 4%.

**Problem 4.** WER8% aggregate accent slice20%: action?

**Solution.** Targeted data/model/biasing, inclusion gate.

**Problem 5.** Endpoint silence600ms latency implication voice agent?

**Solution.** Turn delay budget major component, adaptive endpointing.

## 11. Cheat sheet

| Concept | Rule / formula |
|---|---|
| WER | (S+D+I)/words, slices essential |
| CTC/RNN-T | Streaming alignment/transducer |
| Whisper-style | Attention enc-dec accuracy/hallucination |
| Latency | Chunk+endpoint+compute+network p95 |
| Entities | Names/numbers exact metrics biasing |
| Privacy | Voice sensitive retention, vendor processing and on-device options governed carefully |

## 12. Mastery check

You have mastered speech recognition ASR when you can, without notes: state the mental model in two sentences; write and derive the core formulas; recompute the worked example and explain its sensitivity; read the code and name every leakage, evaluation and logging decision in it; choose between the compared approaches for a stated cost structure; diagnose each failure mode from observable symptoms; and defend a ship / no-ship decision with a primary metric, guardrails and a rollback trigger. If any item is shaky, redo the numbers rather than re-reading the prose — this material is learned by computing and deciding, not by highlighting.

Keep a short decision log for this topic in your product work: the framing chosen, alternatives rejected, evidence relied upon, costs and capacities assumed, guardrails set, and the date or trigger for revisiting the decision. Expert practice is not only reaching good answers once, but making reasoning inspectable so teams can update it when data, costs, regulation or user behaviour change. That habit compounds across models and launches, and it is often the visible difference between senior product judgment and enthusiastic model advocacy in reviews with engineering, risk and executive stakeholders.

## Sources

- Radford et al., Whisper / Robust Speech Recognition via Large-Scale Weak Supervision (2022): [https://arxiv.org/abs/2212.04356](https://arxiv.org/abs/2212.04356)
- Graves et al., Connectionist Temporal Classification (2006): [https://www.cs.toronto.edu/~graves/icml_2006.pdf](https://www.cs.toronto.edu/~graves/icml_2006.pdf)
- Baevski et al., wav2vec 2.0 (2020): [https://arxiv.org/abs/2006.11477](https://arxiv.org/abs/2006.11477)
- Gulati et al., Conformer (2020): [https://arxiv.org/abs/2005.08100](https://arxiv.org/abs/2005.08100)
