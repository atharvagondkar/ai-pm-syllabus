---
title: 'The change-first bet, memory as moat, and build-vs-buy for incident agents'
group: Latest — Dec 2026 update
order: 485
---
# The change-first bet, memory as moat, and build-vs-buy for incident agents

> Incident / RCA agents (2026)

## Definition

Three product bets decide whether an incident agent compounds or stalls. First, the change-first bet: order the investigation around recent changes — deploys, config flips, feature flags, experiments, scaling events — before symptoms, because changes are causally upstream of most incidents while symptoms are shared by every downstream victim. Khoj.AI's V1-to-V2 jump is the public evidence: checking changes first, an agent loop over typed tools, a service-catalogue dependency map, caller/proxy/callee viewpoints and incident memory took reported accuracy from about 38% to above 80%, with the builder crediting rigour and a senior engineer's playbook over a smarter model. Second, memory as moat: every investigated incident, voted on and outcome-checked, makes the next investigation start smarter, and that corpus is specific to your services, failure modes and fixes — a vendor cannot download it. Third, build-vs-buy: vendors sell investigation harnesses, specialised SRE models and workflow layers, but your change timeline, catalogue hygiene and incident memory remain yours to build or neglect either way.

> Evidence note: built from the Meesho Khoj.AI engineering blog (primary source) plus public LinkedIn posts paraphrased 2026-12-29. Accuracy, MTTR and hours-saved figures are author/vendor-reported and are **not comparable** across systems — ground truth, alert mix, lab vs production, and diagnosis vs remediation all differ. Worked examples are hypothetical unless a source is named.

## Intuition

Symptom-first investigation blames the service that paged you. In a microservices graph the alerting service is usually a victim: its latency is high because a dependency slowed, a deploy changed a timeout, or a flag flipped a code path. A small lab study in this sweep makes the point starkly — an alert-only baseline blamed the alerting service 29 times in 30. Change-first inverts the search: list what changed in the blast radius recently, then test each change as a hypothesis against telemetry. It works because the base rate is on your side — most production incidents follow a change — and it fails honestly when the cause is not a change (a dependency's outage, capacity exhaustion, a slow leak), which is why the playbook needs a symptom-and-dependency branch after the change branch comes up empty. Memory compounds the same way a senior engineer's intuition does: 'we saw this shape in March, it was the connection pool, here is the evidence pattern.' Cold start is the hard part — before memory exists, the agent is a generic investigator — so early product work is seeding memory from postmortems and making every investigation write back a structured, vote-weighted record.

## How it works / Formal framework

- **Sequence the investigation change-first.** Deploy/config/flag/experiment/scaling timeline for the alerting service and its dependencies first; symptom drill-down second; dependency walk third. Encode the order in the playbook and tools, not in prompt hope.
- **Design the non-change branch.** When no recent change explains the alert, pivot to saturation, dependency health and external causes, and say so explicitly. Change-first is a prior, not a conclusion; decoy deployments in evaluation keep it honest.
- **Treat memory as the moat, with poisoning defences.** Feedback-weighted ranking (human vote above similarity above recency, as Khoj reports), downvoted memories flagged and re-verified, evidence attached per entry, edit/delete for bad records. Memory that reinforces its own wrong conclusions is worse than no memory.
- **Own the unglamorous dependencies.** Service-catalogue hygiene, change-event ingestion, telemetry quality and postmortem discipline are product dependencies with owners and SLAs. The agent's ceiling is set by these, whoever builds the harness.
- **Build vs buy on the right seam.** Buy the harness, workflow and model layer if a vendor proves accuracy on your replayed incidents; build/own change data, catalogue, memory and evaluation truth set. Never outsource the denominator: your eval set is your negotiating power.

The quantitative spine of the decision is:

$$P(\text{cause}\mid\text{alert})\propto P(\text{alert}\mid\text{cause})\times P(\text{cause})\qquad P(\text{recent change})\gg P(\text{spontaneous failure})$$

Change-first is Bayesian triage: the prior over recent changes is high, so test those hypotheses first and let telemetry update. The failure mode is prior capture — forcing a change explanation when evidence points elsewhere — which decoy changes and an explicit non-change branch guard against.

## Diagram

```text
Alert + dependency blast radius
        |
        v
Change timeline: deploys, flags, config, scaling
        |
        v
Hypotheses ranked by prior x evidence
        |
        v
Memory: similar past incidents, vote-weighted
        |
        v
Verdict or abstention, written back to memory
```

## Worked example

Hypothetical worked example (illustrative numbers only). A platform team must choose: build an incident agent internally (two engineers, two quarters) or buy a vendor AI SRE. They refuse to decide on demos and instead build the asset both options need: a replay set of 120 past incidents with postmortem-confirmed root causes, telemetry snapshots and change timelines. The vendor, replayed on this set, diagnoses 71% correctly; a thin internal prototype — change-first playbook, typed tools over existing telemetry, memory seeded from postmortems — reaches 66% in six weeks, with most misses traced to catalogue gaps (missing dependency edges) rather than reasoning. The decision becomes legible: buy the vendor harness for workflow and coverage now, contractually keep memory and eval data portable, and fund catalogue hygiene plus the replay set as owned assets, because those raised both options' scores and are the moat either way. The kill criterion is stated up front: if the vendor cannot beat the internal prototype on the replay set after two quarters of memory accumulation, insource.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Build in-house (Khoj-style) | Memory, catalogue and eval compound as owned moat | Two quarters before trust flip; on-call for the agent itself | Large platforms with catalogue/telemetry maturity |
| Buy vendor AI SRE | Fast coverage, workflow layer, specialised models | Accuracy claims on their denominator; memory portability risk | Teams needing coverage now, with replay-based contracting |
| Hybrid: buy harness, own data/eval | Speed plus compounding assets | Integration and contract complexity | Most mid-to-large platforms |
| Copilot-only (summaries, no investigation) | Cheap, low risk | No trust flip; senior still does the work | First step while telemetry/catalogue mature |

Models and harnesses commoditise; your change timeline, catalogue, memory and eval truth set appreciate only for you. Spend owned effort there, rent the rest, re-run replay on any claimed step change.

## Failure modes & traps

- Change-first hardening into change-only: every incident blamed on the nearest deploy, including the ones caused by saturation or a dependency outage.
- Memory launched without poisoning defences, so one wrong-but-upvoted investigation teaches the agent a false pattern it then cites as precedent.
- Buying on vendor accuracy without replaying on your own incidents; their denominator is not your alert mix.
- Neglecting catalogue and change-event hygiene because they are unglamorous, then blaming the model for the resulting ceiling.
- Letting memory and eval data become vendor-locked, surrendering the moat and the negotiating power in one contract clause.

## Interview follow-ups

**1. Why check changes before symptoms?**
Base rates and causal order: most incidents follow a change, and symptoms are shared by victims downstream. Change-first tests the highest-prior hypotheses first, with an explicit branch for non-change causes.

**2. What is the moat in an incident agent?**
Vote-weighted incident memory, catalogue accuracy, change-event completeness and the evaluation truth set — assets specific to your estate that compound per incident and cannot be bought off the shelf.

**3. Build or buy?**
Decide on a replay set of your own incidents, not demos. Buy harness/workflow if it wins on your denominator; own data, memory and eval either way, with portability contracted.

**4. How do you cold-start memory?**
Seed from postmortems and past alert threads as structured records, weight by outcome evidence, and make every new investigation write back. Expect generic-investigator quality until the corpus covers your common failure shapes.

**5. When does change-first mislead?**
Coincidental deploys during an external outage, slow leaks with no triggering change, and capacity exhaustion. Decoy deployments in evals and a stated non-change branch keep the prior honest.

## Mastery check

- Argue change-first from base rates and design its non-change branch.
- Specify memory ranking, poisoning defences and cold-start seeding.
- Run a build-vs-buy decision on an owned replay set with portability terms.
- Name the catalogue/change-data dependencies and their owners.

## Sources

- Meesho engineering blog (primary): From hypothesis to answer — how we took Khoj.AI to 80% accuracy — https://www.meesho.io/blog/from-hypothesis-to-answer-how-we-took-khoj-ai-to-80-accuracy
- Khushal Kumar, seed explainer post on Khoj.AI — https://lnkd.in/p/dtut_Run
- Prateek Dixit, Pocket FM Sherlock AI SRE agent (adoption metrics, no accuracy denominator) — https://www.linkedin.com/posts/prateek-dixit-08a80939_most-engineering-teams-dont-have-an-incident-activity-7457331469494001664-hVIU
- Vijay Shankar, Atomicwork incident workflow layer (ticket as system of record) — https://www.linkedin.com/posts/vshankar90_ai-sre-itsm-activity-7454854526957670400-08cm
- Creator posts above are starting points, not authority: re-verify fast-changing vendor, protocol and pricing claims against primary documentation, and treat reported numbers as author claims until replicated.
