---
title: Pilot-failure gap and deployment switching costs
group: Latest — Dec 2026 update
order: 450
---
# Pilot-failure gap and deployment switching costs

> L14. Forward Deployed Product Manager (FDPM) syllabus (2026)

## Definition

The pilot-failure gap is the distance between a successful pilot and a production deployment that customers actually use, pay for, and renew. Pilots succeed under sheltered conditions: a motivated champion, clean sample data, vendor engineers on call, and a narrow workflow chosen to shine. Production removes every shelter at once. Data is messy and permissioned, users are sceptical and busy, integrations must survive security review, and the workflow must compete with the incumbent way of working, however ugly that incumbent is.

Deployment switching costs are the total costs a customer pays to move from their current process to yours, and later, potentially, away from you. They include data migration, integration work, retraining, process redesign, procurement and security review, and the political cost of changing who owns what. The source material emphasises the embedding reality behind this gap: forward-deployed work often means six to eighteen months of sustained presence with a customer, with travel and hybrid constraints, because closing the gap is organisational work, not a feature release.

## Intuition

A pilot proves that a solution can work; production requires that an organisation does work differently every day. Those are different claims, and confusing them is the root error. The pilot answers a technical question under favourable conditions. Production answers an economic and political question: is the improvement worth the switching cost, the risk, and the effort, for the people who must change their behaviour, not just for the champion who signed the pilot?

Switching costs cut both ways, which is why they deserve explicit analysis. High switching costs to adopt you slow every deal and stall pilots at the production gate. But once embedded, high switching costs to leave you protect renewals. The strategic craft is sequencing: lower the cost of starting, through narrow wedges and reversible integrations, while honestly building the depth, data gravity, and workflow embedding that make leaving costly because value is real, not because exit is punished.

There is also an advisory-versus-production gap: recommendations are easy to pilot, while write-back systems carry a heavier burden of proof.

## How it works / Formal framework

Diagnose a stalled pilot across four dimensions. Data: is production data available, permissioned, fresh, and of sufficient quality, or did the pilot run on a curated extract? Workflow: where does the output land, who acts on it, and what existing step does it replace rather than add to? Ownership: is there a named customer owner with budget and authority beyond the original champion, and who is accountable when the vendor team leaves? Switching costs: what must the customer migrate, retrain, re-approve, or abandon, and is the measured value clearly larger?

```text
Production readiness =
    data readiness + workflow embedding + accountable ownership
  + measured value
  - switching costs (migration + training + review + political cost)
  - production burden (security, reliability, audit, support)

If readiness is negative, the pilot result does not matter.
Fix the largest negative term first; it is rarely the model.
```

Sequence the crossing deliberately. Agree production success criteria before the pilot starts, including the metric, the threshold, the owner, and the date of the go-or-no-go decision. Pilot on data and users as close to production as honesty allows. Design the wedge so the first production step is reversible and narrow, then expand along the workflow. Plan the embedding period realistically, including travel, on-site time, and the customer's internal change process, and staff it with people who can do workflow and stakeholder work, not only engineering. Finally, instrument value from day one, because renewal conversations are won with the customer's own numbers.

## Diagram

```text
PILOT (sheltered)                PRODUCTION (real)
champion users                   all users, incl. sceptics
clean sample data      ------>   messy, permissioned data
vendor on call                   support, SLAs, audit
advisory output                  write-back into workflow
no procurement gate              security + legal + budget

        The gap = data + workflow + ownership
                  + switching costs + production burden

Wedge strategy: narrow, reversible first step
                -> measured value -> expand embedding
```

## Worked example

Consider a hypothetical vendor selling an AI document-processing tool to a large operations team. All figures are illustrative. The pilot processes a hypothetical 2,000 clean documents in two weeks and matches human accuracy closely enough to delight the champion. Then production stalls for five months. Diagnosis across the four dimensions explains why.

Data: production documents arrive through three channels, one of which produces rotated, low-quality scans the pilot never saw. Workflow: the tool outputs a review queue, but reviewers must still update the legacy system manually, so the tool adds a step instead of replacing one. Ownership: the champion moves roles, and no budget owner was ever named. Switching costs: security review, retraining a hypothetical 40 reviewers, and rewriting standard operating procedures together exceed the champion's authority.

The vendor responds by attacking the largest negative terms. It integrates write-back into the legacy system so the review queue replaces manual entry, which converts the tool from advisory to embedded. It pilots again, narrowly, on the worst scan channel, with success criteria and a named owner agreed in writing. It quantifies value in the customer's terms: a hypothetical saving of six minutes per document across 500 documents a day is roughly 50 staff-hours daily, dwarfing the retraining cost. Production follows, not because the model improved, but because the gap was closed dimension by dimension.

## Comparisons & trade-offs

| Dimension | Pilot condition | Production condition | Diagnostic question |
|---|---|---|---|
| Data | Curated extract | Live, permissioned, messy | Have we run on the worst real data? |
| Workflow | Side-by-side trial | Replaces an existing step | What step disappears when we arrive? |
| Ownership | Enthusiastic champion | Budget owner with authority | Who is accountable after we leave? |
| Switching cost | Near zero to try | Migration, training, review | Is measured value clearly larger? |
| Burden | Best-effort support | Security, reliability, audit | Who carries failure at 2 a.m.? |
| Value proof | Accuracy on a sample | Customer's own operating metric | Which number decides renewal? |

The trade-offs are uncomfortable. Piloting on realistic data makes pilot results look worse but production decisions sounder. Narrow wedges close faster but risk being dismissed as toys unless expansion is pre-agreed. Deep embedding builds moats and renewals but consumes scarce forward-deployed staff for months, limiting how many customers can be served. Raising switching costs deliberately, through proprietary formats or punitive exit terms, may protect a contract while destroying trust and references; embedding through genuine workflow value protects both.

## Failure modes & traps

The classic trap is celebrating pilot accuracy while ignoring the four dimensions, then blaming the customer's slowness when production stalls. A second trap is single-champion dependency: if one person's departure kills the deal, there was never organisational commitment. A third is advisory drift, building ever better recommendations that nobody is obliged to act on, because write-back integration is hard and politically sensitive.

Other traps include underestimating security timelines and customising so deeply that the product becomes a consultancy.

## Interview follow-ups

**1. A pilot succeeded but the customer will not go to production. What do you do?**
Diagnose across data, workflow, ownership, and switching costs; find the largest negative term; agree written production criteria with a named owner; narrow the wedge if needed.

**2. How do you design a pilot that predicts production?**
Use production-like data and users, include sceptics, pre-agree the metric, threshold, owner, and decision date, and test the integration and review path during the pilot.

**3. When are high switching costs good for you?**
When they arise from embedded value, data gravity, and workflow depth after adoption; they are harmful when they raise the cost of starting or feel like hostage-taking.

**4. How do you staff a six-to-eighteen-month embedding?**
Mix engineering with workflow and stakeholder skills, plan travel and hybrid cadence honestly, set milestones tied to customer outcomes, and protect against single-person dependency on both sides.

**5. How do you stop deployments becoming bespoke consultancy?**
Track customer-specific work, generalise recurring needs into product, price true customisation explicitly, and review the ratio of product to bespoke effort regularly.

## Mastery check

- Diagnose a stalled pilot across data, workflow, ownership, and switching costs.
- Write production success criteria for a pilot: metric, threshold, owner, decision date.
- List a customer's switching costs to adopt you and to leave you, separately.
- Design a narrow, reversible first production step that still proves real value.
- Explain the advisory-versus-production gap with one concrete workflow example.

## Sources

- Santosh Rajput, LinkedIn post on forward-deployed work: https://www.linkedin.com/posts/santosh-rajput_a-few-people-reached-out-after-my-last-post-activity-7461939914507558912-DVcA
