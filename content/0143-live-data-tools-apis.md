---
title: live data → tools/APIs)
group: TRACK B — AI Product Management (core to frontier)
order: 143
---
# Live data: tools/APIs

## Definition

When answers depend on live or transactional data — account balances, order status, inventory, prices, calendar availability, ticket state — the correct mechanism is tool/API access, not retrieval over documents or model memory. The model calls governed APIs through tool calling, receives current state, and answers or acts on it. This is the third leg of the classic triage: static knowledge may be stuffed, large changing knowledge retrieved, behaviour fine-tuned, and live state fetched through tools at request time.

## Intuition

No document, however fresh, tells you your current bank balance; you query the ledger. Indexing balances into a vector store would be stale on arrival and a security nightmare. Live-data questions need a phone call to the system of record, made with the user's credentials, at the moment of asking. Tools are that phone call, with the model deciding when to dial and your code controlling the line.

## How it works

Design starts by classifying data by volatility and authority. Reference data (policies, manuals) changes slowly and suits retrieval. Operational data (balances, statuses, availability) changes constantly and has a system of record; it must be fetched live, with the API's own authorisation enforcing what the user may see. Derived data (metrics, aggregates) comes through semantic layers or analytics APIs with governed definitions.

Tool design for live data emphasises contracts: precise parameters with enums and formats, bounded result sizes, pagination, explicit freshness timestamps in results, and errors the model can act on. Read tools and write tools are governed differently — writes need idempotency keys, confirmation for irreversible actions, and audit logs. Caching is allowed only with TTLs matched to volatility and permission-scoped keys; a cached balance shown as current is a trust-destroying bug.

```
classify data: static knowledge -> stuff/RAG | behaviour -> fine-tune
               live/transactional state -> tools/APIs (system of record)
tool result carries: value + timestamp + source; answer states "as of" when relevant
governance: user-scoped auth, least privilege, idempotent writes, audit log
```

Latency and failure handling are product decisions: tool calls add hops, APIs time out, and partial data must produce honest partial answers ("I could check your orders but the payments service is unavailable") rather than invention. Rate limits and cost per call belong in the design, especially when models may call tools in loops; step budgets and result-size caps protect both.

## Diagram

```text
        [Need live/private data?]
            |
            v
        [Tool/API call authorised]
            |
            v
        [Fresh result returned]
            |
            v
        < Model answers from result >
            |
            v
        [No stale memorised facts]
```

## Worked example

Hypothetical: a retail assistant initially answers order-status questions from a nightly-synced document index; 14% of answers are stale, generating "where is my parcel" contacts the assistant was meant to deflect. Replacing the index with a live `get_order_status` tool — user-scoped, returning status, carrier, and timestamp — cuts stale answers to near zero and deflection rises. A write tool for address changes ships later with confirmation and idempotency after read tools prove reliable. Hypothetical numbers; the mechanism correction — live state from the system of record — is the lesson.

API readiness is often the real project timeline. Legacy systems may lack user-scoped auth, rate-limit headroom, or stable contracts; building a governed tool layer over them — with caching where safe, circuit breakers, and contract tests — is platform work that benefits every future agent. Agree SLAs and error semantics with API owners before launch, and instrument tool calls as first-class product analytics: call volume, error classes, latency, and the share of conversations resolved without human help. When an API deprecates, tool versioning and regression tests prevent silent agent breakage.

## Comparisons & trade-offs

| Data type | Mechanism | Freshness | Main risk |
|---|---|---|---|
| Static knowledge | Context stuffing | Manual updates | Rot at scale |
| Large changing knowledge | RAG retrieval | Ingestion lag | Stale/unauthorised chunks |
| Live transactional state | Tools/APIs | Real-time | Auth, latency, API failure |
| Behaviour/format | Fine-tuning | Until retrained | Forgetting, stale habits |
| Governed metrics | Semantic layer | Warehouse lag | Definition drift |

Freshness communication is part of the answer, not metadata for engineers. "Balance as of 14:32" or "2 rooms left at this price, checked just now" lets users judge how much to trust and whether to act quickly. Where data may have changed since fetching — long conversations, delayed confirmations — re-fetch before consequential actions rather than acting on conversational memory. Designing these re-check points is product judgement about where staleness becomes harm.

## Failure modes & traps

- Indexing live state into RAG and answering from stale snapshots.
- Tool results without timestamps, so old cached values pose as current.
- Broad service-account credentials instead of user-scoped authorisation.
- Write tools without idempotency or confirmation; retries double-act.
- No partial-failure behaviour, so API outages become hallucinations.
- Unbounded tool loops burning rate limits and budget.

## Interview follow-ups

**Q1. RAG or tools for order status?** Tools: live transactional state belongs to the system of record, fetched user-scoped at request time.

**Q2. How do you classify data for mechanism choice?** By volatility, authority, and permission shape: static, changing knowledge, live state, behaviour, governed metrics.

**Q3. How do you govern write tools?** Idempotency keys, confirmation for irreversible actions, least privilege, audit logs, and step budgets.

**Q4. What happens when the API fails?** Honest partial answers with stated limits, never invention; fallback paths designed in advance.

**Q5. Can you cache live data?** Only with TTLs matched to volatility, permission-scoped keys, and timestamps shown to users.

## Cheat sheet

- Live state → tools/APIs; never index balances into RAG.
- Tool results carry value + timestamp + source.
- User-scoped auth, least privilege, idempotent writes, audit.
- Design partial-failure honesty; cap tool loops and result sizes.
- Triage: stuff static, retrieve changing, tune behaviour, call for live.
