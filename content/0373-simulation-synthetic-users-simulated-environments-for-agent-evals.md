---
title: Simulation & synthetic users: simulated environments for agent evals
group: Latest — Dec 2026 update
order: 373
---
# Simulation & synthetic users: simulated environments for agent evals

> L9. Evals as product specification (2026)

## Definition
Simulation-based eval runs an agent against simulated users, tools, and environments — LLM-driven personas with goals and hidden state, mock APIs with realistic data, and scenario scripts — so thousands of multi-turn episodes can be tested before real users are exposed. A synthetic user might be an impatient customer who changes their mind mid-refund; a simulated environment returns plausible flight inventory, payment failures, and policy documents. The output is a distribution of episode outcomes (resolved, escalated, abandoned, policy violated) under controlled, repeatable conditions.

## Intuition
Flight simulators let pilots practise engine failure without crashing planes. Agent simulation does the same for rare, expensive, or dangerous conversations: the abusive user, the double-booking race, the customer who pastes a password. You accept that the simulator is not reality in exchange for volume, safety, and the ability to rerun the exact scenario after every fix.

## Diagram

```text
agent <--> simulated user (persona, hidden goal)
       <--> mock tools / environment (state, failures)
        |
   thousands of episodes --> failure clusters before real users
```

Primary source: Yao et al., tau-bench (simulated user + tool environment), https://arxiv.org/html/2406.12045

## How it works / Formal theory
Three components need design. The user simulator: a model prompted with a persona, a goal, private facts it reveals only when asked, and behaviour rules (patience budget, likelihood of going off-script). The environment: stateful mock tools whose responses depend on prior calls — a booking exists only after creation, inventory depletes — because stateless mocks teach agents that actions have no consequences. The scenario library: a coverage matrix over intents × difficulty × persona traits × edge conditions, weighted toward production frequency but deliberately over-sampling high-severity rarities. Validate the simulator itself: compare simulated episode outcomes against real traces on matched scenarios and track sim-to-real correlation of success rates by slice. If simulation says slice A beats slice B and reality reverses it, the simulator is misleading for that slice. Watch for simulator artefacts: LLM users are typically more articulate, patient, and cooperative than real users, rarely typo, and may leak their instructions or accept nonsense. Mitigations include persona prompts grounded in real transcripts (with consent and redaction), injecting noise (typos, interruptions, topic switches), capping simulator cooperativeness, and calibrating difficulty so simulated success rates sit slightly below real ones — a conservative simulator is a useful one. Cost maths favour simulation: a simulated episode costs model tokens only, often cents, versus recruited human testers at tens of dollars per session.

## Worked example
Hypothetical: a telecom support agent is tested on 2,000 simulated episodes across 40 scenarios before launch. Overall simulated resolution is 81%. Slices reveal weakness: users who switch topic mid-task resolve at 54%, and a persona instructed to be terse and typo-prone resolves at 61%, versus 88% for cooperative verbose users. Two fixes follow — explicit topic-switch acknowledgement and confirmation summaries for terse users. Simulated resolution rises to 87%. In a 5% production canary, real resolution is 79% and the slice ranking matches simulation (topic-switchers worst), giving sim-to-real rank correlation the team trusts for regression testing, while treating absolute simulated numbers as optimistic by roughly 8 points.

## Comparisons & trade-offs
| Method | Scale | Realism | Best for |
|---|---|---|---|
| Simulated users/tools | Thousands of episodes, repeatable | Artefacts: too cooperative, clean language | Regression, rare/dangerous cases, pre-launch |
| Human testers (recruited) | Tens of sessions | High, but recruited behaviour differs | Usability, tone, trust calibration |
| Production canary | Real traffic slice | Perfect realism, real risk | Final validation, drift detection |
| Static golden dataset | Fixed cases, cheap | No multi-turn dynamics | Unit-level regression |

## Failure modes & traps
- **Simulator–reality gap:** optimising for polite LLM users while real users are terse, emotional, and ambiguous; ground personas in real transcripts and inject noise.
- **Cooperation leak:** the simulated user hints at the answer or accepts wrong resolutions; score outcomes against environment state, not user satisfaction alone.
- **State-free mocks:** tools that always succeed hide missing error handling; mocks must fail, time out, and contradict.
- **Coverage theatre:** 2,000 episodes of five easy scenarios; report coverage across the scenario matrix, not raw episode count.
- **Self-grading loop:** same model family as agent, simulator, and judge compounds shared blind spots; diversify at least the judge.

Scenario libraries need the same curation as golden datasets: versioned, owned, and pruned when scenarios stop representing production. Promote real incidents into scenarios within days while details are fresh, and retire scenarios whose failure modes have been structurally eliminated. Simulator model upgrades are version changes requiring re-validation of sim-to-real correlation, since a smarter simulated user may quietly become a less realistic one. Track scenario coverage against production intent mix quarterly so the library drifts with the product, not away from it.

## Interview follow-ups
**Q: When is simulation worth building?** A: Multi-turn, stateful, or risky workflows where real-user testing is slow or dangerous, and where regression volume matters; not for single-turn Q&A a golden set covers.
**Q: How do you know the simulator is trustworthy?** A: Validate against real traces: slice-level rank correlation and a stable optimism offset; re-validate after major product or population changes.
**Q: Simulated success is 90%, production is 70%. Response?** A: Diff the populations: persona traits, language noise, tool failure rates; recalibrate difficulty and treat simulation as relative, not absolute, until the gap closes.
**Q: What scenarios go in the library?** A: Production-frequency-weighted intents plus over-sampled high-severity rarities: abuse, PII disclosure, payment failure, topic switches, contradictory instructions.
**Q: Who owns scenario upkeep?** A: The PM owns the coverage matrix and severity weighting; engineering owns mock fidelity; both review failures weekly and promote real incidents into scenarios.

## Cheat sheet
- Simulator = persona + goal + hidden facts + patience rules; environment must be stateful.
- Score end state, not simulated-user politeness.
- Validate sim-to-real by slice ranking; expect simulated numbers to run optimistic.
- Inject typos, interruptions, tool failures; over-sample rare high-severity cases.
- Report coverage across the scenario matrix, not episode count alone.
