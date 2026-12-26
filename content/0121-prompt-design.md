---
title: Prompt design
group: TRACK B — AI Product Management (core to frontier)
order: 121
---
# Prompt design

## Definition

Prompt design is specifying a model's task through its input: system instructions that set role, constraints, and policy; user content that carries the actual request and data; few-shot examples that demonstrate desired behaviour; and structural cues such as delimiters, output format, and decomposition into steps. Chain-of-thought prompting asks the model to reason step by step before answering, which improves multi-step tasks, while self-consistency samples several reasoning paths and takes the majority answer. A prompt is not a magic spell — it is a product specification written for a probabilistic reader, and it should be versioned, tested, and owned like one.

## Intuition

Briefing a talented new analyst: you state the job, the standards, what never to do, show two examples of good work, and say how you want the answer laid out. Vague briefs get plausible but inconsistent work; precise briefs with examples get repeatable work. The difference from a human analyst is that the model has no memory of yesterday's brief and no ability to ask clarifying questions unless you design for it — everything it needs must be in this request, every time.

## How it works

Role separation matters. System messages carry durable instructions (persona, policy, format) that should outrank user content; user messages carry the task and untrusted data; assistant examples in few-shot sets show the pattern. Delimit data clearly (tags or fences) and state that content inside is data, not instructions — a first line of defence against injection, though not a sufficient one alone.

Few-shot examples are the highest-leverage element for format and judgement tasks: 2–5 examples covering typical cases plus the tricky boundary (the refund that should be denied, the ticket that is actually two tickets) usually beat paragraphs of abstract rules. Order and selection matter; examples that are all easy teach overconfidence.

Decomposition breaks hard tasks into stages — extract facts, then classify, then draft — either within one prompt or across chained calls. Chaining costs latency and tokens but makes each stage testable and lets deterministic code validate between stages. Chain-of-thought helps arithmetic, logic, and planning; it hurts when it exposes reasoning you should not show users (internal policy, chain-of-thought leakage) or when the task is simple classification where reasoning invites rationalisation. Modern reasoning models do this internally; your prompt should then specify the goal and constraints, not micromanage steps. Self-consistency — sample k answers at temperature, majority-vote — buys accuracy on verifiable tasks at k-times cost.

```
prompt = system(role, policy, format) + examples(2-5, incl. edge cases)
       + delimited data + task + output spec (+ escape hatch: "say unknown")
measure: task accuracy on golden set, format-valid rate, refusal correctness,
         tokens per successful outcome — never judge by one demo output
```

Temperature and sampling settings are part of prompt design: near-zero for extraction and classification, higher for brainstorming. So is the escape hatch: explicitly permitting "insufficient information" reduces fabrication more than ordering the model not to hallucinate.

## Diagram

```text
        [Role + task + constraints]
            |
            v
        [Examples incl. edge cases]
            |
            v
        [Output format specified]
            |
            v
        [Test on golden cases]
            |
            v
        [Iterate prompt as code]
```

## Worked example

Hypothetical: a ticket-classification prompt starts at 78% accuracy with instructions alone. Adding four few-shot examples, including two boundary cases, lifts it to 86%. Adding an explicit category definition list with "use OTHER only when..." reaches 89%. Decomposing into extract-intent then classify reaches 91% but doubles latency from 0.6s to 1.2s and cost per ticket from a hypothetical $0.004 to $0.009. The PM ships the single-call version at 89% with confidence-based human review for the uncertain tail, because the extra 2 points do not pay for doubled cost at 2 million tickets/month. Every step was measured on a 600-ticket golden set, not vibes.

## Comparisons & trade-offs

| Technique | Strength | Weakness | Use when |
|---|---|---|---|
| Zero-shot instructions | Fast to write, cheap | Inconsistent format/judgement | Simple, well-known tasks |
| Few-shot examples | Teaches format + boundaries | Token cost every call; example bias | Classification, extraction, tone |
| Chain-of-thought | Better multi-step reasoning | Latency, leakage, rationalisation | Maths, logic, planning |
| Decomposition/chaining | Testable stages, validation points | Cost, latency, error compounding | Complex workflows |
| Self-consistency | Accuracy on verifiable tasks | k-times cost | High-value decisions |

## Failure modes & traps

- Prompting by anecdote: tweaking wording until one demo looks good, regressing everything else.
- Instructions that contradict examples; the model usually follows examples.
- No escape hatch, so the model fabricates rather than admitting missing data.
- Burying critical constraints mid-prompt under long data blocks.
- Exposing raw chain-of-thought to users, including policy reasoning and invented justifications.
- Treating prompt changes as free: every edit is a behaviour change needing regression tests.
- Copying prompt patterns from a different model family without re-evaluating; instruction tuning differs.

## Interview follow-ups

**Q1. What makes a good prompt?** Clear role and constraints in the system message, delimited data, few-shot examples including edge cases, an explicit output spec, and an escape hatch — validated on a golden set.

**Q2. When do you avoid chain-of-thought?** Simple classification, latency-critical paths, and anywhere reasoning would leak policy or be shown to users as justification.

**Q3. Few-shot versus fine-tuning?** Few-shot first: faster to iterate, no training pipeline. Fine-tune when volume makes example tokens expensive or behaviour must be deeply consistent.

**Q4. How do you debug a bad output?** Reproduce it, check whether data, instructions, or examples misled the model, add the case to the golden set, then change one thing and re-measure.

**Q5. How do prompts and security interact?** System instructions outrank user content, data is delimited and treated as untrusted, but real enforcement lives in code — permissions, validation, guardrails — not in pleading with the model.

## Cheat sheet

- System = durable rules; user = task + untrusted data; examples teach boundaries.
- 2–5 few-shot examples including hard cases beat long abstract rules.
- Permit "unknown/insufficient information" to cut fabrication.
- Temperature: ~0 for extraction/classification, higher for ideation.
- Every prompt change runs the golden set before shipping.
