---
title: Long context vs RAG vs CAG: the knowledge-architecture decision
group: Latest — Dec 2026 update
order: 401
---
# Long context vs RAG vs CAG: the knowledge-architecture decision

> L12. Latest model & product landscape (2026)

## Definition
Long context, RAG (retrieval-augmented generation), and CAG (cache-augmented generation) are three architectures for giving a model knowledge beyond its weights. Long context stuffs documents directly into the prompt. RAG retrieves relevant chunks from an indexed corpus per query. CAG preloads a fixed corpus into the KV cache once and reuses it across queries. The PM decision turns on corpus size, update rate, permissioning, query volume, and cost per query — bigger windows do not repeal any of those.

## Intuition
Long context is carrying the whole filing cabinet to every meeting. RAG is a librarian fetching the three relevant folders. CAG is leaving the cabinet open on your desk because you consult it all day. Each wins in a different office; the mistake is choosing by fashion.

## Diagram

```text
knowledge fits + stable? --> long context / CAG
knowledge large / changing / permissioned? --> RAG
  decide on freshness, ACLs, cost per query, citation needs
```

## How it works / Formal theory
Cost and quality mechanics differ. Long context: input tokens per query grow with corpus size; attention quality degrades as context fills (context rot — models attend unevenly, middle content gets lost), and every query repays prefill unless prefix caching applies. RAG: indexing cost upfront, small per-query context, freshness via re-indexing, and permission filtering at retrieval time — but retrieval misses cap answer quality, and chunking/embedding choices need evals. CAG: corpus KV computed once and tiered/cached; per-query cost is low and latency good, but corpus must fit cache economics and updates require recompute. Decision matrix variables:

```
corpus tokens C, queries/day Q, update rate U, ACL granularity A
long context cost/query ≈ C × input price (minus cache discount)
RAG cost/query ≈ retrieved tokens × price + retrieval infra; quality ≤ retrieval recall
CAG cost/query ≈ cache storage amortised + small marginal; update cost ∝ C per refresh
```

Permissioning is often decisive: per-user document access (each employee sees only their files) fits RAG's filtered retrieval naturally, while shared long context or CAG caches risk leaking across permission boundaries unless segmented per audience. Freshness: minutes-level updates favour RAG or long context with current documents; stable corpora (policy manuals, product docs) favour CAG. Eval per option on the same golden questions: answer quality, citation accuracy, latency, cost per query at forecast volume. Hybrids are common: RAG to select documents, long context to read them fully; CAG for the stable core corpus plus RAG for the long tail.

## Worked example
Hypothetical: a customer wants support answers over 8M tokens of product documentation, updated weekly, 30,000 queries/day, no per-user ACLs. Long context is impossible per query (corpus exceeds windows and cost). RAG: retrieve ~3K tokens/query; at a hypothetical $1.50/1M input tokens, input cost ≈ $0.0045/query plus retrieval infra; eval answer quality 84%, limited by retrieval recall on multi-document questions. CAG over a distilled 400K-token core corpus (top manuals) plus RAG for the rest: core questions (68% of volume) answer at 88% quality with lower latency; blended cost falls 30%. A second customer with per-employee file permissions gets pure RAG with ACL-filtered retrieval — architecture follows constraints, not preference.

## Comparisons & trade-offs
| Dimension | Long context | RAG | CAG |
|---|---|---|---|
| Corpus size | Fits window (≤~1M tokens) | Effectively unbounded | Fits cache economics |
| Freshness | Per-query current | Re-index cadence | Recompute on update |
| Permissions | Hard to segment | ACL-filtered retrieval | Segment caches per audience |
| Cost/query at volume | High without caching | Low–medium | Low after preload |
| Quality risk | Context rot, distraction | Retrieval misses | Stale corpus, cache eviction |
| Setup effort | Minimal | Indexing + retrieval evals | Cache infrastructure |

## Failure modes & traps
- **"Just put everything in context":** cost, latency, context rot, and permission leakage ignored until the invoice or incident.
- **Retrieval recall ceiling:** generation evals tuned while the right chunk is never retrieved; measure recall separately.
- **Stale CAG corpus:** documents updated, cached KV not invalidated; version cache keys with corpus version.
- **ACL leakage via shared cache/context:** one audience's documents answering another's questions.
- **No per-option eval:** architecture chosen by demo on five questions instead of golden-set quality/cost at volume.

Migration paths matter because corpora grow into different architectures: a product that starts with long context over a small corpus should instrument query volume, corpus size, and cost per query so the trigger to adopt RAG or CAG is data-driven rather than crisis-driven. Similarly, RAG systems whose corpus stabilises and query volume explodes should re-evaluate CAG economics. Architecture reviews on a cadence, with the decision matrix re-scored on current numbers, prevent yesterday's right answer becoming today's margin problem.

## Interview follow-ups
**Q: Customer wants everything in context. Response?** A: Quantify corpus size, query volume, update rate, and ACL needs; show cost/query and context-rot evidence; propose RAG/CAG hybrid with evals on their questions.
**Q: When is long context right?** A: Small, per-query document sets — one contract, one codebase module — where retrieval overhead and miss risk exceed token cost.
**Q: RAG quality is capped. Diagnose.** A: Measure retrieval recall on golden questions; if recall is the cap, fix chunking/embeddings/hybrid search before touching generation.
**Q: Where does CAG beat RAG?** A: Stable, heavily queried corpora fitting cache economics: lower latency and per-query cost, no retrieval misses.
**Q: How do permissions decide architecture?** A: Per-user ACLs strongly favour filtered retrieval; shared caches/contexts need segmentation proofs.

## Cheat sheet
- Decide on corpus size, update rate, ACLs, query volume — then eval options head-to-head.
- Long context: simple, costly at volume, context rot, weak permissioning.
- RAG: scalable, fresh, ACL-friendly; quality capped by retrieval recall.
- CAG: stable corpus preloaded in KV cache; cheap queries, update recompute.
- Hybrids win often: RAG selects, long context reads, CAG serves the stable core.
