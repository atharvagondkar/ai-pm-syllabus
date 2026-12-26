---
title: guardrail/classifier models
group: TRACK B — AI Product Management (core to frontier)
order: 118
---
# Guardrail/classifier models

## Definition

Guardrail models are smaller, specialised models that inspect inputs, outputs, or tool calls and classify them against policy: prompt injection, jailbreak attempts, PII leakage, toxicity, off-topic requests, or domain-specific violations such as unapproved financial advice. They output a label or score, and your system decides the action — allow, block, redact, rewrite, or escalate. They differ from the main model's built-in safety training because they are explicit, tunable, and auditable layers you control, with thresholds you set per use case.

## Intuition

A bank does not rely on tellers' good intentions alone; it has fraud screens on transactions, dual control on large transfers, and cameras. Guardrails are those screens for language: fast, narrow checks running alongside the main interaction. Like fraud screens, they trade false alarms against missed attacks, and the right balance depends on what a miss costs versus what an insulted customer costs.

## How it works

Guardrails sit at several points: input classifiers screen user prompts and retrieved documents (indirect injection hides in documents, not just user text); output classifiers screen the model's reply before display; tool-call guardrails check arguments before execution. Implementation options include fine-tuned encoder classifiers, small LLMs prompted as judges, vendor moderation APIs, and deterministic checks (regex for card numbers, allowlists for URLs) — deterministic first where the pattern is exact.

Each classifier needs a threshold, chosen from the cost asymmetry:

```
block if score > t;  choose t to minimise  P(FP) x cost_false_block + P(FN) x cost_miss
report: precision/recall at t, block rate, appeal/override rate, latency added
```

Latency stacks: an input check plus output check can add 100–500 ms, so streaming responses complicate output screening — you may stream then retract, buffer sentences, or screen only high-risk features. Guardrails also need their own eval sets: attack corpora, benign-but-edgy cases (a security researcher asking about injection, a clinician discussing self-harm professionally), and multilingual variants, because classifiers trained mostly on English degrade elsewhere. Finally, guardrails must fail in a chosen direction: fail-closed (block when the checker errors) for payments, fail-open with logging for low-risk drafting.

## Diagram

```text
        [User input screened]
            |
            v
        [Rules + classifier guardrails]
            |
            v
        [Model generates]
            |
            v
        [Output guardrails check]
            |
            v
        [Allow / block / escalate]
```

## Worked example

Hypothetical: a customer-support assistant faces prompt-injection attempts in 0.3% of 1 million monthly chats (3,000 attacks). An input classifier with 95% recall catches 2,850; at its chosen threshold it also false-blocks 0.1% of legitimate chats (about 1,000 users). Tightening the threshold to halve false blocks drops recall to 88%, letting 360 attacks through to the main model, which itself resists most. The PM decision weighs the support cost of 1,000 annoyed users against residual attack risk after defence-in-depth, and adds a soft path — warn and continue in restricted mode — instead of a hard block for mid-range scores. Hypothetical numbers; the threshold conversation is the job.

Guardrails also interact with product tone and trust. A hard block with no explanation teaches users to route around the system; a brief reason plus a legitimate alternative path ("I cannot share account details here, but I can verify you and continue in the app") preserves both safety and relationship. Appeal and override data should feed threshold reviews monthly: if human reviewers overturn a category of blocks at high rate, the classifier or policy definition is wrong, not the users. Finally, guardrail decisions belong in the same audit trail as model outputs, so an incident review can reconstruct what was screened, what scored what, and which threshold version was live.

## Comparisons & trade-offs

| Layer | Strength | Weakness | Best for |
|---|---|---|---|
| Main model safety training | Always on, contextual | Opaque, not tunable | Baseline behaviour |
| Classifier guardrails | Tunable thresholds, auditable scores | False positives, extra latency, own drift | Injection, PII, policy topics |
| Deterministic rules | Exact, fast, explainable | Brittle to paraphrase | Card numbers, banned URLs, formats |
| Human review | Judgement | Slow, expensive | High-value or ambiguous cases |

## Failure modes & traps

- One global threshold for every feature, ignoring that blocking a payment instruction and blocking a poem have different costs.
- Screening user input but not retrieved documents or tool results, where indirect injection actually lives.
- Guardrail evals with only obvious attacks; real attackers paraphrase, encode, and switch languages.
- False-positive blindness: nobody measures legitimate users blocked, so the threshold only ever tightens after incidents.
- Streaming output before screening, then being unable to unsend a leaked secret.
- Treating the guardrail score as truth in logs and appeals, with no human override path.

## Interview follow-ups

**Q1. Why not rely on the model's own safety?** I need tunable, measurable, auditable policy per feature, with thresholds set by my error costs — built-in safety is a baseline, not a control surface.

**Q2. How do you set a threshold?** From labelled eval data and the FP/FN cost ratio, with a soft-action band between allow and block.

**Q3. Where do guardrails sit?** Input, retrieved content, tool calls, and output — each with its own policy and fail direction.

**Q4. How do you handle latency?** Small fast classifiers, parallel checks, sentence-level buffering for streaming, and screening depth matched to feature risk.

**Q5. How do you know guardrails work?** Attack recall, false-block rate on benign traffic, override/appeal outcomes, and red-team exercises — reviewed like any other model.

## Cheat sheet

- Guardrail = specialised classifier + your threshold + your action.
- Screen inputs, retrieved docs, tool calls, and outputs.
- Deterministic checks first for exact patterns (PII formats, allowlists).
- Threshold from error costs; add a soft-action middle band.
- Choose fail-open vs fail-closed per feature; measure false blocks.
