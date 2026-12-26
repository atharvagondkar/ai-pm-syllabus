---
title: AI feature onboarding
group: TRACK B — AI Product Management (core to frontier)
order: 197
---
# AI feature onboarding

> B8. AI UX and human–AI interaction [P0/L2]

## Definition
AI feature onboarding is the first-run experience that teaches users what an AI feature does, where its limits are, and how to get a good result — through examples, guided first tasks, templates and progressive capability reveal. For AI, onboarding carries extra weight because capabilities are invisible: a blank prompt box teaches nothing, and first impressions of reliability form within two or three interactions.

## Intuition
Users arrive with expectations set by consumer chatbots: infinite scope, instant answers, occasional confident nonsense. Your feature has a specific job and specific failure modes. Onboarding is where you replace the generic mental model with the accurate one, ideally by letting users succeed at a real task immediately rather than reading about capabilities.

## Diagram

```text
First-run: guided first task -> success moment -> scope understood
  -> return trigger; activation = success x understanding x return
```

## How it works / Formal theory
Principles from activation research applied to AI: **time-to-first-value** — get a useful output in under a minute using the user's own data or a realistic sample; **example prompts** spanning the supported range, including one that demonstrates a boundary or a correction flow; **templates and structured inputs** for users who cannot formulate prompts — prompt-writing skill must not gate value; **progressive reveal** — start with the highest-success use case, introduce advanced capabilities after first success; **teach verification** — show sources, edit affordance and feedback controls during onboarding so checking becomes habit, not an afterthought; **set data expectations** — what the feature reads, remembers and shares, in one plain screen. Personalise by role: a support agent, an analyst and an executive need different first tasks. Avoid the anti-patterns: multi-slide feature tours, forced prompt-writing tutorials, and sample data so clean it misrepresents real performance. Measure activation as first successful task completion, not onboarding completion.

```
activation = P(first task succeeds) × P(user understands scope) × P(user returns)
onboarding that only informs moves none of the three reliably
```

## Worked example (hypothetical)
Hypothetical: an AI meeting-notes feature. Tour-based onboarding: 70% skip, first-week activation 18%. Redesign: on first open, the feature processes the user's most recent real meeting (with consent), shows summary with action items, highlights one uncertain attribution to teach verification, and offers three example follow-ups ("Draft follow-up email", "List decisions", "Find budget mentions"). Hypothetical result: activation 46%, second-week retention up 1.8×, support questions about scope down. The product demonstrated itself on real work instead of describing itself.

## Comparisons & trade-offs
| Onboarding style | Time to value | Scope teaching | Risk |
|---|---|---|---|
| Feature tour slides | Slow | Weak | Skipped, forgotten |
| Example prompts | Fast | Medium | Users only try examples |
| Guided first real task | Fastest | Strong | Needs data access/consent |
| Templates / structured input | Fast | Strong | Less flexible feel |
| Empty prompt box | Varies | None | Blank-page paralysis, off-scope use |

## Failure modes & traps
- **Cherry-picked demo data**: flawless samples set expectations real data breaks; use realistic messy examples.
- **Teaching prompting instead of the job**: users want outcomes, not a new skill; templates beat prompt tutorials.
- **Hiding limits until failure**: first refusal or error feels like betrayal if scope was never shown.
- **One-size onboarding**: same flow for novice and expert, admin and end user; segment by role and prior usage.
- **Onboarding as compliance dump**: privacy and AI disclosures crammed into first run so nothing is absorbed; layer them.

## Interview follow-ups
**Q: What is your activation metric for an AI feature?** A: First successful task completion with acceptable quality — output accepted or lightly edited — within the first session or week, plus return usage.
**Q: How do you onboard a feature with real failure modes?** A: Show a boundary example and the correction path during onboarding; users who have seen recovery trust the feature more, not less.
**Q: Example prompts: how many and which?** A: Three to five, spanning common jobs and difficulty, rotated by role; retire prompts with low success rates — they are teaching failure.
**Q: When do you re-onboard?** A: On material capability changes: new scope, new autonomy, new data use. Announce and demonstrate, don't silently change behaviour.

## Cheat sheet
- First value in under a minute, on real or realistic data.
- Examples span scope including a boundary and a correction.
- Templates so prompt skill never gates value.
- Teach verification (sources, edit, feedback) as part of first use.
- Activation = successful task + understood scope + return, not tour completion.

## Metrics and rollout
Instrument the funnel: feature seen, onboarding started, first task attempted, first task succeeded, second session. Diagnose drop-off by segment and entry point; a prompt box with high abandonment usually signals scope confusion, not lack of interest. A/B test example prompts and first-task design on activation and 4-week retention, watching quality metrics so onboarding does not buy activation with overpromise. Roll out onboarding changes with capability launches, and keep a permanent "what can this do" surface in-product for users who skipped or forgot.

## Onboarding for teams and admins
In workplace products, onboarding has two audiences: end users learning the feature and admins configuring data access, permissions and policy. Admin onboarding that stalls — unclear data-use terms, missing SSO or audit controls — blocks every user behind it, so treat admin activation as its own funnel with security documentation and sandbox data. Team features add social proof: shared examples, templates from colleagues and visible wins accelerate adoption more than tutorials. Plan re-engagement for users who tried once during a weak model version and left; capability improvements deserve a fresh first impression, with honest notes on what changed.
