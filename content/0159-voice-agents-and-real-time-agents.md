---
title: voice agents and real-time agents
group: TRACK B — AI Product Management (core to frontier)
order: 159
---

# Voice agents and real-time agents

## Definition
Voice agents conduct spoken conversations: speech recognition (ASR) transcribes the user, a model reasons and may call tools, and text-to-speech (TTS) speaks the reply — or a single speech-to-speech model handles audio end to end. Real-time agents generalise this to any latency-critical interaction where turn-taking, interruption and streaming responses define quality as much as correctness.

## Intuition
Text chat forgives delay; conversation does not. A two-second silence in chat is nothing, on a phone call it is a broken line, and people start talking over it. Voice is therefore a latency and choreography problem wrapped around a language problem: who speaks, who interrupts, how you know the other person finished, and how gracefully you recover when you mishear.

## Diagram

```text
Caller speech -> ASR (streaming) -> LLM (streaming) -> TTS (streaming)
     ^ endpointing/barge-in detection          first audio out
Latency budget = sum of stage delays; overlap stages to hide it
```

## How it works / Formal theory
The cascaded pipeline budgets latency stage by stage: endpointing (deciding the user finished speaking, ~200-500 ms of silence detection), ASR streaming, model time-to-first-token, tool calls, TTS time-to-first-audio. Human conversational gaps average roughly 200 ms; users perceive sluggishness beyond about 800 ms to first audio and abandonment rises sharply past a few seconds of dead air.

```
latency budget example (hypothetical targets):
endpointing 300ms + ASR final 150ms + model TTFT 400ms + TTS first audio 200ms
= ~1,050ms to first sound; stream everything, overlap stages
```

Techniques that buy time honestly: streaming ASR and TTS, speaking a brief acknowledgement while a tool runs ("checking that now"), filler that is truthful rather than deceptive, and prefetching likely data. Barge-in — the user interrupting mid-sentence — must stop TTS immediately and treat the interruption as the new turn; agents that talk over users feel broken regardless of accuracy.

Error structure differs from text: ASR mishears names, numbers and accents; numbers and identifiers need confirmation read-backs ("that's 4-9-9, correct?"); low-confidence transcripts should trigger clarification, not confident action. Speech-to-speech models reduce latency and preserve tone, but sacrifice inspectability: no clean transcript of reasoning, harder tool integration and evaluation. Cascades remain easier to control, log and evaluate per stage.

## Worked example
Hypothetical: a phone agent for appointment booking. Version one: 2.4 seconds to first audio, no barge-in, booking completion 41%. Fixes: streaming pipeline cutting first audio to 900 ms, barge-in enabled, read-back confirmation for date and phone number, and a spoken acknowledgement during calendar lookup. Completion rises to 68%, average call length falls despite confirmations, because fewer calls derail into repetition. The model did not change; choreography did. Note the metric choice: completion and correction rate, not transcript accuracy alone.

Voice also changes evaluation practice. Transcript-based scoring misses prosody, interruption handling and the felt experience of dead air, so voice evals need audio-level review: sampled call recordings scored for turn-taking quality, recovery after mishearing, and whether confirmations actually prevented errors. Instrument the call timeline — silence gaps, barge-in events, repeated phrases — because those signals predict abandonment better than word error rate alone. A voice agent is a performance, and it must be reviewed as one, not only read as a transcript.

## Comparisons & trade-offs
| Architecture | Latency | Control/eval | Expressiveness | Fits |
|---|---|---|---|---|
| Cascaded ASR-LLM-TTS | Higher, budgetable | Per-stage logs, tool-friendly | TTS-limited | Transactions, regulated flows |
| Speech-to-speech model | Lowest | Opaque, harder eval | Natural tone, emotion | Companionship, fluid dialogue |
| Hybrid | Medium | Mostly inspectable | Good | Most production voice today |
| Text chat with voice notes | N/A | Full | Low | Async, low urgency |

## Failure modes & traps
- **Dead air:** tool calls with silence; users hang up or repeat themselves, corrupting the turn.
- **No barge-in:** the agent monologues over interruptions.
- **Confident mishearing:** acting on a misrecognised amount or name without read-back confirmation.
- **Endpointing errors:** cutting users off mid-thought, or waiting so long the conversation stalls; tune per population, including slower speakers.
- **Accent and language inequity:** ASR quality varies by accent, age and language; measure completion by segment, not just overall.
- **No escape to human or keypad:** some users and some moments need DTMF, text or a person; forcing voice-only is an accessibility failure.
- **Recording and consent gaps:** disclosure, retention and consent rules vary by jurisdiction; design them in, not on.

## Interview follow-ups
**Q: What latency target for voice, and how do you hit it?**
A: First audio under roughly 800 ms to 1 second; stream ASR, model and TTS, overlap stages, acknowledge during tool calls, and budget each stage explicitly.

**Q: Cascaded versus speech-to-speech?**
A: Cascade for control, logging, tools and evaluation in transactional or regulated settings; speech-to-speech for naturalness and latency where opacity is acceptable. Hybrid is common.

**Q: How do you handle misrecognition of critical data?**
A: Confidence-aware clarification and read-back confirmation for numbers, names and amounts; never execute irreversible actions on unconfirmed transcripts.

**Q: Metrics for a voice agent?**
A: Task completion, time to first audio, barge-in handling, correction and repetition rate, escalation rate, and completion segmented by accent/language group.

**Q: When is voice the wrong channel?**
A: Noisy environments, privacy-sensitive content in public, complex visual information, and users who need text for accessibility. Offer channel choice.

## Cheat sheet
- Voice quality = latency + turn-taking + recovery, not only accuracy.
- Budget endpointing, ASR, model and TTS; target first audio under ~1s.
- Barge-in must stop speech instantly and take the new turn.
- Read back numbers, names and amounts before acting.
- Acknowledge truthfully during tool calls; never leave dead air.
- Measure completion by accent/language segment; always offer escape.
