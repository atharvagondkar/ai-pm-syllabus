---
title: technical debt conversations
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 45
---
# technical debt conversations

## Definition

Technical debt is the implied future cost of choosing an expedient implementation over a better one. In Ward Cunningham's metaphor, like financial debt it carries interest: extra effort on every subsequent change in that area. Forms include code, architecture, test, documentation, dependency, and data debt. The technical-debt conversation is the PM–engineering negotiation over how much capacity repays interest-bearing areas versus building features.

## Intuition — why this decides outcomes

Debt is not a synonym for bad code. Deliberate debt — hardcoding one partner integration to hit a launch window, with a repayment ticket — can be excellent business. The danger is invisible debt: interest paid silently as slower delivery, more incidents, and engineers routing around fragile modules, while roadmaps assume velocity that no longer exists. The PM's contribution is making interest visible in business terms executives and stakeholders can weigh.

Technical debt conversations fail when PMs hear only cost and engineers present only pain. The PM skill is translating debt into product currency — velocity, defect rate, launch risk, hiring — and negotiating a portfolio allocation, because in AI products debt also lives in data pipelines, eval coverage, and prompt sprawl.

## Core concepts, split apart

Bundled syllabus titles hide several distinct mechanisms. Each sub-concept below is treated on its own terms — what it is, when it dominates, and how it interacts with the others — because interviewers and executives probe exactly the seams between them.

### 1. Debt taxonomy

Deliberate versus inadvertent; prudent versus reckless (Fowler's quadrant). Deliberate-prudent debt — ship now with a known shortcut and a repayment plan — is a legitimate product decision. Reckless debt, deliberate or not, compounds silently. Naming the quadrant changes the conversation from blame to portfolio choice.

### 2. Interest payments made visible

Debt's interest is paid as slower features, more defects, longer onboarding, and incidents. Quantify it: cycle time trend, change failure rate, percentage of capacity on unplanned work. A team spending 35% of capacity on unplanned work is servicing debt whether or not anyone approved the loan.

### 3. AI-specific debt

Untested prompts in production, eval sets nobody refreshes, training-serving skew, unversioned retrieval corpora, notebooks promoted to pipelines, and vendor lock-in through proprietary fine-tunes. This debt is invisible in code review and surfaces as unexplained quality decay.

### 4. Negotiating allocation

Durable patterns: a fixed capacity slice (for example 15-20%) owned by engineering for debt and reliability, debt items competing in the same prioritisation as features with quantified interest, and debt paydown attached to feature work in the same area (the boy-scout rule at epic scale).

### 5. When not to pay down

Debt in a product being sunset, a prototype validating demand, or a component about to be replaced should not be repaid. The question is always interest rate versus remaining life; paying down debt on a dying product is waste dressed as virtue.

## Formal model and formulas

Quantify where possible:

```
Interest per quarter ≈ extra engineer-days on changes touching the area
                     + incident cost attributable to the area
                     + onboarding cost of working in it
Payback: refactor 6 engineer-weeks vs interest 2 days/week team-wide
         (~4 engineer-weeks/quarter) -> pays back in ~1.5 quarters
```

Fowler's quadrant separates deliberate/inadvertent and prudent/reckless; only prudent-deliberate debt is strategy. Mechanisms: a debt register (area, symptom, interest estimate, repayment cost), a standing engineering-health allocation commonly 15–25% of capacity tuned by incident and lead-time data, the boy-scout rule for touched code, and strangler-fig migration for large replacements. Leading indicators include change lead time by module, defect density, build and test duration, and areas only one senior engineer dares modify. Deliberate debt gets a repayment trigger — a date, a scale threshold, or the second partner integration, whichever arrives first.

The governing relationship, in KaTeX form, is:

$$
\text{Debt interest} \approx \text{capacity on unplanned work} + \Delta\text{cycle time} \times \text{throughput value}
$$

If unplanned work consumes a third of capacity, the team effectively has two-thirds of its headcount. Framing debt service as headcount converts an engineering complaint into a resourcing fact leadership can act on.

## Diagram

<svg viewBox="0 0 640 175" width="100%" height="auto" role="img" aria-label="Debt conversations in product currency" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><rect x="20" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="84" y="88" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="84" dy="0">Name the debt</tspan></text><line x1="152" y1="88" x2="172" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M172 88 l-7 -4 v8 z" fill="currentColor"/><rect x="177" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="241" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="241" dy="0">Quantify</tspan><tspan x="241" dy="15">interest</tspan></text><line x1="309" y1="88" x2="329" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M329 88 l-7 -4 v8 z" fill="currentColor"/><rect x="334" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="398" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="398" dy="0">Negotiate</tspan><tspan x="398" dy="15">allocation</tspan></text><line x1="466" y1="88" x2="486" y2="88" stroke="currentColor" stroke-width="1.6"/><path d="M486 88 l-7 -4 v8 z" fill="currentColor"/><rect x="491" y="55" width="129" height="66" rx="8" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="555" y="81" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="555" dy="0">Verify velocity</tspan><tspan x="555" dy="15">gain</tspan></text><text x="320" y="155" text-anchor="middle" fill="currentColor" font-size="12" opacity="0.75">Debt conversations in product currency</text></svg>

*Figure: Debt conversations in product currency. Read left to right; each box is a decision or state the PM can inspect, and each arrow is where evidence, delay, or risk enters.*

## Worked example

Hypothetical: a billing module hardcodes pricing rules per merchant. Each pricing change takes five days including manual regression; four changes are planned this year, totalling twenty days plus incident risk. Extracting a rules engine costs fifteen engineer-days and cuts each change to one day. Interest saved is about sixteen days in year one, so payback arrives within two changes — before counting pricing experiments the team currently cannot run at all. Framed this way the refactor wins roadmap space on business merit rather than engineering preference.

## Worked example 2 — the numbers, end to end

A team of 8 engineers spends 30% of capacity on incidents and workarounds from a fragile data pipeline: 2.4 engineer-equivalents servicing debt. A 6-engineer-week pipeline rebuild is proposed. Payback: if unplanned work falls to 12%, capacity recovered is 1.44 engineers ongoing; the rebuild pays for itself in about 4 weeks of recovered capacity (6 / 1.44) and every week after is profit. Presented this way, the decision is arithmetic; presented as code quality, it is taste.

## Comparisons and trade-offs

| Strategy | When it wins | Risk |
|---|---|---|
| Standing 15–25% allocation | Steady interest reduction | Becomes unaccountable slack |
| Big-bang rewrite | Architecture truly blocking | Months without user value |
| Strangler-fig migration | Large, risky replacement | Long dual-running period |
| Register plus triggers | Deliberate borrowing | Register rots without review |
| Ignore until incident | Short-lived product | Interest compounds invisibly |
| Boy-scout rule | Cheap and continuous | Insufficient for structural debt |

Feature velocity now versus velocity forever. The honest frame is a portfolio: some debt is the price of learning fast, and zero-debt codebases usually signal over-engineering or a product nobody uses. The PM's job is choosing which debt, consciously, with repayment triggers.

## Failure modes and traps

- Labelling every engineering preference as debt; demand the interest calculation.

- Refusing all repayment until velocity collapses, then funding a panic rewrite.

- Rewrites justified by aesthetics with no measured interest, shipping the same features later.

- A debt register with no owners or review cadence — a museum of complaints.

- Borrowing without recording it, so the repayment trigger never fires.

Traps: rewrite proposals that underestimate migration cost by half; debt lists with no interest quantification, so everything looks equally urgent; paying down the most annoying debt rather than the highest-interest; and AI debt — prompt and eval debt — never entering the register because it does not look like code.

## PM metrics and signals

| Metric | Definition / healthy signal | How a PM uses it |
|---|---|---|
| Unplanned work share | Percentage of capacity on incidents, bugs, workarounds | The interest payment, in one number |
| Change failure rate | Share of changes causing degradation | Fragility indicator for debt-laden areas |
| Cycle time trend | Idea-to-production time for comparable work | Detects compounding slowdown early |
| Debt allocation delivered | Planned debt capacity actually spent on debt | Tests whether the negotiated slice survives feature pressure |

Track debt interest with proxies the whole team can see: lead time for changes in the worst modules, defect escape rate by area, build and test duration, onboarding time to first merged change, and the share of incidents whose postmortem cites fragility or missing tests. Plot these quarterly beside feature throughput; the correlation usually persuades better than any single estimate. Set explicit thresholds that trigger repayment investment — for example, a module whose change lead time doubles the codebase median, or test suite duration past fifteen minutes — so the conversation starts from agreed signals rather than competing anecdotes in planning week.

## PM practice notes — operating cadence

Score debt items in the same backlog as features, with interest estimates as the value input, so trade-offs are explicit rather than theological. Review the register monthly with tech leads: new debt taken, interest observed, repayments completed. Protect repayment time in Sprint planning as firmly as feature commitments, or it always loses to the urgent. Report interest reduction as a product outcome — lead time in a module halving is visible progress. Over quarters the payoff executives feel is forecast reliability: teams with managed debt predict delivery better.

Monthly: unplanned-work share and cycle time reviewed with engineering. Quarterly: debt portfolio re-ranked by interest, allocation renegotiated. Per epic: debt in the touched area assessed and boy-scout items included in scope.

## Interview answers

Answer structure that scores: state the mechanism first, name the trade-off, quantify with a labelled hypothetical or a real metric, then close with the decision rule you would apply. The follow-ups below are practice-style, with model answers.

**Q1. How much capacity for debt?** Start near 20%, tune by incident rate, lead-time trend, and error budget; state and defend the number with data.

**Q2. Engineering wants a three-month rewrite?** Ask for interest quantification and an incremental alternative; usually negotiate strangler-fig milestones.

**Q3. When is borrowing right?** A time-sensitive window or uncertain feature survival, with a recorded repayment trigger.

**Q4. Explaining debt to executives?** In delivery terms: pricing changes take five days instead of one, and four are planned.

**Q5. AI-generated code and debt?** Faster production can accumulate debt faster; tests, review, and ownership matter more, not less.

**Hard follow-up. Engineering wants a quarter-long rewrite. Leadership wants features. How do you decide?**

*Model answer.* I would ask for the interest quantification and the migration plan with strangler-style increments, because big-bang rewrites fail on underestimated parity work. Usually the answer is sequenced: fund the highest-interest slice now with a measurable velocity or reliability target, deliver features in parallel, and re-decide with evidence. If the rewrite cannot be decomposed, that itself is information about risk.

## Practice problems with solutions

**Problem 1. Classify: shipping with manual review instead of building automation, with a plan to automate at 10x volume.**

*Solution.* Deliberate and prudent — a conscious loan with a repayment trigger tied to volume. Document the trigger so it is not forgotten.

**Problem 2. Unplanned work is 40% but feature deadlines keep winning prioritisation. What do you propose?**

*Solution.* A protected capacity slice owned by engineering, reported monthly, because item-by-item competition systematically undervalues interest reduction.

**Problem 3. Name three AI-debt items and their interest payments.**

*Solution.* Stale eval set (regressions ship undetected), unversioned prompts (incidents unattributable), training-serving skew (offline metrics lie). Interest is quality decay and slow diagnosis.

## Scenario drill

Engineering requests a month to rebuild a fragile reporting module. Ask for interest evidence — change lead time, incident share, blocked requests — and an incremental plan with a usable milestone at two weeks. Funded on evidence, the work stops being a faith argument.


## Mastery checklist — can you do each of these without notes?

- Explain **Debt taxonomy** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Interest payments made visible** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **AI-specific debt** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **Negotiating allocation** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Explain **When not to pay down** in two sentences, give a concrete product example, and name the metric that proves it is working.
- Work the numeric example above from scratch and state which assumption the answer is most sensitive to.
- Name the top three failure modes and the guardrail for each, without looking.
- Answer the hard follow-up aloud in under three minutes using mechanism, trade-off, quantification, decision rule.

## Decision checklist for the job

When this topic lands on your desk, work the list in order. First, name which sub-concept is actually in play — debt taxonomy, interest payments made visible, ai-specific debt, negotiating allocation, when not to pay down — because each has different mechanics, evidence, and owners, and treating them as one blob is the most common source of muddled decisions. Second, state the decision required, its owner, and its deadline in writing; analysis without a decision attached decays into commentary. Third, pull the governing metrics from the table above and check them by segment or slice, not only in aggregate, since averages routinely hide the cohort that is actually harmed or actually winning. Fourth, price at least two real options, including doing nothing, with cost, benefit, risk, and reversibility for each. Fifth, name the failure mode you are most exposed to from the list above and the guardrail that would catch it early. Finally, record the decision, the dissent, and the trigger that would reopen it, so the organisation learns instead of relitigating.

In interviews, the same checklist becomes your answer structure: mechanism first, sub-concepts distinguished, a quantified worked example, trade-offs named, metrics and guardrails stated, and a decision rule to close. Candidates who recite definitions sound junior; candidates who run this checklist on the interviewer's scenario sound like they have already done the job. Practise by taking one practice problem above per day and answering aloud in under three minutes, then checking your answer against the solution for missing metrics, missing slices, and missing reversibility thinking.

## Cheat sheet

- Debt = principal (fix cost) + interest (ongoing drag); manage the interest.

- Prudent, deliberate debt with a repayment trigger is legitimate strategy.

- Quantify extra days per change, incidents, and blocked experiments.

- Standing allocation 15–25%, tuned by reliability and lead-time data.

- Prefer incremental strangler-fig over big-bang rewrites.
- Formula to remember: $\text{Debt interest} \approx \text{capacity on unplanned work} + \Delta\text{cycle time} \times \text{throughput value}$
- Decision rule: Quantify the interest, negotiate a protected allocation, and never repay debt on a dying product.

## Sources

- [Technical debt quadrant — Martin Fowler](https://martinfowler.com/bliki/TechnicalDebtQuadrant.html)
- [Technical debt — Wikipedia](https://en.wikipedia.org/wiki/Technical_debt)
- [DORA research programme](https://dora.dev/research/)
