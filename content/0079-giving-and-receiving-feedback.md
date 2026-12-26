---
title: giving and receiving feedback
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 79
---
# giving and receiving feedback

> A6. Stakeholders, leadership and communication [P0/L2]

## Definition

Feedback is specific, timely information about the gap between observed behaviour or output and the expected standard, delivered so the receiver can act on it. Useful models: SBI (Situation–Behaviour–Impact, from the Center for Creative Leadership), COIN (Context–Observation–Impact–Next steps), and Radical Candor's two axes — care personally and challenge directly (Kim Scott). For a PM, feedback flows in every direction: to engineers and designers without line authority, to stakeholders, upward to managers, and — hardest — receiving it about your own product judgement without becoming defensive.

## Intuition

People cannot fix what they cannot see, and most workplace feedback fails by being either vague ("be more strategic"), late (saved for a performance review), or about identity ("you are not detail-oriented") instead of behaviour ("the spec had no error states, so QA found them in staging"). Good feedback is a gift of information with a short half-life: give it close to the event, in private for anything corrective, with one clear requested change. Receiving feedback well is a separate skill: your first reaction is data about your ego, not about the feedback's validity.

## How it works

Giving: pick the moment (same day for small things, never in anger, never in public for corrective feedback). State the situation and observable behaviour, the impact on users/team/metrics, and the specific change you want; then stop talking and listen. Separate observation from interpretation: "the demo crashed twice" is observation; "you did not prepare" is interpretation. Ask about constraints you may not see — often the behaviour was rational given a deadline or missing input you controlled. Agree a next step and a check-in; feedback without follow-up decays into nagging or noise. Balance: a steady ratio of specific positive feedback (what to repeat) makes corrective feedback land as coaching rather than attack; the often-cited 5:1 positive-to-negative ratio from relationship research is a useful direction, not a quota.

Receiving: listen without interrupting, ask for a concrete example, restate what you heard, thank the giver, and decide later what to act on — you are not obliged to agree with every interpretation, but you are obliged to understand it. Look for the pattern across givers; one person's opinion is taste, three people's is signal. Close the loop: tell the giver what you changed, or why you did not. Upward feedback needs extra care: frame around outcomes and what you need ("I need a decision on scope by Friday or the launch slips"), not around the manager's character.

## Diagram

```text
        [Situation + behaviour observed]
            |
            v
        [Impact stated plainly]
            |
            v
        [Ask / offer specific change]
            |
            v
        [Listen + agree next step]
            |
            v
        [Follow up on change]
```

## Worked example (hypothetical)

Hypothetical: an engineer repeatedly merges features without the agreed analytics events. Weak feedback: "You need to care more about data." SBI version, same day, in private: "In Tuesday's release (situation), the checkout change shipped without the three funnel events in the spec (behaviour). We now cannot measure the experiment, so the launch decision slips a week (impact). Can we add the events to the definition-of-done checklist and pair on the next spec review?" The engineer reveals the events were dropped because the tracking plan changed mid-sprint and nobody told them — a process fix the PM owns. One conversation produced a checklist change instead of resentment.

## Comparisons & trade-offs

| Style | What it sounds like | Effect |
|---|---|---|
| Vague praise/criticism | "Great job" / "be more strategic" | No behaviour change; breeds guessing |
| SBI / COIN | Specific behaviour, impact, next step | Actionable; preserves relationship |
| Radical Candor | Direct challenge + evident care | Fast learning; needs trust to work |
| Ruinous empathy | Softening until meaning is lost | Kind in moment, cruel over a career |
| Obnoxious aggression | Direct, no care | Compliance at best, attrition at worst |
| Feedback sandwich | Praise–criticism–praise by formula | Receivers learn to distrust the praise |

## Failure modes & traps

- Saving feedback for review season, when it is unactionable and feels like an ambush.
- Feedback about personality or motive instead of observable behaviour.
- Public correction that humiliates; private praise that nobody else learns from (invert both).
- Giving feedback to vent after a bad launch rather than to change a specific behaviour.
- Receiving feedback with instant rebuttal, so people stop bringing you bad news — fatal for a PM.
- Asking for feedback ("any thoughts?") with no specific question, then receiving silence or trivia. Ask: "What is the weakest part of this plan?"

## Interview follow-ups

**Q: Tell me about hard feedback you gave an engineer/designer.** A: Use SBI structure, show you checked for constraints you owned, agreed a concrete change, and followed up. Interviewers listen for specificity and for whether the relationship survived.

**Q: How do you receive feedback that you think is wrong?** A: I separate the observation from the interpretation, ask for examples, look for the kernel that is true even if the conclusion is not, and close the loop with what I will change or why I will not. Defensiveness in the moment teaches people to stop telling me things.

**Q: How do you give feedback upward?** A: Around outcomes and needs, with data: "When scope changes land mid-sprint without a trade-off discussion, the team loses two days; can we agree changes come with something removed?" Private, specific, and with a proposed mechanism.

**Q: How do you build a feedback culture in a team?** A: Model receiving it publicly and well, make retros produce one owned change each time, normalise specific praise, and give feedback close to events in small doses so it is routine rather than an event.

## Cheat sheet

- SBI: Situation → Behaviour (observable) → Impact → requested change → listen.
- Corrective in private, praise in public; same day beats review season.
- Observation ≠ interpretation; check constraints you may own.
- Receiving: listen, example, restate, thank, decide later, close the loop.
- Ask specific questions: "What is the weakest part of this plan?"
