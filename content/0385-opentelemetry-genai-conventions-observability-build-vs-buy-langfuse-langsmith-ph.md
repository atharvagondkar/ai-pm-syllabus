---
title: OpenTelemetry GenAI conventions & observability build-vs-buy (Langfuse/LangSmith/Phoenix class)
group: Latest — Dec 2026 update
order: 385
---
# OpenTelemetry GenAI conventions & observability build-vs-buy (Langfuse/LangSmith/Phoenix class)

> L10. Telemetry & observability for PMs (2026)

## Definition
OpenTelemetry GenAI semantic conventions standardise how AI operations are traced: span names and attributes for model calls, embeddings, tool use, and agent steps — model identifier, token usage, request parameters, finish reasons — emitted in a vendor-neutral format. Observability platforms in the Langfuse/LangSmith/Phoenix class consume these traces and add evals, datasets, prompt management, and dashboards. For PMs, the decision is build versus buy for the analytics layer, while emitting standard telemetry either way to avoid lock-in.

## Intuition
Standardised shipping containers did not care which port crane lifted them. OpenTelemetry spans are the container format for AI telemetry: instrument once, and the traces can land in any compliant backend. The PM question shifts from "whose SDK do we marry?" to "whose analysis layer earns its price?"

## Diagram

```text
agent/model/tool spans --OTel GenAI conventions--> collector
        |  gen_ai.* attributes: model, tokens, finish reason
        v
Langfuse / LangSmith / Phoenix class platform (evals, dashboards)
```

Primary source: OpenTelemetry GenAI semantic conventions (moved to the dedicated GenAI semconv repository; treat attribute names as evolving, not frozen), https://opentelemetry.io/docs/specs/semconv/gen-ai/

## How it works / Formal theory
Instrumentation emits spans per operation with conventional attributes: gen_ai.system (provider), gen_ai.request.model, gen_ai.usage.input_tokens / output_tokens, temperature and max-token settings, plus tool-call and agent-step spans linked into the trace tree. Content attributes (prompts, completions) are opt-in, aligning with privacy policy. Backends then provide: trace search and visualisation, cost and latency aggregation, eval scoring pipelines, dataset curation from production traces, prompt/version management, and alerting. Evaluate platforms on PM criteria, not feature lists: convention fidelity (do they ingest and export standard spans losslessly?), data residency and retention controls, pricing model (per trace/span/event — at agent scale, span counts explode: a 20-step agent emits 20+ spans per task, so per-span pricing can exceed inference cost for cheap models), eval and dataset workflow fit, access controls and audit logs, and exit plan (export traces and datasets in open formats). Build-versus-buy maths:

```
buy cost  = platform fees (traces × spans/trace × price) + integration effort
build cost = storage + query infra + eng time for UI/evals/alerts + maintenance
break-even shifts with span volume, residency constraints, and eval workflow depth
```

A common pattern: emit OpenTelemetry everywhere, buy the platform for speed, and keep a raw span archive in own storage so history survives a vendor switch. Re-evaluate annually; the category moves fast and pricing models change.

## Worked example
Hypothetical: an agent product emits 2M tasks/month averaging 14 spans each — 28M spans. A platform pricing per span at a hypothetical $0.0005/span costs $14,000/month, rivaling model spend for the cheap-model tier. Alternatives: sample success traces at 10% for the platform while keeping 100% of errors and a full raw archive in object storage; platform cost falls to roughly $2,000/month with debugging coverage retained where it matters. The team verifies the platform ingests standard GenAI attributes (token usage populates cost dashboards without custom mapping) and exports datasets cleanly, then signs a one-year term with residency in their required region.

## Comparisons & trade-offs
| Option | Speed to value | Lock-in | Watch out |
|---|---|---|---|
| Vendor SDK + platform | Fastest | High if spans are proprietary | Exit cost; pricing at span scale |
| OpenTelemetry + bought platform | Fast | Low–medium | Convention support varies; verify export |
| OpenTelemetry + build analytics | Slow | None | UI/eval/alert maintenance burden |
| Logs + dashboards only | Fast start | Low | No trace causality; debugging pain |

## Failure modes & traps
- **Proprietary instrumentation:** vendor-specific spans that cannot move; insist on standard emission plus raw archive.
- **Per-span pricing surprise:** agent step counts multiply spans; model cost at production volume before signing.
- **Content capture by default:** platform defaults logging full prompts against privacy policy; configure capture deliberately.
- **Eval workflow mismatch:** platform evals that cannot represent trajectory or slice gates the team needs.
- **No exit test:** export promised but never tried; test trace and dataset export during evaluation.

Sampling policy belongs in the platform decision: full-fidelity tracing of every span is rarely affordable or necessary, so define what is kept complete (errors, escalations, high-cost tasks), what is sampled (routine successes), and what is aggregated only. The platform must support those policies without losing the ability to reconstruct a single bad task end to end. Retention tiers interact with pricing too — hot searchable traces for weeks, cold archive for audit — and the contract should state deletion and export behaviour in operational terms your team has actually tested, not marketing assurances.

## Interview follow-ups
**Q: Build or buy LLM observability?** A: Emit OpenTelemetry GenAI spans regardless; buy the analytics/eval layer for speed unless residency, span-volume economics, or workflow fit force building; keep a raw archive and tested export.
**Q: What do you check in a vendor evaluation?** A: Convention fidelity, residency/retention, pricing at realistic span volume, eval/dataset workflow, access controls, and a proven exit path.
**Q: Why do standards matter to a PM?** A: They convert a marriage into a contract: switching costs fall, negotiation leverage rises, and trace history survives vendor changes.
**Q: Platform cost exceeds model cost. Response?** A: Sample success traces, keep errors complete, archive raw spans cheaply, renegotiate pricing model, or build the thin layer actually used.
**Q: What must be in every span?** A: Model/provider, token usage, versions, attribution keys, status — with content capture governed by privacy policy.

## Cheat sheet
- Emit OpenTelemetry GenAI spans; buy or build the analysis layer separately.
- Agent span volume drives platform pricing — model it before signing.
- Verify convention fidelity and test export during evaluation.
- Keep a raw span archive in own storage; residency and retention are requirements.
- Content capture opt-in, aligned to telemetry privacy policy.
