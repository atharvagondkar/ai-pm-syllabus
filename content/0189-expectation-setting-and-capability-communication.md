---
title: expectation setting and capability communication
group: TRACK B — AI Product Management (core to frontier)
order: 189
---
# expectation setting and capability communication

> B8. AI UX and human–AI interaction [P0/L2]

## Definition
Expectation setting and capability communication is how a product tells users — before and during use — what an AI feature can and cannot do, how reliable it is, what data it uses, and where its boundaries lie. It includes naming, onboarding copy, empty-state prompts, confidence cues, refusal behaviour and error messages. Its goal is calibrated expectations: users attempt tasks the system handles well and route around tasks it handles badly.

## Intuition
Most AI disappointment is a mismatch problem, not a quality problem. A summariser that users treat as an oracle disappoints; the same summariser framed as a first draft delights. Because LLM interfaces accept any text, users assume unbounded competence — the blank chat box is an unlimited promise. Every design choice either narrows that promise honestly or lets users discover limits through failure, which costs trust disproportionately.

## Diagram

```text
Promised capability vs delivered capability -> trust gap
Onboarding + copy set promise; evals + UX must close the gap
```

## How it works / Formal theory
Communicate on four dimensions. **Scope**: name the job narrowly ("Draft a reply from this thread") rather than "Ask AI anything"; offer example prompts that span the supported range, including one that shows a boundary. **Reliability**: state it in usable terms — "Usually accurate on amounts; always check account numbers" beats a percentage users cannot act on. Where numbers help, use frequencies from your evals: "Gets the total right about 19 times in 20 on invoices like this." **Data**: what it reads, what it remembers, what leaves the device or company. **Recourse**: what to do when it is wrong — edit, regenerate, escalate to a human. Mechanically: capability statements at first use, just-in-time hints when users stray out of scope ("I can't move money, but I can prepare the payment for your approval"), and refusals that redirect rather than dead-end. Keep claims consistent with measured eval performance; marketing copy that outruns the eval set is a future churn and complaints problem. Re-communicate when capability changes materially — silent model upgrades shift behaviour users had calibrated to.

```
trust gap = promised capability − delivered capability
churn and complaints scale with the gap, not with absolute quality
```

## Worked example (hypothetical)
Hypothetical: a bank launches an AI assistant in its app. Version A banner: "Meet your AI banker — ask anything." Users ask for loan decisions, tax advice and rate predictions; 38% of sessions end in refusal or wrong answers; CSAT 2.9/5. Version B: "I can explain transactions, find documents, and prepare payments for your approval. I can't give financial advice or move money on my own." Example prompts show three supported tasks. Out-of-scope attempts fall to 9%, task completion rises, CSAT 4.2/5 — same model, same tools. The copy did the work by routing demand to competence.

## Comparisons & trade-offs
| Technique | Sets scope | Cost | Risk |
|---|---|---|---|
| Narrow naming + examples | Strongly | Low | Undersells real capability |
| Capability list in onboarding | Medium | Low | Unread, forgotten |
| Just-in-time boundary hints | Strongly, in context | Medium | Interrupts flow if overused |
| Confidence display | Reliability only | Medium | Misread as guarantee |
| Human-like persona/avatar | Weakens calibration | Low | Over-attribution of competence |

## Failure modes & traps
- **Anthropomorphic overpromise**: a name, face and "I understand how you feel" invite users to expect judgement and memory the system lacks.
- **Disclaimer dumping**: legalistic fine print nobody reads, while the headline promises magic. The headline is the expectation.
- **Silent capability drift**: model swap changes tone, refusal rate or accuracy; users experience it as the product becoming unreliable.
- **Refusal without redirect**: "I can't help with that" for in-scope-adjacent requests teaches users the feature is useless.
- **Demo-driven expectations**: launch videos show cherry-picked successes; support inherits the gap.

## Interview follow-ups
**Q: How do you communicate accuracy without confusing users?** A: Task-specific, frequency-based, tied to an action: "Check account numbers — they're the most common error." Avoid raw model confidence unless calibrated and tested for comprehension.
**Q: A stakeholder wants "AI-powered, ask anything" marketing. Response?** A: Show the mismatch cost with data: refusal rate, CSAT and complaint drivers from a pilot; propose copy that is ambitious inside the proven scope.
**Q: How do you handle capability improvements?** A: Version the promise: announce expanded scope, update examples, re-run expectation testing; don't let users discover changes by accident.
**Q: Where does expectation setting live besides copy?** A: Affordances — constrained inputs, templates, suggested prompts, disabled actions — communicate scope more reliably than paragraphs.

## Cheat sheet
- Blank chat box = unlimited promise; narrow it with naming, examples, affordances.
- Communicate scope, reliability, data use, recourse.
- Frequencies tied to actions beat percentages and disclaimers.
- Refusals redirect to what is possible; never dead-end.
- Keep copy ≤ measured eval performance; re-announce capability changes.

## Metrics and rollout
Measure expectation quality directly: out-of-scope attempt rate, refusal rate, first-session task success, and the share of support contacts that are really capability mismatches ("why can't it just…"). Segment by acquisition channel, since marketing-driven users arrive with different promises than in-product discoverers. Test copy the way you test features: A/B the naming, example prompts and boundary hints, and judge on completed tasks and repeat use rather than click-through. When a model upgrade expands capability, treat it as a relaunch of the promise — update examples, notify users of the new scope, and watch whether attempts shift. Expectation setting is never finished; it is maintained against every model, pricing and marketing change.
