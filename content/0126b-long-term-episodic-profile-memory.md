---
title: Long-term, episodic, and profile memory
group: TRACK B — AI Product Management (core to frontier)
order: 126.2
---
# Long-term, episodic, and profile memory
> Split page from 0126: cross-session memory, consent, decay, correction, and evaluation.
## Thesis: what this is and why it decides products

Long-term memory persists facts, episodes, and profile attributes across sessions — creating continuity value and the highest privacy/staleness risk in assistant design. Capture policy (explicit vs inferred), provenance, decay, user visibility/correction/deletion, and uplift evaluation determine whether memory is a feature or a liability. This split page covers cross-session memory governance and engineering.

## Core concepts, in the order you should reason about them

### 1. Semantic long-term facts

Durable preferences/constraints captured explicitly with confirmation where consequential; inferred facts confidence-gated and correctable. Provenance and age attached; retrieval labelled in context.

### 2. Episodic memory

Past interaction records retrieved by relevance/recency: prior decisions, attempts, outcomes. Episode staleness and permission scope managed; summaries with source pointers.

### 3. Profile attributes

Language, expertise, goals, style preferences. Explicit profile fields user-controlled; sensitive inference excluded. Profile drives personalisation within privacy controls (0127).

### 4. Write/read policies

Write criteria: durability, utility, sensitivity, intent. Read: relevance ranking, recency weighting, budget, conflict presentation. Over-writing pollutes; under-reading wastes.

### 5. Decay and re-confirmation

Facts expire or re-confirm by consequence tier; supersession on change; periodic memory review prompts for consequential facts.

### 6. User controls and rights

View/edit/delete memory, export, opt-out; deletion propagates to indexes/backups per retention. Access/erasure rights apply as personal data.

### 7. Evaluation

Precision, staleness, retrieval relevance, correction rate, uplift vs no-memory control. Wrong-memory incidents as defect class with severity.

## The mathematics that matters

$$
\text{value}=P(\text{relevant recall})\Delta\mathrm{Acc}-P(\text{stale/wrong})C_{\text{wrong}}-\text{privacy cost}
$$

Precision and staleness dominate recall maximisation; uplift must exceed privacy surface. Measure against no-memory control by segment.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Long-term, episodic, and profile memory diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Capture with</tspan><tspan x="98" dy="16">consent/gates</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Store provenance +</tspan><tspan x="288" dy="16">expiry</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Retrieve relevant +</tspan><tspan x="478" dy="16">labelled</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0"></tspan><tspan x="668" dy="16">Decay/correct/delete</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Eval precision +</tspan><tspan x="858" dy="16">uplift</tspan></text></svg><figcaption>Long-term, episodic, and profile memory — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): memory feature gate decision

Hypothetical: explicit preference memory (language, currency, explanation style) uplift +4pt task success, correction rate 0.8%, shipped with controls. Inferred life-stage memory experiment: precision 69%, helpfulness down, stereotyping complaints; rejected despite engagement simulation gains. Episodic recall for support continuity: repeat-contact resolution +7pt with provenance-labelled prior-case summaries, shipped with retention limits. Each memory type gated on its own evidence and risk.

## Code sketch

```python
class Memory(BaseModel):
    kind: Literal["fact","episode","profile"]; content: str
    source: Literal["explicit","inferred","system"]; confidence: float
    created_at: datetime; expires_at: Optional[datetime]; provenance: str
# Write gate: inferred + sensitive -> reject. Read: relevance+recency,
# labelled with age/provenance. User controls: list/edit/delete/export.
```

Provenance, confidence, expiry, and controls in the record design.

## Trade-offs at a glance

| Type | Capture | Main risk |
|---|---|---|
| Semantic facts | Explicit preferred | Staleness |
| Episodic | System summaries | Outdated context |
| Profile | User-controlled fields | Sensitive inference |
| Inferred | Confidence-gated, low-stakes | Stereotyping, wrongness |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Precision/staleness/correction rates | Memory trustworthiness | Recall-only |
| Uplift vs no-memory control | Feature justification | Demo delight |
| Deletion propagation verification | Rights compliance | UI-only delete |
| Wrong-memory incident severity | Defect management | Silent errors |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Precision/staleness/correction rates, Uplift vs no-memory control, Deletion propagation verification watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Silent sensitive inference.** Stereotyping/regulatory risk. Exclude/gate.
- **Stale facts as current.** Decay/re-confirmation absent.
- **Deletion theatre.** Indexes retain erased memory.
- **No uplift evidence.** Privacy surface unjustified.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse silent sensitive inference in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Gate each memory type on precision/uplift/risk evidence.
- Ship controls with feature; verify deletion propagation.
- Exclude sensitive inference; explicit capture for consequential facts.
- Retention/decay policy per memory type with owners.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Classify memory types and capture policies.
2. Build store with provenance/expiry/controls.
3. Eval precision, staleness, uplift vs control.
4. Monitor corrections/incidents; audit deletion.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Precision/staleness/correction rates, Uplift vs no-memory control, Deletion propagation verification by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: Long-term memory governance?** A: Consent/gated capture, provenance, decay, user controls, deletion propagation, uplift evaluation.

**Q2: Episodic vs semantic memory?** A: Episodes are past interactions; semantic facts are durable knowledge; profile is attributes/preferences.

**Q3: Wrong memory vs forgetting?** A: Wrong memory actively harms trust/tasks; precision over recall.

## Practice problems (with solutions)

**P1.** Inferred precision 69% consequential attribute. Ship? **Solution:** No; explicit capture or exclude.

**P2.** Uplift insignificant, privacy flags raised. Decision? **Solution:** Do not ship memory type.

**P3.** Fact age 2 years, job-related. Read policy? **Solution:** Decay/re-confirm before consequential use; label age.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Capture with consent/gates → Store provenance + expiry → Retrieve relevant + labelled → Decay/correct/delete → Eval precision + uplift — naming the metric watched at each stage (Precision/staleness/correction rates, Uplift vs no-memory control, Deletion propagation verification), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for long-term, episodic, and profile memory on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for long-term, episodic, and profile memory from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about long-term, episodic, and profile memory to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Explicit for consequential; inference gated low-stakes.
- Provenance, decay, controls, deletion propagation.
- Precision/staleness/uplift gate every memory type.
- Wrong memory worse than forgetting.

## Sources

- Wang et al., LongMemEval (2024) — https://arxiv.org/abs/2410.10813
- Park et al., Generative Agents (2023) — https://arxiv.org/abs/2304.03442
- Anthropic, Context engineering for AI agents — https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- NIST Privacy Framework — https://www.nist.gov/privacy-framework
