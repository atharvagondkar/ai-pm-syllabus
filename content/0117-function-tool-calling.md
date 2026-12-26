---
title: function/tool calling
group: TRACK B — AI Product Management (core to frontier)
order: 117
---
# Function/tool calling

## Definition

Function or tool calling lets a model request that your code run a named function with structured arguments — `get_balance(account_id)`, `search_docs(query)`, `create_ticket(...)` — instead of answering from memory. The model emits a tool call; your runtime executes it, returns the result as a new message, and the model continues. The model never executes anything itself. For a PM, tool calling is the bridge from chatbot to product: it is how AI features read live data, take actions, and become accountable to systems of record.

## Intuition

A model without tools is a brilliant colleague locked in a room with no phone, answering from training. Tool calling gives them a phone and a directory: they can look up the actual balance, check the actual calendar, file the actual ticket. Your job as PM is writing the directory — which numbers exist, what each is for, what information a call requires — and deciding which calls need a supervisor's approval before dialling.

## How it works

You declare tools with a name, a natural-language description, and a JSON Schema for parameters. The model chooses among answering directly, calling one tool, or calling several in parallel. Your code validates arguments, enforces permissions, executes, and returns results or structured errors. The loop repeats until the model answers or a step budget runs out.

```
declare tools (name + description + JSON Schema)
model -> tool_call(name, args) -> validate + authorise -> execute
      -> tool_result -> model -> ... -> final answer or step limit
```

Tool descriptions are prompts: vague descriptions cause wrong-tool selection, especially as the catalogue grows beyond roughly 10–20 tools, where retrieval over tools or grouping by domain becomes necessary. Parameter design matters equally: enums instead of free strings, explicit units and formats (ISO dates, currency codes), and required fields only when truly required. Errors must be returned in a form the model can act on — "account not found; check the ID format" beats a stack trace — with retryable versus fatal errors distinguished.

Safety lives in your runtime, not the model: authenticate the user, authorise each call against that user's permissions, make write operations idempotent where possible, log every call, and require human confirmation for irreversible or high-value actions. Parallel calls speed things up but complicate partial failure: if three calls run and one fails, the model needs to know exactly which. Latency also compounds per hop, so tool design includes payload discipline: return the fields needed, not entire records.

## Diagram

```text
        [Tools declared with schemas]
            |
            v
        [Model emits tool call]
            |
            v
        [Runtime validates + authorises]
            |
            v
        [Execute, return result]
            |
            v
        [Model answers or calls again]
            ^
            +---- repeat (with updated evidence/state)
```

## Worked example

Hypothetical: a banking assistant answers "Why was I charged twice?" Without tools it produces a generic explanation. With tools it calls `get_recent_transactions(account, days=14)`, sees two identical $49 charges, calls `get_merchant_details` to identify a subscription renewal plus a manual purchase, and answers with specifics and a dispute option. Hypothetical pilot metrics: resolution without a human agent rises from 18% to 46%, average handle time falls 35%, but 2.1% of conversations contain a wrong-account lookup attempt blocked by authorisation checks. That last number is why the PM, not the model, owns the permission layer.

A practical rollout sequence reduces risk: start with read-only tools, prove selection and argument accuracy in shadow mode against human-handled cases, then add write tools behind confirmation, and only later consider autonomous writes within tight limits. Each stage needs its own eval slice because failure modes differ — a model that looks up flawlessly may still confirm poorly, summarise tool results inaccurately, or retry a timed-out write. Tool catalogues also need lifecycle management: versioned schemas, deprecation notices to prompt owners, and regression tests whenever a tool description changes, since a wording tweak in one description can shift selection behaviour across the whole catalogue.

## Comparisons & trade-offs

| Approach | Strength | Weakness | Use when |
|---|---|---|---|
| No tools (prompt only) | Simple, predictable | Stale, invented specifics | Drafting, summarising given text |
| Tool calling | Live data, actions, audit trail | Wrong-tool/arg errors, latency per hop | Anything touching systems of record |
| RAG retrieval | Grounds in documents | Cannot act or fetch live state | Knowledge questions |
| Deterministic workflow | Fully controlled | Rigid, engineering per path | Fixed, regulated processes |

## Failure modes & traps

- Exposing a generic `run_sql` or `call_api` tool and hoping the model behaves; least privilege applies to tools.
- Tool descriptions written for engineers, not the model: no guidance on when *not* to use the tool.
- Trusting model-supplied IDs without authorisation checks — prompt injection becomes account takeover.
- No step or cost budget, so a confused model loops through tools burning money.
- Returning raw errors or huge payloads that flood context and confuse the next step.
- Write tools with no idempotency key, so a retry creates two payments or tickets.

## Interview follow-ups

**Q1. How does tool calling actually work?** The model emits a structured request; my runtime validates, authorises, executes, and returns the result. The model proposes, the system disposes.

**Q2. How do you stop the model calling the wrong tool?** Sharp descriptions with negative examples, fewer tools per context, enums, evals on tool selection, and confirmation for consequential calls.

**Q3. What do you log?** Every call: user, tool, arguments, result status, latency, and the conversation trace, for audit and error analysis.

**Q4. Parallel versus sequential calls?** Parallel for independent lookups; sequential when later arguments depend on earlier results. Handle partial failure explicitly.

**Q5. How do you evaluate a tool-using feature?** Task success end-to-end, tool-selection accuracy, argument correctness, blocked-unauthorised rate, steps and cost per resolution.

## Cheat sheet

- Model proposes calls; your runtime validates, authorises, executes.
- Tool descriptions are prompts — write when to use and when not to.
- Enums, ISO formats, explicit units in parameter schemas.
- Idempotency keys on writes; confirmation on irreversible actions.
- Budget steps/cost; log every call; eval selection + arguments + outcome.
