---
title: Voice and multimodal agents as products
group: Latest — Dec 2026 update
order: 299
---
# Voice and multimodal agents as products

> L1. Agentic products & harness era (2026)

## Definition

A voice agent conducts a spoken conversation — listening, reasoning, speaking, and usually calling tools — over phone, app or device, while a multimodal agent additionally uses images, documents, screen state or video. The product is defined less by model intelligence than by conversational physics: realtime latency, turn-taking and interruption (barge-in), speech recognition under noise and accents, telephony integration, and the economics of containment (resolving without a human) versus repeat contact when containment is fake. A brilliant answer delivered after four seconds of silence is a failed product.

## Intuition

Text forgives; voice exposes. In chat, users tolerate a spinner and re-read; on a call, a pause reads as a dropped line, talking over the user reads as rudeness, and mishearing an account number has no visual correction unless you design read-back. Design voice as a performance with timing budgets, not as chat with a microphone attached. Multimodality helps where speech is weak — reading a bill photo, showing a confirmation screen — so the best products hand off between channels mid-task.

## Diagram

```text
mic --> ASR --> agent (plan + tools) --> TTS --> speaker
                  ^        |
                  |        v
            barge-in   screen / camera context (multimodal)
```

## How it works / Formal theory

The pipeline is audio capture → voice activity detection → speech-to-text (streaming, partial hypotheses) → dialogue/model reasoning with tools → text-to-speech (streaming) → playback, with endpointing deciding when the user has finished. Latency budgets are additive:

```
response_latency = endpointing + ASR_finalisation + model_TTFT + tool_time + TTS_first_audio
target: first audio within ~600-900 ms of user finishing (hypothetical budget)
```

Human turn gaps average roughly 200 ms, so every extra 500 ms feels broken; techniques include streaming partials, filler/backchannel audio ("mm-hm, checking"), speculative tool calls, and small fast models for acknowledgement with a larger model for substance. Barge-in requires echo cancellation and instant TTS stop when the user speaks. Key metrics: containment rate, repeat contact within 7 days, average handle time, ASR word error rate by accent/language segment, interruption success, escalation rate, CSAT, and cost per resolved contact. Telephony adds PSTN/SIP integration, number provisioning, call recording consent, DTMF fallback and carrier costs per minute.

## Worked example

Hypothetical: a lender's voice agent handles balance and due-date queries, 100,000 calls/month. Containment is 62%, but 18% of "contained" callers ring back within a week, so true resolution is nearer 51%. Latency analysis shows p95 first-audio at 2.1s, driven by a slow account lookup; adding a spoken acknowledgement at 400 ms and caching the lookup cuts hang-ups during silence from 9% to 4% (hypothetical). Cost: agent at a hypothetical ₹6/minute for 2.4 minutes ≈ ₹14.4 per call versus ₹95 for a human call; even after repeat contacts, cost per resolved query falls by roughly two-thirds. The PM's next lever is not a bigger model but read-back of amounts and a WhatsApp confirmation, attacking repeat contact.

Channel design deserves equal billing with the agent itself. Phone suits urgent, hands-busy and low-literacy contexts; in-app voice can pair speech with screen confirmation; messaging follow-ups provide receipts and links that voice cannot. Decide per task which channel starts, which confirms, and how context carries across — a caller who must repeat an account number after switching channels experiences one broken product, however good each leg is. Accessibility cuts both ways: voice serves users who cannot type easily, while deaf or speech-impaired users need text parity for every voice flow. Language coverage should follow real caller distribution, including code-switching, rather than a marketing list of supported languages with uneven quality.

## Comparisons & trade-offs

| Design | Latency feel | Accuracy | Cost | Best for |
|---|---|---|---|---|
| Cascaded ASR→LLM→TTS | Tunable, modular | Each stage debuggable | Moderate | Enterprise, compliance, tool use |
| Speech-to-speech model | Most natural, low latency | Harder to constrain/audit | Higher per minute | Open conversation, companions |
| IVR + DTMF | Instant, rigid | High for digits | Lowest | Menus, authentication steps |
| Voice + screen companion | Voice pace, visual proof | High (read-back on screen) | App dependency | Payments, bookings, documents |

## Failure modes & traps

- **Fake containment:** deflecting callers who then re-contact; always pair containment with repeat-contact and resolution.
- **Latency death spiral:** slow tools plus no filler equals hang-ups counted as "contained."
- **Accent and language bias:** aggregate WER hides failure for specific regions or code-switching (e.g., Hinglish).
- **No barge-in:** the agent monologues over corrections, destroying trust.
- **Sensitive data spoken aloud:** balances read in public; offer masking and channel switch.
- **Recording/consent gaps:** telephony recording, retention and disclosure rules vary by jurisdiction.

## Interview follow-ups

**Q1. How would you improve a voice agent's CSAT?** A: Segment by latency, WER and task; fix endpointing and acknowledgement first, add read-back for numbers, then model quality. Measure repeat contact, not just containment.

**Q2. Cascaded pipeline or speech-to-speech?** A: Cascaded for auditability, tool control and cost in enterprise; speech-to-speech where naturalness dominates and guardrails can be tested.

**Q3. How do you price it?** A: Per resolved contact or per minute with containment guarantees tied to repeat-contact windows, so incentives align.

**Q4. Handling noisy, multilingual users?** A: Language ID per turn, code-switch tolerant ASR, DTMF/screen fallback for digits, per-segment WER gates before launch.

**Q5. When escalate to human?** A: Repeated misunderstanding (two failed repairs), emotional distress, high-value or irreversible actions, explicit request — with transcript and state handed over.

## Cheat sheet

- Budget first-audio latency; stream everything; acknowledge while tools run.
- Containment without repeat-contact is a vanity metric.
- Barge-in, endpointing and read-back are product features, not polish.
- Segment WER/CSAT by accent, language, noise.
- Cost per resolved contact = (minutes × rate + repeats) / true resolutions.
