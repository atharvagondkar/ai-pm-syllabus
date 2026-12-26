---
title: Pass@k vs Pass^k reliability thinking
group: Latest — Dec 2026 update
order: 308
---

# Pass@k vs Pass^k reliability thinking

Pass@k measures whether at least one of k attempts succeeds — a capability metric. Pass^k (pass-hat-k) measures whether all k attempts succeed — a reliability metric. For agents that must work every time, for every user, without a human picking the best of several tries, Pass^k is the honest number. The gap between the two exposes variance: a system can look brilliant under Pass@k while being unusable in production, where each customer gets exactly one run.

**Version check (December 2026).** pass^k comes from tau-bench (Yao et al., 2024; ICLR 2025): gpt-4o scored about 61% pass^1 on tau-retail yet under 25% at pass^8. Anthropic's 2026 eval guidance adopts the same capability-versus-reliability split. Quote benchmark versions precisely; scores do not travel across benchmark releases.

Evals became the core PM skill because model capability stopped being the bottleneck: measurement is. Anthropic's January 2026 eval guidance, the tau-bench reliability results and the LLM-as-judge literature all converge on one lesson — a single success rate on an easy set is marketing, while sliced, calibrated, repeated-trial measurement with known grader error is engineering. Every launch, pricing and autonomy decision in this syllabus ultimately rests on whether the measurement system can detect the change you care about at the slice where harm or value concentrates.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Pass@k vs Pass^k reliability thinking flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Run k trials</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Count successes</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Estimate pass@k</tspan><tspan x="395" dy="15">/ pass^k</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Decide autonomy</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: pass@k measures capability with selection; pass^k measures reliability without it — products usually need the second. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Pass@k is a talent-show metric: given five auditions, can it nail the song once? Production is a job: nail it every shift. A support agent that resolves a refund correctly 80% of runs sounds decent until you realise one in five customers gets a wrong outcome, and running the same task five times in a row — as a busy operation effectively does — succeeds all five times only about a third of the time. Reliability thinking forces the PM to price variance, not just average quality.

Treat the eval as a measurement instrument with its own error bars. The task set defines the population, the rubric defines the construct, the grader adds noise and bias, and the sample size decides what change you can detect. Reporting a score without its slice sizes, grader agreement and version pins is like reporting revenue without currency or period: the number is not wrong, it is uninterpretable.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### pass@k: at least one success

Capability under selection: generate k attempts, a verifier picks a winner. Right for code with tests, search with checkers, draft generation with human choice.

### pass^k: all k succeed

Reliability under exposure: every user gets one attempt and it must work. Right for support actions, payments, autonomous workflows.

### Unbiased estimators

With c successes in n trials, estimate pass^k as C(c,k)/C(n,k) averaged over tasks, not by raising the observed rate to a power. Plug-in powers are biased at small n.

### Heterogeneity

Tasks differ in difficulty; aggregate rates hide clusters that always fail. Report per-task success histograms, not only means.

### Matching k to exposure

Choose k from deployment reality: how many consecutive successes must the business tolerate failing? Higher stakes and volume demand higher k evidence.

### Confidence intervals

Resample tasks, not trials, for intervals; trial-pooled intervals understate uncertainty because tasks cluster.

## 3. How it works, formally

If a single run succeeds with probability p (independent runs, same task distribution):

```
Pass@k  = 1 - (1-p)^k        # at least one success in k tries
Pass^k  = p^k                # all k tries succeed
p=0.8:  Pass@5 = 0.9997      Pass^5 = 0.33
p=0.9:  Pass@5 ≈ 1.00        Pass^5 = 0.59
p=0.99: Pass^5 = 0.95        Pass^20 = 0.82
```

Independence is optimistic: failures correlate by task difficulty, so measure empirically by running each eval task k times (commonly 3–10) and reporting both metrics plus per-task consistency. Use Pass@k when a human or verifier selects among candidates (code generation with tests, draft options, search). Use Pass^k when the agent acts autonomously, actions are irreversible, or consistency itself is the product (compliance responses, financial operations). Raising Pass^k levers: lower temperature for action steps, deterministic tools and validation, self-check/verification passes, constrained action spaces, retries with state checks, human approval on low-confidence steps, and narrowing scope to tasks with proven consistency.

Reporting discipline: always state k, runs per task, temperature/settings, and task set version alongside either metric; a bare "92% pass rate" is meaningless. Segment Pass^k by task risk tier — a blended number hides the payment slice failing one run in four. Track consistency over releases: a model upgrade that raises mean success from 88% to 90% but widens variance on hard tasks may lower Pass^5 where it matters. For customer-facing SLAs, translate Pass^k into operational terms: expected failures per 1,000 tasks, human-review load, and compensation/refund exposure. That translation is what turns an eval metric into a launch decision executives can price.

The quantitative core can be written compactly:

$$
\widehat{\text{pass}^k} = \mathbb{E}_{\text{tasks}}\left[\frac{\binom{c}{k}}{\binom{n}{k}}\right], \qquad \widehat{\text{pass@}k} = 1 - \mathbb{E}\left[\frac{\binom{n-c}{k}}{\binom{n}{k}}\right]
$$

Here $n$ trials per task yield $c$ successes. At $k=1$ both metrics equal the success rate; as $k$ grows they diverge dramatically, which is the point. Never estimate either by plugging the mean rate into a power — heterogeneity makes that badly wrong.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a vendor demos an invoice-processing agent with "99% Pass@5." The PM runs their own eval: 200 tasks × 5 runs. Single-run success p = 0.86, Pass@5 = 99.5%, but Pass^5 = 47% — on a given task, all five runs agree in success less than half the time, meaning roughly one in seven production invoices needs correction. At 50,000 invoices/month, that is about 7,000 manual fixes, erasing the automation saving. Negotiation shifts: contract on single-run success and Pass^3 on the customer's task set, add a verification step that lifts p to 0.94 (Pass^5 ≈ 73%), and route low-confidence cases to humans. The demo number was not false; it was answering the wrong question.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: one task, n=8 trials, c=6 successes. pass^4 estimate: $\binom{6}{4}/\binom{8}{4} = 15/70 \approx 21.4\%$. pass@4: $1 - \binom{2}{4}/\binom{8}{4} = 100\%$ since at most 2 failures cannot fill 4 draws. Same agent, opposite headlines. A PM quoting pass@4 for an autonomous refund agent is misleading the launch review; quoting pass^4 starts the right reliability conversation.

## 5. Code and artefacts

```python
from math import comb

def pass_hat_k(n, c, k):    # all k succeed: reliability
    return comb(c, k) / comb(n, k) if c >= k else 0.0

def pass_at_k(n, c, k):     # at least one succeeds: capability
    return 1.0 if n - c < k else 1 - comb(n - c, k) / comb(n, k)

print(pass_hat_k(8, 6, 4), pass_at_k(8, 6, 4))   # 0.214 1.0
```

Average the per-task estimates across tasks and bootstrap over tasks for intervals. Record n, k, temperature and harness version with every reported number; reliability claims without trial design are marketing.

## 6. Options, comparisons and trade-offs

| Metric | Question answered | Rewards | Hides | Use when |
|---|---|---|---|---|
| Pass@1 / accuracy | Typical single run | Average quality | Variance across runs | Baseline reporting |
| Pass@k | Can it ever succeed? | Capability ceiling, diversity | Unreliability | Human/verifier selects best |
| Pass^k | Does it always succeed? | Consistency, determinism | Capability headroom | Autonomous, irreversible actions |
| Worst-slice Pass^k | Reliability where it hurts | Risk-tier honesty | Overall progress | Regulated/high-value tasks |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Demo-metric substitution:** quoting Pass@k for a product that runs once per customer.
- **Small-k theatre:** k=2 or 3 runs hiding variance; state k and sample size.
- **Correlated failures ignored:** p^k maths assumed while hard tasks fail every run.
- **Temperature games:** eval at temperature 0, production at 0.7 (or vice versa).
- **Mean over slices:** global consistency masking a failing high-risk category.
- **Retry without verification:** re-running until "success" with no state check, duplicating side effects.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Set autonomy and launch gates in pass^k terms for user-facing actions, reserve pass@k for selection settings with real verifiers, and demand trial design in every vendor claim. Fund repeated-trial eval infrastructure; it is the price of reliability evidence.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| pass^k at deployment-relevant k | Reliability | Gate autonomy promotion on it |
| Per-task success histogram | Failure clustering | Fix always-fail clusters first |
| pass@k where selection exists | Capability ceiling | Only with a trustworthy verifier |
| Interval width by task resampling | Evidence strength | Widen task set before claiming deltas |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: refresh a rotating slice of the golden set from production monthly while keeping a frozen core, recalibrate judges against fresh human labels, audit grader agreement per dimension and publish an eval card with every release. Measurement systems drift like products do; without scheduled recalibration, gates quietly stop meaning what the launch review thinks they mean.

Decision checklist for this topic:

- Verify pass^k at deployment-relevant k — reliability; enforce: gate autonomy promotion on it.
- Verify per-task success histogram — failure clustering; enforce: fix always-fail clusters first.
- Verify pass@k where selection exists — capability ceiling; enforce: only with a trustworthy verifier.
- Verify interval width by task resampling — evidence strength; enforce: widen task set before claiming deltas.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Vendor claims 95% success. Your questions?**

Model answer: Per what: pass@k or pass^1, how many trials, which tasks and slices, grader type, harness and model versions, and clean-success definition including policy violations.

Follow-up to expect: What convinces you? pass^k at relevant k on tasks resembling yours, with intervals.

**Q2. Why does pass^8 collapse when pass^1 is 61%?**

Model answer: Per-task inconsistency compounds: even moderate per-trial failure makes eight consecutive successes unlikely unless tasks are heterogeneous with many always-solved. The histogram tells which story holds.

Follow-up to expect: Product implication? Reliability work — verification, recovery, narrower scope — before autonomy.

### Rapid-fire follow-ups

**Q1. Pass@k vs Pass^k in one line each?** A: At least one of k succeeds versus all k succeed — capability versus reliability.

**Q2. Vendor claims 99% Pass@5. Your response?** A: Ask single-run p and Pass^k on my tasks; compute expected production failures and correction cost.

**Q3. When is Pass@k the right metric?** A: When a verifier or human reliably selects the best candidate — code with tests, ranked drafts.

**Q4. How do you raise Pass^k?** A: Determinism in action steps, validation, self-checks, constrained tools, confidence-based human routing, narrower scope.

**Q5. Launch gate for an autonomous payments agent?** A: Pass^k per risk slice above threshold, forbidden-action rate near zero, cost per success and failure-handling proven.

## 10. Practice problems with solutions

**Problem 1.** n=10, c=7, k=3. pass^3 estimate?

Solution: $\binom{7}{3}/\binom{10}{3}=35/120\approx29.2\%$.

**Problem 2.** Selection setting with perfect verifier, k=5, per-trial 40%. pass@5 approx?

Solution: $1-0.6^5\approx92.2\%$ under independence; verify empirically with the unbiased estimator.

**Problem 3.** CI computed over pooled trials looks tiny. Flaw?

Solution: Tasks cluster; resample tasks for honest intervals.

## 11. Cheat sheet

- Pass@k = 1-(1-p)^k (capability); Pass^k = p^k (reliability).
- p=0.9 still gives Pass^5 ≈ 0.59 — variance is brutal.
- Autonomous/irreversible → judge by Pass^k, per risk slice.
- Always report k, runs, settings, task-set version.
- Translate to failures per 1,000 tasks and human-fix cost.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (pass@k, pass^k, Unbiased estimators, Heterogeneity, Matching k to exposure, Confidence intervals); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Yao et al., tau-bench: [https://arxiv.org/abs/2406.12045](https://arxiv.org/abs/2406.12045)
- Chen et al., Evaluating Large Language Models Trained on Code (pass@k): [https://arxiv.org/abs/2107.03374](https://arxiv.org/abs/2107.03374)
- Anthropic, Demystifying Evals for AI Agents: [https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
