---
title: 'Harness convergence: what coding agents are standardising, what still differentiates, and build-vs-borrow'
group: Latest — Dec 2026 update
order: 483
---
# Harness convergence: what coding agents are standardising, what still differentiates, and build-vs-borrow

> L7. Agent harness, context & memory deep dive (2026)

## Definition

Harness convergence is the observed tendency of independent coding-agent products — Claude Code, Codex, Gemini CLI, OpenCode and others — to arrive at the same runtime anatomy: their own agent loop rather than a framework's, file-search tools (ripgrep/glob) instead of vector-database code search, Markdown instruction files, SKILL.md-style skills, MCP for tool integration, hooks for lifecycle enforcement, and hard rules migrating out of prompts into enforced settings. Sairam Sundaresan's post reports an 11-agent source study with exactly these findings (skills in 9 of 11, MCP in 8 of 11, Codex borrowing Claude Code's hooks vocabulary); those counts are LinkedIn-reported and should be verified against the primary paper before being cited as fact, but the direction matches what any practitioner sees across the tools. For a PM, convergence is a strategy input: whatever has converged is table stakes you must match or interoperate with, and differentiation moves to the layers that have not converged — model quality, context economics, permission/sandbox design, evals, distribution and trust.

> Evidence note: built from public LinkedIn posts paraphrased 2026-12-29; post/study claims are author-reported, vendor defaults change fast — re-verify against primary docs.

## Intuition

Convergence happens where the problem is forced. A coding agent must search a repo fast and exactly, so grep-like tools beat embedding indexes that go stale and miss exact symbols. It must be steerable by the team that owns the repo, so a Markdown file in the repo wins over a settings UI. It must connect to tools the vendor does not control, so a protocol (MCP) beats bespoke integrations. Rules that must never break migrate from prose into settings and hooks, independently in every product. What does not converge is where vendors genuinely disagree or where the moat lives: how much autonomy to grant by default, how context is compacted, how sub-agents are orchestrated, what the eval harness proves, and how the product is priced and distributed. The PM skill is reading a competitor's release and sorting each feature into 'converging — match or interoperate', 'differentiating — decide whether to contest', and 'noise — ignore'.

## How it works / Formal framework

- **Map the converged layer.** Own loop, exact file search, Markdown instructions, skills, MCP, hooks, settings-enforced rules, sub-agent delegation, session persistence. Treat absence of any of these as a parity gap with a date, not a philosophy.
- **Interoperate where users bring assets.** Skills, instruction files and MCP servers are user-owned assets; supporting the common formats imports the ecosystem's work into your product. Proprietary formats for converged layers tax adoption for no moat.
- **Contest the unconverged layers deliberately.** Sandbox/approval defaults, context compaction quality, verification depth (tests, diagnostics, review), cost per successful task, enterprise governance and audit. Pick two to be famous for; matching everything is matching nothing.
- **Borrow the loop, own the evidence.** Frameworks and SDKs (LangGraph, agent SDKs) are legitimate for prototypes, but production coding agents converged on owning their loop because control flow is where reliability lives. Borrow commodity plumbing; own evals, traces and the failure taxonomy.
- **Watch rule migration as a signal.** When a competitor moves a behaviour from prompt to settings/hooks, they have learned it breaks. Their changelog is a free failure-mode database; mine it before your users teach you the same lesson.

The quantitative spine of the decision is:

$$\text{parity cost}=\sum_{\text{converged features}}\text{build or interoperate}\qquad\text{moat}=\frac{\text{measured outcome gap}}{\text{time for competitors to copy}}$$

Budget parity work as a fixed tax and judge differentiation by how long a measured gap (success rate, cost per task, trust) survives copying — not by feature novelty. A feature competitors copy in a release cycle was never a moat, however it demoed.

## Diagram

```text
Converged layer: loop, search, skills, MCP, hooks
        |
        v
Interoperate: user assets import cleanly
        |
        v
Contested layer: sandbox, context, verification, cost
        |
        v
Evidence: evals + traces prove the gap
        |
        v
Roadmap: parity tax vs moat investment
```

## Worked example

Hypothetical worked example (illustrative numbers only). A team building a coding agent for regulated industries audits four incumbents against the converged-layer map. They already match on loop, search and MCP; they lack hooks and skills support, which enterprise evaluators now list as checklist items — parity gaps, estimated at three engineer-weeks each including docs. Their claimed differentiator is governance: managed policy that repo config cannot widen, plus audit reconstruction of any run. In a bake-off on 60 representative tasks (hypothetical), task success is within 2 points of the best incumbent, but their policy layer blocks 11 of 12 red-team widening attempts versus 4 of 12 for a prompt-and-settings baseline. The roadmap decision: fund the two parity gaps immediately (they block deals), keep governance as the contested layer, and explicitly not build a proprietary skills format even though it was on the roadmap — convergence says the ecosystem's format is the asset. The kill criterion is also stated: if incumbents ship managed policy with equal red-team results, the moat claim expires and pricing must change.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Match everything (fast follower) | No parity gaps, credible in checklists | No reason to switch; always a release behind | Distribution-led plays |
| Interoperate + contest two layers | Ecosystem assets import; clear wedge | Requires choosing what not to build | Most challenger products |
| Proprietary stack end-to-end | Full control, coherent UX | Users' skills/configs stranded; adoption tax | Closed ecosystems with distribution power |
| Framework/SDK-based agent | Fastest prototype | Loop and state owned by someone else; reliability ceiling | Prototypes and internal tools |

## Failure modes & traps

- Citing the 11-agent study's counts as verified fact. They are LinkedIn-reported in the source post; verify the primary paper before putting numbers in a strategy doc.
- Treating convergence as permission to stop differentiating — parity is the entry ticket, not the product.
- Inventing proprietary formats for converged layers (skills, instructions) and calling the adoption tax a moat.
- Confusing framework adoption with harness ownership: if you cannot inspect state, pause, resume and replay, you borrowed the reliability layer too.
- Copying a competitor's autonomy default without their sandbox and eval maturity — defaults are a system, not a toggle.

## Interview follow-ups

**1. Claude Code, Codex and OpenCode run the same loop. Where do they actually differ?**
Sort by layer: converged anatomy (loop, search, skills, MCP, hooks) vs contested choices (sandbox/approval defaults, context handling, verification, cost, governance). Name which differences are measured outcomes and which are vocabulary.

**2. What would you standardise vs keep proprietary building a competitor?**
Standardise/interoperate on user assets (skills, instructions, MCP); keep proprietary the layers carrying measured gaps (policy, evals, context economics) — and state the evidence that would expire each proprietary claim.

**3. When do you write your own agent loop instead of adopting an SDK?**
When control flow, state inspection, pause/resume and failure localisation become the reliability bottleneck — the point every production coding agent in the study reportedly reached. Prototype on the SDK; own the loop before enterprise promises.

**4. How do you price parity work in roadmap planning?**
As a tax with deal-blocking dates: checklist features evaluators require get funded first, sized honestly, and never marketed as differentiation.

**5. What is your evidence that a differentiator is real?**
A bake-off on representative tasks with red-team cases, cost per successful task, and a copy-time estimate — refreshed when competitors ship, not once at launch.

## Mastery check

- Produce a converged/contested map for three coding agents from primary docs, not posts.
- Decide build-vs-borrow per layer with parity cost and moat half-life stated.
- Verify or retire the 11-agent study counts against the primary source before citing them.
- Name two layers you would contest and the metric that proves the gap.

## Sources

- Sairam Sundaresan, harness engineering / 11-agent anatomy (counts LinkedIn-reported, verify primary) — https://www.linkedin.com/posts/sairam-sundaresan_harness-engineering-activity-7532764106186117120-82wx
- Prasad Rao, six-component harness with Claude Code and Codex CLI as exemplars — https://www.linkedin.com/posts/kprasadrao_agenticai-aiagents-aiengineering-activity-7535715257445437440-JJrV
- Sarveshwaran Rajagopal, seed post: six harness components (context, tools, environment, permissions, sub-agents, execution loop) — https://lnkd.in/p/dPgjRdrr
- Creator posts above are starting points, not authority: re-verify fast-changing vendor, protocol and pricing claims against primary documentation, and treat reported numbers as author claims until replicated.
