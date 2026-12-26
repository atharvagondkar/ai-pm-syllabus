---
title: Voice UX (turn-taking, interruption, latency)
group: TRACK B — AI Product Management (core to frontier)
order: 193
---

# voice UX (turn-taking, interruption, latency)

> B8. AI UX and human–AI interaction [P0/L2]

## Definition
Voice UX for AI covers how spoken interaction works end to end: wake or push-to-talk, speech recognition, turn-taking (who speaks when), interruption handling (barge-in), latency management, and spoken output design. Unlike text, voice is linear, ephemeral and socially loaded — users cannot skim, scroll back, or easily correct a mishearing, so the design tolerances are entirely different.

## Intuition
Conversation has timing rules humans enforce unconsciously: gaps under ~200ms feel natural, silence beyond a second feels like failure, and talking over someone is rude unless they yield instantly. A voice agent that answers correctly but after 2.5 seconds of dead air, or that cannot be interrupted, feels broken. Voice UX is therefore mostly latency and turn management wearing a language costume.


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

## Deep dive: the mechanisms that decide quality

Most summaries of voice ux (turn-taking, interruption, latency) stop at vocabulary. What separates a product manager who can ship this from one who can only describe it is command of the mechanisms underneath — where quality is actually created, where it silently leaks away, and which of those points you can instrument. Work through the four mechanisms below as design obligations, not as reading comprehension: for each one, you should be able to name the artefact your team maintains, the metric that would reveal trouble, and the decision you would take if that metric moved.

### Turn-taking signals

Endpoint detection decides when the user finished; too eager truncates, too patient feels unresponsive. Prosody, syntax, and pause length all inform the decision, tuned by language and context.

Operationally, turn-taking signals should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Interruption and barge-in

Users must be able to interrupt naturally, and the agent must stop, acknowledge, and incorporate the interruption. Backchannels like 'mm-hm' should not derail the turn.

Operationally, interruption and barge-in should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

### Latency and filler strategy

Brief acknowledgements and progress cues bridge processing time without pretending to be answers. Silence is the worst interface in voice.

The practical test for latency and filler strategy is whether it survives adversarial review by your own team. Ask what evidence would convince a sceptical engineer, a risk reviewer, and a frontline operator — three audiences who distrust different things — that this mechanism is working. If the honest answer is a demo, a vendor claim, or a single aggregate score, the mechanism is not yet engineered; it is hoped for. Convert it into something inspectable: a written policy, a versioned dataset, a logged decision, or a threshold with a named owner. That conversion, repeated across all four mechanisms, is most of what senior AI product work actually consists of, and it is exactly what interviewers probe when they follow up a correct definition with 'and how would you know?'

### Repair dialogue

Mishearing is routine; designed repair — targeted clarification, read-back of critical slots — keeps conversations on rails without restarting them.

Operationally, repair dialogue should show up in three places: a named owner, a measurable signal, and a pre-agreed response when that signal moves. If any of the three is missing, the mechanism exists in presentations rather than in the product. A useful exercise is to write, in one sentence each, how you would detect its failure within a week, who would be paged, and what they are authorised to change without convening a meeting. Teams that can answer those sentences ship calmly; teams that cannot are relying on the absence of bad luck, which is not a control.

## Formalism and measurement

Perceived latency is a pipeline sum minus streaming overlap; each stage is a design lever, and endpoint delay is often the hidden largest term.

$$
L_{\text{perceived}} = L_{\text{endpoint}} + L_{\text{reason}} + L_{\text{first audio}} - \text{overlap from streaming}
$$

Read the formula as a budgeting tool rather than as mathematics for its own sake. Each term corresponds to a lever a product team controls — a rate, a volume, a threshold, a cost — and the equation tells you which lever has leverage at your current operating point. Teams get into trouble when they optimise the term that is easiest to move instead of the term the formula says dominates. Before any roadmap discussion, plug in your current numbers, then plug in the numbers after a tenfold increase in volume and after a halving of the error rate; the ranking of priorities usually changes, and that change is the insight worth bringing to the room.

### Worked example: putting numbers on it

Hypothetical: a voice agent feels sluggish despite a fast model. Measurement shows endpoint detection waits 900 ms of silence, reasoning takes 700 ms, first audio adds 300 ms — perceived pause 1.9 seconds. Tightening endpointing with partial-transcript confidence to 450 ms, streaming reasoning, and speaking an acknowledgement at 500 ms cuts perceived silence below 700 ms. Call completion rises and repeat-utterance errors fall, with no model change. Voice UX quality is mostly timing engineering plus repair design, which is why it belongs in product requirements with millisecond budgets, not in post-launch tuning.

Notice what the arithmetic does to the conversation. A qualitative debate about whether quality is “good enough” becomes a quantitative one about which term to attack, what improvement is worth paying for, and what residual risk remains after the improvement. That is the standard to hold in launch reviews: if nobody can state the current values of the terms, the team is not yet managing this system — it is merely operating it. Keep the worked example's structure and re-run it with your own production numbers monthly; drift in the inputs is often the earliest warning that the product, the users, or the underlying model has changed underneath you.

## Diagram

<svg viewBox="0 0 640 190" width="100%" height="auto" role="img" aria-label="Voice UX (turn-taking, interruption, latency) flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<rect x="10" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="72" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="72" dy="0">User speaks</tspan></text><line x1="135" y1="78" x2="175" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M168 72 L176 78 L168 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="175" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="237" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="237" dy="0">Endpoint</tspan><tspan x="237" dy="15">detected</tspan></text><line x1="300" y1="78" x2="340" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M333 72 L341 78 L333 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="340" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="402" y="78" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="402" dy="0">Agent responds</tspan></text><line x1="465" y1="78" x2="505" y2="78" stroke="currentColor" stroke-width="1.6"/><path d="M498 72 L506 78 L498 84" fill="none" stroke="currentColor" stroke-width="1.6"/><rect x="505" y="45" width="125" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="567" y="71" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="567" dy="0">Interruption</tspan><tspan x="567" dy="15">handled</tspan></text>
<path d="M567 111 L567 150 L72 150 L72 115" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4"/>
<path d="M66 122 L72 112 L78 122" fill="none" stroke="currentColor" stroke-width="1.4"/>
<text x="320" y="172" text-anchor="middle" fill="currentColor" font-size="12.5">Measure, review failures, and feed corrections back</text>
</svg>

*Figure: the operating loop. Quality is not a property of any single box; it is a property of the loop — what enters, what is checked, what is measured, and how corrections re-enter. When you review a design, walk the loop clockwise and ask at each arrow what could be lost, delayed, or silently transformed.*

## Product management playbook

The artefact that anchors this topic in a real team is a voice interaction spec: latency budgets per stage, endpointing behaviour, interruption handling, and repair dialogue patterns. If it does not exist, creating a first version — even a rough one, reviewed weekly — is usually the highest-leverage move available, because it converts scattered opinions into a shared object that engineering, design, data, and risk can all point at. Treat it as a living product surface with an owner and a changelog, not as documentation written once for a launch gate and then abandoned.

Sequence the work in this order. First, define the outcome and the unacceptable outcomes in writing, with examples; ambiguity here propagates into every later decision. Second, instrument before you optimise: you cannot manage a rate you cannot see, segmented by the slices that matter (user type, language, value at risk, channel). Third, set explicit thresholds for action — what value triggers investigation, what value triggers rollback or escalation, and who is paged — because a dashboard nobody acts on is decoration. Fourth, run the smallest rollout that can falsify your assumptions, with a pre-registered success criterion, rather than the largest rollout the organisation will tolerate. Fifth, close the loop on a fixed cadence: review failures, update the artefact, and re-measure, so improvement compounds instead of resetting each quarter.

| Metric | Definition | Why it matters |
|---|---|---|
| Perceived pause distribution | Silence between user finish and agent audio | Early warning before users or auditors find the problem. |
| Interruption success rate | Barge-ins handled without derailment | Early warning before users or auditors find the problem. |
| Repair turn rate | Turns spent clarifying mishearing | Early warning before users or auditors find the problem. |

The failure to design against first is this: endpointing truncates hesitant speakers, systematically excluding elderly or non-native users. Name it explicitly in the product requirements document, assign it an owner, and decide in advance what evidence would show it happening. The most expensive AI product failures are rarely exotic; they are the predictable failure that everyone vaguely knew about and nobody instrumented. A useful discipline is the pre-mortem: assume it is six months after launch and this feature has been withdrawn — write the story of why, in specific mechanical detail, then check which sentences in that story your current design already prevents and which it merely hopes away.

Second-order effects in AI user experience are mostly about learned behaviour. Users calibrate how much to check based on the last several outcomes they saw, not on your stated accuracy, so a run of fluent successes silently trains over-reliance right before the consequential failure. Copy, defaults, and ordering all teach a mental model of what the system is; if that model is wrong, users will ask for things outside the capability envelope and blame themselves or the product when it fails. Accessibility and language coverage are not polish here — an AI feature that only works well for fast typists writing standard English redistributes its benefits toward already-advantaged users. Finally, every feedback control you ship creates an expectation that feedback changes something; collecting signals you never act on, or never acknowledge, teaches users that the product does not listen, which is worse than not asking.

## Practice

Attempt each question in writing before reading the answer; the value is in committing to a mechanism and a number, not in recognising the right words afterwards.

**Practice 1. Users say the agent 'doesn't listen'. Likely causes?**

Answer: Endpoint truncation, failed barge-in, or latency causing overlap. Measure pause distribution and interruption success by user segment before changing prompts.

**Practice 2. Why budget latency in milliseconds in the PRD?**

Answer: Because conversational tolerance is quantitative and pipeline stages trade against one another. Without budgets, each stage optimises locally and the total fails.

**Practice 3. Your dashboard shows the headline quality number improving for three consecutive weeks, yet support tickets about this feature are rising. Reconcile the two signals and state your next three actions.**

Answer: Treat the divergence itself as the finding. First, segment both signals — by user cohort, language, task type, and value at risk — because an aggregate can improve while a consequential slice deteriorates, especially if volume mix shifted toward easier cases. Second, audit the instrument: check whether perceived pause distribution is still measuring the same thing (rubric, judge, sampling, or logging changes all break comparability), and read a raw sample of recent failures rather than trusting labels. Third, act on the slice, not the average: tighten the guardrail or threshold for the deteriorating segment, communicate proactively to affected users if harm is plausible, and only then revisit the headline claim. In particular, revisit turn-taking signals — when measurement and user experience disagree, the mechanism that connects them is usually where the truth is hiding.

## Interview questions and model answers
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

## Sources

- Microsoft, Human-AI eXperience (HAX) Toolkit: https://www.microsoft.com/en-us/haxtoolkit/
- Google PAIR, People + AI Guidebook: https://pair.withgoogle.com/guidebook/
- Amershi et al., “Guidelines for Human-AI Interaction” (CHI 2019): https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/
