---
title: 'FDPM portfolio proof: the evidence pack behind a forward-deployed story — pilot metrics, eval gates, adoption and honest limits'
group: Latest — Dec 2026 update
order: 530
---

# FDPM portfolio proof: the evidence pack behind a forward-deployed story — pilot metrics, eval gates, adoption and honest limits

> Forward deployed engineering · genuine-gap sweep 2026-12-31

## Definition

**The single PM-altitude gap from this seed is not another FDE topic; it is how a forward deployed product manager proves delivery. This lesson defines the evidence pack — problem, baseline, pilot design, eval gate, adoption, outcome, limits — that turns deployment anecdotes into inspectable product proof.**

> Evidence note: Seed @appliedai.tech (Rupesh Yadav) https://www.instagram.com/p/DhAm4HEDFuT/ — 72 topics / 6 projects is the author claim as briefed; individual seed titles were not in the workspace, so nothing is copied or re-listed and section-level dedupe governs. FDE discovery/scoping/adoption/handover/agents/MCP/evals/RAG/cloud/system-design are saturated (Eng 0438-0455, PM 0420-0437, Interview 0065-0128, 10+10+3 cases) and are cross-linked, not re-taught. Salary, primary postings checked Dec 2026 only: Anthropic US FDE lists $280,000-$320,000 annual salary (NYC/SF/Seattle) and London £225,000-£255,000 — posted annual salary, NOT stated as base+equity or total comp on the primary page, not an offer or market rate, currencies not directly comparable; OpenAI Seattle FDE variant $185k-$300k + equity (variant-specific); Palantir FDSE estimate $135k-$200k/yr excluding sign-on/benefits/long-term incentives, hires incl. new grads vs Anthropic 4+ yrs / OpenAI 5+ yrs floors — do not rank bands across level/city/currency. Creator salary/growth claims (60-70 LPA, 65 LPA-1.8Cr, $500K-$1M, 800%/1000% listings) are unverified author claims, never repeated as fact. Interview round names decomposition/learning/re-engineering are candidate-reported, not official Palantir/OpenAI/Anthropic loops; OpenAI publishes a general loop (skills assessment, 4-6h finals, formats vary), Anthropic publishes candidate AI-usage guidance (no AI in live interviews/take-homes unless stated). Travel is real: Anthropic US ~25%, London 25-50%, OpenAI example up to 50%. 90-day/six-15-day-block and Brij 8-step templates are copy clusters — burned, not reused. No comment-keyword/DM promise.

## Why proof, not narrative

FDPM interviews probe whether you owned outcomes inside a customer's constraints or merely attended them. An evidence pack answers with artefacts: discovery notes, scoping decision with what was cut, success metrics defined before the pilot, eval-gate results, adoption data, expansion or honest stop decision, and the field-to-roadmap feedback you sent product.

## The pack, section by section

Problem and baseline with method; customer constraints (data, security, politics, timeline); pilot scope and explicit non-goals; eval gate criteria and results including failures; adoption funnel and champion story; business outcome versus baseline with sample sizes; bespoke-versus-generalisable judgement; what you would do differently. Label simulated or anonymised material as such; never invent a customer or a metric.

## Salary and role honesty

Primary postings checked Dec 2026: Anthropic US FDE $280,000-$320,000 annual salary, London £225,000-£255,000 — posted annual salary, not stated base+equity or total comp; OpenAI Seattle variant $185k-$300k plus equity; Palantir FDSE $135k-$200k estimate excluding sign-on/benefits/long-term incentives, different level mix. Creator salary claims are unverified. A PM who quotes bands without level, city and currency caveats signals exactly the carelessness the role punishes.

## Using the pack in interviews

Each section maps to a probe: scoping pushback, eval-gate discipline, adoption diagnosis, saying no to a paying customer, expansion judgement. Prepare the 2-minute, 10-minute and deep-dive versions; bring numbers with method or do not bring numbers.

## Diagram

```text
Customer constraint -> scoped build -> eval gate -> constrained deploy -> adoption/handover
        ^                  |               |                |                    |
        +---- discovery ---+--- idempotent, audited, tenant-safe ---+--- proof pack
Coding bar underneath: timed DSA + live debugging + concurrency + review/API judgement
```

## Worked example and maths

Worked example (labelled practice): pilot pack for a support copilot — baseline handle time, 4-week pilot scope with non-goals, eval gate at stated acceptance threshold, adoption 62% of pilot group weekly, outcome table with n, stop/expand recommendation with reasons. Simulated data labelled simulated.

$$\text{proof}=\text{baseline}\rightarrow\text{pilot}\rightarrow\text{eval gate}\rightarrow\text{adoption}\rightarrow\text{outcome},\ \text{each with method}$$

## Decision table

| Situation | Do | Refuse |
|---|---|---|
| Topic already saturated in corpus | Cross-link the dedicated FDE block | Re-teach discovery/agents/RAG/cloud |
| Salary figure quoted | Primary posting, level/city/currency caveats | Creator hype bands |
| Interview format claimed | Label candidate-reported vs official | Promise exact round lists |
| Portfolio proof | Shipped, evaluated, constrained, inspectable | Demo-only or invented client |
| Customer code | Minimal fix, regression proof, handover | Rewrite by stealth |

## Traps

- Anecdotes with no baseline, gate or adoption data
- Invented customers or metrics
- Salary bands quoted without level/city/currency caveats
- Bespoke work presented as platform strategy with no generalisation judgement
- Hiding the stop decision when the honest answer was stop

## Practice

Build one evidence pack from real or honestly-simulated work; rehearse the three lengths aloud.

Cross-links: [FDPM role](0420-fdpm-role-definition-vs-core-pm-fde-solutions-engineering-customer-success-profe.html) · [pilot scoping/eval gates](0423-scoping-pilots-success-metrics-launch-criteria-eval-gates.html) · [proving value](0424-proving-value-in-production-from-demo-to-tangible-business-outcome.html) · [adoption](0427-adoption-change-management-champions-training-workflow-redesign.html)

## Sources

- [Anthropic FDE US (Greenhouse, primary)](https://job-boards.greenhouse.io/anthropic/jobs/5302966008)
- [Anthropic FDE London (Greenhouse, primary)](https://job-boards.greenhouse.io/anthropic/jobs/5423029008)
- [Anthropic candidate AI-usage guidance](https://www.anthropic.com/candidate-ai-guidance)
- [OpenAI FDE Seattle (primary, variant-specific)](https://openai.com/careers/forward-deployed-engineer-(fde)-seattle-seattle/)
- [OpenAI interview guide (general, not FDE-specific)](https://openai.com/interview-guide/.)
- [Palantir careers Echo/Delta/Dev (primary)](https://www.palantir.com/careers)
- [Palantir phone interview (primary)](https://www.palantir.com/careers/getting-hired/the-phone-interview/)
- [Palantir navigating open-ended questions (primary)](https://www.palantir.com/careers/getting-hired/navigating-open-ended-questions/)
- [MCP official intro](https://modelcontextprotocol.io/docs/2025-06-18/getting-started/intro)
- [Seed post (provenance only, author claim)](https://www.instagram.com/p/DhAm4HEDFuT/)
