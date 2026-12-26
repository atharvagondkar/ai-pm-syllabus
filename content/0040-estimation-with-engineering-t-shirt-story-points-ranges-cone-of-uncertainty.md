---
title: estimation with engineering (t-shirt, story points, ranges, cone of uncertainty)
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 40
---
# estimation with engineering (t-shirt, story points, ranges, cone of uncertainty)

## Definition
Estimation with engineering is forecasting effort and duration under uncertainty. T-shirt sizes (XS–XL) give coarse relative buckets for roadmap horizons. Story points estimate relative complexity, effort, and risk against a reference story, using a non-linear scale such as Fibonacci (1, 2, 3, 5, 8, 13). Ranges express forecasts as intervals with confidence, for example "6–10 weeks, 80% confident". The cone of uncertainty (Boehm, later McConnell) shows estimate error shrinking as a project is defined: roughly 0.25x–4x at initial concept, narrowing toward 0.9x–1.1x near completion.

## Intuition
Early estimates are not imprecise because engineers are lazy; the work itself is undefined — integrations unknown, edge cases undiscovered, approvals unscoped. Demanding a single date early forces false precision, and the organisation then plans launches, contracts, and marketing around a number nobody believed. Honest ranges let stakeholders choose how much certainty to buy with discovery work.

## How it works / Formal theory
Three-point (PERT) estimation combines optimistic (O), most likely (M), and pessimistic (P) values:

```
Expected = (O + 4M + P) / 6
Std dev  ≈ (P - O) / 6
Example: O=4, M=7, P=16 weeks -> (4+28+16)/6 = 8 weeks, sd = 2 weeks
```

Reference-class forecasting (Kahneman) corrects optimism bias: instead of estimating this migration from its insides, ask how long the last five similar migrations actually took. Monte Carlo simulation over throughput history turns "when will 40 items finish?" into a probability distribution. Story points work only with stable team composition and consistent sizing; converting points to hours destroys the relativity that made them safe. Estimation techniques include planning poker (independent votes, discuss outliers), affinity grouping for large backlogs, and splitting any item larger than about a third of a Sprint, because big items dominate forecast variance.

PM duties: supply the "why" and acceptance scope so engineers estimate the same thing, record assumptions beside the estimate, and re-estimate when scope or dependencies change rather than defending the first number.

## Diagram

```text
        [Slice work smaller]
            |
            v
        [T-shirt / points / ranges]
            |
            v
        [PERT: O, M, P estimate]
            |
            v
        [Cone narrows over time]
            |
            v
        [Commit with buffer + scope flex]
```

## Worked example
Hypothetical: a card-tokenisation migration is T-shirt L at roadmap stage. Reference class: three past migrations took 9, 13, and 17 weeks. Three-point estimate from engineers: O=8, M=12, P=20, giving (8+48+20)/6 ≈ 12.7 weeks, sd 2. The PM communicates "about 13 weeks, plausibly 11–17", and schedules the scheme certification slot with a fallback date. After a two-week spike proves the vault API, P drops to 15 and the range tightens — discovery bought certainty cheaper than padding would have.

## Comparisons & trade-offs
| Method | Horizon | Output | Weakness |
|---|---|---|---|
| T-shirt | Quarters | Relative bucket | Too coarse for dates |
| Story points | Sprints | Velocity forecast | Inflates under pressure |
| Three-point/PERT | Project | Expected value + spread | Needs honest pessimistic case |
| Reference class | Any | Outside-view distribution | Needs comparable history |
| Monte Carlo throughput | Backlog | Probability by date | Assumes item mix stays similar |
| Single date | — | False certainty | Hides all risk in one number |

## Failure modes & traps
- Anchoring: a senior voice says "two weeks" first and every later estimate orbits it; poker exists to prevent this.
- Estimating only coding, forgetting review, QA, security sign-off, data migration, and app-store review.
- Hofstadter effects on integrations: third-party sandboxes, certificates, and compliance queues dominate elapsed time.
- Using estimates as performance targets, which teaches padding and destroys the signal.
- Never comparing estimate to actual, so calibration never improves.

## Interview follow-ups
**Q1. An executive demands one date for a six-month programme. What do you give?** A date with its confidence and the scope-flex alternative: "80% confident by 1 November at full scope; 95% if reporting moves to phase two."
**Q2. Why not estimate in hours?** Hours invite individual comparison and ignore interruption; relative sizing plus throughput forecasts the team system.
**Q3. Estimates keep doubling. Fix?** Reference-class data, smaller items, explicit dependency and approval time, and calibration reviews after delivery.
**Q4. When is a spike worth it?** When uncertainty is reducible and the decision it informs is expensive — a one-week prototype to collapse a 4x cone.
**Q5. How do you estimate AI features?** Wider ranges: data quality, evaluation design, and model behaviour add variance; estimate the evaluation harness as its own item.

## PM practice notes
Keep an estimation log: item, estimate, assumptions, actual, and reason for variance. Within a quarter it reveals systematic patterns — approvals always add two weeks, data work is underestimated by half, vendor sandboxes are never ready — that no generic buffer captures. Communicate estimates in the unit the audience decides in: executives need dates with confidence, engineers need scope boundaries, finance needs cost ranges tied to team-months. When scope grows after an estimate, re-estimate visibly and show the delta as a scope decision, not an engineering miss. Finally, separate estimation from commitment in language: "the forecast is 11–15 weeks; we commit to the 1 November slot by cutting reporting" preserves both honesty and decisiveness.

## Visual diagram

<svg viewBox="0 0 720 170" width="100%" height="auto" role="img" aria-label="estimation with engineering (t-shirt, story points, ranges, cone of uncertainty) diagram" style="max-width:720px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="77" y="76" text-anchor="middle" fill="currentColor" font-size="14">T-shirt</text>
<text x="77" y="96" text-anchor="middle" fill="currentColor" font-size="14">rough size</text>
<line x1="137" y1="81" x2="159" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="162" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="218" y="76" text-anchor="middle" fill="currentColor" font-size="14">Story points</text>
<text x="218" y="96" text-anchor="middle" fill="currentColor" font-size="14">relative</text>
<line x1="278" y1="81" x2="300" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="303" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="360" y="76" text-anchor="middle" fill="currentColor" font-size="14">Range</text>
<text x="360" y="96" text-anchor="middle" fill="currentColor" font-size="14">P50/P85</text>
<line x1="420" y1="81" x2="442" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="445" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="502" y="76" text-anchor="middle" fill="currentColor" font-size="14">Cone</text>
<text x="502" y="96" text-anchor="middle" fill="currentColor" font-size="14">uncertainty narrows</text>
<line x1="561" y1="81" x2="583" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="586" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="643" y="76" text-anchor="middle" fill="currentColor" font-size="14">Forecast</text>
<text x="643" y="96" text-anchor="middle" fill="currentColor" font-size="14">probabilistic</text>
</svg>

*Figure: estimation with engineering (t-shirt, story points, ranges, cone of uncertainty) — flow from left to right; each stage feeds evidence into the next.*

## Expert deep dive

Estimation techniques answer different precision needs. **T-shirt sizes** (XS–XL) triage early ideas cheaply. **Story points** estimate relative complexity/effort for a specific team, calibrated by reference stories; velocity then forecasts sprint capacity — points are not hours and never comparable across teams. **Ranges** (optimistic/likely/pessimistic, or P50/P85 dates) communicate uncertainty honestly for stakeholder planning. The **cone of uncertainty** (Boehm, McConnell) shows estimates early in a project can be off by 4× in either direction, narrowing as requirements, design and code become concrete — demanding a precise date at idea stage is demanding fiction.

Expert practice: estimate after clarification, not before; use reference-class forecasting (how long did similar past work actually take?) to counter optimism bias; separate estimate (effort), target (business desire) and commitment (promise) — conflating them corrupts all three; and re-forecast as evidence arrives rather than defending the first number. Monte Carlo simulation over throughput history gives probabilistic delivery forecasts (85% chance by date X) that executives can plan around better than single dates.

AI work widens the cone: model quality, data readiness and eval pass rates are unknown until tested. Estimate AI features as discovery spikes with decision gates, then delivery ranges — never as fixed-date commitments before eval evidence.

## Second worked example (numerical)

Range arithmetic (hypothetical): a migration estimated optimistic 6, likely 10, pessimistic 20 weeks. PERT expected duration $$= \frac{O + 4M + P}{6} = \frac{6 + 40 + 20}{6} = 11\text{ weeks}$$ — already beyond the likely case, because skew matters. Reference class: last five similar migrations took 9, 12, 14, 11, 18 weeks (median 12). A commitment of 8 weeks contradicts both methods; P85 planning would use ~16 weeks. Presenting the distribution, not the hope, is the PM's job.

## PM metrics and decisions

**Metrics and decisions:** forecast accuracy by horizon (P50/P85 hit rates), estimate-vs-actual calibration, spillover rate. Decision: match technique to stage — T-shirt early, points for sprint planning, ranges/probabilistic forecasts for stakeholder commitments.

## Practice questions with solutions

**P1. Exec demands a fixed date for an unexplored AI feature. Response?**

Solution: Offer a timeboxed discovery spike with an eval gate, then a range forecast; explain the cone of uncertainty with reference-class data.

**P2. Why not convert story points to hours?**

Solution: Points encode relative complexity for one team; conversion creates false precision and cross-team comparison games.

**P3. Estimates always optimistic. Systemic fix?**

Solution: Reference-class forecasting, P85 commitments, separating targets from estimates, and reviewing calibration without blame.

## Advanced nuance and decision checklist

Advanced nuance: estimation is also negotiation — stakeholders anchor on the first number, so present ranges with confidence levels first and single dates last, if ever. Track estimate accuracy by work type to build your own reference classes; AI, integration and compliance work each have characteristic overrun patterns. Buffers belong at portfolio level, visible, not padded secretly into every estimate where they get consumed invisibly. Checklist: technique matched to stage, reference class consulted, estimate/target/commitment separated, ranges with P50/P85, re-forecast on evidence, calibration reviewed without blame. Honest uncertainty, communicated early, is a senior PM signal.

## Worked decision scenario

Scenario: asked for a launch date on an integration with an unknown partner API, the PM offers a one-week spike, then a P50/P85 range with reference class from past integrations. Stakeholders plan around P85, team works to P50. When the partner API surprises, the range absorbs it without credibility loss. Probabilistic honesty is planning-grade information.

Deeper cut — estimation and commitment ethics: pressuring teams for smaller estimates does not shrink work; it shrinks honesty, and the overrun arrives anyway with interest. Separate forecasting (what the data says) from negotiation (what the business wants) and record both. When a date is truly fixed — regulatory mandate, contractual launch — scope becomes the variable, and the PM's job is slicing scope to fit with quality intact on the core. Monte Carlo forecasts from throughput history make these conversations quantitative: an 85% confidence date with scope options beats a fictional certain date. Senior PMs protect estimation honesty because every downstream plan depends on it.

## Cheat sheet
- Cone: 0.25x–4x early, narrows with definition; buy certainty with discovery.
- PERT: (O+4M+P)/6, sd ≈ (P−O)/6.
- Points are relative, team-local; never convert to hours or compare teams.
- Split items bigger than ~1/3 Sprint.
- Always state range, confidence, and assumptions together.

## Sources

- [Mike Cohn — estimation and user stories (Mountain Goat Software)](https://www.mountaingoatsoftware.com/agile/user-stories)
- [Scrum Guide — forecasting with empiricism](https://scrumguides.org/scrum-guide.html)
- [Atlassian — story points and estimation](https://www.atlassian.com/agile/project-management/estimation)
