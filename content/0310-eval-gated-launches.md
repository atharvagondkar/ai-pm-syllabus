---
title: Eval-gated launches
group: Latest — Dec 2026 update
order: 310
---

# Eval-gated launches

An eval-gated launch makes release conditional on measured quality thresholds rather than dates or demos: offline evals on golden sets, shadow mode on live traffic without user impact, canary rollout to a small percentage with online metrics, and pre-agreed rollback triggers. Regression suites run in CI so prompt, model, retrieval or policy changes cannot silently degrade quality. The gate is a contract agreed before results arrive — what must pass, on which slices, with what sample sizes, and who can override.

Evals became the core PM skill because model capability stopped being the bottleneck: measurement is. Anthropic's January 2026 eval guidance, the tau-bench reliability results and the LLM-as-judge literature all converge on one lesson — a single success rate on an easy set is marketing, while sliced, calibrated, repeated-trial measurement with known grader error is engineering. Every launch, pricing and autonomy decision in this syllabus ultimately rests on whether the measurement system can detect the change you care about at the slice where harm or value concentrates.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Eval-gated launches flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Eval suite</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Gate thresholds</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Canary / shadow</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Ship or</tspan><tspan x="550" dy="15">rollback</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Eval-gated launches convert quality evidence into ship, hold or rollback decisions with pre-agreed thresholds. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

AI changes are not like code changes: swapping a model or editing a prompt can improve average quality while breaking a critical slice, and nobody can eyeball ten thousand behaviours. Eval gates replace launch-day optimism with staged evidence. Each stage buys information at increasing realism and risk: offline is safe but artificial, shadow is real but consequence-free, canary is real with bounded blast radius. Skipping stages is borrowing confidence you have not earned.

Treat the eval as a measurement instrument with its own error bars. The task set defines the population, the rubric defines the construct, the grader adds noise and bias, and the sample size decides what change you can detect. Reporting a score without its slice sizes, grader agreement and version pins is like reporting revenue without currency or period: the number is not wrong, it is uninterpretable.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Capability vs regression suites

Capability evals probe frontier tasks at low pass rates; regression evals protect known-good behaviour near 100%. Anthropic's guidance separates them because they answer different questions.

### Gate thresholds

Floors on high-risk slices, ceilings on cost and latency, violation budgets. Thresholds set before results arrive, with owners for waivers.

### CI integration

Prompt, model, tool, skill and harness changes all trigger the suite. A change that bypasses evals is an unreviewed release.

### Shadow and canary

Production traffic without user impact, then phased exposure with automatic rollback triggers. Compare incumbent and candidate on identical traffic.

### Waiver discipline

Documented, time-boxed waivers with residual-risk owners. Undocumented waivers convert gates into theatre.

### Post-launch monitoring

Online metrics and drift detection continue the gate after launch; rollback criteria stay armed.

## 3. How it works, formally

Stage 1, offline gate: golden-set scores per slice (task, segment, risk tier) must meet thresholds and not regress beyond tolerance versus the current production version; cost/latency budgets included. Stage 2, shadow: new version processes mirrored live traffic, outputs logged and compared, no user exposure; measures distribution match, disagreement rate, latency under real load. Stage 3, canary: 1–5% of users, online metrics — task success, acceptance/edit/override rates, escalation, complaints, cost per success — with statistical guardrails and minimum sample sizes before promotion. Stage 4, progressive rollout with automatic rollback triggers.

Gate design specifics:

```
promote if: slice_quality >= threshold AND regression <= tolerance
            AND cost_per_success <= budget AND safety_violations == 0 (high-risk)
rollback if: error_rate or complaint_rate exceeds trigger for T minutes
```

Regression suites in CI run on every prompt/model/tool change; a failing suite blocks merge like a failing unit test. Include adversarial and policy cases, not only happy paths. Define override process in advance: who can waive a gate, with what written risk acceptance, because schedule pressure will test it. Feature flags decouple deployment from exposure and enable instant rollback without redeploy. Post-launch, production failures feed back into the golden set, closing the loop.

Sample-size honesty separates real gates from ritual. A canary of 200 users cannot detect a 2-point quality drop; compute required samples from baseline rates and the smallest regression worth catching, and let the canary run until it has power or accept a wider tolerance explicitly. Sequential monitoring with pre-set stopping rules prevents both premature promotion on lucky early data and endless canaries. Also gate the whole system, not just the model: retrieval index changes, tool schema updates, policy edits and judge changes all alter behaviour and belong behind the same regression suite. Version the full bundle — model, prompt, tools, index, policy — so rollback restores a known-good combination, not a guess.

The quantitative core can be written compactly:

$$
\text{Ship iff } \min_{\text{risk slices}} \text{quality} \ge \tau_q \;\wedge\; \text{cost/task} \le \tau_c \;\wedge\; p95 \le \tau_l
$$

Gates are conjunctions over slices, not averages: one failing high-risk slice blocks launch regardless of aggregate gains. Pre-register thresholds and sample sizes so results cannot be negotiated after the fact.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a support agent v2 scores +4 points offline overall but −6 on refund-policy cases, a high-risk slice. The gate blocks launch despite the headline gain. After a retrieval fix, offline passes; shadow mode on 100% mirrored traffic shows disagreement with v1 on 11% of cases, sampled review favouring v2, latency p95 within budget. Canary at 3% for four days: resolution rate +2.1 points, escalation flat, cost per resolution +6% within the 10% budget. Rollout proceeds to 25%, then 100%, with rollback trigger armed at complaint rate 1.5× baseline. Two weeks later a prompt tweak fails the CI regression suite on policy cases and is blocked before users see it — the gate working as designed.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: candidate improves overall quality 84% to 87% but finance groundedness falls 91% to 86% against a 90% floor, and cost per task rises 18% against a 10% ceiling. Correct decision: hold, fix groundedness, re-eval. Shipping on the average would trade a visible gain for concentrated harm in the slice regulators and enterprise buyers inspect first.

## 5. Code and artefacts

```yaml
launch_gate:
  suite: golden-v14 + regression-v9
  thresholds:
    overall_quality: ">= 0.85"
    finance_groundedness: ">= 0.90"   # risk slice floor
    policy_violations: "== 0"
    cost_per_success: "<= 1.10x incumbent"
    p95_latency_s: "<= 8"
  rollout: {shadow_days: 3, canary_pct: [1, 10, 50], auto_rollback: true}
  waiver: {requires: [pm, risk_owner], expires_days: 14}
```

Gates as versioned configuration reviewed in the launch meeting, with waiver expiry. Note policy violations as an equality-to-zero gate, not a rate to optimise. Attach gate evidence to the release record permanently.

## 6. Options, comparisons and trade-offs

| Stage | Realism | User risk | Catches | Misses |
|---|---|---|---|---|
| Offline golden set | Low-medium | None | Regressions, slice failures | Distribution shift |
| Shadow mode | High | None | Real-traffic disagreement, latency | User reaction, outcomes |
| Canary 1–5% | Full | Bounded | Online metrics, complaints | Rare-event failures |
| Full launch + monitoring | Full | Full | Everything, late | Prevention |
| A/B test | Full | Half exposed | Causal lift | Safety absolutes |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Gate theatre:** thresholds set after seeing results, or waived routinely under deadline pressure.
- **Mean-only gates:** overall pass hiding high-risk slice regression.
- **Underpowered canary:** tiny sample, promotion on noise.
- **No rollback plan:** triggers undefined, flags missing, rollback untested.
- **CI suite rot:** regression cases stale or leaked into prompts, always green.
- **Shadow without review:** disagreement logged, never sampled or judged.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Negotiate thresholds with risk and engineering before building, publish gate results with launches, and defend holds when averages look attractive. Your credibility compounds every time a gate prevents a visible incident.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Gate pass/hold rate and waiver count | Gate integrity | Frequent waivers mean thresholds or quality are wrong |
| Canary delta vs incumbent | Real-traffic evidence | Automatic rollback on trigger breach |
| Regression suite pass rate | Known-good protection | Near 100% expected; investigate every failure |
| Time from candidate to decision | Release velocity | Speed from automation, not skipped gates |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: refresh a rotating slice of the golden set from production monthly while keeping a frozen core, recalibrate judges against fresh human labels, audit grader agreement per dimension and publish an eval card with every release. Measurement systems drift like products do; without scheduled recalibration, gates quietly stop meaning what the launch review thinks they mean.

Decision checklist for this topic:

- Verify gate pass/hold rate and waiver count — gate integrity; enforce: frequent waivers mean thresholds or quality are wrong.
- Verify canary delta vs incumbent — real-traffic evidence; enforce: automatic rollback on trigger breach.
- Verify regression suite pass rate — known-good protection; enforce: near 100% expected; investigate every failure.
- Verify time from candidate to decision — release velocity; enforce: speed from automation, not skipped gates.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Exec pressure to ship despite a failing risk slice. Response?**

Model answer: Show the slice, the harm concentration, the pre-agreed threshold and the waiver path with named residual-risk owner and expiry. Offer scoped launch excluding the failing slice if architecture allows.

Follow-up to expect: If overruled? Record decision and owner, arm rollback, increase monitoring on that slice.

**Q2. How do gates avoid slowing every release?**

Model answer: Tier by risk: fast regression suite in CI for all changes, deep capability and human eval for model or autonomy changes, shadow/canary automation. Speed comes from automation and tiering, not exemption.

Follow-up to expect: What never tiers down? Policy-violation and permission tests.

### Rapid-fire follow-ups

**Q1. Design a launch process for a new agent version.** A: Offline slice gates, shadow comparison, powered canary with online guardrails, progressive rollout, automatic rollback, CI regression suite.

**Q2. Overall +4, one critical slice −6. Ship?** A: No. High-risk slices have absolute floors; fix or scope-exclude that slice with routing to the old version/human.

**Q3. How big a canary?** A: Sized from baseline rates and minimum detectable regression; run until powered, with pre-set stopping rules.

**Q4. Who can override a gate?** A: Named owner with written risk acceptance and expiry; overrides logged and reviewed.

**Q5. What runs in CI?** A: Golden-set regression, policy/adversarial cases, cost/latency checks on every model/prompt/tool/index change.

## 10. Practice problems with solutions

**Problem 1.** Overall up 3, risk slice down 4 below floor. Decision?

Solution: Hold or scoped launch excluding the slice; averages do not override floors.

**Problem 2.** Regression suite at 97% with failures in old behaviour. Ship?

Solution: Investigate: regression failures are broken promises. Fix or explicitly retire the behaviour with comms.

**Problem 3.** Waiver requested for third consecutive release. Signal?

Solution: Threshold, quality or resourcing is wrong; escalate as a systemic issue, not another waiver.

## 11. Cheat sheet

- Offline → shadow → canary → progressive rollout, each stage gated.
- Slice floors for high-risk categories; means do not override them.
- Power the canary; pre-agree thresholds, triggers, override owner.
- Regression suite in CI blocks merges like failing tests.
- Flags + tested rollback; production failures refresh the golden set.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Capability vs regression suites, Gate thresholds, CI integration, Shadow and canary, Waiver discipline, Post-launch monitoring); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Anthropic, Demystifying Evals for AI Agents: [https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- Google, Site Reliability Engineering (canarying releases): [https://sre.google/sre-book/release-engineering/](https://sre.google/sre-book/release-engineering/)
- Yao et al., tau-bench: [https://arxiv.org/abs/2406.12045](https://arxiv.org/abs/2406.12045)
