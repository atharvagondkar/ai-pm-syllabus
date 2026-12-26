---
title: Model selection and bake-offs
group: Latest — Dec 2026 update
order: 316
---

# Model selection and bake-offs

Model selection is choosing among frontier proprietary models, open-weight models, and small or specialised models for a given product task; a bake-off is the structured evaluation that justifies the choice. The decision sits on a latency–cost–quality–reliability frontier, with additional axes PMs ignore at their peril: data residency and privacy terms, rate limits and capacity, licence constraints, tool-use competence, multilingual performance, and vendor viability. There is rarely one best model — there is a portfolio routed by task.

Model commoditisation moved value from owning intelligence to owning distribution, workflow, proprietary feedback, trust and unit economics. Inference is now a cost of goods sold that moves with token prices, cache hit rates, reasoning budgets and utilisation, so pricing, packaging and build-buy-partner choices must be made with arithmetic, not adjectives. The PM who can do cost-per-successful-task maths live, state the sensitivity that would flip the decision, and tie it to willingness to pay will beat the PM with a longer feature list.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Model selection and bake-offs flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Shortlist</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Golden-set</tspan><tspan x="240" dy="15">bake-off</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Cost + latency</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Contract + exit</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Model selection is a bake-off on your tasks, slices, reliability and economics — with an exit plan. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Leaderboards rank models; products need fitness for a workflow. A frontier model may reason beautifully and still be wrong for a high-volume classification step where a small fine-tuned model is faster, cheaper, more consistent and easier to govern. Conversely, saving money with a weak model on the one step that determines user trust is false economy. Bake-offs convert vendor claims into evidence on your tasks, your harness, your slices and your cost model.

Anchor on cost per successful outcome, not cost per token or per seat. Tokens are an input whose price falls; outcomes are what customers renew for. Every strategic choice here — model tier, caching, reasoning budget, build versus buy, pricing meter — should be traceable to its effect on successful outcomes per dollar and on the moat that remains when a competitor rents the same model next quarter.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Shortlisting

Public benchmarks, modality, context, deployment, data terms and price narrow the field. Document elimination reasons.

### Bake-off design

Same golden set, harness, prompts adapted fairly per model, repeated trials, slice reporting and blind grading where possible.

### Total cost comparison

Tokens, retries, verification, latency, engineering integration and migration cost. Cheapest token rarely means cheapest success.

### Vendor and data terms

Retention, training use, residency, subprocessors, SLA and roadmap dependence. Terms are selection criteria, not legal afterthoughts.

### Portability and exit

Abstraction layers, prompt portability, eval assets you own. Exit cost priced before signing, while leverage exists.

### Refresh cadence

Model landscape moves quarterly; schedule re-bake-offs and contract flexibility instead of permanent allegiance.

## 3. How it works, formally

Process: define tasks and slices (including high-risk and multilingual), assemble a private benchmark with golden labels, run candidates under production-like harness (same prompts adapted fairly, same tools, same step limits), multiple runs for reliability, and score:

```
score = quality + reliability(Pass^k) - lambda1*cost_per_success - lambda2*latency_p95
        subject to: safety/policy floors, data terms, capacity, licence
```

Evaluate failure style, not only scores: abstention versus fabrication, tool-argument errors, format compliance. Include total cost: tokens, retries, human review triggered, integration and migration effort, eval maintenance. Test operational properties: rate limits under peak, latency variance, uptime/SLA, version-pinning and deprecation policy, data retention/training terms. Open-weight options add hosting, quantisation, fine-tuning control and data sovereignty, at the cost of operating GPUs and safety tooling yourself. Specialised small models (classifiers, extractors, rerankers, domain fine-tunes) often dominate narrow steps. Re-run bake-offs on a cadence and on major releases; model rankings decay quickly, and routing tables should be versioned like code.

Decision hygiene prevents bake-off theatre. Pre-register tasks, metrics, slice floors and the decision rule before seeing results, so the winner is not chosen by whichever metric flatters a favourite. Blind human review where feasible, since brand expectations bias scoring. Include a "do nothing" incumbent baseline and a simple-rules baseline; occasionally the best model is no model for a deterministic step. Document the decision with evidence, trade-offs accepted and revisit triggers — new release, price change, volume threshold, quality drift — so future teams inherit reasoning, not folklore. Procurement should negotiate version pinning, deprecation notice, data terms and exit assistance while leverage exists, which is before signature.

The quantitative core can be written compactly:

$$
\text{Selection score} = \sum w_i \cdot \text{criterion}_i \quad \text{with hard gates on risk slices, terms and latency}
$$

Weighted scores organise debate; hard gates prevent a high average from compensating for a failed risk slice or unacceptable data term. Publish weights before results to avoid retrofitting the rubric to a favourite.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a document-processing product bake-off across three models on 800 real documents. Frontier model: extraction accuracy 93%, USD 0.21/doc, p95 9s. Mid model: 91%, USD 0.06/doc, p95 4s. Small fine-tuned open model: 90% on standard forms, 71% on messy scans, USD 0.015/doc self-hosted. Chosen architecture: small model for standard forms (70% of volume), mid model for messy scans, frontier only for low-confidence escalations (6%). Blended accuracy 92.4%, blended cost about USD 0.045/doc versus USD 0.21 all-frontier (hypothetical), with per-slice floors monitored. The bake-off's product was not a winner; it was a routing table.

Migration readiness should be scored as part of selection. Portable prompts, standard tool schemas, exportable evals and logs, and an abstraction layer over provider APIs determine how painful the next switch will be. Estimate switching cost explicitly and include it in total cost of ownership; a marginally better model that traps prompts, fine-tunes and data in proprietary formats may be the expensive choice over two years. Dual-running finalists in shadow mode before committing exposes latency, rate-limit and failure-style differences that offline bake-offs miss, at modest cost.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: Model A quality 87%, cost per success 1.02 dollars; Model B 85.5%, cost 0.41 dollars; Model C 88% but fails data-residency terms. With quality floor 85% on risk slices met by A and B, B wins for standard tiers and A serves premium or high-risk routing. C is eliminated by gate, not score. Portfolio routing often beats single-model selection.

## 5. Code and artefacts

```python
def bakeoff(models, golden, gates):
    results = {}
    for m in models:
        r = golden.evaluate(m, trials=4)      # reliability included
        r["gates_passed"] = gates.check(r)    # risk slice, terms, latency
        r["cost_per_success"] = r["total_cost"] / r["successes"]
        results[m.name] = r
    return rank(results, by="value", gated=True)
```

Repeated trials and gate checks inside the bake-off, not as follow-up questions. Keep prompts and harness versions recorded per model so results reproduce when vendors dispute them.

## 6. Options, comparisons and trade-offs

| Option | Quality ceiling | Cost/latency | Control/privacy | Operational burden |
|---|---|---|---|---|
| Frontier proprietary | Highest, broad | Highest | Vendor terms, retention questions | Low |
| Mid-tier proprietary | High for most tasks | Moderate | Vendor terms | Low |
| Open-weight self-hosted | High, tunable | Low at utilisation | Full data control | High: GPUs, safety, updates |
| Small specialised/fine-tuned | Narrow but excellent | Lowest, fastest | Full | Medium: training data, drift |
| Rules/deterministic | Exact within scope | Near zero | Full | Brittle outside scope |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Leaderboard selection:** public rank substituting for task fitness.
- **Unfair harness:** prompts tuned for one candidate, handicapping others — or vice versa.
- **Mean-only scoring:** high-risk or language slice failure hidden.
- **Ignoring terms:** training-use, retention, residency or licence surprises post-launch.
- **Capacity blindness:** rate limits and latency collapse at peak volume.
- **One-model dogma:** frontier everywhere (margin death) or small everywhere (trust death).

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Own selection criteria and weights, involve security and legal at shortlist stage, and negotiate exit and price-protection while alternatives are live. Re-run bake-offs on a cadence and after major model releases.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Golden-set quality by slice | Selection evidence | Risk-slice floors as hard gates |
| Cost per success and p95 latency | Economics | At production-like traffic mix |
| Terms compliance checklist | Eligibility | Residency, retention, training use |
| Migration effort estimate | Exit cost | Priced before signing |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: review cost per successful task, segment margins and routing or cache levers monthly with finance; re-run model bake-offs quarterly or on major releases; and revisit build-buy-partner records when their named triggers fire. Strategy in this market decays quarterly, so decisions need expiry dates and evidence refresh, not annual planning theatre.

Decision checklist for this topic:

- Verify golden-set quality by slice — selection evidence; enforce: risk-slice floors as hard gates.
- Verify cost per success and p95 latency — economics; enforce: at production-like traffic mix.
- Verify terms compliance checklist — eligibility; enforce: residency, retention, training use.
- Verify migration effort estimate — exit cost; enforce: priced before signing.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. New model claims big benchmark gains. Adoption path?**

Model answer: Shortlist, bake-off on golden set with reliability trials and cost, shadow traffic, canary with rollback. Speed comes from prepared eval assets, not skipped steps.

Follow-up to expect: What if it wins quality but doubles cost? Route by task value; portfolio beats wholesale switch.

**Q2. Single vendor or multi-model portfolio?**

Model answer: Portfolio where routing gains exceed complexity cost; single vendor where integration, terms and support simplicity dominate. Decide from bake-off and COGS data.

Follow-up to expect: Lock-in control? Owned evals, abstraction, contract exit terms.

### Rapid-fire follow-ups

**Q1. How do you run a model bake-off?** A: Private benchmark, production harness, multiple runs, slice floors, cost per success, latency, failure style, terms and capacity checks; pre-registered decision rule.

**Q2. Frontier vs open-weight?** A: Frontier for ceiling and speed to market; open-weight for data control, customisation and unit cost at volume, if we can operate it.

**Q3. When small specialised models?** A: Narrow, high-volume, well-labelled steps — classification, extraction, reranking — with escalation paths.

**Q4. How often re-evaluate?** A: On major releases, price/volume shifts, quality drift; scheduled quarterly review of routing.

**Q5. Vendor deprecates your model version?** A: Version pinning and notice in contract, portable prompts/evals, tested fallback model, migration runbook.

## 10. Practice problems with solutions

**Problem 1.** A: 90% quality, cost/success 2. B: 88%, cost 0.7. Task value 10. Choose?

Solution: Expected net A: $9-2=7$; B: $8.8-0.7=8.1$ per task. B, unless risk slices dictate A.

**Problem 2.** Model fails residency gate but wins quality. Options?

Solution: Eliminate, negotiate deployment variant, or scope to non-regulated workloads with clear boundaries.

**Problem 3.** Bake-off prompts tuned for incumbent only. Fairness fix?

Solution: Adapt prompts per model within a fixed budget and disclose adaptation effort.

## 11. Cheat sheet

- Decide on your tasks, harness, slices — not leaderboards.
- Score quality + Pass^k reliability − cost per success − latency, with safety floors.
- Portfolio routing beats one-model dogma.
- Check data terms, licence, rate limits, deprecation policy before signing.
- Pre-register the decision rule; document trade-offs and revisit triggers.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Shortlisting, Bake-off design, Total cost comparison, Vendor and data terms, Portability and exit, Refresh cadence); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Liang et al., Holistic Evaluation of Language Models (HELM): [https://arxiv.org/abs/2211.09110](https://arxiv.org/abs/2211.09110)
- Anthropic, Demystifying Evals for AI Agents: [https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- Zheng et al., Judging LLM-as-a-Judge: [https://arxiv.org/abs/2306.05685](https://arxiv.org/abs/2306.05685)
