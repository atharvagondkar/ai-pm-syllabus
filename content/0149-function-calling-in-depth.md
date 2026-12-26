---
title: function calling in depth
group: TRACK B — AI Product Management (core to frontier)
order: 149
---

# Function calling in depth

## Definition
Function calling (tool calling) is a model interface in which the model, given declared functions with names, descriptions and JSON Schemas for their arguments, emits a structured request to invoke one or more of them instead of — or alongside — free text. The host application validates the arguments, executes the function, returns the result as a tool message, and the model continues. The model never executes anything itself; it proposes a call, and your runtime disposes. That separation is the whole safety story.

## Intuition
Think of a competent analyst who cannot touch any system directly. She writes a precise instruction slip — "get_account_balance(account_id='A-1042', currency='INR')" — a clerk checks the slip is legible and permitted, runs it, and hands back the result. Everything interesting in product terms lives in the clerk's job: validation, authorisation, error handling, and deciding what the analyst is allowed to ask for at all. Teams that focus only on the analyst's cleverness ship demos; teams that design the clerk ship products.

## Diagram

```text
User intent -> model selects function -> fills JSON arguments
  -> host validates schema/permissions -> executes -> result to model
  -> model answers or calls again  (P(success)=product of stage probs)
```

## How it works / Formal theory
A call has four stages: selection (which function, including the option of none), argument filling (values conforming to the schema), execution by the host, and incorporation of the result into the next response. Modern APIs support parallel calls (independent lookups in one turn), forced choice (naming a specific function, or "required"), and strict mode, where constrained decoding guarantees schema-valid JSON — validity of shape, not correctness of values.

Quality decomposes multiplicatively. If selection accuracy is S, argument accuracy given correct selection is A, and execution success is E:

```
P(success) = P(select correct) x P(args correct | selected) x P(execute ok)
e.g. 0.97 x 0.94 x 0.99 = 0.903
```

Three 95%-ish stages compound to about 86%, which is why demos disappoint in production. Schema design drives A: enums instead of free strings, explicit units in field names (`amount_paise`, not `amount`), required versus optional used sparingly, and descriptions written for the model as if for a new hire — including when *not* to call. Argument errors cluster predictably: hallucinated IDs, dates in the wrong format or timezone, numbers copied with commas, optional fields filled with invented defaults.

Idempotency matters because retries happen: a timed-out `create_payment` may have succeeded. Give mutating functions an idempotency key, injected by the host or copied by the model from context, so a retry is a no-op rather than a double charge. Errors should return as structured tool outputs the model can react to — `{"error":"account_frozen","retryable":false}` — not exceptions that kill the turn. Finally, authorisation is per-call and per-user: the model proposing a call never grants permission to run it.

## Worked example
Hypothetical: a support assistant has `get_order(order_id)`, `refund(order_id, amount_paise, reason_code)` and `escalate(ticket_id, queue)`. Across 1,000 evaluated conversations, selection is right 96% of the time; given correct selection, arguments are fully correct 92% (most failures: refund amount in rupees instead of paise, a 100x error); execution succeeds 99%. End-to-end: 0.96 x 0.92 x 0.99 = 87.4%. Renaming the field clearly, adding "integer paise; Rs 499 = 49900" to the description, and adding a host-side cap (refund cannot exceed order total) lifts argument accuracy to 97% and blocks the catastrophic tail entirely: 0.96 x 0.97 x 0.99 = 92.2%, with remaining failures benign. Host-side validation converts model errors from money-losing to merely annoying — the highest-leverage work in the system.

## Comparisons & trade-offs
| Approach | Strength | Weakness | Use when |
|---|---|---|---|
| Function calling | Typed, auditable, model trained for it | Schema upkeep; selection degrades past ~20-30 tools | Actions and precise lookups |
| Free-text plus parsing | No API dependency | Brittle, hard to test | Almost never now |
| Structured outputs only | Guaranteed shape | No execution loop | Extraction, classification |
| Model-written code execution | Flexible composition | Security, unpredictability | Sandboxed analysis only |

## Failure modes & traps
- **Hallucinated identifiers:** an invented order ID that looks plausible. Require IDs to come from earlier tool results; validate existence host-side.
- **Unit and format drift:** currency, timezone, date order. Encode units in names; normalise host-side.
- **Over-calling:** calling when the answer is already in context, adding latency and cost. Measure unnecessary-call rate separately.
- **Under-calling:** answering from memory when live data was required — the dangerous direction in finance.
- **Tool sprawl:** 60 similar functions destroy selection accuracy. Consolidate, namespace, or retrieve tools dynamically per turn.
- **Trusting strict mode:** schema-valid JSON can still be semantically wrong; validation is not verification.
- **Blind retries** of non-idempotent mutations after timeouts.

## Interview follow-ups
**Q: Selection accuracy is 98% but users complain. Where do you look?**
A: Argument accuracy and execution first, then unnecessary and under-calling, then result incorporation — the model may call correctly and still summarise the result wrongly. Instrument each stage separately; a blended score hides the fixable stage.

**Q: How do you handle a mutating call that times out?**
A: Idempotency keys, a status-check function, and never blind-retry. Surface uncertainty to the user rather than guessing whether money moved.

**Q: How many tools can you give a model?**
A: Accuracy decays with count and similarity; beyond roughly 20-30, use tool retrieval or hierarchical routing, and measure selection on your own eval set rather than trusting a vendor figure.

**Q: When do you force tool choice?**
A: When the flow guarantees a call (always fetch the account before answering) or in extraction pipelines. Forcing removes the legitimate "clarify or refuse" escape hatch, so do not force where those are valid.

**Q: How do you evaluate function calling?**
A: Golden conversations scored on selection, argument match (semantic equivalence for dates and amounts), execution outcome and final-answer quality — reported as separate rates.

## Cheat sheet
- Model proposes, host validates and executes; strict mode guarantees shape, not truth.
- Success multiplies across selection, arguments, execution — instrument each stage.
- Units in field names; enums over free strings; descriptions say when not to call.
- Mutating calls need idempotency keys and host-side caps.
- Return structured errors to the model; do not crash the turn.
- Past ~20-30 tools, retrieve or route tools instead of listing all.
