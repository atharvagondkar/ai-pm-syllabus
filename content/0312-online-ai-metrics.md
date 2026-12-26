---
title: Online AI metrics
group: Latest — Dec 2026 update
order: 312
---

# Online AI metrics

Online AI metrics measure a live AI product's real-world performance: task success, acceptance, edit, override and escalation rates, containment, repeat contact, CSAT, and business-outcome attribution. They complement offline evals, which cannot capture distribution shift, user behaviour, or downstream consequences. The craft is choosing metrics that resist gaming — a containment number that rises when users give up is worse than no metric — and pairing every efficiency metric with a quality or outcome guardrail.

Evals became the core PM skill because model capability stopped being the bottleneck: measurement is. Anthropic's January 2026 eval guidance, the tau-bench reliability results and the LLM-as-judge literature all converge on one lesson — a single success rate on an easy set is marketing, while sliced, calibrated, repeated-trial measurement with known grader error is engineering. Every launch, pricing and autonomy decision in this syllabus ultimately rests on whether the measurement system can detect the change you care about at the slice where harm or value concentrates.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Online AI metrics flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Instrument</tspan><tspan x="85" dy="15">signals</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Slice metrics</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Experiment</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Improve loop</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: Online AI metrics measure real outcomes under real distribution — with biases that must be understood, not ignored. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Offline evals ask "can it do the task in the lab?" Online metrics ask "did it help, for whom, at what cost, and did the problem stay solved?" Users vote with edits, overrides, escalations and silence. Each signal is ambiguous alone: high acceptance may mean excellence or rubber-stamping; low escalation may mean resolution or a hidden escape hatch. Triangulate several imperfect signals and anchor on outcomes that are expensive to fake, like repeat contact and verified task completion.

Treat the eval as a measurement instrument with its own error bars. The task set defines the population, the rubric defines the construct, the grader adds noise and bias, and the sample size decides what change you can detect. Reporting a score without its slice sizes, grader agreement and version pins is like reporting revenue without currency or period: the number is not wrong, it is uninterpretable.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Task success proxies

Acceptance, completion, resolution and downstream business outcomes, validated against human-labelled samples so proxies do not drift from truth.

### Edit and override rates

How much users change AI output measures quality with effort bias: heavy edits signal failure, zero edits may signal rubber-stamping.

### Escalation and abstention

Handoff to humans and refusal rates by slice; rising escalation can mean worse quality or better caution — pair with outcome data.

### Satisfaction signals

CSAT, thumbs and complaints: sparse, selected and lagging. Useful as smoke alarms, dangerous as steering wheels.

### Business metrics

Conversion, retention, cost-to-serve and revenue per successful task connect AI quality to the P&L and to pricing decisions.

### Experiment design

Randomisation unit, guardrails, novelty effects and interference between users. AI features need longer windows and quality guardrails beside growth metrics.

## 3. How it works, formally

Metric families. (1) Outcome: verified task success, resolution rate, repeat contact within 7/30 days, downstream conversion or loss prevented. (2) Interaction: acceptance rate (output used as-is), edit rate and edit distance, override rate (human reverses agent action), escalation rate and time-to-escalate, abandonment. (3) Experience: CSAT, complaint rate, effort score. (4) Efficiency: cost per successful task, latency, handle time. (5) Safety/quality proxies: policy-violation rate, judge scores on sampled traffic, hallucination reports.

Guardrail pairing is the core discipline:

```
containment ↑ is good ONLY IF repeat_contact →/↓ AND CSAT →/↑ AND escalation_quality ↑
acceptance ↑ is good ONLY IF override ↓ AND outcome_success ↑ (not rubber-stamping)
```

Attribution: A/B tests for causal lift where feasible; otherwise pre/post with seasonality controls, matched cohorts, and honest confidence intervals. Segment everything by task, user segment, channel, language and risk tier — averages conceal harm. Define metrics precisely in a shared dictionary: numerator, denominator, window, exclusions; "resolution" defined differently by two teams destroys trust in all numbers. Watch Goodhart effects: optimising CSAT prompts, deflecting hard cases to inflate containment, or shortening handle time by rushing. Review metric definitions when behaviour adapts to them.

Cadence and ownership matter as much as definitions. A weekly metrics review with product, engineering, operations and quality owners should walk the same small set: outcome, guardrails, cost, top failure classes, and slice movements, with decisions logged. Real-time alerts cover safety and availability; daily views cover quality drift; monthly reviews cover attribution and business value. Instrument metric integrity itself — logging gaps, definition changes, and pipeline delays annotated on charts — because a silent instrumentation break looks exactly like a quality miracle. When a metric moves, the first hypothesis is measurement, the second is distribution, the third is the model.

The quantitative core can be written compactly:

$$
\text{Proxy validity} = \text{corr}(\text{online proxy}, \text{human-labelled quality}) \; \text{re-measured on a cadence}
$$

Every online proxy is a hypothesis about quality that decays as users adapt. Re-validate proxies against labelled samples quarterly and after major changes; a proxy that was honest at launch can become a target users and models game.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a support agent reports containment up from 58% to 67% after a redesign that made "talk to human" harder to find. Repeat contact within 7 days rises from 14% to 23%, CSAT falls 0.4 points, and complaint rate doubles. True resolution — contained and no repeat — actually falls from about 50% to 52%×... precisely: 0.58×0.86 ≈ 49.9% before, 0.67×0.77 ≈ 51.6% after, a marginal gain bought with user frustration. The PM restores visible escalation, containment settles at 61%, repeat contact drops to 12%, true resolution rises to about 53.7%, and CSAT recovers. The lesson is reported to leadership as a metrics-design fix, not an agent failure.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: acceptance rate rises 78% to 86% after a UX change that pre-fills AI drafts. Human audit shows true quality flat at 81% and edit effort shifted to reviewers downstream. The proxy improved because accepting got easier, not because output improved. Pairing acceptance with edit distance and downstream rework exposes the truth; single-proxy dashboards manufacture good news.

## 5. Code and artefacts

```python
def online_metrics(events):
    return {
      "acceptance_rate": rate(events, "accepted"),
      "median_edit_distance": median(events.edit_distance),
      "override_rate": rate(events, "overridden"),
      "escalation_rate": rate(events, "escalated"),
      "cost_per_success": events.total_cost / events.successes,
      "csat": mean(events.csat_responses),   # report response rate too
    }  # always slice by task, segment, model and prompt version
```

Report response rates beside CSAT, edit distance beside acceptance and cost beside quality. Slice by version so metric moves attribute to changes. Any metric that cannot be sliced will eventually mislead a launch decision.

## 6. Options, comparisons and trade-offs

| Metric | Signals | Gaming risk | Pair with |
|---|---|---|---|
| Containment | Deflection from humans | Hiding escalation | Repeat contact, CSAT |
| Acceptance rate | Output usability | Rubber-stamping, defaults | Override rate, outcomes |
| Edit distance | Draft quality | Users giving up editing | Send rate, reopen rate |
| Escalation rate | Agent limits | Too-easy/too-hard escape | Escalation appropriateness |
| CSAT | Felt experience | Prompt timing, selection | Response rate, complaints |
| Cost per success | Unit economics | Cutting quality corners | Success + safety guardrails |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Containment theatre:** deflection counted as resolution while users re-contact or churn.
- **Rubber-stamp acceptance:** busy humans approving unchecked; audit with outcome sampling.
- **Survivor CSAT:** only happy completers surveyed; include abandoners and escalations.
- **Attribution overclaim:** seasonal or mix shift credited to the AI launch.
- **Average-only reporting:** a harmed segment hidden inside a healthy mean.
- **Definition drift:** teams quietly redefining resolution; numbers incomparable over time.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Choose a primary outcome metric, quality guardrails and cost ceiling per feature; validate proxies against labels on a cadence. Resist growth metrics that reward engagement with AI output regardless of correctness.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Primary outcome per successful task | Business value | Tie to pricing and roadmap reviews |
| Acceptance plus edit distance | Quality proxy pair | Audit against human labels quarterly |
| Escalation and override rates | Failure visibility | Slice by risk tier |
| CSAT with response rate | Satisfaction smoke alarm | Never steer by CSAT alone |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: refresh a rotating slice of the golden set from production monthly while keeping a frozen core, recalibrate judges against fresh human labels, audit grader agreement per dimension and publish an eval card with every release. Measurement systems drift like products do; without scheduled recalibration, gates quietly stop meaning what the launch review thinks they mean.

Decision checklist for this topic:

- Verify primary outcome per successful task — business value; enforce: tie to pricing and roadmap reviews.
- Verify acceptance plus edit distance — quality proxy pair; enforce: audit against human labels quarterly.
- Verify escalation and override rates — failure visibility; enforce: slice by risk tier.
- Verify csat with response rate — satisfaction smoke alarm; enforce: never steer by csat alone.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Acceptance up, complaints up. Reconcile.**

Model answer: Different populations or proxy gaming: easy accept path, downstream harm, segment mix shift. Audit labelled samples and slice by segment and task before celebrating either number.

Follow-up to expect: Decision? Hold rollout expansion until proxy validity is re-established.

**Q2. Design an experiment for an AI copilot.**

Model answer: Randomise by user or team to limit interference, primary outcome plus quality and cost guardrails, pre-registered duration covering novelty decay, human-labelled quality sample inside the experiment.

Follow-up to expect: Contamination risk? Shared documents and teammates; cluster randomisation where needed.

### Rapid-fire follow-ups

**Q1. Your agent's containment rose 9 points. Celebrate?** A: Only after repeat contact, CSAT, complaints and true resolution confirm; otherwise suspect deflection gaming.

**Q2. Core metric set for an AI copilot?** A: Verified task success, acceptance/edit distance, override, escalation, repeat contact, CSAT, cost per success — segmented.

**Q3. How do you attribute business impact?** A: A/B where possible; matched cohorts and seasonality controls otherwise; state uncertainty.

**Q4. Acceptance is 95%. Great?** A: Audit outcomes and overrides; near-perfect acceptance often means no real review.

**Q5. Metric definitions across teams?** A: Shared dictionary with numerator/denominator/window; changes versioned and annotated.

## 10. Practice problems with solutions

**Problem 1.** CSAT 4.8 from 2% response rate. Interpretation?

Solution: Selected sample; report response rate and weight by segment before acting.

**Problem 2.** Overrides fall after approval UX simplifies. Quality improved?

Solution: Unknown: friction fell. Audit override correctness before and after.

**Problem 3.** Cost per success rises, success rate rises faster. Net?

Solution: Compare value per success against cost; compute expected value, not ratios in isolation.

## 11. Cheat sheet

- Pair efficiency with outcome guardrails: containment + repeat contact + CSAT.
- True resolution = contained × (1 − repeat rate).
- Acceptance needs override/outcome audit against rubber-stamping.
- Segment by task, segment, channel, risk; averages hide harm.
- Define metrics precisely; annotate definition and instrumentation changes.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Task success proxies, Edit and override rates, Escalation and abstention, Satisfaction signals, Business metrics, Experiment design); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Anthropic, Demystifying Evals for AI Agents: [https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- Kohavi et al., Trustworthy Online Controlled Experiments: [https://experimentguide.com/](https://experimentguide.com/)
- Liang et al., Holistic Evaluation of Language Models (HELM): [https://arxiv.org/abs/2211.09110](https://arxiv.org/abs/2211.09110)
