---
title: Voice agents and real-time agents
group: TRACK B — AI Product Management (core to frontier)
order: 159
---


# Voice agents and real-time agents

## Definition
Voice agents conduct spoken conversations: speech recognition (ASR) transcribes the user, a model reasons and may call tools, and text-to-speech (TTS) speaks the reply — or a single speech-to-speech model handles audio end to end. Real-time agents generalise this to any latency-critical interaction where turn-taking, interruption and streaming responses define quality as much as correctness.

## Intuition
Text chat forgives delay; conversation does not. A two-second silence in chat is nothing, on a phone call it is a broken line, and people start talking over it. Voice is therefore a latency and choreography problem wrapped around a language problem: who speaks, who interrupts, how you know the other person finished, and how gracefully you recover when you mishear.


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

## Deep dive: the mechanisms that decide quality

Most summaries of voice agents and real-time agents stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Latency budget across the pipeline

Speech recognition, reasoning, tool calls, and synthesis each spend from one conversational latency budget; users judge the total pause, not the components. Streaming, partial transcripts, and filler strategies exist to keep the total inside what conversation tolerates.

Operationally, latency budget across the pipeline should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Turn-taking and interruption

Humans interrupt, hesitate, and talk over each other; a voice agent that cannot be interrupted, or that treats every 'uh-huh' as a command, feels broken within one call. Barge-in handling and endpoint detection are core product behaviour, not audio plumbing.

Judge turn-taking and interruption by its behaviour under stress, not in the happy path: volume spikes, provider changes, adversarial inputs, staff turnover, and the quarter when nobody is watching the dashboard. Design choices that look like overhead in calm conditions — versioning, thresholds, rehearsed fallbacks — are precisely what separates a product from a demonstration. When you review a proposal, ask which stress it has been tested against and demand the artefact: the eval result, the drill record, or the incident that taught the lesson.

### Error recovery in speech

Misheard names, numbers, and negations are routine. Confirmation strategies for high-stakes slots — read back the amount, spell the name — and graceful repair ('sorry, was that fifteen or fifty?') determine whether errors become incidents.

Operationally, error recovery in speech should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Identity, consent, and disclosure

Voice carries biometric and consent implications: disclose that the caller is speaking to an AI where required, handle recording consent, and never let voice authentication claims exceed what the underlying verification supports.

Operationally, identity, consent, and disclosure should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

## Formalism and measurement

Perceived responsiveness is governed by time to first audio, not time to complete answer; streaming synthesis and early acknowledgement buy perceived latency that raw model speed cannot.

$$
L_{\text{total}} = L_{\text{ASR}} + L_{\text{reason}} + L_{\text{tools}} + L_{\text{TTS, first audio}}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: a banking voice agent with ASR finalisation at 300 ms, reasoning at 900 ms, a balance tool call at 400 ms, and first synthesised audio 250 ms after text begins: total pause before the caller hears anything is about 1,850 ms — long enough that callers start repeating themselves, which corrupts the next turn. Streaming partial transcripts into reasoning, speculatively calling the balance tool once intent is confident, and speaking a brief acknowledgement ('one moment, checking that balance') while tools run cuts perceived silence to roughly 600 ms. Same model, same tools; the product work was pipeline choreography against a latency budget the team had actually written down.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Voice agents and real-time agents flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">Listen (ASR)</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Reason and act</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Speak (TTS)</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Handle</tspan><tspan x="567" dy="15">interruption</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a latency and dialogue budget: per-stage milliseconds, interruption behaviour, confirmation rules for high-stakes slots, and disclosure copy. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Time to first audio | Pause from caller finishing to agent speaking, p50 and p95 | Early warning before users or auditors find the problem. |
| Task completion by phone | Calls resolved without transfer to a human | Early warning before users or auditors find the problem. |
| Repair rate | Turns requiring clarification or correction of mishearing | Early warning before users or auditors find the problem. |

The failure to design against first is this: a misheard amount or account detail is acted on without read-back confirmation because the dialogue was optimised for speed. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects decide whether an agent feature survives contact with production. Every additional step multiplies the chance of a silent deviation, so reliability must be budgeted per step, not quoted per demo. Latency and cost also compound: a design that is charming at three tool calls can be unusable at thirty, both because the user waits and because each intermediate artefact becomes context that later steps must re-read. State is the third compounding quantity — the longer a task runs, the more its working memory diverges from the systems of record it touches, and the more a resume, retry, or partial failure needs an explicit reconciliation rule rather than a hopeful re-run. Finally, autonomy changes the user's job from doing to supervising, and supervision is itself work that must be designed, staffed, and measured; an agent that saves ten minutes of execution but creates twelve minutes of checking has negative value no matter how impressive the trajectory looks in a launch review.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Callers keep talking over the agent. Diagnosis?**

Answer: Usually latency: pauses long enough that callers assume the agent finished or failed, plus weak barge-in handling. Measure time to first audio and interruption success before touching the model; conversational timing is the product.

**Practice 2. Which slots always get read-back confirmation?**

Answer: Irreversible or high-value ones: amounts, account identifiers, dates with penalties, and negations ('do not renew'). Confirmation cost is seconds; unconfirmed error cost is remediation, complaints, and regulatory exposure.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether time to first audio is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit latency budget across the pipeline — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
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

## Sources

- Anthropic, “Building Effective Agents” (engineering guide): https://www.anthropic.com/engineering/building-effective-agents
- Yao et al., “ReAct: Synergizing Reasoning and Acting in Language Models” (2022): https://arxiv.org/abs/2210.03629
- Model Context Protocol documentation: https://modelcontextprotocol.io/
