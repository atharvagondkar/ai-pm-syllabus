---
title: opportunity solution trees
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 10
---
# opportunity solution trees

> A1. Product fundamentals and discovery [P0/L2]

## Definition

An opportunity solution tree (OST), from Teresa Torres's *Continuous Discovery Habits* (2021), is a visual map connecting a desired outcome at the top to customer opportunities (needs, pains, desires) beneath it, then to candidate solutions under each opportunity, and finally to assumption tests under each solution. It is a decision-making artefact: it shows how a team's work ladders to a metric, keeps problem and solution spaces separate, and makes it obvious where evidence is thin.

An opportunity is phrased from the customer's perspective — "I can't tell whether my payment reached the supplier" — not as a feature. Sub-opportunities break a big pain into addressable parts. Solutions are deliberately plural: at least three per opportunity before committing.

## Intuition

A tree forces the question every roadmap review should ask: which branch is this feature on, and what happens to the trunk if it works? Without the map, teams collect orphan features — a dashboard here, an integration there — each locally justified, none moving the outcome. With it, killing a solution is painless because the opportunity remains and sibling solutions exist; you prune a leaf, not the whole plan.

## How it works / Formal theory

Build top-down, learn bottom-up:

1. **Outcome:** one measurable result the team owns, e.g. "increase weekly active merchants from 18,000 to 24,000 in two quarters" (hypothetical). Business outcomes sit above product outcomes; the tree starts at the level the team controls.
2. **Opportunities:** from interviews, support data and analytics, map the customer needs that, if met, would move the outcome. Structure them as a tree of needs and sub-needs; assess each on frequency, severity, segment size and strategic fit.
3. **Solutions:** generate multiple per opportunity — product changes, but also pricing, onboarding, content, process or partnership moves.
4. **Assumption tests:** for the leading solution, list desirability, usability, feasibility and viability assumptions, identify the riskiest, and design the smallest test that could falsify it.

```text
Outcome (metric the team owns)
 └─ Opportunity (customer need/pain)     <- evidence: interviews, data
     ├─ Sub-opportunity
     │    ├─ Solution A ── assumption tests
     │    ├─ Solution B ── assumption tests
     │    └─ Solution C ── assumption tests
     └─ Sub-opportunity ...
```

Torres's comparison discipline matters: compare solutions *within* an opportunity first, and compare opportunities against each other using structured criteria, rather than scoring every idea in one giant list. The tree is a living artefact updated weekly as interviews and tests land; stale trees are wall decoration.

## Diagram

```text
[Desired outcome]
  +-- [Opportunities (needs/pains)]
  +-- [Solutions per opportunity]
  +-- [Assumption tests]
  +-- [Evidence -> prune / pursue]
```

## Worked example

Hypothetical: outcome — raise 30-day retention of new small-business accounts from 44% to 52%. Opportunities from 14 interviews: "I don't know if my first payout worked" (mentioned by 11), "adding my accountant is scary" (8), "fees surprise me" (6). Under the first, sub-opportunities: no confirmation, unclear timing, failure without reason. Solutions: real-time payout status timeline; proactive SMS/WhatsApp on credit; a "first payout concierge" call; in-app expected-date calculator. Assumption test for the timeline: prototype test with 6 new users — can they state when money arrives and what to do if it does not? Five of six succeed; a fake-door notification test shows 63% opt-in (hypothetical). The team ships status plus notifications, defers the concierge call as unscalable, and retention of the exposed cohort reaches 50% — progress attributed to a branch, not a vague initiative.

## Comparisons & trade-offs

| Artefact | Shows | Strength | Weakness |
|---|---|---|---|
| Opportunity solution tree | Outcome → needs → solutions → tests | Keeps problem/solution separate, shows evidence gaps | Needs weekly upkeep and interview habit |
| Roadmap | Features over time | Stakeholder communication | Hides reasoning, becomes commitments |
| Backlog | Ordered work items | Delivery sequencing | No outcome or customer-need linkage |
| Impact map | Goal → actors → impacts → deliverables | Similar lineage, workshop-friendly | Less emphasis on assumption tests |
| OKRs | Objectives and key results | Alignment across teams | No customer-need layer beneath |

Trade-off: the tree adds discovery overhead. For well-understood, mandated work (regulatory change), a plan suffices; for outcome-seeking product work, the tree prevents expensive wandering.

## Failure modes & traps

- Solutions disguised as opportunities: "users need a dashboard" on the opportunity layer collapses the tree into a feature list.
- One solution per opportunity: no comparison, first idea wins by default.
- Outcome too vague ("improve engagement") or owned by nobody; every branch then justifies itself.
- Tree as one-off workshop output, never updated with interview or test evidence.
- Opportunity sprawl: 40 unranked needs; assess and focus on one target opportunity at a time.
- Skipping assumption tests and jumping from solution to build, which recreates the feature factory with better graphics.

## Interview follow-ups

**Q1: How do you choose which opportunity to target?** A: Score frequency, severity, segment reach and strategic fit from interview and behavioural evidence, then pick one and go deep rather than spreading across five.

**Q2: Stakeholder asks why their feature is not on the roadmap. Use the tree how?** A: Show which opportunity it addresses, what evidence supports that opportunity, and what sibling solutions tested better. The conversation shifts from opinion to evidence and trade-offs.

**Q3: How often do you update the tree?** A: Weekly, fed by continuous interviews and test results; it is the team's shared memory of what we believe and how strongly.

**Q4: What if the outcome is set by leadership and you disagree?** A: Clarify the business outcome behind it, propose the product outcome I can control, and negotiate with data on where leverage actually is.

**Q5: OST vs RICE — which prioritises?** A: The tree structures the decision space and evidence; scoring like RICE can rank solutions within a branch. Structure first, arithmetic second.

## Visual diagram

<svg viewBox="0 0 720 170" width="100%" height="auto" role="img" aria-label="opportunity solution trees diagram" style="max-width:720px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="77" y="76" text-anchor="middle" fill="currentColor" font-size="14">Outcome</text>
<text x="77" y="96" text-anchor="middle" fill="currentColor" font-size="14">desired</text>
<line x1="137" y1="81" x2="159" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="162" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="218" y="76" text-anchor="middle" fill="currentColor" font-size="14">Opportunities</text>
<text x="218" y="96" text-anchor="middle" fill="currentColor" font-size="14">needs/pains</text>
<line x1="278" y1="81" x2="300" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="303" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="360" y="76" text-anchor="middle" fill="currentColor" font-size="14">Solutions</text>
<text x="360" y="96" text-anchor="middle" fill="currentColor" font-size="14">options</text>
<line x1="420" y1="81" x2="442" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="445" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="502" y="76" text-anchor="middle" fill="currentColor" font-size="14">Assumption</text>
<text x="502" y="96" text-anchor="middle" fill="currentColor" font-size="14">tests</text>
<line x1="561" y1="81" x2="583" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="586" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="643" y="76" text-anchor="middle" fill="currentColor" font-size="14">Evidence</text>
<text x="643" y="96" text-anchor="middle" fill="currentColor" font-size="14">loop</text>
</svg>

*Figure: opportunity solution trees — flow from left to right; each stage feeds evidence into the next.*

## Expert deep dive

Teresa Torres's opportunity solution tree (OST) structures discovery so teams do not leap from a business outcome to one pet solution. The root is a measurable outcome (increase weekly transacting merchants 15%). The next layer is **opportunities**: customer needs, pains and desires, phrased from the customer's perspective and grounded in interview evidence, structured as a tree (parent opportunity decomposed into sub-opportunities). Under each opportunity sit multiple **solutions**, and under each solution, **assumption tests** — the cheapest experiments that de-risk value, usability, feasibility and viability. The tree makes two things visible that roadmaps hide: whether you are exploring multiple opportunities or fixated on one, and whether solutions were compared or crowned.

Working the tree is iterative: interview continuously to grow and refine opportunities, pick a target opportunity using sizing and strategy fit, generate at least three solutions (compare-and-contrast beats evaluate-one), map assumptions, test the riskiest. Opportunities are not features in disguise — needs faster onboarding is an opportunity; add video KYC is a solution. Keeping that linguistic discipline is half the value.

For AI products, OSTs prevent the default solution (add a chatbot/agent) from swallowing the tree: the opportunity might be analysts cannot find why transactions were flagged, with solutions spanning better explanations, search, workflow redesign or an AI copilot — each with eval-based assumption tests.

## Second worked example (numerical)

Comparing solutions under one opportunity (hypothetical): opportunity = merchants abandon onboarding at document upload (38% drop). Solutions: A guided re-upload with error reasons (impact +6 pts conversion, confidence 70%, effort 2 weeks); B AI document extraction auto-fill (+9 pts, confidence 45%, effort 6 weeks, inference cost); C human-assisted onboarding for large merchants (+4 pts overall, confidence 85%, effort 1 week, ops cost). Expected impact per week of effort: A $$6\times0.7/2=2.1$$, B $$9\times0.45/6=0.68$$, C $$4\times0.85/1=3.4$$. Sequence C and A now, test B's extraction accuracy offline before committing — the tree plus simple maths beats solution advocacy.

## PM metrics and decisions

**Metrics and decisions:** outcome movement, opportunities backed by fresh evidence, solutions compared per opportunity (target ≥3), assumption tests run and kill rate. Decision cadence: weekly trio review of the tree; prune branches with weak evidence rather than letting the tree become wallpaper.

## Practice questions with solutions

**P1. Your OST has one opportunity and one solution. Diagnosis?**

Solution: Discovery has collapsed into a feature request. Re-interview for the opportunity space and force three solution options before testing.

**P2. How do you choose the target opportunity?**

Solution: Size it (frequency × severity × segment), check strategy fit and evidence strength, and consider whether competitors already solve it — then state the choice and what you deprioritised.

**P3. Where do AI evals sit in an OST?**

Solution: As assumption tests under AI solutions: accuracy on a golden set, latency and cost per task are feasibility/value assumptions to test before building the full feature.

## Advanced nuance and decision checklist

Advanced nuance: OSTs fail when they become static posters. Keep them alive: weekly trio review, opportunities updated from fresh interviews, branches pruned when evidence weakens, target opportunity revisited quarterly. Opportunity sizing can be rough — frequency, severity, segment reach — but must exist, or the loudest opportunity wins. Solutions should include non-product options (pricing change, ops process, partner, education) which are often cheaper than features. Checklist: outcome measurable, opportunities in customer language with evidence links, three-plus solutions per target opportunity, assumptions mapped, riskiest tested first, tree reviewed on cadence. The tree's value is the conversations it forces, not the diagram itself.

## Worked decision scenario

Scenario: outcome is reducing support contacts per 1,000 transactions. Opportunities from interviews: users cannot tell payment status, refund timelines are opaque, KYC rejection reasons are cryptic. Each opportunity gets multiple solutions — status timeline UI, proactive notifications, AI support agent, clearer rejection copy with fix-it paths. The tree prevents the AI agent from being the default answer to every opportunity and shows where copy and notifications beat model building on cost and speed.

## Cheat sheet

- Outcome → opportunities (customer language) → solutions (plural) → assumption tests.
- Compare solutions within an opportunity; compare opportunities on evidence.
- Update weekly from interviews/tests; prune leaves, keep the branch.
- If an "opportunity" contains a feature noun, rewrite it.

## Sources

- [Product Talk — opportunity solution trees (Torres)](https://www.producttalk.org/opportunity-solution-trees/)
- [Product Talk — Continuous Discovery Habits](https://www.producttalk.org/)
- [SVPG — discovery and the four risks](https://www.svpg.com/)
