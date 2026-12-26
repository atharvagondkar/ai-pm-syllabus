---
title: multi-source/enterprise search
group: TRACK B — AI Product Management (core to frontier)
order: 137
---
# Multi-source/enterprise search

## Definition

Multi-source or enterprise search retrieves across many systems — wikis, documents, tickets, email, chat, code, CRM, databases — through one query interface, whether for humans or as the retrieval layer of an AI assistant. Its hard problems are not ranking algorithms but heterogeneity: each source has different structure, freshness, permissions, vocabulary, and authority, and the system must federate or centralise them while preserving access control and provenance. The product promise is "ask once, search everything you are allowed to see"; the engineering reality is connectors, sync, deduplication, and identity mapping.

## Intuition

Asking a new employee a question used to mean knowing which team, wiki, drive, or chat channel held the answer. Enterprise search is the colleague who knows where everything lives and what you are allowed to see. Building that colleague means connecting every filing cabinet, keeping the catalogue current as cabinets change, and never revealing the contents of cabinets your badge does not open.

## How it works

Two architectures dominate. Centralised indexing copies content from all sources into one index via connectors, enabling unified ranking, hybrid search, and reranking, at the cost of sync lag, duplicated data, and ACL replication. Federated search queries each source's native search at request time and merges results, keeping data in place and permissions native, at the cost of inconsistent ranking, latency set by the slowest source, and no cross-source semantic understanding. Many products hybridise: centralise document-like sources, federate sensitive or fast-changing ones.

Connectors are the long tail: each source needs authentication, incremental sync, deletion handling, ACL capture, and schema mapping into common fields (title, body, author, dates, source, URL, permissions). Identity mapping reconciles the same person across systems. Deduplication spans sources — the same policy in the wiki, a drive, and an email attachment — with canonical-source rules deciding which copy answers.

```
sources -> connectors (sync, ACL, schema map) -> unified index
query -> permission-aware hybrid retrieval -> rerank across sources
      -> answer/results with source, date, owner, link per item
ranking signals: relevance + freshness + authority + source-type priors
```

Ranking must blend relevance with authority and freshness: a two-year-old chat message should not outrank the current policy page merely for keyword density. Source-type priors, recency decay, and authority weights are tunable product decisions, evaluated per query class. Personalisation (your team's documents first) helps and must respect permissions. For AI assistants, multi-source retrieval feeds RAG, adding citation and conflict handling across sources: when the wiki and the ticket disagree, the answer should say so.

## Diagram

```text
        [Many sources + connectors]
            |
            v
        [Unified index + permissions]
            |
            v
        [Query routed/federated]
            |
            v
        [Merged ranked results]
            |
            v
        [Freshness per source shown]
```

## Worked example

Hypothetical: a 5,000-person company connects wiki, drive, tickets, and chat — 2.1 million items. Centralised indexing with 15-minute incremental sync, ACL pre-filtering, and hybrid retrieval plus reranking lifts search success (user clicks a result and does not reformulate) from 54% to 78% in a hypothetical rollout. Error analysis shows chat messages over-ranking for policy queries; adding source priors and freshness decay fixes that slice. The assistant built on the same index answers with citations across sources and flags wiki-versus-ticket conflicts. Remaining pain: one legacy system without an API, federated with visible latency and weaker ranking, scheduled for migration. Hypothetical numbers; connector and ranking work dominates.

Rollout strategy matters as much as architecture. Connect high-value, well-governed sources first, prove permission safety and ranking quality, then expand source by source with per-source quality gates. Communicate coverage honestly inside the product — which sources are searched, how fresh each is — because users who believe "everything" is indexed will trust absence of results as absence of information. Usage analytics per source reveal which connectors earn their maintenance cost and which legacy systems should be migrated or retired rather than searched forever.

## Comparisons & trade-offs

| Architecture | Strength | Weakness | Use when |
|---|---|---|---|
| Centralised index | Unified ranking, hybrid search | Sync lag, ACL replication | Most document sources |
| Federated search | Data stays put, native permissions | Inconsistent ranking, slow tail | Sensitive/legacy systems |
| Hybrid | Best of both | Most complexity | Large enterprises |

## Failure modes & traps

- Connectors that sync content but not deletions or permission changes.
- Ranking that treats chat chatter and official policy as equals.
- Duplicate copies across sources crowding results and contradicting each other.
- Identity mapping failures making permission filtering wrong in both directions.
- Launching with two sources connected while marketing "search everything".
- No per-source freshness monitoring, so a dead connector silently stales results.

## Interview follow-ups

**Q1. Centralised versus federated?** Centralise for unified ranking where sync and ACL replication are feasible; federate sensitive or API-poor sources; hybridise at enterprise scale.

**Q2. What makes enterprise search hard?** Heterogeneity: connectors, ACL sync, identity mapping, deduplication, and authority-aware ranking — not the search algorithm.

**Q3. How do you rank across sources?** Relevance plus freshness decay, authority weights, and source priors, tuned per query class on labelled data.

**Q4. How do permissions work across sources?** ACLs captured per source, identity mapped across systems, pre-filtering in retrieval, adversarial access testing.

**Q5. How do you measure success?** Search success rate, reformulation rate, time-to-answer, and assistant answer accuracy with citations — sliced by source.

## Cheat sheet

- Connectors, ACL sync, identity mapping are the real work.
- Centralise for ranking; federate sensitive/legacy; hybrid at scale.
- Rank by relevance + freshness + authority, not keywords alone.
- Dedup across sources; canonical copy wins.
- Monitor per-source freshness; dead connectors must alarm.
