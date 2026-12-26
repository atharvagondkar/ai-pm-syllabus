---
title: Long context vs RAG vs CAG: the knowledge-architecture decision
group: Latest — Dec 2026 update
order: 401
---

# Long context vs RAG vs CAG: the knowledge-architecture decision

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Long context, RAG (retrieval-augmented generation), and CAG (cache-augmented generation) are three architectures for giving a model knowledge beyond its weights. Long context stuffs documents directly into the prompt. RAG retrieves relevant chunks from an indexed corpus per query. CAG preloads a fixed corpus into the KV cache once and reuses it across queries. The PM decision turns on corpus size, update rate, permissioning, query volume, and cost per query — bigger windows do not repeal any of those.

## 2. Intuition
Long context is carrying the whole filing cabinet to every meeting. RAG is a librarian fetching the three relevant folders. CAG is leaving the cabinet open on your desk because you consult it all day. Each wins in a different office; the mistake is choosing by fashion.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Long context | Stuff the corpus in the window: simple, no retrieval errors, pays per query and suffers context rot. | See failure table in section 9 |
| RAG | Retrieve per query: scalable, permission-aware, retrieval quality becomes the ceiling. | See failure table in section 9 |
| CAG (cache-augmented) | Preload corpus into KV cache once, reuse across queries: amortises prefill, bounded by cache capacity. | See failure table in section 9 |

### 3.1 Long context
Stuff the corpus in the window: simple, no retrieval errors, pays per query and suffers context rot. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 RAG
Retrieve per query: scalable, permission-aware, retrieval quality becomes the ceiling. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 CAG (cache-augmented)
Preload corpus into KV cache once, reuse across queries: amortises prefill, bounded by cache capacity. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Long context vs RAG vs CAG: the knowledge-architecture decision diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Long context</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">RAG</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">CAG</tspan><tspan x="485" dy="15">(cache-augmented)</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Cost and quality mechanics differ. Long context: input tokens per query grow with corpus size; attention quality degrades as context fills (context rot — models attend unevenly, middle content gets lost), and every query repays prefill unless prefix caching applies. RAG: indexing cost upfront, small per-query context, freshness via re-indexing, and permission filtering at retrieval time — but retrieval misses cap answer quality, and chunking/embedding choices need evals. CAG: corpus KV computed once and tiered/cached; per-query cost is low and latency good, but corpus must fit cache economics and updates require recompute. Decision matrix variables:

```
corpus tokens C, queries/day Q, update rate U, ACL granularity A
long context cost/query ≈ C × input price (minus cache discount)
RAG cost/query ≈ retrieved tokens × price + retrieval infra; quality ≤ retrieval recall
CAG cost/query ≈ cache storage amortised + small marginal; update cost ∝ C per refresh
```

Permissioning is often decisive: per-user document access (each employee sees only their files) fits RAG's filtered retrieval naturally, while shared long context or CAG caches risk leaking across permission boundaries unless segmented per audience. Freshness: minutes-level updates favour RAG or long context with current documents; stable corpora (policy manuals, product docs) favour CAG. Eval per option on the same golden questions: answer quality, citation accuracy, latency, cost per query at forecast volume. Hybrids are common: RAG to select documents, long context to read them fully; CAG for the stable core corpus plus RAG for the long tail.

## 6. Deep mechanism: what experts actually manage
The knowledge-architecture decision turns on corpus size, update rate, query volume, permission granularity and latency. Long context wins for small, stable corpora and cross-document synthesis, but pays full context cost per query and degrades as irrelevant material accumulates (lost-in-the-middle/context rot). RAG scales to vast, changing, permissioned corpora at retrieval-quality risk. CAG preloads a corpus into KV cache so repeated queries skip prefill — attractive for medium stable corpora queried heavily, bounded by cache memory and invalidation on updates. Hybrids dominate in practice: cached stable core plus retrieved fresh tail. Decide with numbers: corpus tokens, queries/day, update frequency, ACL complexity.

Frontier capabilities arrive as dials, not magic: compute budget, model tier, modality and autonomy each trade quality against cost, latency and risk. Product advantage comes from routing and packaging these dials per task and segment, with evals mapping the exchange rates. The failure pattern is uniform maximum capability — dearest, slowest, sometimes least accurate — or uniform minimum capability that wastes the frontier where it would differentiate.

## 7. Formal model (KaTeX)
$$
C_{LC}=Q\times T_{corpus}\times p_{in},\quad C_{RAG}=Q\times T_{retrieved}\times p_{in}+C_{index},\quad C_{CAG}=C_{preload}+Q\times T_{query}\times p_{in}
$$

Compare per-period costs: long context scales with corpus x queries; RAG with retrieved slice; CAG amortises preload over queries.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a customer wants support answers over 8M tokens of product documentation, updated weekly, 30,000 queries/day, no per-user ACLs. Long context is impossible per query (corpus exceeds windows and cost). RAG: retrieve ~3K tokens/query; at a hypothetical USD 1.50/1M input tokens, input cost ≈ USD 0.0045/query plus retrieval infra; eval answer quality 84%, limited by retrieval recall on multi-document questions. CAG over a distilled 400K-token core corpus (top manuals) plus RAG for the rest: core questions (68% of volume) answer at 88% quality with lower latency; blended cost falls 30%. A second customer with per-employee file permissions gets pure RAG with ACL-filtered retrieval — architecture follows constraints, not preference.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical: 180k-token policy corpus, 40,000 queries/month. Long context: 40,000 x 180k = 7.2B input tokens; at USD 0.30/M cached = USD 2,160/month, quality 89% but degrading on detail questions. RAG retrieving 6k tokens/query: 240M tokens = USD 720 at fresh price USD 3/M... plus index costs; quality 91% detail, 84% synthesis. CAG: preload once, queries attend over cached corpus; cost near long-context cached pricing with better latency, but corpus updates weekly force reload and ACLs are uniform-only. Chosen: CAG for the uniform policy core, RAG for permissioned case files. Architecture follows corpus properties, not fashion.

## 9. Comparisons, trade-offs and failure modes
| Dimension | Long context | RAG | CAG |
|---|---|---|---|
| Corpus size | Fits window (≤~1M tokens) | Effectively unbounded | Fits cache economics |
| Freshness | Per-query current | Re-index cadence | Recompute on update |
| Permissions | Hard to segment | ACL-filtered retrieval | Segment caches per audience |
| Cost/query at volume | High without caching | Low–medium | Low after preload |
| Quality risk | Context rot, distraction | Retrieval misses | Stale corpus, cache eviction |
| Setup effort | Minimal | Indexing + retrieval evals | Cache infrastructure |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| "Just put everything in context" | **"Just put everything in context":** cost, latency, context rot, and permission leakage ignored until the invoice or incident. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Retrieval recall ceiling | **Retrieval recall ceiling:** generation evals tuned while the right chunk is never retrieved; measure recall separately. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Stale CAG corpus | **Stale CAG corpus:** documents updated, cached KV not invalidated; version cache keys with corpus version. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| ACL leakage via shared cache/context | **ACL leakage via shared cache/context:** one audience's documents answering another's questions. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| No per-option eval | **No per-option eval:** architecture chosen by demo on five questions instead of golden-set quality/cost at volume. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **"Just put everything in context":** cost, latency, context rot, and permission leakage ignored until the invoice or incident.
- **Retrieval recall ceiling:** generation evals tuned while the right chunk is never retrieved; measure recall separately.
- **Stale CAG corpus:** documents updated, cached KV not invalidated; version cache keys with corpus version.
- **ACL leakage via shared cache/context:** one audience's documents answering another's questions.
- **No per-option eval:** architecture chosen by demo on five questions instead of golden-set quality/cost at volume.

Migration paths matter because corpora grow into different architectures: a product that starts with long context over a small corpus should instrument query volume, corpus size, and cost per query so the trigger to adopt RAG or CAG is data-driven rather than crisis-driven. Similarly, RAG systems whose corpus stabilises and query volume explodes should re-evaluate CAG economics. Architecture reviews on a cadence, with the decision matrix re-scored on current numbers, prevent yesterday's right answer becoming today's margin problem.

## 10. Decision table

| Situation | Expert move | Trap avoided |
|---|---|---|
| Capability demo impresses, unit cost unknown | Price per successful task by segment before roadmap commitment | Feature that cannot be sold profitably |
| Quality gain concentrated in hard slice | Route budget to hard slice; keep easy slice cheap | Uniform spend, diluted gain |
| New modality/model announced | Eval on own slices versus incumbent; migration cost counted | Churn without customer value |
| Autonomy increase proposed | Mandates, approvals, audit and liability design first | Capability outrunning authority |

## 11. Code / artefact

```python
# Route by predicted difficulty/stakes; measure the exchange rate per slice
def route(task, budget_table):
    difficulty = predict_difficulty(task)        # calibrated classifier
    stakes = task.stakes                         # regulated / financial / casual
    tier = budget_table.select(difficulty, stakes)
    result = run(task, model=tier.model, thinking_budget=tier.budget,
                 tools=tier.tools, approval=tier.approval_required)
    log(task, tier, result.quality_signals, result.cost_usd, result.latency_s)
    return result

# Weekly: re-estimate accuracy/cost/latency per tier and slice;
# move thresholds only through eval gates, never by anecdote.
```

Treat this as a specification sketch: adapt names to your stack, but keep the invariants — slice-level reporting, version attribution, explicit gates and cost accounting are not optional extras.

## 12. PM decisions and metrics

| Metric | Why it matters | Review cadence |
|---|---|---|
| quality by question type per architecture | Directly tied to long context and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| cost per query at volume | Directly tied to rag and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| update propagation lag | Directly tied to cag (cache-augmented) and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| ACL granularity supported | Directly tied to long context and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| latency TTFT by architecture | Directly tied to rag and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Customer wants everything in context. Response?** A: Quantify corpus size, query volume, update rate, and ACL needs; show cost/query and context-rot evidence; propose RAG/CAG hybrid with evals on their questions.
**Q: When is long context right?** A: Small, per-query document sets — one contract, one codebase module — where retrieval overhead and miss risk exceed token cost.
**Q: RAG quality is capped. Diagnose.** A: Measure retrieval recall on golden questions; if recall is the cap, fix chunking/embeddings/hybrid search before touching generation.
**Q: Where does CAG beat RAG?** A: Stable, heavily queried corpora fitting cache economics: lower latency and per-query cost, no retrieval misses.
**Q: How do permissions decide architecture?** A: Per-user ACLs strongly favour filtered retrieval; shared caches/contexts need segmentation proofs.

**Q: How do you price a capability dial?** A: Map quality/cost/latency curves per segment, package tiers around willingness to pay for outcomes, and protect margin with routing and fair-use bands.

**Q: What evidence justifies adopting a new model/modality?** A: Slice-level eval gains on production-shaped tasks, total cost per success, latency, risk review and migration/rollback plan — not benchmark headlines.

**Q: Where does human approval belong?** A: Proportional to irreversibility, amount and error cost; deterministic policy enforcement outside the model, with approval UX measured for fatigue.

Follow-up discipline: expect the interviewer to change one variable — volume x10, stakes regulated, latency halved, budget cut — and re-run your arithmetic live. Practise stating assumptions first, then numbers, then the decision and its reversal trigger.

## 14. Practice problems with solutions
**Problem 1.** Thinking budget x4 lifts hard-slice accuracy 84 to 89%, easy slice flat. Routing decision?

**Solution.** Allocate high budget only to predicted-hard tasks; blended gain retained at fraction of cost. Validate difficulty classifier calibration.

**Problem 2.** Outcome pricing at USD 1.00/resolution, success 55%, serve cost USD 0.42/chat. Margin?

**Solution.** Revenue per chat = 0.55; margin before support/risk = USD 0.13/chat. Sensitivity to success rate and case mix decides viability.

**Problem 3.** Local model quality -5 points, cloud cost avoided USD 0.008/request, privacy-sensitive segment. Default?

**Solution.** Local-first for that segment if quality floor holds and escalation path exists; segment defaults may legitimately differ.

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for long context vs rag vs cag and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Decide on corpus size, update rate, ACLs, query volume — then eval options head-to-head.
- Long context: simple, costly at volume, context rot, weak permissioning.
- RAG: scalable, fresh, ACL-friendly; quality capped by retrieval recall.
- CAG: stable corpus preloaded in KV cache; cheap queries, update recompute.
- Hybrids win often: RAG selects, long context reads, CAG serves the stable core.
- Split the bundle: Long context; RAG; CAG (cache-augmented) — own and measure each separately.
- Gate on slices and lower confidence bounds, not aggregates and point estimates.
- Quote cost per successful outcome at a latency/quality SLO, never raw attempt cost.

## 16. Mastery check
- Explain each sub-concept in section 3 without notes, with one failure example each.
- Reproduce the section 8.2 arithmetic with different inputs and state the sensitivity.
- Name the metric that would first reveal each failure in section 9, and its owner.
- State the expand/iterate/stop rule you would pre-commit for a pilot of this capability.

## Sources
- Rafailov et al., Direct Preference Optimization, NeurIPS 2023 (arXiv:2305.18290).
- Shao et al., DeepSeekMath / Group Relative Policy Optimization, 2024 (arXiv:2402.03300).
- Fedus et al., Switch Transformers, JMLR 2022 (arXiv:2101.03961) — sparse MoE routing.
- Verify current model capabilities, pricing and protocol/payment standards against provider primary documentation before committing; this layer changes fastest.
- Hypothetical examples in this page are illustrative arithmetic, not reported customer results.
