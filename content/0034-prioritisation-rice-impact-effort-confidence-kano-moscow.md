---
title: Prioritisation (RICE, impact/effort/confidence, Kano, MoSCoW
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 34
---
# Prioritisation (RICE, impact/effort/confidence, Kano, MoSCoW

> A4. Execution and delivery [P0/L2]

## Definition

Prioritisation is deciding the order in which limited team capacity is spent, and — the harder half — what will not be done. Frameworks structure the judgement: **RICE** (Reach, Impact, Confidence, Effort) from Intercom scores initiatives; **impact/effort** (with confidence added in ICE) plots quick wins against big bets; **Kano** classifies features by how they affect satisfaction (must-be, performance, attractive, indifferent, reverse); **MoSCoW** sorts scope into Must have, Should have, Could have, Won't have (this time), common in fixed-date delivery. None replaces judgement; each forces assumptions into the open where they can be argued with evidence.

The detail in the syllabus title is the point: RICE, impact/effort/confidence, Kano, MoSCoW — and judgement over formulas.

## Intuition

A triage nurse does not treat patients in arrival order or by who shouts loudest; she scores severity, survivability and resources, then treats in that order and re-scores as conditions change. Roadmaps need the same discipline. Frameworks are the triage chart — they make the reasoning inspectable — but a nurse who follows the chart while a patient crashes in front of her has misunderstood the job.

## How it works / Formal theory

```text
RICE score = (Reach x Impact x Confidence) / Effort
Reach: users/transactions affected per period (e.g. per quarter)
Impact: 3=massive, 2=high, 1=medium, 0.5=low, 0.25=minimal (Intercom scale)
Confidence: 100% high, 80% medium, 50% low (evidence-based)
Effort: person-months, whole team cost
ICE = Impact x Confidence x Ease (each 1-10) - faster, coarser
```

Impact/effort matrix: quick wins (high/low) do now, big bets (high/high) plan and de-risk, fill-ins (low/low) delegate or batch, time sinks (low/high) refuse. Kano surveys ask functional/dysfunctional question pairs ("how would you feel if present/absent?") to classify features; must-be features (security, basic reliability) cause outrage when absent and no delight when present, so they never win impact scoring yet must be funded — Kano exists to catch exactly that. MoSCoW fits constrained releases: Must = launch fails without it (regulatory, core job), Should = important but survivable, Could = nice if capacity remains, Won't = explicitly out, which protects the team from scope creep.

Good practice: score with the triad, expose inputs, sensitivity-check (does ranking flip if impact halves?), reserve capacity buckets (e.g. roughly 60% core outcome work, 20% platform/tech health, 10% compliance, 10% exploration — proportions vary), and revisit quarterly as evidence changes.

## Diagram

```text
        [Candidates + evidence]
            |
            v
        [RICE / ICE scoring]
            |
            v
        [Kano must-be check]
            |
            v
        [MoSCoW for fixed scope]
            |
            v
        [Ranked roadmap + capacity]
```

## Worked example

Hypothetical: three candidates for one quarter. (A) One-click repeat payment: reach 400,000 users/quarter, impact 1, confidence 80%, effort 2 person-months → RICE = 400,000×1×0.8/2 = 160,000. (B) AI expense insights: reach 60,000, impact 2, confidence 50%, effort 4 → 60,000×2×0.5/4 = 15,000. (C) Settlement-status transparency: reach 250,000, impact 0.5, confidence 100% (support data), effort 1 → 125,000. Ranking A > C > B. Kano check: status transparency is a must-be for merchants (absence drives tickets and churn), reinforcing C despite lower impact score. MoSCoW for the quarter: A and C Must/Should, B Could pending a discovery test to raise confidence. The formula ordered the discussion; Kano and judgement adjusted it (numbers hypothetical).

## Comparisons & trade-offs

| Framework | Best for | Strength | Weakness |
|---|---|---|---|
| RICE | Comparing initiatives at roadmap level | Reach and confidence explicit | False precision; impact guesses |
| Impact/effort (+confidence) | Fast team-level sorting | Visual, quick | Coarse, gaming-prone |
| Kano | Feature/satisfaction strategy | Catches must-bes and delighters | Survey effort; categories drift over time |
| MoSCoW | Fixed-date scope negotiation | Clear in/out, protects launch | No ordering within Must |
| Opportunity scoring / OST | Problem selection | Evidence-led, customer-first | Slower, needs research habit |
| Cost of delay / WSJF | Sequencing with time value | Penalises waiting | Needs credible delay estimates |

Trade-off: scoring everything costs time and manufactures precision; score the consequential few, use judgement and buckets for the rest.

## Failure modes & traps

- Formula worship: defending a ranking because "RICE says so" while inputs are invented.
- Confidence inflation: every initiative 100% confident; demand evidence links per score.
- Effort underestimation ignoring design, QA, compliance, support and migration.
- Must-be starvation: reliability, security and accessibility never win impact scores and rot until an incident prioritises them.
- HiPPO override without record: executive pet project jumps the queue silently; log the trade-off and what slipped.
- Prioritising once a year; evidence and markets move quarterly.
- No capacity buckets, so exploration and platform health get zero every quarter.

## Interview follow-ups

**Q1: How do you prioritise a roadmap?** A: Start from strategy and outcome, generate options from customer evidence, score with RICE exposing reach/impact/confidence/effort, Kano-check must-bes, bucket capacity, then apply judgement and state what is not being done.

**Q2: Two initiatives tie on RICE. Tie-break?** A: Strategic fit, cost of delay, risk retired, dependency unlocking, and confidence quality. Prefer the one that teaches more or unblocks more.

**Q3: Stakeholder insists their feature is top priority. Response?** A: Score it transparently with them, show what it displaces, and agree the evidence that would raise its confidence. Make the trade-off theirs to own jointly.

**Q4: When is MoSCoW better than RICE?** A: Fixed-date, fixed-scope negotiation — regulatory launches, contractual releases — where in/out clarity matters more than fine ordering.

**Q5: How do you protect platform/tech-debt work?** A: Capacity buckets agreed with leadership, justified by lead-time, incident and cost data; reviewed quarterly like any investment.

## Visual diagram

<svg viewBox="0 0 720 170" width="100%" height="auto" role="img" aria-label="Prioritisation (RICE, impact/effort/confidence, Kano, MoSCoW diagram" style="max-width:720px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="77" y="76" text-anchor="middle" fill="currentColor" font-size="14">RICE</text>
<text x="77" y="96" text-anchor="middle" fill="currentColor" font-size="14">score</text>
<line x1="137" y1="81" x2="159" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="162" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="218" y="76" text-anchor="middle" fill="currentColor" font-size="14">Impact×Confidence</text>
<text x="218" y="96" text-anchor="middle" fill="currentColor" font-size="14">/Effort</text>
<line x1="278" y1="81" x2="300" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="303" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="360" y="76" text-anchor="middle" fill="currentColor" font-size="14">Kano</text>
<text x="360" y="96" text-anchor="middle" fill="currentColor" font-size="14">delight vs basic</text>
<line x1="420" y1="81" x2="442" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="445" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="502" y="76" text-anchor="middle" fill="currentColor" font-size="14">MoSCoW</text>
<text x="502" y="96" text-anchor="middle" fill="currentColor" font-size="14">must/should/could</text>
<line x1="561" y1="81" x2="583" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="586" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="643" y="76" text-anchor="middle" fill="currentColor" font-size="14">Judgment</text>
<text x="643" y="96" text-anchor="middle" fill="currentColor" font-size="14">override openly</text>
</svg>

*Figure: Prioritisation (RICE, impact/effort/confidence, Kano, MoSCoW — flow from left to right; each stage feeds evidence into the next.*

## Expert deep dive

Prioritisation frameworks structure judgment; none replace it. **RICE** (Intercom): Reach × Impact × Confidence ÷ Effort, forcing quantification of audience size and belief strength. **Impact/effort/confidence** matrices suit quick triage. **Kano** classifies features by satisfaction response: must-be (absence angers, presence unnoticed — payment success), performance (more is better — speed), attractive/delighters (unexpected joy), indifferent and reverse; Kano's insight is that must-bes decay over time as delighters become expected. **MoSCoW** (Must/Should/Could/Won't) suits fixed-scope releases and contractual contexts, forcing explicit won't-haves.

Expert use means knowing each framework's blind spots. RICE undervalues platform/risk work with diffuse reach, strategic bets with low initial confidence, and anything whose impact is avoiding catastrophe. Kano needs survey craft and ages quickly. MoSCoW inflates Musts under stakeholder pressure. The PM therefore scores transparently, then applies strategy, risk and sequencing judgment openly — documenting overrides rather than fudging inputs to reach a preferred answer, which destroys framework credibility.

AI initiatives add cost/latency/eval-quality terms: an AI feature's effort includes eval set creation and monitoring, and confidence should reflect measured model quality, not demo impressions.

## Second worked example (numerical)

RICE worked example (hypothetical): Feature A, refund tracker: Reach 400,000 users/quarter, Impact 1 (medium scale 0.25–3), Confidence 80%, Effort 6 person-weeks. Score $$= \frac{400{,}000 \times 1 \times 0.8}{6} \approx 53{,}333$$. Feature B, rewards: Reach 900,000, Impact 0.5, Confidence 40%, Effort 14. Score $$= \frac{900{,}000 \times 0.5 \times 0.4}{14} \approx 12{,}857$$. A wins 4:1 despite lower reach — confidence and effort dominate. Sensitivity check: B would need confidence above 100% at current effort to tie, so debate should focus on cutting B's effort or raising evidence, not on advocacy.

## PM metrics and decisions

**Metrics and decisions:** forecast-vs-actual impact per shipped item (calibrates future confidence), share of capacity by category (growth, retention, risk, platform), override log. Decision: score in the open, decide with strategy overlay, review calibration quarterly.

## Practice questions with solutions

**P1. RICE ranks a compliance must-do last. Response?**

Solution: Compliance is a constraint, not a scored option; ring-fence mandatory work, then prioritise discretionary capacity with RICE.

**P2. Kano: where do AI explanations for declined payments sit?**

Solution: Likely performance-to-delighter today, migrating to must-be as users expect transparency; validate with Kano survey craft, not assumption.

**P3. Stakeholders inflate Impact scores. Fix?**

Solution: Anchor impact to metric movement with evidence standards, publish past forecast accuracy, and let confidence carry uncertainty honestly.

## Advanced nuance and decision checklist

Advanced nuance: portfolio balance beats item ranking — allocate capacity across horizons and categories (growth, retention, risk/compliance, platform, delight) before scoring within each, or RICE will starve long-term work every quarter. Confidence scores should be calibrated by past forecast accuracy per team; uncalibrated confidence is optimism with decimals. Revisit scores as evidence arrives; a static prioritisation spreadsheet decays into politics. Checklist: mandatory work ring-fenced, capacity allocated by category, scores transparent with evidence, overrides documented, forecast accuracy reviewed. Frameworks make judgment inspectable; that is their real value.

## Worked decision scenario

Scenario: RICE scores a delight feature above a reliability fix because reach is larger. Portfolio overlay corrects: reliability sits in the trust category with protected capacity, delight competes within growth. Framework plus allocation beats framework alone. Document the override reasoning so the system stays credible.

Deeper cut — prioritisation under constraints: dependencies and sequencing can dominate scores; a lower-scored platform item that unblocks three high-scored items goes first, and the framework should surface that rather than hide it. Risk-reduction work (fraud, reliability, compliance) needs its own capacity allocation because its impact is avoided loss, which RICE systematically undervalues. Opportunity cost framing helps stakeholders: choosing item A means explicitly not doing B and C this quarter — publish the not-doing list. Re-score when evidence changes materially, and keep a decision log so re-litigation requires new evidence, not louder voices. Prioritisation is a recurring governance process, not a quarterly spreadsheet event.

## Cheat sheet

- RICE = Reach × Impact × Confidence / Effort; expose every input.
- Kano catches must-bes that impact scoring starves; delighters decay into must-bes.
- MoSCoW for fixed-date scope; Won't-have protects the team.
- Buckets for core/platform/compliance/exploration; judgement over formulas.

## Sources

- [Intercom — RICE prioritisation framework](https://www.intercom.com/blog/rice-simple-prioritization-for-product-managers/)
- [SVPG — prioritisation and product strategy](https://www.svpg.com/)
- [Product Talk — opportunity prioritisation](https://www.producttalk.org/)
