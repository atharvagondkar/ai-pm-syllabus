---
title: giving and receiving feedback
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 79
---
# giving and receiving feedback

## Definition

Feedback is specific, timely information about the gap between observed behaviour or output and the expected standard, delivered so the receiver can act on it. Useful models: SBI (Situation–Behaviour–Impact, from the Center for Creative Leadership), COIN (Context–Observation–Impact–Next steps), and Radical Candor's two axes — care personally and challenge directly (Kim Scott). For a PM, feedback flows in every direction: to engineers and designers without line authority, to stakeholders, upward to managers, and — hardest — receiving it about your own product judgement without becoming defensive.

## Intuition — why this decides outcomes

People cannot fix what they cannot see, and most workplace feedback fails by being either vague ("be more strategic"), late (saved for a performance review), or about identity ("you are not detail-oriented") instead of behaviour ("the spec had no error states, so QA found them in staging"). Good feedback is a gift of information with a short half-life: give it close to the event, in private for anything corrective, with one clear requested change. Receiving feedback well is a separate skill: your first reaction is data about your ego, not about the feedback's validity.

Feedback is the cheapest performance-improvement technology available and the most underused, because it feels risky. PMs give feedback across functions without authority and receive it from every direction; skill here compounds into influence, team quality, and career velocity.

## Core concepts, split apart

Bundled syllabus titles hide several distinct mechanisms. Each sub-concept below is treated on its own terms — what it is, when it dominates, and how it interacts with the others — because interviewers and executives probe exactly the seams between them.

### 1. Feedback structure

Situation, behaviour, impact, and request or question — specific, observable, and actionable. Vague feedback (be more strategic) cannot be acted on; behavioural feedback can.

### 2. Giving feedback across functions

Without authority, feedback must be invitational and evidence-based: share observations, impact on shared goals, and curiosity about constraints. Feedback as gift, not verdict, gets heard across team boundaries.

### 3. Receiving feedback

Listen fully, clarify with examples, thank, then evaluate later. Defensiveness in the moment teaches people to stop offering feedback — the costliest outcome. Separate the feedback's accuracy from its delivery quality.

### 4. Feedback cadence and culture

Frequent small feedback beats annual reviews. Teams where feedback is routine treat it as information; teams where it is rare treat it as attack. PMs model this by soliciting feedback publicly and acting on it visibly.

### 5. Hard feedback and performance

Persistent performance issues need directness, documented expectations, support offered, and consequences stated. Kindness is clarity delivered early enough to act on; avoidance is cruelty with delay.

## Formal model and formulas

Giving: pick the moment (same day for small things, never in anger, never in public for corrective feedback). State the situation and observable behaviour, the impact on users/team/metrics, and the specific change you want; then stop talking and listen. Separate observation from interpretation: "the demo crashed twice" is observation; "you did not prepare" is interpretation. Ask about constraints you may not see — often the behaviour was rational given a deadline or missing input you controlled. Agree a next step and a check-in; feedback without follow-up decays into nagging or noise. Balance: a steady ratio of specific positive feedback (what to repeat) makes corrective feedback land as coaching rather than attack; the often-cited 5:1 positive-to-negative ratio from relationship research is a useful direction, not a quota.

Receiving: listen without interrupting, ask for a concrete example, restate what you heard, thank the giver, and decide later what to act on — you are not obliged to agree with every interpretation, but you are obliged to understand it. Look for the pattern across givers; one person's opinion is taste, three people's is signal. Close the loop: tell the giver what you changed, or why you did not. Upward feedback needs extra care: frame around outcomes and what you need ("I need a decision on scope by Friday or the launch slips"), not around the manager's character.

The governing relationship, in KaTeX form, is:

$$
\text{Feedback value} \approx \text{specificity} \times \text{timeliness} \times \text{actionability} \times \text{trust}
$$

All four multiply: specific but late, or timely but vague, feedback loses most value. Trust determines whether even perfect feedback is heard as help or attack.

## Diagram

<svg viewBox="0 0 640 175" width="100%" height="auto" role="img" aria-label="Feedback as specific, timely, actionable information" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><rect x="20" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="84" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="84" dy="0">Observe</tspan><tspan x="84" dy="15">behaviour</tspan></text><line x1="152" y1="88" x2="172" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M172 88 l-7 -4 v8 z" fill="currentColor"/><rect x="177" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="241" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="241" dy="0">State impact</tspan></text><line x1="309" y1="88" x2="329" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M329 88 l-7 -4 v8 z" fill="currentColor"/><rect x="334" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="398" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="398" dy="0">Invite dialogue</tspan></text><line x1="466" y1="88" x2="486" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M486 88 l-7 -4 v8 z" fill="currentColor"/><rect x="491" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="555" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="555" dy="0">Agree next step</tspan></text><text x="320" y="155" text-anchor="middle" fill="currentColor" font-size="12" opacity="0.75">Feedback as specific, timely, actionable information</text></svg>

*Figure: Feedback as specific, timely, actionable information. Read left to right; each box is a decision or state the PM can inspect, and each arrow is where evidence, delay, or risk enters.*

## Worked example

Hypothetical: an engineer repeatedly merges features without the agreed analytics events. Weak feedback: "You need to care more about data." SBI version, same day, in private: "In Tuesday's release (situation), the checkout change shipped without the three funnel events in the spec (behaviour). We now cannot measure the experiment, so the launch decision slips a week (impact). Can we add the events to the definition-of-done checklist and pair on the next spec review?" The engineer reveals the events were dropped because the tracking plan changed mid-sprint and nobody told them — a process fix the PM owns. One conversation produced a checklist change instead of resentment.

## Worked example 2 — the numbers, end to end

Weak: your demos need to be better. Structured: in yesterday's enterprise demo (situation), you showed only happy-path documents (behaviour); the client's risk lead asked about failure modes and we had no answer ready (impact); next demo, include one failure mode with mitigation — I will help prepare the eval slide (request/support). The second version can be acted on by Friday; the first can only be worried about.

## Comparisons and trade-offs

| Style | What it sounds like | Effect |
|---|---|---|
| Vague praise/criticism | "Great job" / "be more strategic" | No behaviour change; breeds guessing |
| SBI / COIN | Specific behaviour, impact, next step | Actionable; preserves relationship |
| Radical Candor | Direct challenge + evident care | Fast learning; needs trust to work |
| Ruinous empathy | Softening until meaning is lost | Kind in moment, cruel over a career |
| Obnoxious aggression | Direct, no care | Compliance at best, attrition at worst |
| Feedback sandwich | Praise–criticism–praise by formula | Receivers learn to distrust the praise |

Candour versus care is a false trade when feedback is behavioural and private: radical candour's formulation — care personally, challenge directly — captures it. Public correction is reserved for in-the-moment safety or customer harm.

## Failure modes and traps

- Saving feedback for review season, when it is unactionable and feels like an ambush.

- Feedback about personality or motive instead of observable behaviour.

- Public correction that humiliates; private praise that nobody else learns from (invert both).

- Giving feedback to vent after a bad launch rather than to change a specific behaviour.

- Receiving feedback with instant rebuttal, so people stop bringing you bad news — fatal for a PM.

- Asking for feedback ("any thoughts?") with no specific question, then receiving silence or trivia. Ask: "What is the weakest part of this plan?"

Traps: feedback sandwiches that bury the message; annual-review ambushes; feedback about personality instead of behaviour; soliciting feedback then punishing honesty with defensiveness; and PMs who give feedback everywhere except upward, where it is also needed.

## PM metrics and signals

| Metric | Definition / healthy signal | How a PM uses it |
|---|---|---|
| Feedback frequency | Meaningful feedback exchanges per person per month | Culture health |
| Action closure | Agreed feedback actions completed | Whether feedback changes behaviour |
| Upward feedback rate | Feedback given to managers/leads | Psychological safety signal |
| Surprise rate in reviews | Issues first raised at formal review | Target zero |



## PM practice notes — operating cadence



Weekly small feedback in one-to-ones; immediate feedback for significant events; quarterly solicitation of feedback on your own PM practice with visible follow-through.

## Interview answers

Answer structure that scores: state the mechanism first, name the trade-off, quantify with a labelled hypothetical or a real metric, then close with the decision rule you would apply. The follow-ups below are practice-style, with model answers.

**Q: Tell me about hard feedback you gave an engineer/designer.** A: Use SBI structure, show you checked for constraints you owned, agreed a concrete change, and followed up. Interviewers listen for specificity and for whether the relationship survived.

**Q: How do you receive feedback that you think is wrong?** A: I separate the observation from the interpretation, ask for examples, look for the kernel that is true even if the conclusion is not, and close the loop with what I will change or why I will not. Defensiveness in the moment teaches people to stop telling me things.

**Q: How do you give feedback upward?** A: Around outcomes and needs, with data: "When scope changes land mid-sprint without a trade-off discussion, the team loses two days; can we agree changes come with something removed?" Private, specific, and with a proposed mechanism.

**Q: How do you build a feedback culture in a team?** A: Model receiving it publicly and well, make retros produce one owned change each time, normalise specific praise, and give feedback close to events in small doses so it is routine rather than an event.

**Hard follow-up. A peer PM's launches keep creating support chaos, but they are not your report. Give feedback how?**

*Model answer.* Privately, with data: ticket rates from their last two launches versus baseline, impact on shared support capacity, curiosity about their constraints, and an offer to share the enablement checklist that worked for my launches. Peer feedback framed as shared-goal help usually lands; if pattern persists, raise systemically with both managers as a process gap, not a person complaint.

## Practice problems with solutions

**Problem 1. Convert vague feedback into SBI form.**

*Solution.* Be more proactive becomes: in the last two launches, risks surfaced in launch week; earlier surfacing would have given options; agree a risk review at T-4 weeks.

**Problem 2. Receive harsh feedback you think is unfair. Protocol?**

*Solution.* Listen, clarify examples, thank, evaluate later against evidence, respond with what you will change and what you see differently — calmly, once.

**Problem 3. Build a feedback culture in a new team.**

*Solution.* Model soliciting and acting on feedback, make it routine in retros, separate feedback from evaluation, praise it publicly when given well.



## Mastery checklist — can you do each of these without notes?

- Explain **Feedback structure** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Giving feedback across functions** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Receiving feedback** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Feedback cadence and culture** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Hard feedback and performance** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Work the numeric example above from scratch and state which assumption the answer is most sensitive to.
- Name the top three failure modes and the guardrail for each, without looking.
- Answer the hard follow-up aloud in under three minutes using mechanism, trade-off, quantification, decision rule.

## Decision checklist for the job

When this topic lands on your desk, work the list in order. First, name which sub-concept is actually in play — feedback structure, giving feedback across functions, receiving feedback, feedback cadence and culture, hard feedback and performance — because each has different mechanics, evidence, and owners, and treating them as one blob is the most common source of muddled decisions. Second, state the decision required, its owner, and its deadline in writing; analysis without a decision attached decays into commentary. Third, pull the governing metrics from the table above and check them by segment or slice, not only in aggregate, since averages routinely hide the cohort that is actually harmed or actually winning. Fourth, price at least two real options, including doing nothing, with cost, benefit, risk, and reversibility for each. Fifth, name the failure mode you are most exposed to from the list above and the guardrail that would catch it early. Finally, record the decision, the dissent, and the trigger that would reopen it, so the organisation learns instead of relitigating.

In interviews, the same checklist becomes your answer structure: mechanism first, sub-concepts distinguished, a quantified worked example, trade-offs named, metrics and guardrails stated, and a decision rule to close. Candidates who recite definitions sound junior; candidates who run this checklist on the interviewer's scenario sound like they have already done the job. Practise by taking one practice problem above per day and answering aloud in under three minutes, then checking your answer against the solution for missing metrics, missing slices, and missing reversibility thinking.

## Cheat sheet

- SBI: Situation → Behaviour (observable) → Impact → requested change → listen.

- Corrective in private, praise in public; same day beats review season.

- Observation ≠ interpretation; check constraints you may own.

- Receiving: listen, example, restate, thank, decide later, close the loop.

- Ask specific questions: "What is the weakest part of this plan?"
- Formula to remember: $\text{Feedback value} \approx \text{specificity} \times \text{timeliness} \times \text{actionability} \times \text{trust}$
- Decision rule: Specific, timely, behavioural, private — and receive it without defensiveness.

## Sources

- [Radical Candor — Kim Scott](https://www.radicalcandor.com/)
- [Feedback — Wikipedia](https://en.wikipedia.org/wiki/Feedback)
- [Google re:Work — feedback](https://rework.withgoogle.com/)
