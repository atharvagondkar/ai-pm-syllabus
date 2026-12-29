---
title: 'MCP Events as a product surface: trigger taxonomy, consent, noise budgets and beta risk'
group: Latest — Dec 2026 update
order: 494
---
# MCP Events as a product surface: trigger taxonomy, consent, noise budgets and beta risk

> L5. Agent protocols & interoperability deep dive (2026)

## Definition

MCP Events is a beta extension (reached beta November 2026) that lets an MCP server notify a client about triggers — a new email, a repository push — so an agent can react without being asked in a chat turn. Server-initiated push and webhook standardisation remain roadmap priority one, which means the delivery contract is still being standardised and the wire format can change. As a product surface, Events converts an agent from a tool the user invokes into a subscriber that interrupts, drafts, reviews and acts on its own initiative. That conversion is the product decision: every trigger is a promise about attention. The PM owns the trigger taxonomy (source, filter, urgency, action class), consent per trigger-plus-action, a noise budget that caps interruptions, freshness expectations, and the failure experience when events are missed, duplicated or arrive mid-task. Selling Events as 'always-on' without those controls sells an interruption machine.

> Evidence note: built from public LinkedIn posts paraphrased 2026-12-29 and primary MCP/Claude sources; author claims are labelled unverified, roadmap items are not firm commitments, and beta/stable/GA status is stated per primitive. Worked examples use hypothetical numbers, labelled as such, unless a source is named.

## Intuition

Think of triggers as employees allowed to tap the user on the shoulder. One tap for a genuinely important email is service; forty taps for every commit is a reason to fire the whole team. Users do not evaluate an always-on agent by its best catch but by its interruption-to-value ratio over a month, and they revoke consent wholesale when the ratio sours — losing the good triggers with the bad. The design goal is therefore not maximum reactivity but maximum accepted actions per interruption: narrow filters, digest by default, instant only for the few classes the user explicitly promoted, and a visible activity log so the agent's initiative is auditable rather than mysterious. Beta status sharpens this: you are asking users to trust an initiative-taking surface built on a still-moving protocol, so the exit and the off-switch are part of the feature, not settings-page afterthoughts.

## How it works / Formal framework

- **Trigger taxonomy before triggers.** Every trigger class names source, filter, urgency, action class (notify, draft, act) and default cadence. New classes enter at notify/digest and earn instant/action status from acceptance data, never from launch enthusiasm.
- **Consent per trigger-plus-action.** Subscribing to 'email events' is not consent to send replies. Consent binds source, filter and action, is revocable in one tap, and re-checks at delivery time; revoked means queued events die too.
- **Noise budget as a product metric.** Cap interruptions per day per user, digest the rest, respect quiet hours, coalesce bursts. Budget exhaustion degrades to digest, never to silent dropping of important classes the user promoted.
- **Freshness and failure UX.** State the freshness expectation per class and what happens on missed, duplicated or late events: reconcile against current state, show 'caught up as of' markers, and never act on stale triggers without re-reading.
- **Price the beta risk.** Events is beta and push standardisation is roadmap work: adapter-isolate the wire format, feature-flag per source, keep a polling/reconciliation fallback, and sell the outcome with an exit rather than the primitive.

The quantitative spine is:

$$\text{interruptions per accepted action}=\frac{\text{user-facing interruptions}}{\text{actions user accepts}}\qquad \text{trigger precision}=\frac{\text{useful triggers}}{\text{all triggers fired}}$$

Two ratios run the surface: precision tells you whether filters are honest, interruptions per accepted action tells you whether initiative is welcome. A trigger class with high precision but instant cadence can still fail the second ratio; cadence is a product lever, not a delivery detail.

## Diagram

```text
Trigger taxonomy: source, filter, urgency, action class
        |
        v
Consent per trigger-plus-action, revocable
        |
        v
Noise budget: instant vs digest vs quiet hours
        |
        v
Agent re-reads state, drafts or acts, logs attribution
        |
        v
Acceptance metrics promote or demote trigger classes
```

## Worked example

Hypothetical worked example (illustrative numbers only). A work agent launches two trigger classes: important-email draft (instant) and repo-push review (digest hourly). In week one, email precision is 71% — 29% of 'important' drafts are for newsletters the filter misread — and interruptions per accepted draft is 2.8, above the team's 1.5 ceiling. Rather than adding more triggers, the PM tightens the filter with sender and thread rules, moves borderline mail to a twice-daily digest, and keeps instant only for senders the user replies to within an hour historically. Precision rises to 89%, interruptions per accepted draft fall to 1.3, and opt-outs drop by two-thirds. The repo class, coalescing bursts into one review of the latest head, runs at 94% acceptance on digest and is promoted to instant only for pushes to release branches. The lesson the roadmap review records: cadence and filter changes moved the metrics; no new primitive was needed.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Instant everything | Maximum freshness, impressive demos | Interruption fatigue, wholesale opt-out, beta failures felt immediately | Almost never beyond a single promoted class |
| Digest by default, instant by promotion | Attention respected, acceptance data drives cadence | Slightly stale for urgent classes until promoted | Default for consumer and work agents |
| Notify-only, never act | Safest consent story, simple audit | User still does the work; agent feels like an alarm clock | Regulated or high-stakes action classes |
| Draft/act with approval gate | Real time saved with human control | Approval queue becomes the bottleneck if noisy | Where action value is high and reversible |

Ask of any proposed trigger: what is its expected precision, its cadence, its action class, and what metric demotes it? A trigger without a demotion rule is a permanent interruption claim on the user.

## Failure modes & traps

- Launching triggers at instant cadence to demo always-on value, then discovering opt-outs are wholesale and irreversible.
- Treating subscription consent as action consent; drafting, sending and spending need separate grants.
- Acting on the event payload instead of re-reading current state, so duplicates and stale triggers produce duplicate or wrong actions.
- Hiding beta status from users and sales material; a wire-format change then reads as a broken promise.
- Measuring triggers fired instead of actions accepted, optimising for noise.

## Interview follow-ups

**1. How do you decide instant versus digest for a new trigger class?**
Start digest, measure precision and acceptance, promote only classes where delay destroys value and users demonstrably act immediately. Cadence follows evidence.

**2. What does the user see when events were missed overnight?**
A caught-up marker with reconciliation summary: what fired, what was coalesced, what needs attention now. Silence about gaps destroys trust faster than gaps.

**3. How is Events different from push notifications?**
Push notifies a human; Events triggers an agent that may draft or act. The consent, attribution and audit requirements are therefore stricter, not looser.

**4. Beta protocol, enterprise customer: what do you promise?**
The outcome and the exit: adapter isolation, fallback reconciliation, feature flags, and contract language that does not pin you to a beta wire format.

**5. Which metric kills a trigger class?**
Interruptions per accepted action above ceiling for a sustained window, or precision below floor after filter iteration. Demote to digest first, delete second.

## Mastery check

- Write a trigger taxonomy with cadence and demotion rules per class.
- Draft consent copy that separates subscribe, draft, send and spend.
- Set a noise budget and the degradation path when it exhausts.
- Explain beta/roadmap status honestly in a customer-facing roadmap.

## Sources

- Sydney Runkle, 2026-12-28, seed post: all-in on MCP for 2027, persistent agents, Tasks/Events/Skills/Elicitation/Apps, roadmap — https://lnkd.in/p/dFbmWssC (author claims labelled; 6B downloads unverified)
- MCP project, roadmap (updated 2026-11-16; current thinking, not firm commitments; next spec targeted 2027-03-30) — https://modelcontextprotocol.io/development/roadmap (primary source)
- MCP project, two-year post (Nov 2026): 5B cumulative SDK downloads across five SDKs, >700M in 30 days to 2026-11-23, Events/Skills beta — https://blog.modelcontextprotocol.io/posts/mcp-turns-two/ (primary source; download counts include CI/mirror/dependency traffic)
- MCP TypeScript SDK docs, Events extension (Beta, SEP-3415) — https://ts.sdk.modelcontextprotocol.io/v2/servers/events.html (primary source)
- Re-verify fast-changing spec, extension-status and host-support claims against primary documentation before building or teaching; treat reported numbers as author claims until replicated.
