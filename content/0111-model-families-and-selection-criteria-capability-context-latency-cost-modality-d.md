---
title: model families and selection criteria (capability, context, latency, cost, modality, data residency, licence)
group: TRACK B — AI Product Management (core to frontier)
order: 111
---
# model families and selection criteria (capability, context, latency, cost, modality, data residency, licence)

> B3. LLM and foundation-model fluency [P0/L2]

## Definition

Model families are lineages of foundation models from a provider or open-source ecosystem — frontier closed APIs, open-weight models (Llama, Qwen, Mistral-class), small language models, embedding/reranker models, multimodal models, speech/vision specialists. Selection criteria for a product: task capability on your evals, context window, latency (time-to-first-token and throughput), cost per successful outcome, modality support, data residency/privacy terms, licence constraints, rate limits/reliability, tool-use/structured-output support, fine-tuning options, and provider longevity/version policy. Selection is a portfolio decision: most mature products route across tiers rather than marrying one model.

## Intuition

Public benchmarks are marketing-adjacent: they measure general capability under conditions unlike your workload, saturate quickly, and are gamed by training contamination. The only benchmark that matters is your golden dataset scored on your tasks, sliced by language/segment, at your latency and cost constraints. Model choice is also reversible if architected well — an abstraction layer plus regression evals lets you swap providers when prices, quality or terms shift, which they do quarterly. Treat models as replaceable components with contracts, not as identity.

## How it works

Selection process: define tasks and golden sets (representative, edge, adversarial cases); shortlist 3–5 candidates across tiers (frontier, mid, small/open); evaluate quality (rubric accuracy, groundedness, refusal behaviour), latency percentiles under load, cost per 1,000 successful outcomes including retries/fallbacks; check constraints — data residency (where prompts are processed/stored, retention, training-use opt-out), compliance (SOC 2, GDPR/DPDP, sectoral rules), licence (open-weight terms may restrict use cases, scale, or distillation), rate limits and SLA; pilot via shadow/A-B; decide routing tiers.

Tiering pattern: small/fast model for classification, extraction, routing; mid model for drafting and standard chat; frontier/reasoning model for hard analysis and agentic tasks; specialist models for embeddings, reranking, ASR/TTS, vision. Cascades: try cheap model, escalate on low confidence. Self-hosting open weights trades API simplicity for control (residency, customisation, marginal cost at scale) against GPU operations burden.

Commercial mechanics: per-token input/output pricing (output often priced above input; cached-input and batch discounts vary by provider — verify current provider pricing docs), committed-use pricing, fine-tuning costs. Negotiate on volume and terms; re-evaluate quarterly as prices fall and models leapfrog.

## Diagram

```text
        [Golden eval set defined]
            |
            v
        [Candidates shortlisted by tier]
            |
            v
        [Capability/context/cost/latency]
            |
            v
        [Residency, licence, terms]
            |
            v
        [Route portfolio, re-evaluate]
```

## Worked example (hypothetical)

Hypothetical: support copilot, 1,500,000 conversations/month. Bake-off on 800-case golden set: Frontier model A quality 91, cost $0.038/conversation, p50 latency 2.1s. Mid model B quality 88, $0.011, 1.2s. Small open model C self-hosted quality 84, $0.003 marginal, 0.7s, full data residency. Routing design: C handles intent/routing and simple FAQs (55% of volume), B drafts standard replies (35%), A handles complex/dispute cases (10%). Blended cost ≈ 0.55×0.003 + 0.35×0.011 + 0.10×0.038 = $0.0093/conversation vs $0.038 frontier-only — ~75% saving at blended quality within 1 point on weighted golden score. Residency: regulated data stays on C/B with appropriate terms; A receives redacted context only. Quarterly re-bake-off scheduled; abstraction layer makes swaps a config change plus eval run.

## Comparisons & trade-offs

| Tier | Capability | Cost/latency | Control | Typical role |
|---|---|---|---|---|
| Frontier closed API | Highest, reasoning, multimodal | Highest | Provider terms, residency options | Hard tasks, agents |
| Mid closed API | Strong general | Medium | Provider terms | Drafting, chat |
| Small language model | Narrow but capable | Low, fast | API or self-host | Classification, extraction, routing |
| Open-weight self-hosted | Varies; fine-tunable | GPU capex/ops; low marginal | Full residency/control | Regulated, high-volume, custom |
| Specialist models | Best at one modality/task | Low per task | Varies | Embeddings, ASR, vision, guardrails |

## Failure modes & traps

- Selecting on public benchmarks or demos instead of golden-set bake-offs.
- Single-model architecture with no abstraction: provider price/version changes become crises.
- Ignoring data residency/retention until legal review blocks launch.
- Licence surprises with open weights (use restrictions, attribution, scale caps).
- Cost modelled per token instead of per successful outcome including retries and escalation.
- No re-evaluation cadence: last year's best choice quietly becomes overpriced and underpowered.

## Interview follow-ups

**Q: How do you choose a model for a new AI feature?** A: Golden dataset from real tasks, bake-off across tiers on quality/latency/cost-per-success, constraint check (residency, licence, rate limits, tool support), shadow/A-B pilot, tiered routing design, quarterly re-evaluation behind an abstraction layer.

**Q: Closed API vs open-weight self-hosting?** A: APIs win on speed, capability ceiling and ops simplicity; self-hosting wins on residency, customisation and marginal cost at sustained volume. Decide with total cost including GPU ops and team, not token price alone; hybrid is common.

**Q: How do you avoid vendor lock-in?** A: Provider abstraction, portable prompts/evals, pinned versions with regression tests, contractual terms on deprecation/price changes, and a tested fallback model. Lock-in is an architecture choice.

**Q: What do you do when a cheaper model launches mid-quarter?** A: Run it through the golden set and shadow traffic; if quality holds within tolerance, shift routing tiers and bank the saving. Model churn is a recurring saving opportunity, budgeted as routine work.

## Cheat sheet

- Your golden set is the benchmark; public leaderboards are screening only.
- Criteria: capability, context, latency, cost/success, modality, residency, licence, reliability.
- Route across tiers (small/mid/frontier/specialist); cascade on confidence.
- Abstraction layer + pinned versions + regression evals = swap freedom.
- Re-bake-off quarterly; prices and quality move fast.
