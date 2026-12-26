---
title: Simulation & synthetic users: simulated environments for agent evals
group: Latest — Dec 2026 update
order: 373
---

# Simulation & synthetic users: simulated environments for agent evals

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Simulation-based eval runs an agent against simulated users, tools, and environments — LLM-driven personas with goals and hidden state, mock APIs with realistic data, and scenario scripts — so thousands of multi-turn episodes can be tested before real users are exposed. A synthetic user might be an impatient customer who changes their mind mid-refund; a simulated environment returns plausible flight inventory, payment failures, and policy documents. The output is a distribution of episode outcomes (resolved, escalated, abandoned, policy violated) under controlled, repeatable conditions.

## 2. Intuition
Flight simulators let pilots practise engine failure without crashing planes. Agent simulation does the same for rare, expensive, or dangerous conversations: the abusive user, the double-booking race, the customer who pastes a password. You accept that the simulator is not reality in exchange for volume, safety, and the ability to rerun the exact scenario after every fix.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Synthetic users | Simulated personas with goals, knowledge limits and behaviour policies that interact over multiple turns. | See failure table in section 9 |
| Simulated environments | Mock tools/APIs with state, latency and failure injection; the world the agent acts in. | See failure table in section 9 |
| Fidelity limits | Simulators share the builder's blind spots; sim success is a hypothesis about production, not proof. | See failure table in section 9 |

### 3.1 Synthetic users
Simulated personas with goals, knowledge limits and behaviour policies that interact over multiple turns. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Simulated environments
Mock tools/APIs with state, latency and failure injection; the world the agent acts in. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Fidelity limits
Simulators share the builder's blind spots; sim success is a hypothesis about production, not proof. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Simulation &amp; synthetic users: simulated environments for agent evals diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Synthetic users</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Simulated</tspan><tspan x="290" dy="15">environments</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Fidelity limits</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Three components need design. The user simulator: a model prompted with a persona, a goal, private facts it reveals only when asked, and behaviour rules (patience budget, likelihood of going off-script). The environment: stateful mock tools whose responses depend on prior calls — a booking exists only after creation, inventory depletes — because stateless mocks teach agents that actions have no consequences. The scenario library: a coverage matrix over intents × difficulty × persona traits × edge conditions, weighted toward production frequency but deliberately over-sampling high-severity rarities. Validate the simulator itself: compare simulated episode outcomes against real traces on matched scenarios and track sim-to-real correlation of success rates by slice. If simulation says slice A beats slice B and reality reverses it, the simulator is misleading for that slice. Watch for simulator artefacts: LLM users are typically more articulate, patient, and cooperative than real users, rarely typo, and may leak their instructions or accept nonsense. Mitigations include persona prompts grounded in real transcripts (with consent and redaction), injecting noise (typos, interruptions, topic switches), capping simulator cooperativeness, and calibrating difficulty so simulated success rates sit slightly below real ones — a conservative simulator is a useful one. Cost maths favour simulation: a simulated episode costs model tokens only, often cents, versus recruited human testers at tens of dollars per session.

## 6. Deep mechanism: what experts actually manage
Simulation buys scale and safety: thousands of multi-turn episodes, dangerous scenarios without real users, and regression tests for rare paths. Its validity rests on fidelity of three things — user behaviour distribution, environment dynamics (tool responses, errors, state transitions), and the scoring rubric. Calibrate simulators against real transcripts: does the synthetic user abandon, misunderstand and escalate at production rates? Expert use is comparative (does variant B beat A in sim, and does sim ranking correlate with online ranking historically?) rather than absolute. Track sim-to-real correlation per release; when it decays, the simulator needs recalibration before its verdicts mean anything.

Evaluation is measurement engineering: define the construct, build an instrument, calibrate it, report uncertainty, and pre-commit decisions. Most eval failures are not statistical but definitional — the team never agreed what quality means, for whom, at what stakes. Expert practice separates representative measurement from challenge testing, keeps human judgement in the loop where consequences are severe, and treats every judge, rubric and dataset as a versioned artefact with known error.

## 7. Formal model (KaTeX)
$$
\rho_{sim,real}=\text{corr}(\text{sim score by variant},\ \text{online score by variant})
$$

Rank correlation between simulator and production across variants is the simulator's own quality metric. Below roughly 0.6, treat sim results as exploratory.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a telecom support agent is tested on 2,000 simulated episodes across 40 scenarios before launch. Overall simulated resolution is 81%. Slices reveal weakness: users who switch topic mid-task resolve at 54%, and a persona instructed to be terse and typo-prone resolves at 61%, versus 88% for cooperative verbose users. Two fixes follow — explicit topic-switch acknowledgement and confirmation summaries for terse users. Simulated resolution rises to 87%. In a 5% production canary, real resolution is 79% and the slice ranking matches simulation (topic-switchers worst), giving sim-to-real rank correlation the team trusts for regression testing, while treating absolute simulated numbers as optimistic by roughly 8 points.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical: 5,000 simulated support episodes per variant at USD 0.11/episode = USD 550 per evaluation, versus a 2-week online test. Sim ranks variant B above A by 6 points; online A/B later confirms B by 2.1 points — direction right, magnitude inflated, consistent with past releases (rho 0.78). A persona audit finds synthetic users never give up mid-task, while 14% of real users do; adding abandonment behaviour cuts sim success rates 9 points and improves rho to 0.85. Budget line: simulator maintenance is a recurring cost, not a one-off build.

## 9. Comparisons, trade-offs and failure modes
| Method | Scale | Realism | Best for |
|---|---|---|---|
| Simulated users/tools | Thousands of episodes, repeatable | Artefacts: too cooperative, clean language | Regression, rare/dangerous cases, pre-launch |
| Human testers (recruited) | Tens of sessions | High, but recruited behaviour differs | Usability, tone, trust calibration |
| Production canary | Real traffic slice | Perfect realism, real risk | Final validation, drift detection |
| Static golden dataset | Fixed cases, cheap | No multi-turn dynamics | Unit-level regression |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Simulator–reality gap | **Simulator–reality gap:** optimising for polite LLM users while real users are terse, emotional, and ambiguous; ground personas in real transcripts and inject noise. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Cooperation leak | **Cooperation leak:** the simulated user hints at the answer or accepts wrong resolutions; score outcomes against environment state, not user satisfaction alone. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| State-free mocks | **State-free mocks:** tools that always succeed hide missing error handling; mocks must fail, time out, and contradict. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Coverage theatre | **Coverage theatre:** 2,000 episodes of five easy scenarios; report coverage across the scenario matrix, not raw episode count. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Self-grading loop | **Self-grading loop:** same model family as agent, simulator, and judge compounds shared blind spots; diversify at least the judge. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Simulator–reality gap:** optimising for polite LLM users while real users are terse, emotional, and ambiguous; ground personas in real transcripts and inject noise.
- **Cooperation leak:** the simulated user hints at the answer or accepts wrong resolutions; score outcomes against environment state, not user satisfaction alone.
- **State-free mocks:** tools that always succeed hide missing error handling; mocks must fail, time out, and contradict.
- **Coverage theatre:** 2,000 episodes of five easy scenarios; report coverage across the scenario matrix, not raw episode count.
- **Self-grading loop:** same model family as agent, simulator, and judge compounds shared blind spots; diversify at least the judge.

Scenario libraries need the same curation as golden datasets: versioned, owned, and pruned when scenarios stop representing production. Promote real incidents into scenarios within days while details are fresh, and retire scenarios whose failure modes have been structurally eliminated. Simulator model upgrades are version changes requiring re-validation of sim-to-real correlation, since a smarter simulated user may quietly become a less realistic one. Track scenario coverage against production intent mix quarterly so the library drifts with the product, not away from it.

## 10. Decision table

| Situation | Expert move | Trap avoided |
|---|---|---|
| Threshold near observed score | Expand n or accept delay; do not move threshold | Launching on noise |
| Judge disagrees with humans on severe class | Humans decide severe class; judge for ranking | Automated blindness where it matters most |
| Aggregate passes, slice fails | Block or limited rollout excluding slice | Harming a segment invisibly |
| Score jumps suddenly | Suspect contamination or instrument change | Celebrating an artefact |

## 11. Code / artefact

```python
# Gate on lower confidence bound per slice, with paired comparison
import math
def lower_bound(p, n, z=1.96):
    se = math.sqrt(p * (1 - p) / n)
    return p - z * se

def gate(results, thresholds):
    verdicts = {}
    for slice_name, r in results.items():
        lb = lower_bound(r["success_rate"], r["n"])
        verdicts[slice_name] = {
            "point": r["success_rate"], "lower_95": round(lb, 4),
            "n": r["n"], "pass": lb >= thresholds[slice_name],
            "severe_rate": r["severe_rate"],
        }
    return verdicts  # ship only if every slice passes and severe rate is in budget
```

Treat this as a specification sketch: adapt names to your stack, but keep the invariants — slice-level reporting, version attribution, explicit gates and cost accounting are not optional extras.

## 12. PM decisions and metrics

| Metric | Why it matters | Review cadence |
|---|---|---|
| sim-to-real rank correlation | Directly tied to synthetic users and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| episodes per evaluation | Directly tied to simulated environments and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| persona behaviour calibration error | Directly tied to fidelity limits and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| cost per simulated episode | Directly tied to synthetic users and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| failure classes found in sim vs prod | Directly tied to simulated environments and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: When is simulation worth building?** A: Multi-turn, stateful, or risky workflows where real-user testing is slow or dangerous, and where regression volume matters; not for single-turn Q&A a golden set covers.
**Q: How do you know the simulator is trustworthy?** A: Validate against real traces: slice-level rank correlation and a stable optimism offset; re-validate after major product or population changes.
**Q: Simulated success is 90%, production is 70%. Response?** A: Diff the populations: persona traits, language noise, tool failure rates; recalibrate difficulty and treat simulation as relative, not absolute, until the gap closes.
**Q: What scenarios go in the library?** A: Production-frequency-weighted intents plus over-sampled high-severity rarities: abuse, PII disclosure, payment failure, topic switches, contradictory instructions.
**Q: Who owns scenario upkeep?** A: The PM owns the coverage matrix and severity weighting; engineering owns mock fidelity; both review failures weekly and promote real incidents into scenarios.

**Q: How large must your eval set be?** A: From the decision margin: to distinguish 85% from 87% needs roughly a thousand-plus items overall and adequate n per gated slice. State margins with every score.

**Q: When is LLM-as-judge sufficient?** A: For ranking, regression detection and high-volume screening after calibration (kappa, per-class recall, bias tests). Human adjudication remains for launch gates and severe failures.

**Q: How do you prevent eval gaming?** A: Frozen regression subsets, contamination canaries, rotating representative samples, and auditing sudden jumps. Optimising to the instrument is a governance failure, not a team failure.

Follow-up discipline: expect the interviewer to change one variable — volume x10, stakes regulated, latency halved, budget cut — and re-run your arithmetic live. Practise stating assumptions first, then numbers, then the decision and its reversal trigger.

## 14. Practice problems with solutions
**Problem 1.** Score 87% on n=400. Approximate 95% margin?

**Solution.** SE = sqrt(0.87x0.13/400) = 1.7 points; margin about plus/minus 3.3 points. An 85% gate is not proven passed.

**Problem 2.** Judge raw agreement 92% but failure recall 50%. Usable as launch gate?

**Solution.** No. With rare failures, raw agreement flatters. Gate on failure-class recall and kappa; use judge for screening with human review of flagged and sampled cases.

**Problem 3.** Two variants differ by 0.8 points on 600 paired items. Decide?

**Solution.** Use paired analysis (discordant pairs), check severe/slice effects and cost. A non-significant quality difference plus large cost saving can justify shipping; document the reasoning.

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for simulation & synthetic users and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Simulator = persona + goal + hidden facts + patience rules; environment must be stateful.
- Score end state, not simulated-user politeness.
- Validate sim-to-real by slice ranking; expect simulated numbers to run optimistic.
- Inject typos, interruptions, tool failures; over-sample rare high-severity cases.
- Report coverage across the scenario matrix, not episode count alone.
- Split the bundle: Synthetic users; Simulated environments; Fidelity limits — own and measure each separately.
- Gate on slices and lower confidence bounds, not aggregates and point estimates.
- Quote cost per successful outcome at a latency/quality SLO, never raw attempt cost.

## 16. Mastery check
- Explain each sub-concept in section 3 without notes, with one failure example each.
- Reproduce the section 8.2 arithmetic with different inputs and state the sensitivity.
- Name the metric that would first reveal each failure in section 9, and its owner.
- State the expand/iterate/stop rule you would pre-commit for a pilot of this capability.

## Sources
- Zheng et al., Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena, NeurIPS 2023 Datasets and Benchmarks (arXiv:2306.05685) — position, verbosity and self-enhancement biases; agreement methodology.
- Cohen, A coefficient of agreement for nominal scales, Educational and Psychological Measurement, 1960 — kappa statistic.
- Primary practice sources to verify at use time: your model/provider evaluation documentation and internal incident/eval records; thresholds in this page are illustrative, not industry standards.
- Hypothetical examples in this page are illustrative arithmetic, not reported customer results.
