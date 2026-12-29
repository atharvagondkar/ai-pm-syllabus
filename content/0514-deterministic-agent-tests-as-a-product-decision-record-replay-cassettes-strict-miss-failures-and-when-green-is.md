---
title: 'Deterministic agent tests as a product decision: record/replay cassettes, strict-miss failures, and when green is false confidence'
group: Latest — Dec 2026 update
order: 514
---

# Deterministic agent tests as a product decision: record/replay cassettes, strict-miss failures, and when green is false confidence

> Agent test cassettes · AI PM

## Definition

A record/replay test cassette is a stored set of real model and tool request/response pairs, recorded once and replayed in CI with no upstream call, so the deterministic code around the model — prompt construction, parsing, tool dispatch, retries, state handling, guardrails — runs exactly as recorded, offline, in seconds, for zero tokens. The product decision is the miss policy: when a request does not match any recording, does the test fail loudly (strict miss), forcing a deliberate re-record and diff review, or does it quietly call the live model, store the fresh answer and pass (cache-on-miss)? Strict miss makes a prompt, tool-schema or model change visible as a test failure a human must approve. Cache-on-miss silently approves exactly the changes the suite exists to catch.

> Evidence note: seed post by Bernard Tavares, 2026-12-28 (strict-miss `CassetteMissError` with cassette name and hash, SHA256 of canonical request, record wraps retries and circuit breaker, replay gateway with no upstream, cache-on-miss rejected); creator claims are author-claimed/unverified. Hypothetical numbers are labelled.

## Boundary — what this is not

Cassettes are recorded real responses served at the gateway so deterministic agent code runs offline. They are not hand-written mocks or test doubles (AI Engineering 0107 Testing: mocks encode your assumptions), not trace replay (System Design 0485 eval platform: re-executing a candidate configuration against recorded production traces and scoring it, with the model still in the loop), and not eval gates or golden sets, which score the quality of new live outputs. Cassette-green proves the shell still behaves as recorded, for recorded inputs. It never proves the live model still answers that way, or that the recorded answer was good. Keeping those claims separate, in writing, is most of the PM work here.

## Intuition

Think of the cassette suite as a flight simulator with recorded weather. It proves the crew and the aircraft systems respond correctly to conditions that actually occurred, cheaply and repeatably, in any weather the team chooses to replay. It does not prove today's weather, and a simulator session that quietly substitutes live weather whenever the recording runs out — cache-on-miss — is worse than no simulator, because the crew believes they were tested against the recorded storm when they were not. Flaky, slow, token-burning live-model suites train teams to ignore red builds; a cache-on-miss suite trains them to trust green builds that mean nothing. The second failure is quieter and more expensive.

## How it works / Formal framework

- **Strict-miss as release policy.** On the PR gate, replay only: no upstream object, no API keys in CI, a miss fails naming the cassette and request hash. The fix is an explicit re-record whose diff — what changed in requests and responses, especially tool choice — is reviewed like code. A miss is a question for a human, not a cache fill.
- **Cache/record only where a human is present.** Local iteration and eval exploration may cache or record behind an explicit command with a named cassette, because speed matters and spend is visible. What cache semantics must never do is approve a merge.
- **The gate stack, one mechanism per question.** PR: cassette replay (deterministic shell, $0, minutes, blocking). Nightly/release: live evals on golden slices (model quality, slice-level thresholds, blocking at release). Scheduled drift check: fresh answers compared with recorded expectations (has the model moved?). Online: tool-choice distribution and outcome monitoring (production inputs nobody recorded). Each gate is labelled with what it cannot prove.
- **Re-record diff as a PM-readable artefact.** Grouped by cause, highlighting tool-choice and format changes, declaring whether this is an intentional prompt change or model drift, with an owner who blessed it. Anonymous auto-re-recording — baseline replacement as a side effect — is banned by tooling, not by convention.
- **False-confidence metrics.** Cassette age and coverage, share of the suite that is replay-only, miss rate after prompt changes, re-record churn and review latency, live-drift delta, escaped regressions, and CI token spend on the PR gate, which should be exactly zero; any spend is a policy-breach alarm.

$$ \text{green}_{\text{cassette}} = \text{shell behaves as recorded} \qquad \text{green}_{\text{cassette}} \nRightarrow \text{model quality} \;\lor\; \text{live behaviour} $$

$$ \text{miss} \xrightarrow{\text{strict}} \text{human review} \qquad \text{miss} \xrightarrow{\text{cache}} \text{silent baseline replacement} $$

The PM artefacts are three: the gate table (mechanism by cadence by what it proves by cost by blocking), the miss-policy rule in one sentence, and the false-confidence dashboard. If a team can only show a green tick and an aggregate eval score, none of the three exists.

## Diagram

```text
Prompt / tool-schema / model change
              |
              v
PR gate: cassette replay (no upstream, $0, deterministic)
   |                    |
   | all hit            | miss -> CassetteMissError (name + hash)
   v                    v
shell proven      explicit re-record -> grouped diff -> human review
                        | approve              | reject
                        v                      v
                  new baseline lands      change is fixed, not blessed

Nightly: live evals on golden slices (quality)   Drift check: fresh vs recorded
Online:  tool-choice + outcome monitoring         CI token spend must stay 0
```

## Worked example

Hypothetical numbers, labelled as such: a prompt edit touches 180 recorded requests. Under cache-on-miss, all 180 miss, CI quietly spends a hypothetical $6, assertions pass on 179 fresh answers including 23 where tool choice flipped, aggregate eval quality moves 0.4 points, and the regressed answers become the new baseline — production tickets follow. Under strict-miss, the same PR shows 180 named failures and a grouped re-record diff in which the 23 tool-choice flips are visible before merge; a slice eval on that request class shows tool-choice accuracy falling from a hypothetical 94% to 71%. Numbers are invented; invisible baseline replacement versus reviewed diff is the lesson.

## Comparisons & trade-offs

| Policy | Wins when | Loses when |
| --- | --- | --- |
| Strict-miss PR gate | Prompt/tool changes must be reviewed; CI must be free and deterministic | Canonicalisation noise creates false misses — fix fixtures, not policy |
| Cache-on-miss everywhere | Local iteration speed, assertion development | On any gate: silently approves the change under test |
| Live evals on every PR | Small, cheap suite, stable provider | Flake, cost, latency return; scores quality, does not pin shell behaviour |
| Soft gate (`continue-on-error`) | Flaky judge calls must not block merges during adoption | Becomes permanent; red is trained to be ignored |

## Traps

- Reading cassette-green as model assurance, or eval-green as shell assurance.
- Fixing an escaped regression by adding tests while leaving cache-on-miss on the gate.
- Aggregate eval scores hiding a slice collapse in tool choice or one request class.
- Bulk re-record without diff review — snapshot-blessing with extra steps.
- Flipping to strict-miss overnight with noisy canonicalisation, so the team routes around the gate within a week. Instrument report-only first, kill noise misses, then enforce.

## Follow-ups

**1. Engineers say strict-miss slows every prompt tweak. Answer?** Local record/cache stays fast; what changes is that merging requires a reviewed diff. Measure re-record review latency and keep it small with grouped diffs. The cost removed was never speed — it was unreviewed approval.

**2. How do you tell intentional change from model drift?** Intentional change arrives with a prompt diff in the same PR and misses concentrated on affected requests. Drift arrives with no code change, on the scheduled live comparison, across unrelated cassettes. Require the PR to declare which it is.

**3. What replaces the single green tick on the release checklist?** Separately labelled gates — cassette replay, live eval slices, drift check, online monitors armed — each with owner, timestamp and what it cannot prove.

**4. Who may bless new behaviour?** Named owners per cassette area, CODEOWNERS-style review on cassette paths, and a churn metric. Blessing is a product decision about expected behaviour, not a test-maintenance chore.

**5. When is cache-on-miss right?** Wherever a human is present, spend is visible and nothing merges on its say-so: local iteration, assertion development, eval exploration.

## Mastery check

You can state, for one agent feature, the gate table with what each gate proves and cannot prove; explain in one sentence why cache-on-miss on a PR gate approves the change under test; name the metrics that expose false confidence, including the zero-spend alarm; and describe a rollout — report-only instrumentation, noise-miss fixes, then strict enforcement with a fast re-record path — that does not block the team.

## Sources

- Bernard Tavares, 2026-12-28 — https://lnkd.in/p/d-EDp_pN (seed; author claims unverified)
- Syed Mohammed Faham, agentsnap PR-replay + nightly-live cadence (author-claimed) — https://www.linkedin.com/posts/iamfaham_agentsnap-activity-7487854624536780800-79lK
- Anthropic, Demystifying evals for AI agents (Jan 2026) — https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents
- Promptfoo caching documentation (cache-on-miss semantics) — https://www.promptfoo.dev/docs/configuration/caching/
