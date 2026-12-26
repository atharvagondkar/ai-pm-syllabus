---
title: incident/postmortem participation
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 44
---
# incident/postmortem participation

## Definition

An incident is an unplanned disruption or degradation of a service, graded by severity from Sev-1 (critical outage) to Sev-4 (minor). Response assigns roles — incident commander, technical lead, communications lead, scribe — and runs a fixed update cadence until mitigation. A postmortem is the blameless written analysis afterwards: timeline, customer impact, root and contributing causes, detection and response quality, and corrective actions with owners and dates.

## Intuition — why this decides outcomes

During an incident the scarcest resource is coordinated attention. The PM rarely adds value debugging; the value is customer-impact clarity (who is affected, how badly, what workaround exists), stakeholder communication that stops executives interrupting engineers, and product decisions under pressure — disable the feature, extend a deadline, compensate users. Afterwards the PM ensures corrective actions compete fairly in the backlog instead of evaporating once adrenaline fades.

Incidents are where AI products meet reality: a model update degrades a slice, a retrieval index goes stale, a vendor outage turns the assistant into an error generator. The PM's incident role — customer impact assessment, communication, and postmortem follow-through — determines whether an incident costs a day or a quarter of trust.

## Core concepts, split apart

Bundled syllabus titles hide several distinct mechanisms. Each sub-concept below is treated on its own terms — what it is, when it dominates, and how it interacts with the others — because interviewers and executives probe exactly the seams between them.

### 1. Incident lifecycle and roles

Detect, triage severity, mitigate, communicate, resolve, review. Roles: incident commander (decisions), tech lead (fix), communications lead (internal and external updates), and PM typically owning customer impact, workaround guidance, and stakeholder updates. Confusing who decides is the most common cause of slow mitigation.

### 2. Severity and customer impact framing

Severity should be defined by customer harm — transactions failing, wrong decisions issued, data exposed — not by which system is down. For AI, silent quality degradation can be severity-1 without any error spike: wrong answers at scale are an incident even when uptime is green.

### 3. Blameless postmortems

The goal is systemic causes: what made the wrong action easy and the right action hard. Timeline from logs, contributing factors (not a single root cause), and corrective actions with owners and dates. Blame produces concealment; concealment produces repeat incidents.

### 4. Corrective action follow-through

Postmortems fail at the action list: vague actions, no owners, no verification. Track completion like product work, verify the fix actually prevents recurrence (test, alert, game-day), and report overdue actions to leadership. Repeat-incident rate is the scoreboard.

### 5. Communication during incidents

Cadence beats completeness: update on a schedule even if the update is still investigating, state customer impact plainly, give workarounds, and never speculate on cause publicly before it is known. Regulated products add notification duties with clocks attached.

## Formal model and formulas

Core measures:

```
MTTD = mean time to detect;  MTTR = mean time to restore
Impact = affected users x duration x severity of harm
Error budget: 99.9% monthly SLO allows ~43 minutes downtime;
              one 30-minute Sev-1 burns roughly 70% of the budget
```

Flow: detect, declare severity, assemble roles, mitigate first (rollback, flag off, failover) before root-causing, communicate every 30 minutes for Sev-1, verify recovery in customer metrics, then postmortem within a few business days. Analysis separates trigger, latent conditions (missing alert, untested rollback), and systemic causes (review capacity, launch pressure), using five whys or contributing-factor mapping. Corrective actions are typed — prevent, detect faster, mitigate faster, reduce impact — and detection or mitigation actions often beat prevention on cost-effectiveness. Sev-1 actions commonly gate related launches until complete.

The governing relationship, in KaTeX form, is:

$$
\text{MTTD} + \text{MTTR} = \text{customer-impact window}, \qquad \text{Error budget burn} = \frac{\text{observed error rate}}{\text{budgeted error rate}}
$$

Detection time often exceeds repair time for AI quality incidents, because no alarm fires on wrong-but-plausible output. Burn rate converts reliability into a release-governance signal: fast burn freezes launches until budget recovers.

## Diagram

<svg viewBox="0 0 640 175" width="100%" height="auto" role="img" aria-label="Mitigate first, explain second, prevent third" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><rect x="20" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="84" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="84" dy="0">Detect and</tspan><tspan x="84" dy="15">triage</tspan></text><line x1="152" y1="88" x2="172" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M172 88 l-7 -4 v8 z" fill="currentColor"/><rect x="177" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="241" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="241" dy="0">Mitigate harm</tspan></text><line x1="309" y1="88" x2="329" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M329 88 l-7 -4 v8 z" fill="currentColor"/><rect x="334" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="398" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="398" dy="0">Communicate</tspan></text><line x1="466" y1="88" x2="486" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M486 88 l-7 -4 v8 z" fill="currentColor"/><rect x="491" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="555" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="555" dy="0">Postmortem and</tspan><tspan x="555" dy="15">fix</tspan></text><text x="320" y="155" text-anchor="middle" fill="currentColor" font-size="12" opacity="0.75">Mitigate first, explain second, prevent third</text></svg>

*Figure: Mitigate first, explain second, prevent third. Read left to right; each box is a decision or state the PM can inspect, and each arrow is where evidence, delay, or risk enters.*

## Worked example

Hypothetical: payment success falls from 92% to 71% at 11:04; an alert fires at 11:09, so MTTD is five minutes. The PM confirms scope — card payments in one region, wallets unaffected — and posts a status update and support macro by 11:15. The incident commander rolls back a retry-logic flag at 11:32 and success recovers by 11:40. The postmortem finds retries amplified a downstream timeout, and the guardrail dashboard averaged across regions, masking the drop initially. Actions: per-region alerting, a retry budget cap, and a one-click rollback runbook, each owned and dated.

## Worked example 2 — the numbers, end to end

A prompt change raises AI support agent hallucinated-policy answers from 0.3% to 2.1% of conversations. Volume is 30,000 conversations/day, so about 540 extra wrong answers daily. Detection via sampled human review takes 26 hours — roughly 585 wrong answers before mitigation (flag rollback, 10 minutes). The postmortem finds the eval gate covered accuracy on FAQs but not policy questions. Corrective actions: policy slice added to golden set, automated groundedness check in CI, alert on sampled-review failure rate with 4-hour detection target. Cost of detection delay dwarfs cost of fix — the investment case writes itself.

## Comparisons and trade-offs

| Approach | Strength | Weakness |
|---|---|---|
| Mitigate first | Restores users fastest | Recurrence if follow-up slips |
| Root-cause first | Fixes properly once | Prolongs customer harm |
| Blameless postmortem | Honest timelines, systemic fixes | Needs discipline to stay blameless |
| Blame-oriented review | Feels accountable | Teaches concealment |
| Actions in normal backlog | Transparent trade-offs | Starved by feature pressure |
| Launch-gating Sev-1 actions | Guaranteed follow-through | Visibly slows roadmap |

Speed of mitigation versus completeness of diagnosis: rolling back first destroys some evidence but stops harm; the mature pattern captures snapshots (logs, model/prompt versions, sample outputs) automatically so mitigation never waits for forensics.

## Failure modes and traps

- PM freelancing technical direction, undermining the incident commander and confusing the channel.

- Communication silence, which stakeholders fill with escalation calls that pull engineers off the fix.

- Actions like "be more careful" — unowned, unmeasurable, guaranteed to recur.

- Severity inflated or deflated politically, corrupting error-budget accounting.

- Declaring resolution at mitigation without verifying recovery in customer-facing metrics.

Traps: postmortem as blame document; action items that are really wishes (be more careful); declaring resolution when the symptom stops rather than when harm is repaired — wrong decisions issued during the window may need customer remediation; and treating vendor-caused incidents as not our problem while customers experience them as ours.

## PM metrics and signals

| Metric | Definition / healthy signal | How a PM uses it |
|---|---|---|
| MTTD / MTTR | Mean time to detect and to restore, by severity | Shows whether investment should go to monitoring or to fix speed |
| Repeat incident rate | Share of incidents whose cause matches a prior postmortem | Direct measure of corrective-action effectiveness |
| Action completion | Postmortem actions closed on time with verification | Leading indicator of repeat rate |
| Customer impact minutes | Users affected weighted by duration and severity | Keeps severity honest and comparable across incidents |

Judge incident practice by trends, not single events: incident count by severity per quarter, MTTD and MTTR medians, percentage detected by monitoring versus customer reports, repeat-incident rate, and postmortem action completion within deadline. A rising share detected by customers means observability investment is overdue, whatever feature pressure says. Review error-budget consumption monthly with engineering leadership and agree in advance what happens at 50% and 100% burn — typically reliability work displaces features — so the decision is policy, not an argument during exhaustion. Publish a short internal incident summary each month; transparency normalises reporting and prevents the quiet under-declaration that makes metrics look calm while customers suffer.

## PM practice notes — operating cadence

Prepare before incidents: severity definitions, communication templates, status-page access, support macros for the top failure modes, and a list of product levers (flags, throttles, maintenance modes) with who may pull them. Shadow on-call occasionally to learn detection reality. Track themes quarterly — repeat causes by service, MTTD and MTTR trends, action completion rate — and bring that data to roadmap planning so reliability is argued with numbers. Thank responders visibly; incident load is uneven and burnout is itself a reliability risk.

During: updates at fixed cadence, single decision-maker, impact stated in customer terms. Within 5 business days: postmortem published. Monthly: overdue corrective actions reviewed with leadership. Quarterly: game-day simulating the last incident class.

## Interview answers

Answer structure that scores: state the mechanism first, name the trade-off, quantify with a labelled hypothetical or a real metric, then close with the decision rule you would apply. The follow-ups below are practice-style, with model answers.

**Q1. Your role in a Sev-1?** Impact assessment, communications cadence, support enablement, product trade-offs; not directing the technical fix.

**Q2. Prioritising postmortem actions against features?** Risk reduction per effort, Sev-1 actions time-boxed; exhausted error budget means reliability wins by policy.

**Q3. Executives demand root cause in 20 minutes?** Give impact, mitigation status, next update time, and a postmortem date rather than speculating.

**Q4. The same incident recurs. What failed?** Usually action follow-through or detection coverage, not knowledge; audit both.

**Q5. When do you compensate users?** Pre-agreed policy by harm type — failed payments, wrongful fees, data loss — applied consistently.

**Hard follow-up. Engineering says the incident was a one-off human error. How do you respond in the postmortem?**

*Model answer.* Human error is a starting point, not a cause. I would ask what made that action possible, why no guardrail caught it, why detection took as long as it did, and whether the same error by a different person tomorrow would produce the same harm. The corrective actions then target the system — permissions, checks, alerts, rehearsals — because we cannot action-item a human into infallibility.

## Practice problems with solutions

**Problem 1. Uptime is 100% but sampled review shows wrong answers doubled. Is this an incident?**

*Solution.* Yes — severity by customer harm. Declare, mitigate (rollback/throttle), quantify affected outputs, and remediate customers who received wrong decisions.

**Problem 2. Write three corrective actions from a stale-index incident and make them verifiable.**

*Solution.* Freshness alert on index age with threshold and owner; ingestion failure paging; canary queries in monitoring. Each has owner, date, and a test proving it fires.

**Problem 3. When do you notify customers proactively versus wait for tickets?**

*Solution.* When harm is material, identifiable, and actionable — wrong charges, wrong decisions, exposed data. Silence converts an incident into a trust breach; legal/compliance clocks may also compel it.

## Scenario drill

During a Sev-1, a senior leader joins the bridge demanding a root cause. The PM gives impact, mitigation status, and the next update time, then moves detailed speculation offline. Protecting responders' attention is a product decision with customer consequences measured in minutes of outage.


## Mastery checklist — can you do each of these without notes?

- Explain **Incident lifecycle and roles** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Severity and customer impact framing** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Blameless postmortems** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Corrective action follow-through** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Communication during incidents** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Work the numeric example above from scratch and state which assumption the answer is most sensitive to.
- Name the top three failure modes and the guardrail for each, without looking.
- Answer the hard follow-up aloud in under three minutes using mechanism, trade-off, quantification, decision rule.

## Decision checklist for the job

When this topic lands on your desk, work the list in order. First, name which sub-concept is actually in play — incident lifecycle and roles, severity and customer impact framing, blameless postmortems, corrective action follow-through, communication during incidents — because each has different mechanics, evidence, and owners, and treating them as one blob is the most common source of muddled decisions. Second, state the decision required, its owner, and its deadline in writing; analysis without a decision attached decays into commentary. Third, pull the governing metrics from the table above and check them by segment or slice, not only in aggregate, since averages routinely hide the cohort that is actually harmed or actually winning. Fourth, price at least two real options, including doing nothing, with cost, benefit, risk, and reversibility for each. Fifth, name the failure mode you are most exposed to from the list above and the guardrail that would catch it early. Finally, record the decision, the dissent, and the trigger that would reopen it, so the organisation learns instead of relitigating.

In interviews, the same checklist becomes your answer structure: mechanism first, sub-concepts distinguished, a quantified worked example, trade-offs named, metrics and guardrails stated, and a decision rule to close. Candidates who recite definitions sound junior; candidates who run this checklist on the interviewer's scenario sound like they have already done the job. Practise by taking one practice problem above per day and answering aloud in under three minutes, then checking your answer against the solution for missing metrics, missing slices, and missing reversibility thinking.

## Cheat sheet

- Roles: commander decides, technical lead fixes, comms updates, scribe records.

- Mitigate first, root-cause second; Sev-1 updates every 30 minutes.

- MTTD, MTTR, and error-budget burn quantify response quality.

- Postmortem: timeline, impact, contributing factors, owned dated actions.

- PM owns impact, communication, and follow-through.
- Formula to remember: $\text{MTTD} + \text{MTTR} = \text{customer-impact window}, \qquad \text{Error budget burn} = \frac{\text{observed error rate}}{\text{budgeted error rate}}$
- Decision rule: Mitigate harm first, communicate on cadence, and fix systems — not people.

## Sources

- [Google SRE Book — postmortem culture](https://sre.google/sre-book/postmortem-culture/)
- [Google SRE Workbook — incident response](https://sre.google/workbook/incident-response/)
- [Atlassian incident handbook](https://www.atlassian.com/incident-management/incident-response)
