---
title: Voice and multimodal agents as products
group: Latest — Dec 2026 update
order: 299
---

# Voice and multimodal agents as products

A voice agent conducts a spoken conversation — listening, reasoning, speaking, and usually calling tools — over phone, app or device, while a multimodal agent additionally uses images, documents, screen state or video. The product is defined less by model intelligence than by conversational physics: realtime latency, turn-taking and interruption (barge-in), speech recognition under noise and accents, telephony integration, and the economics of containment (resolving without a human) versus repeat contact when containment is fake. A brilliant answer delivered after four seconds of silence is a failed product.

The centre of gravity in AI products has moved from the model call to the system around it: the loop, tools, state, verification, permissions and recovery that turn a stochastic model into a dependable colleague. Anthropic's engineering guidance makes the same point from production experience — start with the simplest composable pattern, curate the smallest set of high-signal tokens, and grade outcomes in the environment rather than the final message. A PM who specs only the prompt is speccing perhaps a fifth of the product; the rest is where reliability, cost and trust are won or lost.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Voice and multimodal agents as products flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Hear + see</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Reason + tools</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Speak + show</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Confirm + log</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Voice and multimodal agents collapse input and output friction; latency, interruption and confirmation design decide trust. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Text forgives; voice exposes. In chat, users tolerate a spinner and re-read; on a call, a pause reads as a dropped line, talking over the user reads as rudeness, and mishearing an account number has no visual correction unless you design read-back. Design voice as a performance with timing budgets, not as chat with a microphone attached. Multimodality helps where speech is weak — reading a bill photo, showing a confirmation screen — so the best products hand off between channels mid-task.

Think of the system as a control loop with a stochastic controller. The model proposes, the harness disposes: tools execute under policy, state is checkpointed, verifiers check, budgets bound the blast radius, and recovery paths handle the inevitable bad step. Reliability comes from shortening the distance between an error and its detection, which is why verification placement, step size and reversibility matter more than raw model intelligence once you pass a capability threshold.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Latency budget

Voice feels broken above roughly a second of silence. Streaming ASR, incremental reasoning, filler behaviour and fast first tokens are product requirements, not polish.

### Turn-taking and barge-in

Users interrupt, correct and talk over agents. Endpointing, interruption handling and graceful state repair separate usable voice from demo voice.

### Multimodal grounding

Images, screens and documents as input; charts, cards and actions as output. Ground references explicitly so 'this charge here' resolves to an auditable object.

### Confirmation for consequential actions

Voice is error-prone for names, numbers and amounts. Read-back confirmation, visual companion surfaces and undo paths are mandatory for money movement.

### Accessibility and inclusion

Accents, speech differences, noisy environments and language coverage decide who the product serves. Evaluate per segment; averages hide exclusion.

### Privacy and recording

Always-listening concerns, retention, consent and redaction. Wake-word design, visible indicators and deletion controls are trust features.

## 3. How it works, formally

The pipeline is audio capture → voice activity detection → speech-to-text (streaming, partial hypotheses) → dialogue/model reasoning with tools → text-to-speech (streaming) → playback, with endpointing deciding when the user has finished. Latency budgets are additive:

```
response_latency = endpointing + ASR_finalisation + model_TTFT + tool_time + TTS_first_audio
target: first audio within ~600-900 ms of user finishing (hypothetical budget)
```

Human turn gaps average roughly 200 ms, so every extra 500 ms feels broken; techniques include streaming partials, filler/backchannel audio ("mm-hm, checking"), speculative tool calls, and small fast models for acknowledgement with a larger model for substance. Barge-in requires echo cancellation and instant TTS stop when the user speaks. Key metrics: containment rate, repeat contact within 7 days, average handle time, ASR word error rate by accent/language segment, interruption success, escalation rate, CSAT, and cost per resolved contact. Telephony adds PSTN/SIP integration, number provisioning, call recording consent, DTMF fallback and carrier costs per minute.

The quantitative core can be written compactly:

$$
T_{\text{response}} = T_{\text{endpoint}} + T_{\text{ASR}} + T_{\text{reason}} + T_{\text{tool}} + T_{\text{TTS first audio}}
$$

Each term is a budget line owned by a different team, which is why voice latency needs one accountable owner and a p95 budget per term. Streaming overlaps terms; serial pipelines sum them and feel broken. Measure time to first audio and interruption recovery, not just total completion.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a lender's voice agent handles balance and due-date queries, 100,000 calls/month. Containment is 62%, but 18% of "contained" callers ring back within a week, so true resolution is nearer 51%. Latency analysis shows p95 first-audio at 2.1s, driven by a slow account lookup; adding a spoken acknowledgement at 400 ms and caching the lookup cuts hang-ups during silence from 9% to 4% (hypothetical). Cost: agent at a hypothetical ₹6/minute for 2.4 minutes ≈ ₹14.4 per call versus ₹95 for a human call; even after repeat contacts, cost per resolved query falls by roughly two-thirds. The PM's next lever is not a bigger model but read-back of amounts and a WhatsApp confirmation, attacking repeat contact.

Channel design deserves equal billing with the agent itself. Phone suits urgent, hands-busy and low-literacy contexts; in-app voice can pair speech with screen confirmation; messaging follow-ups provide receipts and links that voice cannot. Decide per task which channel starts, which confirms, and how context carries across — a caller who must repeat an account number after switching channels experiences one broken product, however good each leg is. Accessibility cuts both ways: voice serves users who cannot type easily, while deaf or speech-impaired users need text parity for every voice flow. Language coverage should follow real caller distribution, including code-switching, rather than a marketing list of supported languages with uneven quality.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: endpointing 400ms, ASR final 300ms, reasoning 900ms, tool 600ms, TTS first audio 250ms: serial total 2.45s. Streaming ASR partials into reasoning and starting TTS on the first clause cuts perceived latency to about 1.1s, with a brief acknowledgement at 500ms. Same model, radically different product. The PM artefact is a latency budget table with owners and p95 gates per term.

## 5. Code and artefacts

```python
async def voice_turn(audio_stream, session):
    async for partial in asr.stream(audio_stream):
        session.update_transcript(partial)
        if partial.is_final:
            break
    async for chunk in agent.respond(session):   # text + tool events
        if chunk.needs_confirmation:
            await speak_and_show(chunk.confirmation)  # read back amounts
        elif chunk.text:
            await tts.speak(chunk.text)          # stream first clause
    log_turn(session, latency=session.timings())
```

Streaming at every boundary and confirmation as a typed event, not a prompt hope. Log per-term timings with every turn so latency regressions are attributable. Design the visual companion for anything numeric: voice proposes, screen proves.

## 6. Options, comparisons and trade-offs

| Design | Latency feel | Accuracy | Cost | Best for |
|---|---|---|---|---|
| Cascaded ASR→LLM→TTS | Tunable, modular | Each stage debuggable | Moderate | Enterprise, compliance, tool use |
| Speech-to-speech model | Most natural, low latency | Harder to constrain/audit | Higher per minute | Open conversation, companions |
| IVR + DTMF | Instant, rigid | High for digits | Lowest | Menus, authentication steps |
| Voice + screen companion | Voice pace, visual proof | High (read-back on screen) | App dependency | Payments, bookings, documents |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Fake containment:** deflecting callers who then re-contact; always pair containment with repeat-contact and resolution.
- **Latency death spiral:** slow tools plus no filler equals hang-ups counted as "contained."
- **Accent and language bias:** aggregate WER hides failure for specific regions or code-switching (e.g., Hinglish).
- **No barge-in:** the agent monologues over corrections, destroying trust.
- **Sensitive data spoken aloud:** balances read in public; offer masking and channel switch.
- **Recording/consent gaps:** telephony recording, retention and disclosure rules vary by jurisdiction.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Pick voice where hands-busy, speed or accessibility creates real advantage; keep visual confirmation for consequential actions. Contract latency budgets, segment evals by accent and environment, and publish recording and retention policy in plain language.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Time to first audio p95 | Conversational feel | Per-term budgets with owners |
| Task success by accent/language segment | Inclusion | No launch on aggregate-only success |
| Confirmation correction rate | ASR and grounding quality | High corrections mean redesign prompts or surfaces |
| Barge-in recovery success | Turn-taking quality | Test interruption explicitly in evals |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: weekly trace and failure review with error taxonomy counts, monthly autonomy-envelope and budget review, and eval-suite refresh as production distribution shifts. Promote autonomy only on accumulated evidence, demote automatically on threshold breaches, and keep a named owner for each harness component. Agent systems degrade silently; cadence is what converts degradation into detected, owned work.

Decision checklist for this topic:

- Verify time to first audio p95 — conversational feel; enforce: per-term budgets with owners.
- Verify task success by accent/language segment — inclusion; enforce: no launch on aggregate-only success.
- Verify confirmation correction rate — asr and grounding quality; enforce: high corrections mean redesign prompts or surfaces.
- Verify barge-in recovery success — turn-taking quality; enforce: test interruption explicitly in evals.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Voice agent mishears an amount and pays wrongly. Design failures?**

Model answer: Missing read-back confirmation, no visual companion, no amount sanity checks and no undo window. Consequential voice actions require confirmation proportionate to irreversibility.

Follow-up to expect: How do you eval this? Adversarial audio sets: noise, accents, similar-sounding numbers, interruptions.

**Q2. When is voice the wrong interface?**

Model answer: Dense comparison, precise data entry, privacy-sensitive settings and noisy shared spaces. Multimodal means choosing the channel per step, not forcing voice everywhere.

Follow-up to expect: Example? Voice to start a dispute, screen to review evidence, voice or tap to confirm.

### Rapid-fire follow-ups

**Q1. How would you improve a voice agent's CSAT?** A: Segment by latency, WER and task; fix endpointing and acknowledgement first, add read-back for numbers, then model quality. Measure repeat contact, not just containment.

**Q2. Cascaded pipeline or speech-to-speech?** A: Cascaded for auditability, tool control and cost in enterprise; speech-to-speech where naturalness dominates and guardrails can be tested.

**Q3. How do you price it?** A: Per resolved contact or per minute with containment guarantees tied to repeat-contact windows, so incentives align.

**Q4. Handling noisy, multilingual users?** A: Language ID per turn, code-switch tolerant ASR, DTMF/screen fallback for digits, per-segment WER gates before launch.

**Q5. When escalate to human?** A: Repeated misunderstanding (two failed repairs), emotional distress, high-value or irreversible actions, explicit request — with transcript and state handed over.

## 10. Practice problems with solutions

**Problem 1.** Serial terms sum to 2.8s; target 1.2s perceived. Levers?

Solution: Stream ASR and TTS, acknowledge early, parallelise tool calls, shorten reasoning for simple intents.

**Problem 2.** Aggregate success 92%, one accent segment 71%. Launch?

Solution: No: segment gate fails. Fix data, model or fallback channel for that segment first.

**Problem 3.** Why log per-term latency?

Solution: Attribution: endpointing, ASR, reasoning, tools and TTS have different owners and fixes.

## 11. Cheat sheet

- Budget first-audio latency; stream everything; acknowledge while tools run.
- Containment without repeat-contact is a vanity metric.
- Barge-in, endpointing and read-back are product features, not polish.
- Segment WER/CSAT by accent, language, noise.
- Cost per resolved contact = (minutes × rate + repeats) / true resolutions.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Latency budget, Turn-taking and barge-in, Multimodal grounding, Confirmation for consequential actions, Accessibility and inclusion, Privacy and recording); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- OpenAI, Realtime API documentation: [https://platform.openai.com/docs/guides/realtime](https://platform.openai.com/docs/guides/realtime)
- Radford et al., Whisper: [https://arxiv.org/abs/2212.04356](https://arxiv.org/abs/2212.04356)
- Anthropic, Building Effective Agents: [https://www.anthropic.com/engineering/building-effective-agents](https://www.anthropic.com/engineering/building-effective-agents)
