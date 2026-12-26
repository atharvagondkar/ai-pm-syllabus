---
title: fraud detection stack (rules, ML models, device/behavioural signals, consortium data)
group: TRACK D — Fintech Domain and Regional Depth
order: 239
---
# fraud detection stack (rules, ML models, device/behavioural signals, consortium data)

## Definition

A fraud detection stack is the layered system that decides, in milliseconds to minutes, whether a transaction, login, or account action is legitimate: data signals (device, behavioural, network, consortium), rules engines, machine-learning models scoring risk, case management for analyst review, and feedback loops from confirmed fraud and chargebacks. No single layer suffices; the stack's job is to catch evolving attacks while letting good customers through with minimal friction, at a cost per decision the business can bear.

## Intuition

Fraud defence is an adversarial classification problem where the opponent studies your defences and adapts. Rules catch known patterns instantly and explainably but age quickly. Models generalise from data but drift and can be probed. Device and behavioural signals raise the attacker's cost of looking like a genuine customer. Consortium data — shared signals across institutions — sees attacks no single firm can. The product craft is orchestration: cheap checks first, expensive models where they matter, human review for the ambiguous middle, and constant measurement of both fraud caught and good business blocked.

## Diagram

```text
Transaction -> signals (device, behaviour, consortium) -> rules + ML
  score -> approve / step-up / review / decline by expected loss
```

## How it works / Formal theory

Signal layers: identity and account history; device fingerprinting and emulator/bot detection; behavioural biometrics (typing, navigation patterns); network/IP reputation and geolocation consistency; transaction context (amount, merchant category, velocity across cards/accounts/devices); and consortium signals such as shared email/phone/device risk and confirmed-fraud lists. Rules encode hard policies (sanctioned geographies, velocity caps, known attack patterns) with immediate effect. ML models output a risk score estimating probability of fraud; decisioning maps score bands to approve, challenge (step-up authentication), review, or decline, tuned by expected value:

```
Expected loss if approved = P(fraud) x loss amount
Approve when expected loss < margin + customer-lifetime cost of false decline
Review when analyst cost < expected loss reduction from human judgement
```

Labels arrive late and biased — chargebacks weeks later, only for transactions that were approved — so training must handle label delay, class imbalance (fraud often well under 0.1% of transactions), and feedback loops where declined transactions never reveal their true label. Champion-challenger testing, drift monitoring, and rapid rule deployment for live attacks complete the operating model.

## Worked example

Hypothetical: an e-commerce processor scores 10 million transactions monthly with a 0.08% fraud rate (8,000 fraudulent). The model at the chosen threshold catches 85% of fraud value while challenging 2% of good transactions and declining 0.3%. Tightening the threshold to catch 92% of fraud would decline 1.1% of good transactions — at an assumed $60 average ticket and 20% merchant margin, false-decline margin loss quickly exceeds fraud saved, and merchants churn over approval rates. The optimum is therefore set by economics per segment: high-ticket, high-risk categories get stricter bands; low-risk repeat customers get near-invisible checks.

Vendor evaluation deserves the same rigour as model development. Fraud platforms differ in signal coverage, data consortium depth, decision latency, rule flexibility, and explainability; procurement should test them on the firm's own historical transactions, including attack periods, rather than vendor-selected benchmarks. Contract terms should cover data ownership, model-update transparency, uptime during peak and attack conditions, and exit portability of rules and history. Build-versus-buy decisions hinge on differentiation: commodity signals and case management are usually bought, while proprietary data and decisioning tuned to the firm's customers may justify building. Either way, the firm retains accountability for customer outcomes and regulatory expectations.

## Comparisons & trade-offs

| Layer | Strength | Weakness | Role |
|---|---|---|---|
| Rules | Instant, explainable, precise for known attacks | Brittle, maintenance grows | Hard policies, live-attack response |
| ML models | Generalise, rank risk finely | Drift, label delay, opacity | Core scoring |
| Device/behavioural | Hard for attackers to fake at scale | Privacy, false positives on shared devices | Signal enrichment |
| Consortium data | Sees cross-institution attacks | Coverage/quality varies, governance | Shared risk signals |
| Analyst review | Judgement on ambiguity | Slow, expensive per case | Middle band, investigations |

## Failure modes & traps

- Optimising catch rate while ignoring false declines; the business bleeds margin and merchants quietly leave.
- Training on stale labels during a new attack wave, so the model confidently approves the novel pattern.
- Rules accumulating for years without owners, interacting unpredictably and blocking legitimate segments.
- Device signals treated as identity proof; emulators and device farms industrialise spoofing.
- Review queues sized for average days, collapsing during attack spikes when they matter most.
- No feedback path from chargebacks and analyst decisions into training data and rule tuning.

## Interview follow-ups

**Q: How do you set a fraud-score threshold?**
A: By expected value per segment: fraud loss avoided versus margin and lifetime value lost to false declines, plus challenge/review costs — validated on recent data and monitored as attack mix shifts.

**Q: Rules or ML — which first for a new product?**
A: Rules and vendor signals for immediate coverage, instrumenting data collection from day one; ML once labelled volume justifies it, with rules retained for hard policies and rapid response.

**Q: How do you handle label delay and imbalance?**
A: Train on matured labels, weight recent patterns, use proxy labels (alerts, analyst confirms) carefully, and evaluate with precision/recall at operating thresholds rather than raw accuracy.

**Q: An attack is live and losses are spiking. What do you do in the first hour?**
A: Identify the pattern, deploy targeted rules (velocity, device, geography, BIN ranges), step up challenges for the affected segment, staff review queues, and communicate with merchants — then convert learnings into model features.

## Cheat sheet

- Stack: signals → rules → ML score → approve/challenge/review/decline → feedback labels.
- Threshold by expected value: P(fraud) x loss vs margin + false-decline cost.
- Fraud is rare (<0.1% typical); judge precision/recall at the operating point.
- Labels are delayed and biased; drift monitoring and champion-challenger are mandatory.
- Consortium and device signals raise attacker cost; neither is proof alone.
- Measure fraud bps and approval rate together, always.
