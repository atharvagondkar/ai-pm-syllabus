---
title: mobile vs web vs embedded/API experiences
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 27
---
# mobile vs web vs embedded/API experiences

> A2. Product sense, design and UX [P0/L2]

## Definition

Products reach users through different surfaces, each with distinct constraints and economics. **Native mobile apps** (iOS/Android) offer device capabilities, push notifications, offline storage and home-screen presence, at the cost of app-store gatekeeping, install friction and dual codebases. **Web experiences** (responsive sites, PWAs) offer instant access via link, one codebase and easy updates, with weaker device integration and discoverability. **Embedded experiences** live inside another product — an SDK, widget, iframe or white-label flow inside a partner's app — trading brand control for distribution. **API experiences** have no end-user UI at all; developers integrate the capability into their own surface.

Surface choice is a strategy decision about distribution, frequency of use, capability needs and who owns the customer relationship.

## Intuition

A native app is owning a shop on the customer's street: expensive to set up, but they pass it daily and you control the experience. Web is a market stall reachable by anyone with the address. Embedded is a counter inside someone else's supermarket: instant footfall, their rules, their branding overhead. API is wholesale supply: no shopfront, your goods under others' labels. The right choice depends on how often customers come, what they need to do, and whose street they already walk.

## How it works / Formal theory

Decision variables:

- **Frequency and habit:** daily-use products earn home-screen presence and push; monthly tasks rarely justify install. App install funnels lose the majority of interested users at each step (store visit, download, sign-up) — a heavy tax for infrequent jobs.
- **Capability needs:** biometrics, NFC, camera scanning, background sync, offline mode, precise location favour native; forms, dashboards and content suit web.
- **Distribution:** search, links and sharing favour web; app stores favour discovery in some categories but take 15–30% commission on digital goods and impose review delays; embedded/API distribution rides partners' traffic.
- **Update and control:** web deploys instantly to everyone; native updates fragment across versions for months; embedded inherits partner release cycles; APIs version and deprecate slowly.
- **Trust and context:** finance flows inside a known bank app (embedded) borrow trust; standalone apps must earn it.

```text
Choose native when: high frequency + device capability + retention value
                    > install friction + store cost + dual maintenance
Choose web when: link-driven, infrequent, SEO/content, fast iteration
Choose embedded/API when: partners own distribution or workflow context
Cross-platform (React Native/Flutter): one codebase, native shell,
  some capability/performance trade-offs
```

Many products layer surfaces: web for acquisition and complex tasks, native for frequent core jobs, API/embedded for partners — with one account and data model beneath.

## Diagram

```text
        [Job + context of use]
            |
            v
        [Mobile: frequent, on-the-go]
            |
            v
        [Web: complex, discoverable]
            |
            v
        < Embedded/API: inside workflow >
            |
            v
        [Share core, adapt surface]
```

## Worked example

Hypothetical: a tax-filing product used intensely for three weeks a year. A native app proposal would pay install friction for an annual job and app-store review risk near filing deadlines. The team chooses responsive web with document upload, save-and-resume, and email/WhatsApp reminders; completion rises because accountants can share links and work on desktop with spreadsheets open. Two years later, a monthly GST product for the same users justifies a native app with push reminders and receipt scanning — frequency changed the answer. Separately, an embedded widget inside accounting software reaches firms that never visit the website, at a revenue share. Three surfaces, three jobs, one account system (hypothetical).

## Comparisons & trade-offs

| Dimension | Native app | Web/PWA | Embedded (SDK/widget) | API |
|---|---|---|---|---|
| Access friction | Install + sign-up | Link click | Inside partner product | Developer integration |
| Device capability | Full | Partial, improving | Host-dependent | N/A |
| Updates | Store review, version lag | Instant | Partner cycle | Versioned, slow deprecation |
| Distribution | Stores, push, home screen | Search, links, sharing | Partner traffic | Partner products |
| Brand control | Full | Full | Shared/limited | Invisible |
| Cost structure | Dual build + store fees | One codebase | Revenue share, partner support | DX, SLA, support |
| Best for | Frequent, capability-rich | Infrequent, complex, discoverable | Contextual finance, B2B2C | Platforms, infrastructure |

Trade-off: every added surface multiplies QA, design and support; layer only when a distinct job or channel justifies it.

## Failure modes & traps

- Native app for an annual task: install friction kills activation; a link would have converted.
- Web-only for a daily habit product, surrendering push, offline and home-screen presence to competitors.
- Embedded without partner-success investment: integration done, placement buried, no joint metrics — distribution that never materialises.
- Inconsistent experiences across surfaces: features, pricing or data differ, users lose trust.
- Ignoring app-store policy and fees in business model until review rejection or margin shock.
- Building all surfaces at once before product-market fit on any.

## Interview follow-ups

**Q1: App or web for a new product?** A: Frequency, capability needs and acquisition channel decide. Infrequent or link-driven: web first. Daily habit with device features: native. Validate fit on the cheapest surface that can deliver the core job.

**Q2: When embedded/API over direct?** A: When partners own distribution or workflow context — B2B2C finance is the classic case — and the revenue share beats direct CAC. Price in partner dependence and brand invisibility.

**Q3: Cross-platform frameworks — your take?** A: Sensible default for many products: one codebase, near-native feel; watch performance-critical flows, platform-specific capabilities and long-term maintenance of the abstraction.

**Q4: How do you keep surfaces consistent?** A: One account/data model, shared design system and API layer, feature-parity matrix with explicit exceptions, and metrics compared by surface.

**Q5: App-store fees impact?** A: 15–30% on digital goods changes pricing and channel strategy; many products steer purchase to web where policy allows, and design the model before launch, not after rejection.

## Cheat sheet

- Frequency + capability justify native; links/infrequency favour web.
- Embedded/API trades brand and margin for partner distribution.
- Install funnel is a tax; push/home-screen is the reward.
- Layer surfaces by job; one account and data model beneath all.
