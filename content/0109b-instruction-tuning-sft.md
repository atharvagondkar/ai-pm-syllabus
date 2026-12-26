---
title: Instruction tuning (SFT) deep dive
group: TRACK B — AI Product Management (core to frontier)
order: 109.2
---
# Instruction tuning (SFT) deep dive
> Split page from 0109: demonstration data design and teaching assistant behaviour.
## Thesis: what this is and why it decides products

Supervised fine-tuning on instruction–response demonstrations converts a document completer into an assistant: following instructions, adopting formats, using tools, refusing in style. SFT quality is data quality — coverage of intents and edge cases, response excellence, consistency of policy behaviour. Small excellent datasets beat large noisy ones; format and persona decisions made here surface in every product interaction. PMs commissioning SFT (vendor or in-house) own demonstration design as product specification.

## Core concepts, in the order you should reason about them

### 1. Demonstration design as specification

Each example teaches task, format, tone, boundary behaviour. Coverage matrix across intents, languages, difficulty, refusal/allow pairs. Gaps in coverage become unpredictable behaviour; contradictions become inconsistency.

### 2. Quality over quantity

LIMA showed 1,000 curated examples can align style strongly atop a capable base. Noisy volume teaches noise. Budget shifts from collection scale to curation, verification, and coverage design.

### 3. Format and tool-use teaching

Structured outputs, function-call formats, citation styles learned from demonstrations more reliably than rules. Tool-use SFT includes error-recovery trajectories, not only successful calls.

### 4. Persona and verbosity defaults

SFT sets default tone, length, hedging, formatting habits users experience as 'the model's personality'. Product requirements for voice/length belong in demonstration design and evals.

### 5. Catastrophic forgetting and capability retention

Narrow SFT degrades general capability; mixture with general data, lower learning rates, adapters mitigate. Retention evals gate SFT releases.

### 6. Synthetic demonstrations

Teacher-model-generated responses filtered/verified for scale; self-instruct pipelines. Teacher bias and style homogenisation risks; human gold subset anchors quality.

### 7. SFT evaluation

Instruction-following suites, format validity, segment task success, refusal/allow behaviour, retention benchmarks. Compare against base+prompting baseline; SFT must earn its maintenance.

## The mathematics that matters

$$
\mathcal{L}_{\text{SFT}}=-\sum_{(x,y)\in\mathcal{D}}\log P(y\mid x), \qquad \text{value}\approx \text{coverage}\times\text{quality}\times\text{consistency}
$$

SFT maximises demonstration likelihood; dataset properties, not loss mechanics, decide product value. Coverage gaps and label inconsistency are measurable before training — audit the dataset like a spec.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Instruction tuning (SFT) deep dive diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Coverage matrix</tspan><tspan x="98" dy="16">design</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Curate/verify</tspan><tspan x="288" dy="16">demonstrations</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Train SFT/adapters</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Eval format +</tspan><tspan x="668" dy="16">retention</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Iterate on failure</tspan><tspan x="858" dy="16">segments</tspan></text></svg><figcaption>Instruction tuning (SFT) deep dive — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): SFT for support assistant format discipline

Hypothetical: prompted model format validity 88%, tone inconsistent, escalation behaviour erratic. SFT dataset: 6,000 demonstrations covering 22 intents × 2 languages, edge/refusal pairs, verified responses with citation format. Post-SFT: format validity 99.2%, task success +6 points, retention benchmarks −0.4 points (acceptable), prompt length cut 60% (behaviour in weights, not instructions) reducing token cost. Maintenance: quarterly data refresh from production failures. Demonstration design, not training scale, delivered the gain.

## Code sketch

```python
# SFT record with coverage tags for dataset auditing
rec = {"instruction": "...", "response": "...",
       "intent": "decline_explanation", "language": "hi",
       "edge": "absent_data_escalate", "verified": True}
# Audit: coverage matrix intent x language x edge; contradiction checks;
# eval split strictly separated before training.
```

Coverage tags make dataset gaps visible before training spend.

## Trade-offs at a glance

| Dataset property | Effect | Audit |
|---|---|---|
| Coverage | Behaviour predictability | Intent×language×edge matrix |
| Quality | Response excellence ceiling | Human verification sampling |
| Consistency | Policy/format reliability | Contradiction detection |
| Balance | Refusal vs helpfulness | Must-refuse/allow ratios |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Format validity + task success by segment | SFT value evidence | Aggregate style scores |
| Capability retention delta | Forgetting cost | Target-task-only eval |
| Refusal/allow behaviour rates | Boundary teaching | One-sided safety |
| Prompt-token saving | Behaviour-in-weights dividend | Ignoring unit economics |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Format validity + task success by segment, Capability retention delta, Refusal/allow behaviour rates watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Noisy volume over curation.** Noise taught at scale. Quality gates.
- **Coverage gaps.** Unpredictable edge behaviour. Matrix audit.
- **Eval contamination.** Inflated results. Split discipline.
- **Retention blindness.** General capability degraded silently. Retention gates.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse noisy volume over curation in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Own demonstration coverage/quality as product spec.
- Require retention and boundary evals alongside target-task gains.
- Budget data refresh from production failures.
- Compare SFT against prompting baseline on total cost.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Coverage matrix from intent/failure taxonomy.
2. Curate and verify demonstrations; audit contradictions.
3. Train; eval segment success, format, retention, boundaries.
4. Refresh data quarterly from failures.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Format validity + task success by segment, Capability retention delta, Refusal/allow behaviour rates by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: SFT data design principles?** A: Coverage across intents/languages/edges, verified quality, consistency, refusal/allow balance; quality over quantity.

**Q2: LIMA lesson?** A: Small curated sets align style atop capable bases; curation beats volume.

**Q3: SFT risks?** A: Forgetting, coverage gaps, contamination, maintenance staleness.

## Practice problems (with solutions)

**P1.** 6,000 demos, 22 intents, 2 languages: average per cell before edges? **Solution:** ~136 per intent-language; edge coverage needs deliberate allocation.

**P2.** Format validity 88%→99% post-SFT; retention −3pt. Ship? **Solution:** Segment/route or adjust mixture/LR; retention cost may exceed format gain for general use.

**P3.** Contradictory refusal examples found. Effect? **Solution:** Inconsistent boundary behaviour; adjudicate policy, clean dataset.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Coverage matrix design → Curate/verify demonstrations → Train SFT/adapters → Eval format + retention → Iterate on failure segments — naming the metric watched at each stage (Format validity + task success by segment, Capability retention delta, Refusal/allow behaviour rates), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for instruction tuning (sft) deep dive on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for instruction tuning (sft) deep dive from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about instruction tuning (sft) deep dive to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Demonstrations are the spec; coverage × quality × consistency.
- Quality over quantity; audit dataset before training.
- Retention and boundary evals gate SFT.
- Behaviour in weights cuts prompt tokens.

## Sources

- Ouyang et al., InstructGPT (2022) — https://arxiv.org/abs/2203.02155
- Zhou et al., LIMA (2023) — https://arxiv.org/abs/2305.11206
- Wang et al., Self-Instruct (2022) — https://arxiv.org/abs/2212.10560
- OpenAI fine-tuning documentation — https://platform.openai.com/docs/guides/fine-tuning
