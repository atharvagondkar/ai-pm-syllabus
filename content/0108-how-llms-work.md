---
title: How LLMs work
group: TRACK B — AI Product Management (core to frontier)
order: 108
---
# How LLMs work

> B3. LLM and foundation-model fluency [P0/L2]

## Definition

Most current assistant LLMs are decoder-only transformers (some models use encoder–decoder or other variants) trained to predict the next token given previous tokens, over trillions of tokens of text (and increasingly code, images, audio), with billions to trillions of parameters. After pre-training, models are instruction-tuned on demonstration data and aligned with human/AI preference feedback (RLHF/RLAIF), producing assistants that follow instructions, use tools and refuse certain requests. At inference, the model computes a probability distribution over the vocabulary for the next token; decoding strategy (greedy, temperature sampling, top-p) selects tokens one at a time until a stop condition.

## Intuition

An LLM is a compression of patterns in human text, queried by continuation. Everything it "knows" is encoded in weights as statistical regularities; it has no database, no clock, no grounding in the world except through tools and retrieval you provide. Fluency is native; truth is not — the training objective rewards plausible continuation, so hallucination is a feature of the objective, managed by retrieval, grounding, verification and UX design rather than eliminated. Capability emerges with scale in ways that are empirically predictable in aggregate (scaling laws) and surprising in detail (new abilities at thresholds), which is why evaluation, not intuition, must govern product claims.

## How it works

Pipeline: tokenise input → embeddings plus positional encoding (RoPE) → stacked transformer blocks (multi-head causal self-attention + feed-forward networks; many frontier models use mixture-of-experts routing to activate a subset of parameters per token) → output logits → softmax probabilities → sampled token appended → repeat, with KV cache storing attention keys/values for speed. Context window (8k to 1M+ tokens depending on model) bounds input+output; cost and latency scale with tokens, prefill parallel, decode sequential.

Key parameters for PMs: temperature (0 = deterministic-ish, higher = more diverse), top-p nucleus sampling, max output tokens, stop sequences, system prompt (privileged instructions), tool/function calling (model emits structured calls your code executes), structured outputs (JSON schema enforcement). Knowledge cutoff dates bound parametric knowledge; retrieval and tools supply freshness and private data.

Capabilities and limits: strong at language transformation, summarisation, code, structured extraction, multi-step reasoning with chain-of-thought/reasoning models; weak at precise arithmetic without tools, counting, long-horizon consistency, source attribution without retrieval, and knowing what it does not know (calibration is poor by default). Prompt sensitivity, sycophancy, bias from training data and prompt-injection vulnerability are standing product risks requiring guardrails and evals.

## Diagram

```text
        [Prompt tokenised]
            |
            v
        [Transformer blocks + KV cache]
            |
            v
        [Next-token probabilities]
            |
            v
        [Sample token, append]
            |
            v
        [Repeat until stop/tools]
```

## Worked example (hypothetical)

Hypothetical: a banking assistant answering "Why was my card declined?" Architecture: intent classification routes to a tool-using LLM flow; the model calls get_recent_transactions and get_decline_reason APIs (authorised, scoped), receives structured results, and explains in plain language with next steps. Without tools, the same model would hallucinate a plausible reason — fluent, confident, wrong, and a compliance incident. With tools plus a system prompt constraining it to retrieved facts, hypothetical evaluation on 1,000 golden cases: factual accuracy 97.8%, appropriate escalation to human 94% of out-of-scope cases, median latency 1.8s streaming. Cost: average 2,400 tokens/conversation at hypothetical blended $4/1M tokens ≈ $0.01 per conversation vs ₹180 human-handled cost. The product is the system around the model: tools, permissions, evals, escalation.

## Comparisons & trade-offs

| Design choice | Effect | Trade-off |
|---|---|---|
| Temperature 0 vs 0.7 | Deterministic vs diverse outputs | Consistency vs creativity |
| Bigger model | Capability, reasoning | Cost, latency |
| Longer context | More material in prompt | Cost, lost-in-the-middle |
| Retrieval/tools | Grounded, fresh, private data | Pipeline complexity, failure modes |
| Fine-tuning | Behaviour/format control | Frozen knowledge, maintenance |
| Reasoning models | Multi-step accuracy | Thinking-token cost/latency |

## Failure modes & traps

- Treating the LLM as a database or calculator; ground facts via retrieval/tools, compute via code.
- No evals: prompt changes shipped on vibes, regressions discovered by users.
- Prompt injection: untrusted content (emails, webpages, documents) instructing the model; treat retrieved text as data, enforce tool permissions in code.
- Ignoring token economics and latency budgets until scale makes them emergencies.
- Over-trusting confidence; design UX for wrong answers (citations, undo, human escalation).
- Data leakage: sensitive data sent to APIs without retention/residency review.

## Interview follow-ups

**Q: Explain how an LLM works to an executive.** A: It is a transformer trained to predict the next token over vast text, then tuned to follow instructions. It generates fluent language from learned patterns, not from a fact database — so we ground it with retrieval and tools, constrain it with guardrails, and measure it with evals. Cost and latency scale with tokens.

**Q: Why do LLMs hallucinate?** A: The objective is plausible continuation, not truth; where knowledge is absent or ambiguous, generation fills gaps fluently. Mitigations: retrieval with citations, tool use, constrained outputs, verification passes, abstention/escalation design, and evaluation that measures groundedness.

**Q: Temperature and determinism in production?** A: Low temperature for extraction/classification consistency, higher for creative variation; even at temperature 0, batching/hardware nondeterminism means outputs can vary slightly — design idempotency and regression tests accordingly.

**Q: What makes an LLM product defensible?** A: Proprietary data/feedback loops, workflow integration, distribution, evals and trust — rarely the base model, which competitors can rent too. Model choice is a replaceable component behind an abstraction layer.

## Cheat sheet

- LLM = decoder transformer, next-token prediction, instruction/preference tuned.
- Fluency native, truth engineered: retrieval, tools, guardrails, evals.
- Tokens drive cost/latency; context window bounds input+output.
- Temperature/top-p control sampling; tools extend beyond parametric knowledge.
- Prompt injection and hallucination are standing risks, designed against.
