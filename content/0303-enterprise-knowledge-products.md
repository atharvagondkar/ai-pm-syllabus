---
title: Enterprise knowledge products
group: Latest — Dec 2026 update
order: 303
---
# Enterprise knowledge products

> L2. Context, memory & data products (2026)

## Definition

An enterprise knowledge product answers employee or customer questions from an organisation's own corpus — policies, tickets, wikis, contracts, code, chats — with permission-aware retrieval, authoritative-source ranking, freshness and deletion handling, and citations that let users verify groundedness. It is retrieval-augmented generation under enterprise constraints: access control lists, data residency, audit, and the reality that the corpus contains duplicates, drafts, and confidently wrong pages. The product succeeds when users trust it enough to stop asking colleagues, which requires being right, current, and visibly sourced.

## Intuition

The hard part is not finding text that looks relevant; it is knowing which of five similar documents is the current policy, whether this user is allowed to see it, and whether the answer is actually supported by what was retrieved. A search engine can show ten links and let the human judge. A knowledge agent gives one answer and absorbs the judgement itself — so its ranking, permissioning and citation discipline must be better than the wiki's, or it becomes a faster way to spread stale policy.

## Diagram

```text
sources (docs, tickets, CRM, code) --> ingest + ACLs + freshness
        |                                      |
        v                                      v
   index / graph ---------------------> permission-aware answers
                                              + citations
```

## How it works / Formal theory

Pipeline: connectors ingest sources with metadata (owner, ACL, updated-at, version, source authority tier); chunking preserves structure (headings, tables); embeddings plus keyword (BM25) hybrid retrieval; reranking; permission filtering applied before or during retrieval — never after generation; generation constrained to retrieved evidence with inline citations; feedback capture per answer.

Quality decomposes multiplicatively:

```
P(correct answer) ≈ P(relevant doc retrieved) x P(current version ranked first)
                    x P(model grounded in evidence) x P(user permitted & shown source)
```

Each term needs its own metric: recall@k on labelled queries, stale-answer rate, citation precision (does the cited chunk support the claim), groundedness/faithfulness scoring, and permission-leak tests. Freshness is an SLA per source: HR policy synced hourly, tickets in minutes, with deletion propagation — when a document is deleted or access revoked, chunks, embeddings and caches must go too. Authority tiers resolve conflicts: signed policy > team wiki > chat message; when top sources conflict materially, the product should say so rather than pick silently. Answer design matters: short answer, citations, source dates, confidence/abstention ("not in the corpus — here's who owns this"), and escalation to a human owner.

Governance is part of the product surface, not back-office plumbing. Admins need connector health, sync lag, coverage gaps by department, top unanswered questions, and content-owner workflows to fix the source rather than patch the answer. Analytics on failed queries become a knowledge-management roadmap: every abstention is either a missing document, a permission problem, or a retrieval miss, and each has a different owner. Pricing and packaging often follow seats plus indexed volume, but value is proven in deflection of internal tickets and time-to-answer for new joiners.

## Worked example

Hypothetical: a 5,000-employee firm deploys a policy assistant over 120k documents. Initial accuracy on 400 labelled questions is 68%; error analysis shows 40% of failures are stale versions outranking current policy, 25% retrieval misses on acronyms, 20% ungrounded synthesis, 15% permission-filtered sources the user could not see. Fixes: version-aware ranking with effective dates, hybrid keyword search for acronyms and codes, citation-required generation with abstention, and "request access" flow instead of silent omission. Accuracy rises to a hypothetical 87%, HR ticket deflection 34%, and stale-answer rate becomes a tracked SLO under 1%. The model never changed.

## Comparisons & trade-offs

| Approach | Trust | Freshness | Permission safety | Cost/effort |
|---|---|---|---|---|
| Enterprise search (links) | User judges | Source-dependent | Mature ACLs | Low |
| RAG assistant with citations | High if grounded | Sync SLA dependent | Must filter pre-generation | Medium |
| Fine-tuned model on corpus | Low, no citations | Frozen at training | Poor, memorises restricted text | High, risky |
| Curated FAQ bot | High within scope | Manual updates | Simple | Narrow coverage |
| Agent with live tool queries | High, current data | Real-time | Per-tool auth needed | Integration heavy |

## Failure modes & traps

- **Permission leakage:** retrieving restricted chunks and paraphrasing them to unauthorised users.
- **Stale policy answers:** old versions with better keyword match beating current ones.
- **Citation theatre:** citations present but not supporting the claim.
- **Deletion lag:** removed documents living on in embeddings and caches.
- **Corpus garbage:** drafts, duplicates and chat speculation treated as authority.
- **Silent abstention failure:** answering from general knowledge when the corpus has no answer, in company voice.

## Interview follow-ups

**Q1. Design an internal knowledge assistant.** A: Connectors with ACL/metadata, hybrid retrieval, authority/version ranking, citation-grounded answers with abstention, feedback loop, per-source freshness SLAs, leak testing.

**Q2. Accuracy is 68%. Where do you look?** A: Decompose retrieval, ranking/freshness, grounding, permissions with labelled queries; fix the largest term before touching the model.

**Q3. How do you prevent data leaks?** A: ACL filter inside retrieval, per-user permission checks, red-team with restricted documents, deletion propagation tests, audit logs.

**Q4. Conflicting sources?** A: Authority tiers and effective dates; surface material conflicts with both citations instead of silently choosing.

**Q5. Success metrics?** A: Answer accuracy, citation precision, stale rate, deflection, time-to-answer, abstention quality, repeat usage by department.

## Cheat sheet

- Correctness = retrieval × current-version ranking × grounding × permissions.
- Filter by ACL before generation, never after.
- Citations must support claims; show source dates; abstain when absent.
- Freshness and deletion are SLAs with owners, not hopes.
- Failed queries are a content roadmap: missing doc, access, or retrieval miss.
