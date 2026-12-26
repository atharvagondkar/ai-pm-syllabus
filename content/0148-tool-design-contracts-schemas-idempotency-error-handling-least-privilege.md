---
title: tool design (contracts, schemas, idempotency, error handling, least privilege)
group: TRACK B — AI Product Management (core to frontier)
order: 148
---
# Tool design: contracts, schemas, idempotency, error handling, least privilege

## Definition

Tool design is specifying the functions an agent may call as rigorously as public APIs: clear contracts (what it does, when to use it, when not to), typed schemas for inputs and outputs, idempotency so retries are safe, structured error handling the model can act on, and least-privilege permissions scoping each tool to the minimum data and actions required. Tools are where agent capability meets real-world consequence; their design determines whether mistakes are recoverable inconveniences or duplicated payments and leaked records.

## Intuition

Handing an agent tools is handing a new employee keys, a company card, and system logins. You would not give master keys and an unlimited card on day one; you would give access to specific rooms, spending limits, and clear procedures, expanding as trust is earned. Tool design is that key-cutting and limit-setting, expressed in schemas and permissions instead of policy documents.

## Diagram

```text
Model proposes call -> [Schema validate] -> [Permission + idempotency key]
  -> execute tool -> typed result OR {code, retryable, suggested_fix}
Side-effecting? --yes--> approval gate first;  retry reuses same key
```

## How it works

Contracts first: name tools by verb and object (`get_order_status`, `create_refund_request`), describe purpose, preconditions, side effects, and negative guidance ("do not use for payment disputes; use `open_dispute`"). Schemas constrain inputs with types, enums, formats, and ranges; outputs return bounded, relevant fields with timestamps and identifiers, never raw database rows. Granularity trade-off: many narrow tools are safer and clearer but harder to select among; few broad tools are flexible and dangerous. Group tools by domain and expose only the relevant set per task stage.

Idempotency: every write tool accepts an idempotency key; repeating a call with the same key returns the original result without re-executing. This makes retries — by the runtime, the model, or the network — safe. Read tools are naturally idempotent but still need caching and rate-limit discipline.

```
tool contract: name, description (use / do-not-use), input schema, output schema,
               side effects, permissions, idempotency, error catalogue
errors: {code, message_for_model, retryable: bool, suggested_fix}
permissions: per-tool scopes, user-context authorisation, approval for high impact
```

Error handling distinguishes retryable failures (timeout, rate limit — back off and retry), fixable input errors (invalid ID format — model can correct), and fatal errors (permission denied, not found — stop and report). Errors returned to the model must be concise and actionable, without stack traces or sensitive internals. Least privilege scopes tools per role and task: read-only investigation tools separate from write tools, amount limits on financial tools, allowlisted destinations for messaging tools, and human approval gates above thresholds. Every call is logged with user, arguments, result, and latency for audit and error analysis.

## Worked example

Hypothetical: an agent with a generic `update_customer` tool and broad permissions makes two costly errors in pilot: a duplicated refund after a timeout retry, and an address change applied to the wrong customer with a similar name. Redesign splits tools into narrow contracts (`get_customer`, `request_address_change`, `issue_refund` with amount caps), adds idempotency keys, requires confirmation showing customer identity before writes, and returns structured errors. Duplicate refunds become impossible by construction; wrong-customer writes require passing an explicit confirmation displaying distinguishing details. Pilot error rate on write actions falls from 2.8% to 0.2%, all caught at confirmation. Hypothetical numbers; contract design, not model improvement, fixed it.

Tool catalogues need the same lifecycle discipline as public APIs: semantic versioning, changelogs, deprecation windows, and contract tests that run when either side changes. Usage analytics per tool — selection rate, argument error rate, success rate, latency — reveal tools that confuse the model or duplicate each other, guiding consolidation. Sandbox environments with realistic fake data let teams test agent behaviour against write tools safely before production exposure. Treat every tool description edit as a behaviour change requiring regression tests, because selection behaviour across the catalogue shifts with wording.

## Comparisons & trade-offs

| Design choice | Strength | Weakness | Guidance |
|---|---|---|---|
| Narrow tools | Safe, clear selection | Catalogue growth | Default; group by domain |
| Broad generic tools | Flexible | Dangerous, ambiguous | Avoid for writes/data access |
| Idempotency keys | Safe retries | Storage/design effort | Mandatory on writes |
| Approval gates | Human control on impact | Latency, staffing | Threshold by value/irreversibility |
| Rich error objects | Model can self-correct | Design effort | Code + retryable + suggested fix |

## Failure modes & traps

- Generic `run_query`/`call_api` tools that bypass every safeguard.
- Write tools without idempotency; retries duplicate real-world actions.
- Error messages as stack traces or bare codes the model cannot act on.
- Permissions inherited from a broad service account, not the user.
- Tool outputs flooding context with unbounded raw records.
- Descriptions without negative guidance, causing wrong-tool selection.

## Interview follow-ups

**Q1. How do you design a tool?** Contract first: purpose, use/do-not-use guidance, typed schemas, side effects, permissions, idempotency, and an error catalogue.

**Q2. Why idempotency keys?** Retries are inevitable; keys make repeated write calls return the original result instead of duplicating actions.

**Q3. How should errors look to the model?** Structured: code, plain message, retryable flag, suggested fix — no stack traces or sensitive internals.

**Q4. How do you apply least privilege?** Narrow tools, per-role scopes, user-context authorisation, amount/destination limits, approval above thresholds.

**Q5. Narrow versus broad tools?** Narrow by default for safety and selection clarity; group and stage exposure to manage catalogue size.

## Cheat sheet

- Tools are APIs: contracts, schemas, versioning, logging.
- Idempotency keys on every write; confirmation on irreversible actions.
- Errors: code + message + retryable + suggested fix.
- Least privilege: narrow scope, user-context auth, limits, approvals.
- Bounded outputs with timestamps; never raw records.
