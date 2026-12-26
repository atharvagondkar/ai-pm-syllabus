---
title: voice UX (turn-taking, interruption, latency)
group: TRACK B — AI Product Management (core to frontier)
order: 193
---
# voice UX (turn-taking, interruption, latency)

> B8. AI UX and human–AI interaction [P0/L2]

## Definition
Voice UX for AI covers how spoken interaction works end to end: wake or push-to-talk, speech recognition, turn-taking (who speaks when), interruption handling (barge-in), latency management, and spoken output design. Unlike text, voice is linear, ephemeral and socially loaded — users cannot skim, scroll back, or easily correct a mishearing, so the design tolerances are entirely different.

## Intuition
Conversation has timing rules humans enforce unconsciously: gaps under ~200ms feel natural, silence beyond a second feels like failure, and talking over someone is rude unless they yield instantly. A voice agent that answers correctly but after 2.5 seconds of dead air, or that cannot be interrupted, feels broken. Voice UX is therefore mostly latency and turn management wearing a language costume.

## Diagram

```text
User speaks -> turn detection -> agent responds (streamed audio)
User interrupts (barge-in) -> agent stops, listens, revises response
```

## How it works / Formal theory
The pipeline is ASR (speech-to-text) → LLM → TTS (text-to-speech), or speech-to-speech models that merge stages. Budget latency per stage: endpointing (deciding the user finished) 300–700ms, ASR finalisation, model first token, TTS first audio. Users perceive total gap; target first audio within roughly 800ms–1.2s for conversational feel, and fill longer gaps with acknowledgement ("Let me check that") rather than silence. **Turn-taking**: voice activity detection plus semantic endpointing — "I want to book a flight to…" is unfinished even with a pause. **Barge-in**: when the user speaks over the agent, stop TTS within ~200ms and treat the interruption as the new turn; failing this is the fastest way to make users shout. **Output design**: spoken answers must be shorter than written ones — front-load the answer, chunk lists to three items, spell out confirmations for numbers ("one-five-zero dollars"), and never read tables or URLs aloud; push detail to a companion screen. **Repair**: misrecognitions need graceful correction loops ("Did you mean Pune or Pune station?") with constrained choices, and a graceful exit to text or keypad for names, codes and amounts. Measure word error rate by accent, language and noise condition, not just overall.

```
perceived quality ≈ f(first-audio latency, barge-in responsiveness, repair success)
accuracy matters only after timing feels human
```

## Worked example (hypothetical)
Hypothetical: a voice agent handles card-blocking calls. Baseline: 2.4s average gap, no barge-in, reads full terms aloud; completion 54%, frequent hang-ups during long prompts. Redesign: streaming ASR with semantic endpointing cuts gap to 900ms; acknowledgement filler covers lookup time; barge-in lets callers skip prompts; confirmation reads back only last four digits and amount limits in chunks; OTP entry moves to keypad. Hypothetical result: completion 81%, average handle time down 35%, repeat calls down. No model change — pure interaction design.

## Comparisons & trade-offs
| Design choice | Benefit | Cost / risk |
|---|---|---|
| Cascaded ASR→LLM→TTS | Controllable, debuggable, text logs | Latency adds up |
| Speech-to-speech model | Natural prosody, low latency | Harder to constrain, audit, redact |
| Push-to-talk | No false wakes, clear turns | Less hands-free |
| Always-listening wake word | Frictionless | Privacy, false activations |
| Voice-only | Works without screen | Numbers/lists painful; add companion UI |

## Failure modes & traps
- **Dead air**: multi-second silence reads as a dropped call; always acknowledge and narrate progress.
- **Uninterruptible monologue**: long TTS with no barge-in; users hang up or shout, and ASR captures garbage.
- **Reading the screen**: URLs, tables, markdown and long lists spoken verbatim.
- **Accent and language gaps**: WER two to three times worse for some accents or code-switching (e.g. Hinglish); average metrics hide excluded users.
- **No repair path**: misheard name loops forever; offer constrained choices, spelling, keypad or human.
- **Privacy in shared spaces**: speaking balances or OTPs aloud; confirm environment or mask by default.

## Interview follow-ups
**Q: What latency target and how do you hit it?** A: First audio ~1s; stream every stage, use smaller models for acknowledgement, cache TTS for fixed prompts, and fill unavoidable waits with speech.
**Q: Voice or text for a banking task?** A: Voice for intent and simple confirmations; text/screen for amounts, lists, terms and anything needing review. Hybrid beats purist.
**Q: How do you evaluate voice UX?** A: Task completion, barge-in success, repair turns per task, WER by segment, hang-up points, and latency percentiles — not transcript accuracy alone.
**Q: How do you handle sensitive output?** A: Authenticate first, mask by default, confirm before speaking sensitive data, and offer screen delivery.

## Cheat sheet
- Latency budget: first audio ≈ 0.8–1.2s; fill gaps with acknowledgement, never silence.
- Barge-in stops TTS in ~200ms; semantic endpointing decides turn end.
- Spoken answers: short, front-loaded, lists ≤3, numbers chunked and confirmed.
- Repair loops with constrained choices; keypad/text escape for codes.
- Measure WER and completion by accent, language and noise.

## Metrics and rollout
Instrument gap-time percentiles (p50/p95), interruption rate and success, repair turns, abandonment point in the dialogue, and completion by language and accent cohort. Roll out to a narrow task set with a human fallback and listen to real calls weekly — transcripts hide timing and tone problems that audio reveals immediately. Expand languages only when WER and completion for that cohort meet the bar; launching a language badly teaches that community the product is not for them. Keep a text transcript and summary after every voice session so users have a reviewable record.

## Designing the dialogue itself
Script the conversation as a state machine with recovery at every state: greeting, authentication, intent capture, confirmation, completion, and graceful exit to human or text at any point. Confirm consequential details by read-back in chunks, and use constrained questions ("Was that savings or current account?") instead of open prompts where recognition is fragile. Persona and voice choice carry trust implications in finance: a calm, competent voice with consistent pacing outperforms an overly friendly one for money tasks. Localise beyond language — number formats, date conventions, forms of address and code-switching patterns differ across Singapore, India, Europe and Australia, and voice exposes these differences more than text does.
