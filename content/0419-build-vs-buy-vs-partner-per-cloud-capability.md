---
title: Build vs buy vs partner per cloud capability
group: Latest — Dec 2026 update
order: 419
---

# Build vs buy vs partner per cloud capability

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Build versus buy versus partner is the per-layer decision of whether a capability should be developed in-house, purchased from a cloud or vendor platform, or obtained through a partner whose product embeds in yours. For AI systems the layers include foundation models, agent runtime, memory and state, retrieval, evaluations, observability, gateway and policy, and identity. The decision is rarely uniform across the stack: differentiation argues for building, commodity maturity argues for buying, and ecosystem access argues for partnering. The PM owns the portfolio of these choices and its combined effect on speed, margin and lock-in.

## 2. Intuition
A restaurant does not raise its own cattle, but it guards its recipes. Similarly, an AI product should build the layers customers would miss if they vanished — proprietary data, workflow logic, eval sets tuned to the domain — and rent everything that is rapidly commoditising. The trap is symmetrical: building a commodity agent runtime burns a year to reach parity, while buying the layer that contains your differentiation hands your margin and roadmap to a supplier who may become a competitor. Each layer deserves its own verdict with an exit option, revisited as the market moves.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Build | Differentiating capability, data advantage, control requirements justify ownership cost. | See failure table in section 9 |
| Buy | Commodity capability, speed, vendor-maintained compliance; integration and exit costs counted. | See failure table in section 9 |
| Partner | Capability plus channel/ecosystem access; revenue share and roadmap dependence priced. | See failure table in section 9 |

### 3.1 Build
Differentiating capability, data advantage, control requirements justify ownership cost. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Buy
Commodity capability, speed, vendor-maintained compliance; integration and exit costs counted. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Partner
Capability plus channel/ecosystem access; revenue share and roadmap dependence priced. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Build vs buy vs partner per cloud capability diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Build</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Buy</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Partner</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Score each layer on five criteria: differentiation (does it win deals?), maturity of buy options, speed to market, total cost of ownership including maintenance, and lock-in or exit cost. Build when differentiation is high and the capability compounds with your data. Buy when the capability is standardised, compliance-heavy or moving faster than your team can track — identity, audit, basic observability. Partner when distribution or ecosystem access matters, such as marketplace listings or integration partners.

```
build_TCO  = build_cost + annual_maintenance x years + opportunity_cost_of_delay
buy_TCO    = licence_or_usage_fees x years + integration_cost + exit_cost x P(exit)
build only if differentiation_value + control_value > build_TCO - buy_TCO
```

Revisit annually: yesterday's build becomes today's commodity (vector search followed this path), and yesterday's buy can become a strategic dependency. Track build/buy TCO variance, time-to-market per layer, differentiation retained — measured by win/loss reasons — and percentage of stack with tested exit. Defending a build decision requires evidence customers pay for the difference.

## 6. Deep mechanism: what experts actually manage
Build-buy-partner per capability, not per platform: identity, observability, evals, retrieval, guardrails, agent runtime and model access each get their own decision with criteria — differentiation, data advantage, time-to-market, compliance burden, total cost including integration/exit, and team capacity. Buying commodity layers accelerates the differentiating layer; building commodity layers is how AI roadmaps die. Partnering adds distribution or ecosystem access (cloud marketplaces, SI channels, data providers) with margin share and roadmap dependence. Revisit decisions on a cadence: yesterday's differentiator commoditises, yesterday's vendor feature becomes table stakes, and switching costs evolve.

Cloud platform decisions are estate, identity, data-gravity and contract decisions wearing technical clothes. Model quality differences between hyperscalers are usually smaller than differences in security boundary fit, regional availability, procurement path and exit cost. Names and packaging churn annually — fact-check against primary documentation at decision time, date every claim in customer-facing material, and architect for portability where leverage matters. Price the whole system per successful task, including platform meters, support and capacity risk.

## 7. Formal model (KaTeX)
$$
\text{Decision score}= \sum_i w_i s_i,\ i\in\{\text{differentiation, speed, cost, control, risk}\}
$$

Score per capability with explicit weights; revisit annually or when a vendor ships your roadmap item.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: your team debates building an agent runtime versus using a hyperscaler's managed runtime. Building takes two engineers six months (roughly USD 180,000 loaded) plus ongoing maintenance, delays launch by a quarter, and produces parity features. Buying costs USD 4,000/month at current scale and launches in six weeks. The differentiation test fails: customers buy your domain workflow and eval quality, not your runtime. You buy the runtime, build the domain eval harness and tool contracts portably, and revisit if runtime fees exceed 15% of revenue or a customer segment demands self-hosting. The saved quarter goes into the layer that actually wins deals.

Partner decisions need the same rigour as build decisions: evaluate the partner's roadmap stability, support quality, data-handling terms and what happens to customers if the partnership ends. Revenue-share and marketplace fees belong in the TCO, as does the cost of keeping integration current through partner API changes. A partner that accelerates this quarter's launch but blocks next year's deployment model is expensive at any discount.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical capability review: build eval harness and domain retrieval (differentiation, data advantage); buy observability platform and identity (commodity, compliance-heavy); partner with cloud marketplaces for distribution and an SI for regulated-industry implementation. Savings versus build-everything: two quarters of platform engineering redirected to domain quality, where eval scores differentiate in deals. One reversal: guardrails initially bought, later built after vendor latency and false-positive rates hurt a key segment — decision revisited with data, not pride.

## 9. Comparisons, trade-offs and failure modes
| Layer | Typical verdict | Rationale |
| --- | --- | --- |
| Foundation models | Buy / route across vendors | Frontier moves faster than in-house training |
| Domain evals & golden sets | Build | Encodes customer value, compounds |
| Agent runtime | Buy initially, revisit at scale | Commodity orchestration, speed matters |
| Memory/state | Buy with export rights | Convenience vs lock-in balance |
| Identity, audit, policy | Buy | Compliance maturity, deal gating |
| Workflow logic & tools | Build | The product customers pay for |
| Observability | Buy, own the data export | Mature tooling, avoid portal captivity |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Building commodity layers | **Building commodity layers:** a year spent reaching parity on runtime or vector search while competitors ship domain value. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Buying the differentiation | **Buying the differentiation:** outsourcing the eval set or workflow logic that constitutes the moat. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Ignoring maintenance | **Ignoring maintenance:** build cost quoted without years of patching, scaling and on-call. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Partner without exit | **Partner without exit:** integration partner whose roadmap or pricing can strand your customers. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Set-and-forget | **Set-and-forget:** decisions never revisited as buy options mature or fees scale with revenue. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Building commodity layers:** a year spent reaching parity on runtime or vector search while competitors ship domain value.
- **Buying the differentiation:** outsourcing the eval set or workflow logic that constitutes the moat.
- **Ignoring maintenance:** build cost quoted without years of patching, scaling and on-call.
- **Partner without exit:** integration partner whose roadmap or pricing can strand your customers.
- **Set-and-forget:** decisions never revisited as buy options mature or fees scale with revenue.

## 10. Decision table

| Situation | Expert move | Trap avoided |
|---|---|---|
| Customer estate on one cloud | Default to that cloud unless eval/regulatory gap is decisive | Fighting identity/networking gravity |
| Vendor discount for long commit | Price exit cost and portability clauses into the deal | Discount bought with dependence |
| Regional/regulatory constraint | Verify processing residency and support-access paths | Residency claim failing legal review |
| Platform rebrand/GA change | Re-verify names, scope and pricing in primary docs; update artefacts | Questionnaires answered with stale facts |

## 11. Code / artefact

```python
# Score platforms on estate-first criteria; weights agreed before demos
CRITERIA = ["estate_fit", "identity_governance", "model_eval_on_own_tasks",
            "agent_runtime", "data_residency", "unit_cost", "exit_portability"]

def score_platforms(candidates, weights):
    assert abs(sum(weights.values()) - 1.0) < 1e-9
    ranking = []
    for name, scores in candidates.items():
        total = sum(weights[c] * scores[c] for c in CRITERIA)
        ranking.append((name, round(total, 3), scores))
    return sorted(ranking, key=lambda x: -x[1])

# Re-run at renewal or after major platform changes; archive dated evidence.
```

Treat this as a specification sketch: adapt names to your stack, but keep the invariants — slice-level reporting, version attribution, explicit gates and cost accounting are not optional extras.

## 12. PM decisions and metrics

| Metric | Why it matters | Review cadence |
|---|---|---|
| capability decision log currency | Directly tied to build and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| build maintenance burden | Directly tied to buy and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| vendor cost vs build estimate | Directly tied to partner and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| time-to-market delta | Directly tied to build and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| partner-sourced revenue share | Directly tied to buy and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Defend building your own agent runtime versus using a managed one.** A: Only if runtime behaviour wins deals, customers require self-hosting, or fees at scale exceed build-plus-maintenance TCO — with numbers for each and an exit comparison.

**Q: How do you decide per layer?** A: Score differentiation, buy-option maturity, speed, TCO including maintenance, and exit cost; build where value compounds, buy commodity, partner for distribution.

**Q: When does buy become dangerous?** A: When fees scale faster than revenue, the vendor enters your market, or export rights are absent; monitor fee-to-revenue ratio.

**Q: What do you never outsource?** A: The golden eval set, customer outcome data and domain workflow logic — the assets that make the product worth buying.

**Q: How do you compare hyperscaler AI platforms?** A: Estate/identity fit, model evals on own tasks, agent runtime maturity, residency, fully loaded unit cost and exit — weighted before demos, evidenced from primary docs.

**Q: What is your lock-in mitigation?** A: Portable agent code, standard protocols, owned prompts/evals, export-tested data/memory/traces, contractual egress/portability terms, rehearsed exit.

**Q: When is multi-cloud worth its tax?** A: When customer estate, regulation or capacity risk demands it and revenue covers duplicated operations; otherwise deliberate single-cloud with exit plan.

Follow-up discipline: expect the interviewer to change one variable — volume x10, stakes regulated, latency halved, budget cut — and re-run your arithmetic live. Practise stating assumptions first, then numbers, then the decision and its reversal trigger.

## 14. Practice problems with solutions
**Problem 1.** Provisioned throughput at 60% of on-demand price; expected utilisation 45%. Buy?

**Solution.** No: break-even utilisation is 60%. At 45% provisioned costs more per unit than on-demand.

**Problem 2.** Discount 20% for 3-year commit; exit cost estimated USD 150,000; annual spend USD 400,000. Evaluate.

**Solution.** Headline saving USD 240,000 over term versus exit exposure and lost flexibility. Negotiate portability/termination terms; risk-adjust before signing.

**Problem 3.** Security review asks where inference processing occurs. Answer standard?

**Solution.** Named regions for processing and rest, deployment type, subprocessor list, support-access controls and retention — evidenced, dated, from primary docs.

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for build vs buy vs partner per cloud capability and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Decide per layer: models, runtime, memory, evals, observability, gateway, identity.
- Build differentiation, buy commodity, partner for distribution.
- build_TCO includes maintenance and delay; buy_TCO includes exit probability.
- Revisit annually; commodities and dependencies both move.
- Own golden sets, outcome data and workflow logic always.
- Split the bundle: Build; Buy; Partner — own and measure each separately.
- Gate on slices and lower confidence bounds, not aggregates and point estimates.
- Quote cost per successful outcome at a latency/quality SLO, never raw attempt cost.

## 16. Mastery check
- Explain each sub-concept in section 3 without notes, with one failure example each.
- Reproduce the section 8.2 arithmetic with different inputs and state the sensitivity.
- Name the metric that would first reveal each failure in section 9, and its owner.
- State the expand/iterate/stop rule you would pre-commit for a pilot of this capability.

## Sources
- AWS, Amazon Bedrock AgentCore overview — https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html (primary; verify current services, GA status and pricing).
- Google Cloud, Google Cloud Next 2026 wrap-up — https://cloud.google.com/blog/topics/google-cloud-next/google-cloud-next-2026-wrap-up (primary; Gemini Enterprise Agent Platform as evolution of Vertex AI, ADK).
- Microsoft Learn, What is Microsoft Foundry? — https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry (primary; Foundry resource model, Azure OpenAI upgrade path, model catalogue).
- Regulatory/certification primary sources at use time: SOC 2 / ISO 27001 scope statements, HIPAA, GDPR and India DPDP texts, and each cloud's trust centre.
- Hypothetical examples in this page are illustrative arithmetic, not reported customer results.
