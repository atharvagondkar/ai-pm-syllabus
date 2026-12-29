---
title: 'MCP vs CLI tools for PMs: when a bash/CLI tool beats an MCP server — token cost, security surface, governance trade-off'
group: Latest — Dec 2026 update
order: 505
---

# MCP vs CLI tools for PMs: when a bash/CLI tool beats an MCP server — token cost, security surface, governance trade-off

> L5. Agent protocols & interoperability deep dive (2026) · Agent Engineer course

## Definition

MCP versus CLI tools, for a PM, is the decision of whether a capability your agent needs — git, a database query, an internal API, a cloud operation — should be exposed as a Model Context Protocol server with typed tools, or simply as a command-line tool the model already knows how to drive in a sandbox. MCP buys typed contracts, scoped permissions, consent UX and discoverability across hosts, at the cost of schema/context tokens for every tool and a server to build, secure and operate. CLI buys near-zero schema cost and mature auth/audit, at the cost of a broad, hard-to-govern surface. Not every tool deserves an MCP server.

> Evidence note: Attribution note: *Agent Engineer* is Addy Osmani's personal free open-source (Apache-2.0) 19-lesson course on a Google ADK/Vertex stack (addyosmani.com/agents, github.com/addyosmani/agent-engineer, created 2026-03-19). The author is now a Member of Technical Staff at Anthropic working on Claude Code (ex-Google Cloud AI director) — it is **not an Anthropic course**, and ADK is Google's. The FDE / business-value angle in seed posts is the poster's framing, not the course's: the course targets software engineers building and shipping agents and has no customer-discovery, pilot, adoption or value module. Do not confuse it with Osmani's separate *agent-skills* pack (the other "19"). Seed post exact wording is unverified in public search. Hypothetical numbers labelled.

## Intuition

Models arrive pre-trained on the world's CLIs: git, jq, curl, cloud CLIs are in the weights, so a bash tool costs almost no context to describe. MCP tools, by contrast, must be described every session — dozens of schemas can crowd out the task itself, which is the sharpest product-relevant claim in the course's MCP deep dive. But familiarity is not governance: a free-form shell inherits ambient credentials and can do anything the sandbox permits, while an MCP server can expose exactly three scoped, auditable actions to every host your customers use. The PM frame is frequency times risk times audience: internal power-user automation favours CLI in a sandbox; customer-facing, cross-team or regulated actions favour MCP with least-privilege scopes.

## How it works / Formal framework

- **Token economics first.** Count schema tokens per MCP tool times tools loaded per session, against task context. Progressive disclosure / tool search mitigates but does not repeal the cost. A CLI the model already knows is the zero-schema baseline every MCP proposal must beat.

- **Security surface.** CLI risk is breadth: command injection, ambient credentials, filesystem/network reach — contained by sandboxing, allowlists and credential scoping. MCP risk is concentration: a server is a new trusted component whose scopes, auth and audit must be right, but the exposed surface can be minimal by design.

- **Governance and consent.** MCP gives per-tool permissions, consent prompts and cross-host policy — the product surface enterprise buyers ask for. CLI governance is sandbox policy and command allowlists, legible to engineers, opaque to customers and auditors.

- **Audience and distribution.** If other teams or hosts must discover and reuse the capability, MCP is the distribution format. If only your agent in your sandbox uses it, a wrapped CLI is less machinery to operate, version and secure.

- **Reliability and errors.** Typed MCP contracts return structured errors the model can recover from; CLI output is text to parse, with exit codes and version drift. Conversely CLIs are battle-tested; a new MCP server is new production code with its own failure modes.

- **Decision rule.** Classify each capability: internal + sandboxable + mature CLI = CLI. Customer-facing, cross-team, regulated or discoverable = MCP. Revisit when audience or risk changes; the classification is per capability, not per company.

$$ \text{MCP cost} \approx \sum_{\text{tools}} \text{schema tokens} + \text{server ops} \qquad \text{CLI cost} \approx \text{sandbox} + \text{governance gap} $$

## Diagram

```text
Capability (git / DB / internal API)
  audience? internal ----> CLI in sandbox (allowlists, scoped creds)
  audience? cross-team/customer/regulated -> MCP server
        (typed tools, least-privilege scopes, consent, audit)
  always: count schema tokens vs task context
```

## Worked example

Hypothetical worked example (illustrative only). A PM inventories ten agent capabilities. Git operations and log tailing stay CLI inside a sandbox with a command allowlist — internal, mature, zero schema cost. Refund issuance and customer-record lookup become MCP tools with scoped permissions and consent, because support leads and an external partner host must use them under audit. A database read starts as CLI for analysts, then graduates to MCP when a customer-facing agent needs it, at which point row-level scoping matters more than token cost. Loading all ten as MCP schemas would have consumed a large share of every session's context before the task began; the hybrid loads four schemas. Numbers are invented; per-capability classification on frequency, risk and audience is the method.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|

| MCP server | Typed, scoped, discoverable, consent/audit surface | Schema tokens; server to build/operate/secure | Cross-team, customer-facing, regulated actions |

| CLI in sandbox | Zero schema cost; mature tools/auth; fast to ship | Broad surface; text parsing; ambient credentials | Internal automation, power users, local work |

| Wrapped CLI as typed tool | Typed contract over a mature CLI; small surface | Wrapper is bespoke; no cross-host discovery | One host, needs structure without a server |

| Direct API function tool | Full control, typed, in-process | No reuse across hosts; you own everything | Single product, latency/control critical |

## Failure modes & traps

- Exposing every capability as MCP because it is fashionable, then watching schemas crowd out task context.

- Free-form bash with ambient credentials in a customer-facing agent — breadth without governance.

- Treating token cost as an engineering detail; it is a per-session product cost and quality tax.

- Building an MCP server nobody else will discover or reuse — distribution value never arrives.

- One company-wide rule instead of per-capability classification; risk and audience differ by tool.

## Interview follow-ups

**1. When does a CLI beat MCP?**

Internal audience, mature CLI the model knows, sandboxable risk, single host — schema and server costs buy nothing.

**2. When is MCP non-negotiable?**

Cross-host discovery, customer-facing or regulated actions needing scoped permissions, consent and audit.

**3. How do you control schema-token bloat?**

Fewer, composable tools; progressive disclosure/tool search; load toolsets per task; measure tokens per successful task.

**4. Is MCP more secure than CLI?**

Differently: MCP narrows the exposed surface but adds a trusted server; CLI inherits mature auth but broad reach. Sandbox + scopes decide, not the label.

**5. What would you measure after shipping?**

Tokens and cost per successful task, tool-error recovery rate, policy denials, and whether reuse across hosts actually happened.

## Mastery check

- Classify ten real capabilities MCP-vs-CLI with cost/security rationale.

- Estimate schema-token load per session for your current toolset.

- Write the sandbox policy (allowlists, credential scope) for CLI tools.

- State the trigger that would graduate a CLI capability to MCP.

## Sources

- Seed post, Hossein Hashemi, 2026-12-28 — https://lnkd.in/p/dBBcBPmF (exact wording unverified in public search; FDE/business-value framing is the poster's, not the course's)

- Addy Osmani, *Agent Engineer* course (personal open-source, Google ADK stack — not an Anthropic course) — https://addyosmani.com/agents/

- Addy Osmani, agent-engineer repo (Apache-2.0) — https://github.com/addyosmani/agent-engineer

- Addy Osmani (author page: MTS at Anthropic, Claude Code; ex-Google Cloud AI) — https://addyosmani.com/

- Comparator: Microsoft, *AI Agents for Beginners* (18 lessons) — https://github.com/microsoft/ai-agents-for-beginners

- Comparator: Hugging Face, *Context Course* — https://huggingface.co/learn/context-course/unit0/introduction.md
