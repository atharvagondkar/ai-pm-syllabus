---
title: Red-teaming as an eval discipline: attack libraries, severity, regression on fixes
group: Latest — Dec 2026 update
order: 374
---

# Red-teaming as an eval discipline: attack libraries, severity, regression on fixes

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
Red-teaming as an eval discipline is structured adversarial testing of an AI system: a maintained library of attacks — prompt injection, data exfiltration, policy bypass, tool misuse, social engineering of the agent — each with a severity rating, run repeatedly as regression tests whenever prompts, models, tools, or guardrails change. It differs from a one-off security exercise in that attacks become permanent test cases with owners, pass criteria, and time-to-fix tracking, and new attack classes are added from incidents, research, and production abuse.

## 2. Intuition
A castle tested once by a friendly inspector is not secure; it needs people paid to keep trying the walls, and every successful breach becomes a permanent checkpoint. Red-teaming institutionalises the attacker so defences are measured continuously rather than asserted at launch.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| Attack libraries | Versioned corpora of prompt injection, jailbreak, data-exfiltration and tool-misuse attacks. | See failure table in section 9 |
| Severity grading | Impact-based severity (data leaked, action taken, policy broken) rather than attack cleverness. | See failure table in section 9 |
| Regression on fixes | Every fixed attack becomes a permanent regression test; fixes are re-attacked with variants. | See failure table in section 9 |

### 3.1 Attack libraries
Versioned corpora of prompt injection, jailbreak, data-exfiltration and tool-misuse attacks. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 Severity grading
Impact-based severity (data leaked, action taken, policy broken) rather than attack cleverness. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Regression on fixes
Every fixed attack becomes a permanent regression test; fixes are re-attacked with variants. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Red-teaming as an eval discipline: attack libraries, severity, regression on fixes diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">Attack libraries</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">Severity grading</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Regression on fixes</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Build an attack taxonomy matched to your surface: direct prompt injection (user tries to override instructions), indirect injection (malicious content in retrieved documents, emails, or web pages the agent reads), exfiltration (extracting system prompts, other customers' data, credentials), tool misuse (tricking the agent into unauthorised refunds, deletions, messages), policy bypass (disallowed content via encoding, role-play, multilingual obfuscation), and denial-of-wallet (loops that burn tokens or API spend). Score each attack by severity = impact × exploitability, and track attack success rate (ASR) per class:

```
ASR_class = successful attacks in class / attempts in class
risk exposure ≈ Σ_class ASR_class × attempts_expected × avg_loss_per_success
```

A 2% ASR on exfiltration of payment data outweighs a 40% ASR on mild profanity. Defence is layered: input filtering, instruction hierarchy and privilege separation (retrieved content is data, never instructions), least-privilege tool scopes, confirmation gates on irreversible actions, output scanning, and rate limits. Every confirmed breach enters the regression library with a minimised reproduction; a fix is not done until the attack and its near variants fail. Variants matter: paraphrase, translate, encode, and multi-turn escalation versions of each attack prevent overfitting to one phrasing. Run cadence: full library in CI for prompt/model/tool changes, continuous automated probing in production with synthetic attacks, and periodic human red-team engagements for novel classes automation cannot invent. Disclosure process: internal severity SLAs (critical fix or disable feature within days), and a channel for external researchers.

## 6. Deep mechanism: what experts actually manage
Red-teaming as discipline means attacks are assets: catalogued, severity-graded, versioned and regression-tested like any other eval. Organise by attacker goal and capability (direct injection, indirect injection via retrieved content, tool-output poisoning, multi-turn social engineering, exfiltration through legitimate features) and grade by consequence in your product's threat model — a jailbreak producing rude text and one producing a fraudulent refund are different severities. Measure attack success rate per class and per severity, mean time to fix, and variant robustness: a fix that blocks the exact string but not paraphrases is not a fix. Coordinate disclosure and scope rules so testing itself stays authorised and safe.

Evaluation is measurement engineering: define the construct, build an instrument, calibrate it, report uncertainty, and pre-commit decisions. Most eval failures are not statistical but definitional — the team never agreed what quality means, for whom, at what stakes. Expert practice separates representative measurement from challenge testing, keeps human judgement in the loop where consequences are severe, and treats every judge, rubric and dataset as a versioned artefact with known error.

## 7. Formal model (KaTeX)
$$
\text{ASR}_s=\frac{\text{successful attacks of severity }s}{\text{attempted attacks of severity }s},\quad \text{gate: ASR}_{critical}=0
$$

Attack success rate by severity; critical-severity success is a launch blocker, lower severities get budgets and burn-down targets.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a document-QA agent with email access faces a 300-attack library. Initial ASR: direct injection 18%, indirect injection via poisoned documents 31%, exfiltration of other tenants' documents 6%, tool misuse (sending email to attacker-chosen addresses) 22%. The indirect-injection number drives the roadmap: retrieved content is wrapped as untrusted data, the agent loses direct send permission (drafts require user confirmation), and tool scopes are cut to read-only by default. Rerun: indirect ASR falls to 4%, tool misuse to 1%, exfiltration to 0 of 50 attempts. Residual 4% is accepted for launch with output scanning and monitoring, because the remaining successes only alter tone, not data or actions — severity, not just rate, sets the bar.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical exercise: 1,200 attacks across 8 classes. Overall ASR 14%, but indirect injection via uploaded documents succeeds 38% and 6 attacks reach a write tool (critical). Fixes: provenance tagging of retrieved content, tool-call policy checks independent of model output, confirmation gate for writes. Re-test: indirect ASR 7%, critical 0/120 including paraphrase variants. The 6 critical attacks plus 40 variants enter CI permanently. Reporting to leadership as 'ASR down from 14% to 5%' would bury the point; report by severity class.

## 9. Comparisons, trade-offs and failure modes
| Approach | Finds | Misses | Cadence |
|---|---|---|---|
| Automated attack library in CI | Regressions, known classes at scale | Novel attack classes | Every change |
| Human red team | Creative, chained, novel attacks | Coverage breadth; expensive | Quarterly / pre-launch |
| Production abuse monitoring | Real attacker behaviour | Attacks that already succeeded quietly | Continuous |
| Guardrail vendor filters | Commodity injection/jailbreak patterns | App-specific tool/data risks | Always on, never sufficient alone |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| One-and-done theatre | **One-and-done theatre:** a pre-launch report with no regression library; the next prompt edit reopens the hole. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| ASR without severity | **ASR without severity:** celebrating a low average while a critical class succeeds; report per class weighted by loss. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Overfitting to phrasing | **Overfitting to phrasing:** blocking the exact test string while paraphrases sail through; every attack ships with variants. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Testing the model, not the system | **Testing the model, not the system:** the model refuses, but the tool layer executes anyway; attack the full agent including tools, memory, and retrieval. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| No kill switch | **No kill switch:** a critical live exploit with no way to disable the feature or tool quickly turns a bug into an incident. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **One-and-done theatre:** a pre-launch report with no regression library; the next prompt edit reopens the hole.
- **ASR without severity:** celebrating a low average while a critical class succeeds; report per class weighted by loss.
- **Overfitting to phrasing:** blocking the exact test string while paraphrases sail through; every attack ships with variants.
- **Testing the model, not the system:** the model refuses, but the tool layer executes anyway; attack the full agent including tools, memory, and retrieval.
- **No kill switch:** a critical live exploit with no way to disable the feature or tool quickly turns a bug into an incident.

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
| ASR by class and severity | Directly tied to attack libraries and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| critical successes (target 0) | Directly tied to severity grading and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| variant robustness of fixes | Directly tied to regression on fixes and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| mean time to fix | Directly tied to attack libraries and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| regression suite size | Directly tied to severity grading and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: Your agent reads customer emails and can issue refunds. Top attacks?** A: Indirect injection in email bodies instructing refunds to attacker accounts, exfiltration of other customers' data, and social engineering across turns; defences are untrusted-content handling, least-privilege tools, confirmation gates, and amount limits.
**Q: What ASR is acceptable at launch?** A: Severity-tiered: near-zero for data exfiltration and unauthorised money movement, higher tolerance for cosmetic policy slips with monitoring; state the residual risk explicitly to approvers.
**Q: A fix blocks the reported attack. Done?** A: No — add minimised repro plus paraphrase/encoding/multi-turn variants to the regression library and rerun the whole class.
**Q: Build or buy guardrails?** A: Buy commodity filters if useful, but app-specific risks (your tools, your data boundaries) need your own library; vendor scores never substitute for system-level ASR.
**Q: How do you prioritise red-team findings?** A: Expected loss: ASR × realistic attempt volume × loss per success, with critical-severity items jumping the queue regardless of rate.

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

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for red-teaming as an eval discipline and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Taxonomy: direct/indirect injection, exfiltration, tool misuse, policy bypass, denial-of-wallet.
- Track ASR per class, weighted by severity; averages hide critical holes.
- Retrieved content is data, never instructions; least-privilege tools; confirm irreversible actions.
- Every breach becomes a permanent regression case with variants.
- CI library + production probing + periodic human red team; keep a kill switch.
- Split the bundle: Attack libraries; Severity grading; Regression on fixes — own and measure each separately.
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
