---
title: API products and developer experience basics
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 20
---
# API products and developer experience basics

> A1. Product fundamentals and discovery [P0/L2]

## Definition

An API product is a capability exposed through an application programming interface that other developers integrate into their own software — payments, KYC verification, messaging, maps, credit scoring. The customer is a developer (and the business behind them); the "user interface" is endpoints, authentication, documentation, SDKs, sandbox, error messages, pricing and support. Developer experience (DX) is the total quality of that journey: time to first successful call, clarity of docs, predictability of behaviour, and trust that the API will not break them in production.

Stripe's rise is the canonical case: payments existed before, but seven lines of code, excellent docs and a test mode made integration a delight instead of a quarter-long project. Twilio did the same for telephony.

## Intuition

An API is a product whose packaging is documentation and whose shopfront is a developer portal. A confusing error code is a broken button; a breaking change without notice is demolishing a customer's shopfront overnight. Developers are unforgiving evaluators with alternatives one search away, and they become your champions or your detractors inside their companies.

## How it works / Formal theory

Core design and product elements:

- **Resources and verbs:** REST conventions — nouns as resources (/payments), HTTP methods (POST create, GET read), status codes used honestly (201 created, 400 bad request, 401 auth, 409 conflict, 429 rate limit, 5xx server). Idempotency keys so retries do not double-charge — critical in payments.
- **Authentication:** API keys for server-to-server, OAuth 2.0 for delegated access, scoped permissions, key rotation, separate test/live keys.
- **Versioning:** never break existing integrations silently; version in URL or header, deprecate with long notice (12+ months common for mature APIs), maintain changelogs.
- **Reliability:** uptime SLA (99.9% ≈ 43 minutes downtime/month; 99.95% ≈ 22 minutes), latency percentiles (p50/p95/p99), rate limits with clear headers, webhooks with retries and signature verification, status page.
- **DX funnel:** discover → sign up → sandbox keys → first call → integration complete → go live → scale. Measure time-to-first-call (minutes is the bar set by leaders), activation rate, and integration drop-off by step.
- **Pricing:** per-call, per-transaction, tiered volume, or platform fee plus usage; align price with customer value and your cost drivers.

```text
Time to first successful call: target minutes, not days
Availability: 99.9% = ~8.8 h downtime/year; 99.99% = ~53 min/year
Error budget thinking: reliability is a feature with a price
Idempotency: same key + same request => same result, no duplicate charge
```

Security and compliance in fintech APIs: PCI DSS scope reduction via tokenisation, PII handling, audit logs, IP allowlisting, webhook signature verification (HMAC), and data-residency options.

## Diagram

```text
    \------------------- Discover docs / portal -------------------/    
                                   v                                    
          \------------- Sign up + sandbox keys -------------/          
                                   v                                    
                \------- First successful call --------/                
                                   v                                    
                      \-- Integration complete --/                      
                                   v                                    
                          \ Go live -> scale /                          
```

## Worked example

Hypothetical: a payouts API has 1,800 signups a month but only 11% make a first successful call; median time-to-first-call is 3.2 days. Funnel analysis shows drop-off at KYC-for-sandbox (requiring full business documents before any test call) and cryptic errors ("ERR_1042"). Fixes: instant sandbox with test money and no documents, live-mode KYC parallel-tracked; human-readable errors with docs links and request IDs; copy-paste quickstart in 4 languages; Postman collection. Within a quarter, first-call rate reaches 34%, median time-to-first-call 26 minutes, and go-live conversion doubles (all hypothetical). No new endpoint was built; DX was the product work.

## Comparisons & trade-offs

| Dimension | API product | GUI product |
|---|---|---|
| Primary user | Developer integrating | End user tasking |
| Interface | Endpoints, docs, SDKs, errors | Screens, flows, visuals |
| Switching cost | High once integrated | Low to moderate |
| Feedback loop | Error rates, latency, support tickets, GitHub issues | Analytics, usability tests |
| Breaking change | Catastrophic, contractual | Annoying, recoverable |
| Pricing | Usage-based common | Seat/subscription common |
| Trust signal | Uptime, versioning discipline, status page | Brand, reviews, design |

Trade-offs: flexibility vs simplicity (expose raw power or opinionated workflows), backwards compatibility vs clean design, and rate limits protecting the platform vs frustrating legitimate scale.

## Failure modes & traps

- Docs as afterthought: endpoints shipped, examples wrong, no quickstart; developers churn silently.
- Breaking changes without versioning or notice — the fastest way to destroy developer trust permanently.
- No sandbox or sandbox unlike production: integration succeeds in test, fails live.
- Useless errors: codes without messages, no request ID, support unable to trace.
- Webhooks without retries/signatures, so customers miss payment events and blame you.
- Pricing surprises: opaque tiers, bills that spike without alerts; developers need usage dashboards and caps.
- Treating DX as marketing: hackathons cannot compensate for a painful first hour.

## Interview follow-ups

**Q1: How do you measure API product success?** A: Activation funnel (signup → first call → go-live), time-to-first-call, active integrating accounts, call volume and success rate, retention of integrations, revenue per account, support tickets per integration.

**Q2: A customer needs a breaking change. Process?** A: Additive change or new version, migration guide, long deprecation window, usage telemetry to find affected integrators, direct outreach. Never break silently.

**Q3: How do you prioritise DX vs new endpoints?** A: Funnel data: if activation leaks at first call, DX work outranks endpoints nobody reaches. Revenue per engineering week usually favours fixing the funnel top.

**Q4: Idempotency — why does it matter in payments?** A: Networks retry; without idempotency keys a retried charge can double-debit. Keys make retries safe and are a trust feature.

**Q5: How do you price an API?** A: Align with value unit and cost driver (per successful verification, per transaction), volume tiers, free sandbox, alerts before bill shock.

## Cheat sheet

- DX funnel: signup → sandbox → first call (minutes) → go-live → scale.
- Honest status codes, readable errors with request IDs, idempotency for money movement.
- Version, deprecate slowly, never break silently; publish SLA and status.
- Docs, SDKs, sandbox and webhooks are the product, not accessories.
