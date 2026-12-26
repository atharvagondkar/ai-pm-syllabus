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

## Visual diagram

<svg viewBox="0 0 720 170" width="100%" height="auto" role="img" aria-label="mobile vs web vs embedded/API experiences diagram" style="max-width:720px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="77" y="76" text-anchor="middle" fill="currentColor" font-size="14">Context</text>
<text x="77" y="96" text-anchor="middle" fill="currentColor" font-size="14">device &amp; moment</text>
<line x1="137" y1="81" x2="159" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="162" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="218" y="76" text-anchor="middle" fill="currentColor" font-size="14">Capability</text>
<text x="218" y="96" text-anchor="middle" fill="currentColor" font-size="14">native features</text>
<line x1="278" y1="81" x2="300" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="303" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="360" y="76" text-anchor="middle" fill="currentColor" font-size="14">Distribution</text>
<text x="360" y="96" text-anchor="middle" fill="currentColor" font-size="14">store vs link</text>
<line x1="420" y1="81" x2="442" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="445" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="502" y="76" text-anchor="middle" fill="currentColor" font-size="14">Update</text>
<text x="502" y="96" text-anchor="middle" fill="currentColor" font-size="14">speed</text>
<line x1="561" y1="81" x2="583" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="586" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="643" y="76" text-anchor="middle" fill="currentColor" font-size="14">Cost</text>
<text x="643" y="96" text-anchor="middle" fill="currentColor" font-size="14">build/maintain</text>
</svg>

*Figure: mobile vs web vs embedded/API experiences — flow from left to right; each stage feeds evidence into the next.*

## Expert deep dive

Channel choice is product strategy. **Native mobile** offers push notifications, biometrics, offline, device APIs and store presence, at the cost of app-store review, version fragmentation and install friction. **Web** offers instant access, linkability, fast iteration and SEO, with weaker re-engagement and device access (narrowing via PWAs). **Embedded/API** experiences live inside partners' products — distribution without owning the user relationship, common in B2B fintech (embedded payments, lending at checkout) — trading brand and data for reach.

Decide from user context: frequency and urgency of use (daily payments justify an app; annual tax filing does not), trust requirements (biometric login), connectivity (offline-first for low-connectivity markets), acquisition path (search/share favours web; partnerships favour embedded), and update criticality (regulated disclosures favour server-driven web content). Many fintechs run all three with a shared core: web for acquisition and complex tasks, app for habitual use, API for partners — the PM job is keeping the experience and rules consistent across them.

AI features shift the calculus: on-device models favour native for privacy/latency; server-side agents work anywhere but need streaming UX and cost control per channel.

## Second worked example (numerical)

Install-friction arithmetic (hypothetical): web flow converts 100,000 visitors at 8% = 8,000 activations. App-first flow: 100,000 visitors → 35% tap install → 60% complete install → 70% open → 50% activate = $$100{,}000 \times 0.35 \times 0.6 \times 0.7 \times 0.5 = 7{,}350$$ activations, but app users retain 2× better (month-3 retention 40% vs 20%): retained app users 2,940 vs web 1,600. The right answer depends on whether your economics reward activation volume or retained depth — compute both, do not argue from preference.

## PM metrics and decisions

**Metrics and decisions:** activation and retention by channel, cost per retained user by channel, version adoption lag (native), partner-embedded volume and revenue share. Decision: match channel to use frequency, trust and distribution; keep rules/pricing consistent across channels.

## Practice questions with solutions

**P1. CEO wants an app because competitors have one. Response?**

Solution: Show activation-friction vs retention maths for your use frequency; propose web-first with PWA/app when habitual use is proven.

**P2. When is embedded/API the best channel?**

Solution: When partners own distribution and context (checkout, accounting software) and your value is infrastructure — accept brand/data trade-offs explicitly.

**P3. How do you keep three channels consistent?**

Solution: Shared core services and design system, server-driven rules where possible, one source for pricing/disclosures, channel-specific UX only where context demands.

## Advanced nuance and decision checklist

Advanced nuance: channel strategy interacts with regulation — app-store policies on financial products, web disclosure rules, embedded partners' compliance duties. Offline capability is a channel feature in low-connectivity markets and can decide adoption. Measure cross-channel journeys: users research on web, transact on app, complain on social; attribution that credits only the last channel misleads investment. Checklist: use frequency/urgency, trust and device needs, acquisition path, update criticality, cross-channel consistency of rules/pricing, retained-user economics per channel. Choose channels from user context and maths, not competitor imitation.

## Worked decision scenario

Scenario: annual tax-filing product chooses web-first with excellent SEO and document upload, skipping native apps users would delete after filing. Daily payments product invests in native for biometrics, notifications and offline queueing. Same company, opposite channel decisions, both correct — because use frequency and context differ. Channel dogma is the enemy; context maths is the method.

## Cheat sheet

- Frequency + capability justify native; links/infrequency favour web.
- Embedded/API trades brand and margin for partner distribution.
- Install funnel is a tax; push/home-screen is the reward.
- Layer surfaces by job; one account and data model beneath all.

## Sources

- [Apple — Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines)
- [Material Design — platform guidance](https://m3.material.io/)
- [web.dev — progressive web apps](https://web.dev/progressive-web-apps/)
