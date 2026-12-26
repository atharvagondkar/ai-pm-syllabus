---
title: Memory: short-term, long-term, episodic, user profile
group: TRACK B — AI Product Management (core to frontier)
order: 126
---
# Memory: short-term, long-term, episodic, user profile
> What assistants remember, for how long, with what consent and correction rights. Split pages: 0126a–0126b.
## Thesis: what this is and why it decides products

Memory turns stateless model calls into continuing relationships: short-term working context within a session, long-term stored facts across sessions, episodic records of past interactions, and user-profile attributes that personalise behaviour. Each type carries different value, risk, and consent requirements. Memory done well feels like being known; done badly it is stale inferences, privacy violations, and confident wrongness about the user. The PM design space: what is captured (explicit vs inferred), how it is stored and retrieved into context, decay and correction, user visibility and deletion, and evaluation of memory precision — because remembering wrongly is worse than forgetting. Split pages 0126a–0126b cover working/session memory and long-term/episodic/profile memory in depth.

## Core concepts, in the order you should reason about them

### 1. Short-term (working) memory

Current session context: conversation, task state, tool results. Bounded by context budget, managed by compression and structured state. No consent complexity beyond session data handling, but still logged, retained, and secured per policy. Quality lever: state design, not transcript length.

### 2. Long-term semantic memory

Durable facts: preferences, constraints, account context, learned terminology. Stored structured or as retrievable notes, injected into context when relevant. Capture explicitly where possible ('remember that…') with confirmation; inferred facts need confidence thresholds and correction paths.

### 3. Episodic memory

Records of past interactions: what was discussed, decided, attempted, and how it ended. Retrieved by similarity or recency to inform current tasks ('last time this failed because…'). Episodic recall must respect permissions and recency — old episodes mislead when circumstances changed.

### 4. User profile memory

Attributes and preferences shaping personalisation: language, expertise level, goals, risk tolerance. Profile inference from behaviour is powerful and sensitive: wrong inferences stereotype, sensitive inferences (health, finances, beliefs) create regulatory and trust risk. Explicit profile fields with user control beat silent inference for anything consequential.

### 5. Write policy: what gets remembered

Not everything deserves storage. Write criteria: durability, future utility, sensitivity, user intent. Over-writing creates noise, cost, and privacy surface; under-writing feels amnesiac. Deduplication, conflict resolution (new fact supersedes old), and provenance (when/how learned) are write-path requirements.

### 6. Read policy: retrieval into context

Memory only matters when retrieved into working context at the right moment, within budget, labelled by provenance and age. Relevance ranking, recency weighting, and conflict presentation ('you previously said X; now Y — which applies?') decide whether memory helps or haunts.

### 7. Decay, correction, deletion

Facts stale: jobs change, preferences evolve, accounts close. Decay policies, periodic re-confirmation for consequential facts, user-visible memory with edit/delete, and deletion that actually propagates to stores, indexes, and backups per retention policy. Regulatory rights (access, erasure) apply to memory stores like any personal data.

### 8. Memory evaluation

Precision (remembered facts correct), recall (relevant facts retrieved), staleness rate, correction rate, and task uplift versus no-memory baseline. Memory features ship on uplift evidence, not demo delight; wrong-memory incidents tracked as a defect class.

## The mathematics that matters

$$
\text{memory value}=P(\text{retrieved relevant})\times \Delta \mathrm{Acc}\;-\;P(\text{stale/wrong})\times C_{\text{wrong-memory}}-\text{privacy/compliance cost}
$$

Memory is an investment with a risk term: wrong or stale recall actively harms tasks and trust, unlike simple forgetting. Precision and staleness management therefore dominate recall maximisation. Measure uplift against a no-memory control; if uplift is not significant, the privacy surface is unjustified.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Memory: short-term, long-term, episodic, user profile diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Capture with consent</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Store structured +</tspan><tspan x="288" dy="16">provenance</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Retrieve into</tspan><tspan x="478" dy="16">context</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Decay / correct /</tspan><tspan x="668" dy="16">delete</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Eval precision +</tspan><tspan x="858" dy="16">uplift</tspan></text></svg><figcaption>Memory: short-term, long-term, episodic, user profile — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): preference memory for a finance assistant

Hypothetical: assistant remembers language preference, reporting currency, and 'explain simply, no jargon' style. Explicit capture with confirmation; profile visible/editable in settings. Eval: task success +4 points vs no-memory control, correction rate 0.8% of sessions. Contrast inferred memory v2 experiment: system inferred 'risk-averse investor' from browsing-like signals and began hedging all answers; users rated helpfulness down, complaints cited stereotyping, and the inference was wrong for 31% of sampled users. Rolled back. Lesson: explicit, user-controlled memory for consequential attributes; inference only for low-stakes, easily corrected preferences with measured precision. The feature is trust architecture, not storage.

## Code sketch

```python
class MemoryRecord(BaseModel):
    user_id: str; kind: Literal["preference","fact","episode"]
    content: str; source: Literal["explicit","inferred","system"]
    confidence: float; created_at: datetime; expires_at: Optional[datetime]
    provenance: str            # session/turn where learned
def remember(rec):
    if rec.source == "inferred" and rec.confidence < 0.9: return  # do not store
    dedupe_and_supersede(rec)  # conflicts resolved, old versions retained for audit
# User-facing: list, edit, delete memories; deletion propagates to indexes.
```

Provenance, confidence gating for inference, supersession instead of silent overwrite, and user controls are the design. Storage technology is the easy part.

## Trade-offs at a glance

| Memory type | Scope | Key risk |
|---|---|---|
| Short-term/working | Session | Rot, state loss on compression |
| Long-term semantic | Cross-session facts | Staleness, wrong inference |
| Episodic | Past interactions | Outdated context misleading |
| User profile | Attributes/preferences | Stereotyping, sensitive inference |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Memory precision / staleness rate | Remembered facts correct and current | Recall-only measurement |
| Task uplift vs no-memory control | Whether memory earns its risk | Demo delight as evidence |
| Correction/deletion rate | User-detected memory errors | Silent wrong memory |
| Retrieval relevance | Right memory at right moment | Memory injected but unused/harmful |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Memory precision / staleness rate, Task uplift vs no-memory control, Correction/deletion rate watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Silent sensitive inference.** Stereotyping and regulatory risk. Explicit capture for consequential attributes.
- **Stale facts treated as current.** Jobs, preferences, accounts change. Decay, re-confirmation, provenance with age.
- **Overwrite without supersession.** Conflicts invisible, audit impossible. Version memory records.
- **Deletion that does not propagate.** Indexes/backups retain erased data. Deletion design across stores.
- **Memory without uplift evidence.** Privacy surface without benefit. Control-group measurement before launch.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse silent sensitive inference in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Define capture policy: explicit vs inferred, confidence gates, sensitive-attribute exclusions.
- Ship user-visible memory with edit/delete from day one; deletion propagation verified.
- Specify decay and re-confirmation for consequential facts; show provenance/age in context design.
- Require uplift vs no-memory control and precision/staleness metrics for launch.
- Treat memory stores as personal-data systems: access, erasure, retention, security review.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Classify memory types needed; exclude sensitive inference by policy.
2. Design write/read policies, provenance, supersession, decay.
3. Build user controls (view/edit/delete) with propagation.
4. Eval precision, staleness, uplift vs control.
5. Monitor correction rate; audit memory incidents as defects.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Memory precision / staleness rate, Task uplift vs no-memory control, Correction/deletion rate by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: Memory types in an AI assistant?** A: Short-term working context, long-term semantic facts, episodic interaction records, user-profile attributes — different capture, consent, decay, and risk profiles.

**Q2: Explicit vs inferred memory?** A: Explicit with confirmation for consequential attributes; inference only low-stakes with confidence gates and correction paths. Wrong memory is worse than forgetting.

**Q3: How do you evaluate memory?** A: Precision, staleness, retrieval relevance, correction rate, and task uplift versus no-memory control.

**Q4: User asks to be forgotten. Requirements?** A: Deletion across stores, indexes, and backups per retention policy, with verification — memory is personal data with erasure rights.

## Practice problems (with solutions)

**P1.** Inferred fact precision 69% on sampling. Ship? **Solution:** No for consequential use; raise confidence gate, restrict to low-stakes, or capture explicitly.

**P2.** Memory uplift +0.5pt, not significant, privacy review flags risk. Decision? **Solution:** Do not ship; unjustified surface. Improve capture/relevance or drop feature.

**P3.** Conflicting memories: 'prefers Hindi' (2024), 'prefers English' (2026). Read policy? **Solution:** Supersession by recency with provenance; confirm with user if consequential.

**P4.** Correction rate spikes after release. Hypotheses? **Solution:** Write policy capturing transient statements as durable facts; tighten criteria and confidence gates.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Capture with consent → Store structured + provenance → Retrieve into context → Decay / correct / delete → Eval precision + uplift — naming the metric watched at each stage (Memory precision / staleness rate, Task uplift vs no-memory control, Correction/deletion rate), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for memory: short-term, long-term, episodic, user profile on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for memory: short-term, long-term, episodic, user profile from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about memory: short-term, long-term, episodic, user profile to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Working, semantic, episodic, profile memory: different risks.
- Explicit capture for consequential facts; inference gated and correctable.
- Provenance, supersession, decay, deletion propagation by design.
- Precision and staleness beat recall; wrong memory harms.
- Ship on uplift vs no-memory control.

## Sources

- Anthropic, Context engineering for AI agents — https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- Wang et al., LongMemEval (2024) — https://arxiv.org/abs/2410.10813
- Park et al., Generative Agents (2023) — https://arxiv.org/abs/2304.03442
- OpenAI platform documentation — https://platform.openai.com/docs
- NIST Privacy Framework — https://www.nist.gov/privacy-framework
