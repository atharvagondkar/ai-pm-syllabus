---
title: vendor evaluation and bake-offs
group: TRACK B — AI Product Management (core to frontier)
order: 120
---
# Vendor evaluation and bake-offs

## Definition

Vendor evaluation is the structured assessment of model providers — capability, cost, latency, reliability, security, compliance, roadmap, and commercial terms — and a bake-off is its empirical core: running the same representative tasks through two or more candidate models under identical conditions and scoring the results. The output is not a leaderboard; it is a decision with evidence: which vendor for which workload, at what unit economics, with what risks and exit options. For an AI PM, this is procurement plus product judgement, and it recurs every time a model generation turns over.

## Intuition

Hiring a contractor: you check references and certifications, but you also give finalists the same paid trial task drawn from your real work, scored blind against a rubric. Resumes (benchmarks) get candidates into the room; the trial decides. And you negotiate terms — notice period, IP, what happens if they quit — before they become embedded in your roadmap.

## How it works

Start from workloads, not models. Segment your use cases by difficulty, volume, latency need, and data sensitivity; a vendor may win one segment and lose another, and a portfolio (frontier model for hard cases, small model for volume) often beats a single winner. Build the bake-off set from real or realistic tasks with rubrics, sized so differences exceed noise, and include adversarial and edge cases. Run identical prompts first, then allow each vendor its best-practice tuning — report both, because "best with our prompt" and "best achievable" answer different questions.

Score the full cost picture:

```
cost per successful task = (tokens_in x p_in + tokens_out x p_out + retries + review)
                           / tasks meeting quality bar
also: p50/p95 latency at your concurrency, rate limits, error rate, cache discounts
```

Beyond the bake-off, evaluate: data handling (retention, training use, residency, subprocessors), security certifications, SLA and status history, version pinning and deprecation notice, fine-tuning and eval tooling, support quality, pricing mechanics (committed-use discounts, batch pricing), and exit costs — how hard is it to leave, really, tested by actually running your golden set on the runner-up quarterly. Commercial leverage comes from credible alternatives; a maintained fallback is both insurance and negotiation power.

Procurement traps hide in terms: output ownership, indemnification for IP claims, liability caps relative to your exposure, price-change clauses, and whether your data may train their models. In regulated industries, add model-risk documentation, audit rights, and regulator notification duties.

## Diagram

```text
        [Vendors shortlisted]
            |
            v
        [Same tasks, blind scoring]
            |
            v
        [Cost per successful task]
            |
            v
        [Terms: data, SLA, residency]
            |
            v
        [Pilot -> contract with exit]
```

## Worked example

Hypothetical: three vendors bake off on 1,200 document-understanding tasks. Vendor A: 91% task success, $0.11 per successful task, p95 latency 4.2s. Vendor B: 90% success, $0.06 per success, p95 2.8s, but no EU residency. Vendor C (open-weight, self-hosted): 87% success, $0.03 per success at expected utilisation, full data control. Decision: B for general traffic, A for the hardest 15% routed by confidence, C for the regulated EU workload where residency is mandatory. Blended cost per success lands near $0.055 with quality above any single-vendor option. Hypothetical numbers; the portfolio answer is the pattern to remember.

Contract structure deserves the same rigour as model quality. Negotiate committed-use discounts only against demand you can forecast, because unused commitments convert flexibility into sunk cost. Seek price-protection windows, advance deprecation notice measured in months, and service credits tied to measured availability rather than marketing uptime. Clarify who owns fine-tunes, prompts, and evaluation data, and what happens to them at termination. For strategic vendors, a joint roadmap review cadence and named support escalation path often matter more in an incident than a small per-token discount negotiated at signing.

## Comparisons & trade-offs

| Criterion | What to measure | Common trap |
|---|---|---|
| Quality | Task success on your golden set, by slice | Trusting public benchmarks |
| Cost | Per successful task incl. retries/review | Comparing per-token list prices |
| Latency/reliability | p95 at your concurrency, error rate, SLA | Testing one request at a time |
| Data/compliance | Retention, residency, certifications, DPA | Assuming enterprise tier = compliant |
| Commercial | Deprecation notice, price protection, exit | Signing before testing the fallback |

## Failure modes & traps

- Bake-off on demo prompts chosen by the vendor, or on tasks unlike production.
- Identical-prompt-only testing that penalises a model needing different formatting — or tuned-only testing hiding integration effort.
- Ignoring rate limits and p95 latency until launch traffic hits them.
- Single-vendor dependence with no tested fallback; deprecation becomes a crisis.
- Evaluating quality and price but not data terms, then failing security review after selection.
- Letting the evaluation go stale: last year's winner may be this year's laggard.

## Interview follow-ups

**Q1. How do you run a bake-off?** Segment workloads, build a representative scored task set, test identical then tuned prompts, and compare cost per successful task, latency, and slice quality.

**Q2. What beyond quality matters?** Data handling, residency, SLA, version pinning, deprecation terms, support, and tested exit options.

**Q3. One vendor or portfolio?** Portfolio when workloads differ in difficulty, volume, or sensitivity; routing by confidence often beats any single choice.

**Q4. How do you keep leverage?** Maintain a qualified fallback, re-run the golden set quarterly, and negotiate price/deprecation protections while alternatives are credible.

**Q5. How do you present the decision?** Evidence table per segment, unit economics, risks with mitigations, and the trigger conditions for revisiting.

## Cheat sheet

- Workloads first; vendors compete per segment, portfolio often wins.
- Bake-off: representative tasks, rubrics, identical + tuned prompts.
- Compare cost per successful task, p95 latency, slice quality.
- Check retention/residency/DPA, pinning, deprecation, exit — before signing.
- Keep a tested fallback; re-evaluate quarterly.
