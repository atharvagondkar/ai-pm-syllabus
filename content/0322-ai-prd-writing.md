---
title: AI PRD writing
group: Latest — Dec 2026 update
order: 322
---

# AI PRD writing

An AI PRD specifies a probabilistic product: beyond problem, users and scope, it defines data requirements, eval plan and quality thresholds, autonomy envelope, fallbacks, guardrails, cost and latency budgets, human oversight, and launch gates. Where a classic PRD describes deterministic behaviour, an AI PRD describes acceptable behaviour distributions — what good looks like, how often, on which slices, what failure costs, and what the system does when unsure.

AI PM interviews in 2026 test whether you can run the whole loop — frame the user problem, choose the model and architecture, define evals, price the unit economics, handle safety and launch gates — under follow-up pressure. The winning artefact, whether a PRD or a spoken answer, makes its assumptions, metrics and trade-offs explicit enough that a sceptical interviewer can attack the reasoning rather than guess at it. Depth here means numbers, failure modes and decision rules, not buzzword coverage.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="AI PRD writing flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Problem + users</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Behaviour +</tspan><tspan x="240" dy="15">evals</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Architecture +</tspan><tspan x="395" dy="15">cost</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Launch + risks</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: An AI PRD specifies behaviour under uncertainty: evals, failure handling, autonomy envelope and unit economics beside features. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Engineers cannot build "smart assistant that handles refunds well." They can build to a spec that says: resolve refund-status queries with 90% verified success on a 600-case golden set, never issue refunds above ₹5,000 without approval, abstain and escalate on policy ambiguity, p95 latency under 3 seconds, cost per resolution under ₹25. The AI PRD converts vibes into testable commitments and surfaces the hard decisions — autonomy, risk, data rights — before code makes them implicitly.

Structure every answer as decision, evidence, trade-off, risk. State what you would build or choose, the metric that would prove it, what you are giving up, and the failure you most fear with its mitigation. Interviewers promote the candidate whose reasoning survives follow-ups, and follow-ups always probe the number you quoted, the slice you ignored and the launch gate you would actually enforce.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Problem and success definition

User, job, baseline and outcome metric before model talk. AI is a means; the PRD opens with the decision it improves.

### Behaviour specification

Examples of good, bad and borderline outputs; abstention and escalation behaviour; tone and disclosure requirements.

### Eval plan

Golden set, slices, rubric, grader, thresholds and trial design written into the PRD, not appended after build.

### Architecture and data

Model tier, retrieval, tools, memory, permissions and data rights with version pins and fallback behaviour.

### Autonomy and safety

Envelope, approval gates, sandboxing, abuse cases and incident response as requirements with owners.

### Economics and launch

Cost per success, pricing implications, rollout phases, gates, rollback triggers and monitoring plan.

## 3. How it works, formally

Sections that earn their place. (1) Problem, users, jobs, non-goals, success metrics with guardrails. (2) Task specification: inputs, outputs, examples of good/bad behaviour, edge cases, languages/segments. (3) Data: sources, permissions, freshness, consent/training rights, retention, known gaps. (4) Model/agent design constraints: tools and their privilege levels, autonomy envelope (observe/suggest/prepare/act-within-bounds), human-in-the-loop points. (5) Evals: golden-set construction, slice thresholds, reliability (Pass^k where relevant), judge calibration, regression suite. (6) Guardrails and safety: policy rules, injection/exfiltration controls, approval gates, kill switch. (7) Fallbacks: low-confidence behaviour, tool failure, model outage, escalation UX with state handoff. (8) Budgets: cost per successful task, latency p50/p95, rate limits. (9) Launch plan: offline gate, shadow, canary, rollback triggers, monitoring dashboards. (10) Risks, open questions, decision log.

Write requirements as measurable statements:

```
MUST: >=90% verified success on golden set v3 (n=600), no high-risk slice <85%
MUST: 0 unauthorised money movements in red-team suite (n=200 attacks)
SHOULD: p95 first response <3s; cost/resolution < budget B at p90 usage
```

Examples are specifications: include 10–20 representative input/output pairs, including refusals and escalations, because teams align on examples faster than abstractions. Version the PRD with the eval set; when thresholds change, record why.

Collaboration pattern matters. Draft the PRD with engineering, data, design, risk/compliance and operations in the room for the autonomy, data and eval sections; late discovery that data rights or approval workflows do not exist is the classic AI schedule killer. Keep the document living but change-controlled: a decision log with dates and owners beats silent edits. Attach artefacts rather than pasting them — golden-set link, trace examples, cost model, threat model — each versioned. Finally, define done beyond launch: monitoring ownership, eval refresh cadence, incident process and the review date at which autonomy may expand or must contract based on evidence. An AI PRD that ends at ship date abandons the product at its riskiest moment.

The quantitative core can be written compactly:

$$
\text{PRD completeness} = \text{behaviour} + \text{evals} + \text{failures} + \text{economics} + \text{launch gates}
$$

Missing any term creates a predictable late-stage crisis: no evals means opinion launches, no failure spec means improvised incidents, no economics means margin surprises. Review PRDs against the five terms explicitly.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a PRD for a claims-intake agent specifies document extraction accuracy ≥96% field-level on 500 labelled claims, abstention when confidence is low, human review for all declines, no customer-facing decision language without approval, p95 processing under 60 seconds, cost per claim under a stated budget. During build, the eval gate catches accuracy of 91% on handwritten forms — a slice the PRD named explicitly — triggering a routing rule to human review for that slice rather than a launch delay for everything. The PRD's slice thresholds turned a potential quality incident into a scoped product decision, and its fallback section already defined the reviewer queue UX.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: two PRDs for a dispute agent. The first specifies screens and model choice; launch stalls when risk asks for violation rates and finance asks for cost per resolution. The second includes behaviour examples, golden-set gates, autonomy envelope, cost model and canary plan; review completes in one session and build starts with testable targets. The second PRD was not longer by much — it was complete in the terms that decide launches.

## 5. Code and artefacts

```markdown
# AI PRD skeleton
## Problem, users, baseline, outcome metric
## Behaviour: good / bad / borderline examples, abstention, disclosure
## Evals: golden set, slices, rubric, grader, thresholds, trials
## Architecture: model tier, retrieval, tools, memory, permissions
## Autonomy envelope, approvals, abuse cases, incident response
## Economics: cost per success, pricing, caps
## Launch: shadow, canary, gates, rollback, monitoring
```

Use the skeleton as a review checklist; every heading needs evidence or an explicit open question with owner and date. Behaviour examples deserve the most PM time — they become rubric anchors and eval cases.

## 6. Options, comparisons and trade-offs

| Element | Classic PRD | AI PRD addition |
|---|---|---|
| Behaviour spec | Deterministic flows | Behaviour distribution + examples |
| Acceptance | Feature checklist | Eval thresholds per slice |
| Data | Schema/integrations | Rights, freshness, consent, gaps |
| Risk | Edge cases | Autonomy envelope, guardrails, red-teaming |
| Fallback | Error states | Low-confidence, abstention, escalation |
| Economics | Infra estimate | Cost per success, latency budgets |
| Launch | Date + rollout | Eval gates, shadow, canary, rollback |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Vibe requirements:** "high accuracy" with no set, slice or threshold.
- **Autonomy by default:** agent authority never explicitly bounded.
- **Data assumed:** rights, permissions or freshness discovered missing mid-build.
- **No fallback design:** low confidence produces confident wrong answers.
- **Cost discovered at scale:** no per-success budget until the invoice arrives.
- **Launch-date gating:** shipping because the date arrived, evals be damned.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Write PRDs that engineers, risk and finance can each approve from their section. Keep behaviour examples current as evals evolve, and version the PRD with the system it specifies.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| PRD review cycles to approval | Specification completeness | Fewer cycles with five-term completeness |
| Eval thresholds defined pre-build | Testability | No build start without gates |
| Launch incidents from unspecified behaviour | Spec gaps | Trace incidents back to PRD sections |
| Cost forecast accuracy | Economics discipline | Compare forecast vs actual per success |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence for preparation: two scored mocks a week against the scaffold, one deep-dive topic rebuilt from primary sources, and a story inventory updated with fresh numbers. Re-drill the weakest section rather than rehearsing strengths, and record follow-up questions that exposed gaps so the next session attacks exactly those.

Decision checklist for this topic:

- Verify prd review cycles to approval — specification completeness; enforce: fewer cycles with five-term completeness.
- Verify eval thresholds defined pre-build — testability; enforce: no build start without gates.
- Verify launch incidents from unspecified behaviour — spec gaps; enforce: trace incidents back to prd sections.
- Verify cost forecast accuracy — economics discipline; enforce: compare forecast vs actual per success.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. What makes an AI PRD different from a normal PRD?**

Model answer: Behaviour under uncertainty: examples and abstention, eval design and thresholds, autonomy envelope, failure and abuse handling, unit economics and gated rollout. Deterministic feature specs assume the system does what is written; AI PRDs specify how you will know.

Follow-up to expect: Most skipped section? Evals and failure behaviour — exactly where launches stall.

**Q2. Engineering wants to start before eval set exists. Response?**

Model answer: Start discovery and harness work, but gate build commitment on a seed golden set and thresholds; otherwise done is undefined and quality debates arrive at launch.

Follow-up to expect: Minimum viable eval? 50-100 representative cases with rubric and risk slices.

### Rapid-fire follow-ups

**Q1. How does an AI PRD differ from a classic PRD?** A: Behaviour distributions, eval thresholds, data rights, autonomy envelope, guardrails, fallbacks, cost/latency budgets, gated launch.

**Q2. Specify quality for an agent.** A: Golden set with slice floors, reliability runs, safety/red-team gates, online guardrails — all measurable.

**Q3. Autonomy envelope example?** A: Suggest and prepare freely, act within monetary/scope bounds, approval beyond, never for named irreversible actions.

**Q4. Fallback design?** A: Abstain/escalate on low confidence with state handoff; graceful degradation on tool/model failure.

**Q5. Who co-authors?** A: Engineering, data, design, risk/compliance, operations — early, for data/autonomy/eval sections.

## 10. Practice problems with solutions

**Problem 1.** PRD lacks abstention behaviour. Risk?

Solution: Confident wrong answers where evidence is thin; specify abstention and escalation with examples.

**Problem 2.** Cost section says 'API costs apply'. Fix?

Solution: Cost per success model with token classes, retries, verification and segment sensitivity.

**Problem 3.** Behaviour examples all happy path. Add what?

Solution: Borderline, adversarial, policy and failure examples that become eval cases.

## 11. Cheat sheet

- Specify distributions: success thresholds per slice on a named golden set.
- Autonomy envelope, approval gates, kill switch — explicit.
- Data rights, freshness, retention before build starts.
- Fallbacks for low confidence, tool failure, outage.
- Cost per success and latency budgets; launch by eval gate, not date.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Problem and success definition, Behaviour specification, Eval plan, Architecture and data, Autonomy and safety, Economics and launch); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Anthropic, Demystifying Evals for AI Agents: [https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- Anthropic, Building Effective Agents: [https://www.anthropic.com/engineering/building-effective-agents](https://www.anthropic.com/engineering/building-effective-agents)
- Yao et al., tau-bench: [https://arxiv.org/abs/2406.12045](https://arxiv.org/abs/2406.12045)
