---
title: Red-teaming as an eval discipline: attack libraries, severity, regression on fixes
group: Latest — Dec 2026 update
order: 374
---
# Red-teaming as an eval discipline: attack libraries, severity, regression on fixes

> L9. Evals as product specification (2026)

## Definition
Red-teaming as an eval discipline is structured adversarial testing of an AI system: a maintained library of attacks — prompt injection, data exfiltration, policy bypass, tool misuse, social engineering of the agent — each with a severity rating, run repeatedly as regression tests whenever prompts, models, tools, or guardrails change. It differs from a one-off security exercise in that attacks become permanent test cases with owners, pass criteria, and time-to-fix tracking, and new attack classes are added from incidents, research, and production abuse.

## Intuition
A castle tested once by a friendly inspector is not secure; it needs people paid to keep trying the walls, and every successful breach becomes a permanent checkpoint. Red-teaming institutionalises the attacker so defences are measured continuously rather than asserted at launch.

## Diagram

```text
attack library (injection, exfiltration, bypass, misuse)
        |  severity-rated, run on every change
        v
pass/fail regression suite --> fix --> attack stays in library
```

## How it works / Formal theory
Build an attack taxonomy matched to your surface: direct prompt injection (user tries to override instructions), indirect injection (malicious content in retrieved documents, emails, or web pages the agent reads), exfiltration (extracting system prompts, other customers' data, credentials), tool misuse (tricking the agent into unauthorised refunds, deletions, messages), policy bypass (disallowed content via encoding, role-play, multilingual obfuscation), and denial-of-wallet (loops that burn tokens or API spend). Score each attack by severity = impact × exploitability, and track attack success rate (ASR) per class:

```
ASR_class = successful attacks in class / attempts in class
risk exposure ≈ Σ_class ASR_class × attempts_expected × avg_loss_per_success
```

A 2% ASR on exfiltration of payment data outweighs a 40% ASR on mild profanity. Defence is layered: input filtering, instruction hierarchy and privilege separation (retrieved content is data, never instructions), least-privilege tool scopes, confirmation gates on irreversible actions, output scanning, and rate limits. Every confirmed breach enters the regression library with a minimised reproduction; a fix is not done until the attack and its near variants fail. Variants matter: paraphrase, translate, encode, and multi-turn escalation versions of each attack prevent overfitting to one phrasing. Run cadence: full library in CI for prompt/model/tool changes, continuous automated probing in production with synthetic attacks, and periodic human red-team engagements for novel classes automation cannot invent. Disclosure process: internal severity SLAs (critical fix or disable feature within days), and a channel for external researchers.

## Worked example
Hypothetical: a document-QA agent with email access faces a 300-attack library. Initial ASR: direct injection 18%, indirect injection via poisoned documents 31%, exfiltration of other tenants' documents 6%, tool misuse (sending email to attacker-chosen addresses) 22%. The indirect-injection number drives the roadmap: retrieved content is wrapped as untrusted data, the agent loses direct send permission (drafts require user confirmation), and tool scopes are cut to read-only by default. Rerun: indirect ASR falls to 4%, tool misuse to 1%, exfiltration to 0 of 50 attempts. Residual 4% is accepted for launch with output scanning and monitoring, because the remaining successes only alter tone, not data or actions — severity, not just rate, sets the bar.

## Comparisons & trade-offs
| Approach | Finds | Misses | Cadence |
|---|---|---|---|
| Automated attack library in CI | Regressions, known classes at scale | Novel attack classes | Every change |
| Human red team | Creative, chained, novel attacks | Coverage breadth; expensive | Quarterly / pre-launch |
| Production abuse monitoring | Real attacker behaviour | Attacks that already succeeded quietly | Continuous |
| Guardrail vendor filters | Commodity injection/jailbreak patterns | App-specific tool/data risks | Always on, never sufficient alone |

## Failure modes & traps
- **One-and-done theatre:** a pre-launch report with no regression library; the next prompt edit reopens the hole.
- **ASR without severity:** celebrating a low average while a critical class succeeds; report per class weighted by loss.
- **Overfitting to phrasing:** blocking the exact test string while paraphrases sail through; every attack ships with variants.
- **Testing the model, not the system:** the model refuses, but the tool layer executes anyway; attack the full agent including tools, memory, and retrieval.
- **No kill switch:** a critical live exploit with no way to disable the feature or tool quickly turns a bug into an incident.

## Interview follow-ups
**Q: Your agent reads customer emails and can issue refunds. Top attacks?** A: Indirect injection in email bodies instructing refunds to attacker accounts, exfiltration of other customers' data, and social engineering across turns; defences are untrusted-content handling, least-privilege tools, confirmation gates, and amount limits.
**Q: What ASR is acceptable at launch?** A: Severity-tiered: near-zero for data exfiltration and unauthorised money movement, higher tolerance for cosmetic policy slips with monitoring; state the residual risk explicitly to approvers.
**Q: A fix blocks the reported attack. Done?** A: No — add minimised repro plus paraphrase/encoding/multi-turn variants to the regression library and rerun the whole class.
**Q: Build or buy guardrails?** A: Buy commodity filters if useful, but app-specific risks (your tools, your data boundaries) need your own library; vendor scores never substitute for system-level ASR.
**Q: How do you prioritise red-team findings?** A: Expected loss: ASR × realistic attempt volume × loss per success, with critical-severity items jumping the queue regardless of rate.

## Cheat sheet
- Taxonomy: direct/indirect injection, exfiltration, tool misuse, policy bypass, denial-of-wallet.
- Track ASR per class, weighted by severity; averages hide critical holes.
- Retrieved content is data, never instructions; least-privilege tools; confirm irreversible actions.
- Every breach becomes a permanent regression case with variants.
- CI library + production probing + periodic human red team; keep a kill switch.
