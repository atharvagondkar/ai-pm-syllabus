---
title: release management, feature flags, phased rollout, rollback
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 42
---
# release management, feature flags, phased rollout, rollback

## Definition
Release management is the controlled movement of software from build to production: versioning, environments, approvals, deployment, verification, and rollback. A feature flag (toggle) is a runtime configuration switch that enables or disables behaviour without redeploying, allowing deploy and release to be separated. Phased rollout exposes a change to increasing slices of users — internal, 1%, 5%, 25%, 50%, 100% — with metric gates between steps. Rollback returns to the previous known-good version or flag state when gates fail.

## Intuition
Deployment risk scales with blast radius and detection time. Flags and phases shrink both: a defect affecting 1% of traffic for 30 minutes is an incident note, while the same defect at 100% over a weekend is a headline. The PM's interest is not the pipeline mechanics but the decision rights: who can halt, on what evidence, and how quickly.

## How it works / Formal theory
Flag types (Fowler): release toggles (short-lived), experiment toggles (A/B), ops toggles (kill switches), and permission toggles (entitlements). Each needs an owner and expiry; stale flags multiply test combinations — n flags imply up to 2^n states. Rollout gates use guardrail metrics with pre-agreed thresholds:

```
Advance if, over the bake window:
  error rate delta < +0.1pp vs control, p95 latency delta < +50ms
  payment success rate delta > -0.2pp, no Sev-1/2 incidents
Halt/rollback if any guardrail breaches for 2 consecutive windows
```

Techniques: canary releases, blue-green deployment (two production environments, switch traffic), dark launches (code live, feature hidden, load tested with mirrored traffic), and ring deployments by geography or tenant. Database changes need expand-and-contract migrations so old and new code coexist during rollback. Error budgets from SRE practice can gate release velocity: exhausted budget means reliability work takes precedence over features.

## Diagram

```text
        [Feature flag default off]
            |
            v
        [Internal -> % rollout]
            |
            v
        [Monitor metrics + errors]
            |
            v
        [Ramp to 100% or rollback]
            |
            v
        [Remove flag + clean up]
```

## Worked example
Hypothetical: a new checkout retry logic ships behind a flag. Internal users 1 day, then 1% of traffic (about 4,000 sessions/day) for 24 hours: payment success +0.3pp, error rate flat. At 10%, p95 latency rises 180ms because retries hammer a downstream service; the gate halts advancement, the flag stays at 10% while engineers add backoff with jitter, then rollout resumes. Total customer impact of the defect: roughly a tenth of traffic saw slower checkout for a day, versus all traffic had it launched at 100%.

## Comparisons & trade-offs
| Technique | Blast radius | Rollback speed | Cost |
|---|---|---|---|
| Big-bang release | 100% | Redeploy, slow | Lowest tooling |
| Feature flags | Configurable % | Seconds | Flag debt, test matrix |
| Canary | Small % first | Traffic shift | Needs good metrics |
| Blue-green | Switchable 100% | Instant switch back | Double infrastructure |
| Dark launch | No user visibility | Flag off | Load without feedback |

## Failure modes & traps
- Flag debt: release toggles never removed, so nobody knows which code path production actually runs.
- No guardrail thresholds agreed in advance, turning halt decisions into arguments during an incident.
- Rollback that fails because a database migration was irreversible — untested rollback is a hope.
- Rolling out on Friday evening or during peak sale without staffing to watch gates.
- Experiment and release flags conflated, so an A/B test's control group gets contaminated by a phased ramp.

## Interview follow-ups
**Q1. When would you not use a feature flag?** Tiny low-risk copy fixes, or where flag evaluation itself adds latency/complexity in a hot path; also security fixes should not be toggleable back on.
**Q2. Metrics at 5% look fine but sample is small. Advance?** Compute detectable effect: if 5% cannot detect a 0.2pp success drop, extend bake time or accept and document the risk.
**Q3. Who can call rollback?** Pre-delegated: on-call engineer or incident commander against written thresholds, no executive approval needed.
**Q4. How do flags interact with mobile releases?** Server-driven flags rescue slow app-store cycles; ship dormant code, enable remotely, but mind version skew across old app versions.
**Q5. Flag cleanup process?** Owner and expiry at creation, dashboard of flags older than 30/60 days, removal ticket created with the feature ticket.

## Signals & measurement
Measure release health: deployment frequency, change failure rate, time to restore, and percentage of rollouts halted by gates. A gate that never halts is either perfectly calibrated or decorative; investigate which. Track flag age and count as debt metrics with the same seriousness as code coverage.

## PM practice notes
Write the rollout plan into the launch document before code is finished: flag name, ramp steps, bake duration at each step, guardrail thresholds, dashboard links, halt authority, and customer-communication triggers. Decide segmentation deliberately — random percentage, geography, tenant tier, or app version — because each answers a different risk question and biases metrics differently. Keep a release calendar avoiding peak trading, salary days, and other teams' launches, since simultaneous changes make metric attribution impossible. After full rollout, schedule flag removal and a short release retrospective: gate performance, detection time, and whether thresholds were too tight or too loose. Release skill compounds; teams that practise small rollouts weekly handle the rare big one calmly.

## Cheat sheet
- Separate deploy from release; flags make rollback a config change.
- Ramp 1→5→25→50→100% with metric gates and bake windows.
- Guardrails pre-agreed: errors, latency, core conversion, incidents.
- Expand-and-contract migrations keep rollback possible.
- Every flag: owner, type, expiry; delete release toggles promptly.
