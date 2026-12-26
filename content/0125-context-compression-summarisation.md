---
title: Context compression / summarisation
group: TRACK B — AI Product Management (core to frontier)
order: 125
---
# Context compression / summarisation
> Shrinking working memory without losing decisions: extractive, abstractive, structured state.
## Thesis: what this is and why it decides products

Long tasks outgrow context windows and budgets; compression keeps working memory usable by summarising history, extracting structured state, and discarding resolved detail. Done naively, compression silently drops the number, commitment, or constraint that mattered — errors that surface turns later as confident inconsistency. Done well, it is a designed state-management system: verbatim preservation of decisions and entities, fidelity-tested summaries for narrative, and explicit forgetting policies. The PM questions are what must never be lost, how fidelity is measured, and what the product does when compressed state and user memory disagree.

## Core concepts, in the order you should reason about them

### 1. What compression is for

Fitting long horizons into finite context, cutting cost/latency, and reducing distraction from resolved threads. Compression triggers: token thresholds, turn counts, task-phase boundaries. It is a quality intervention as much as a cost one — well-compressed state often outperforms raw history even when raw history fits.

### 2. Extractive vs abstractive

Extractive compression selects salient spans verbatim — fidelity high, compression modest. Abstractive summarisation rewrites — compression high, hallucination and omission risk real. Hybrid: abstractive narrative plus extractive anchors (quotes, numbers, IDs) preserved verbatim. Choose by loss tolerance per content type.

### 3. Structured state extraction

Decisions, entities, amounts, dates, open items, user preferences, and constraints extracted into typed state that survives compression exactly. State is updated incrementally and validated; prose summary carries narrative only. This separation — exact state, approximate story — is the core design pattern.

### 4. Summarisation fidelity failures

Omission of negations ('not eligible' → 'eligible'), number drift, attribution loss (who committed to what), temporal flattening (superseded facts retained as current). Each failure class needs eval cases; summary readability scores detect none of them. Test by continuation: can the system answer questions and complete tasks from compressed state alone?

### 5. Hierarchical and incremental compression

Summarise in stages as history grows; re-summarising summaries compounds loss. Prefer incremental state updates plus periodic narrative refresh from source where retained. Keep provenance pointers to original turns/documents so details can be re-fetched just-in-time instead of carried forever.

### 6. Compression of tool results and evidence

Verbose tool outputs and retrieved chunks compress to task-relevant extracts with citations retained. Query-focused compression (keep what answers the current question) beats generic summarisation. Never compress away provenance IDs needed for citation or audit.

### 7. User-visible memory and correction

When compression creates persistent state, users need visibility and correction paths: 'what the assistant remembers', edit/delete controls. Silent state errors that users cannot inspect or fix destroy trust faster than forgetting does.

## The mathematics that matters

$$
\text{compression ratio}=\frac{T_{\text{raw}}}{T_{\text{compressed}}}, \qquad \text{fidelity}=P(\text{task continuation correct}\mid\text{compressed state})
$$

Ratio without fidelity is vanity. Report both, by content type: decisions/numbers should show near-perfect fidelity via structured state; narrative summary fidelity is measured by continuation-task accuracy. Optimise ratio subject to fidelity floors per class, not globally.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Context compression / summarisation diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Trigger on</tspan><tspan x="98" dy="16">budget/phase</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Extract structured</tspan><tspan x="288" dy="16">state</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Summarise narrative</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Validate fidelity</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Continue from state</tspan></text></svg><figcaption>Context compression / summarisation — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): support-agent state compression

Hypothetical: 40-turn dispute-resolution chat, raw history 18k tokens replayed each turn, cost and rot rising, success on continuation questions 86%. Redesign: structured state (dispute ID, amounts, dates, commitments, documents received, open items) extracted and validated each turn (~400 tokens), narrative summary of resolved threads (~600 tokens), last 3 turns verbatim (~900 tokens): working context ~1,900 tokens plus system/evidence. Continuation accuracy 94%, cost per turn down 78%, and amount/commitment errors near zero because state fields are typed and validated against backend records. The summary alone (without structured state) scored 81% — worse than raw history — demonstrating that compression quality lives in state design, not summariser eloquence.

## Code sketch

```python
class SessionState(BaseModel):
    dispute_id: str
    amounts: dict[str, Decimal]      # verbatim, validated vs backend
    commitments: list[Commitment]    # who promised what, by when
    open_items: list[str]
    narrative_summary: str           # approximate by design
def compress(history, state):
    state = extract_state_updates(history, state)   # typed, validated
    state.narrative_summary = summarise(resolved_threads(history))
    return state, last_turns(history, n=3)          # exact state + recent verbatim
```

Typed state for what must be exact, summary for story, recent turns verbatim for local coherence. Validation against systems of record where state mirrors backend facts.

## Trade-offs at a glance

| Content type | Compression method | Fidelity requirement |
|---|---|---|
| Decisions/commitments/amounts | Structured state, verbatim | Near-perfect; validated |
| Narrative/resolved threads | Abstractive summary | Continuation accuracy |
| Evidence/tool results | Query-focused extract + citations | Provenance preserved |
| Recent turns | Verbatim window | Exact local coherence |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Continuation-task accuracy from compressed state | True fidelity measure | Summary readability scores |
| State-field accuracy vs source/backend | Exactness of decisions/numbers | Prose-only evaluation |
| Compression ratio and cost/turn | Efficiency gain | Ratio without fidelity floors |
| Correction rate by users | State errors users catch | Silent state trust |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Continuation-task accuracy from compressed state, State-field accuracy vs source/backend, Compression ratio and cost/turn watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Summary-only compression.** Numbers and negations drift; continuation fails. Structured state for exact content.
- **Re-summarising summaries.** Compounding loss each cycle. Incremental state, provenance re-fetch.
- **Provenance compressed away.** Citations/audit impossible. Retain source IDs in extracts.
- **Invisible persistent state.** Users cannot correct wrong memory. Visibility and edit/delete controls.
- **Compression trigger too late.** Rot already degraded turns before compression. Budget-based triggers with headroom.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse summary-only compression in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Specify never-lose content classes and fidelity floors per class in the PRD.
- Require continuation-task evals for compression changes, not summary quality scores.
- Design structured state schemas with validation against systems of record.
- Provide user-visible memory with correction/deletion where state persists.
- Budget compression triggers with headroom; monitor cost and continuation accuracy together.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Classify history content by loss tolerance.
2. Design structured state schema and extraction/validation.
3. Implement summary + verbatim window; set triggers.
4. Eval continuation accuracy and state-field fidelity.
5. Ship with memory visibility/correction; monitor correction rate.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Continuation-task accuracy from compressed state, State-field accuracy vs source/backend, Compression ratio and cost/turn by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: How do you compress long conversations safely?** A: Structured state for decisions/numbers/commitments verbatim and validated, abstractive summary for narrative, recent turns verbatim. Measure continuation accuracy, not summary readability.

**Q2: Extractive vs abstractive compression?** A: Extractive preserves fidelity at modest ratio; abstractive compresses more with omission/hallucination risk. Hybrid by content loss tolerance.

**Q3: What fidelity failures matter most?** A: Negation flips, number drift, attribution loss, superseded facts retained. Eval cases per class; typed state prevents the worst.

**Q4: When is compression a quality win, not just cost?** A: Removing resolved threads and dead ends reduces distraction; designed state often beats raw history even when it fits.

## Practice problems (with solutions)

**P1.** Raw 18k tokens → compressed 1.9k. Ratio and cost implication? **Solution:** ~9.5x ratio; per-turn input cost falls roughly proportionally for history portion.

**P2.** Summary fidelity 95% per cycle, 6 cycles. Retained fidelity? **Solution:** $0.95^6\approx74\%$ if losses compound — incremental state avoids re-summarisation decay.

**P3.** Amount in summary differs from backend. Architecture fix? **Solution:** Amounts live in validated structured state sourced from backend, never in prose summary.

**P4.** Users report assistant 'forgot' a commitment. Debugging path? **Solution:** Inspect state extraction logs and compression triggers; check commitment capture eval coverage.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Trigger on budget/phase → Extract structured state → Summarise narrative → Validate fidelity → Continue from state — naming the metric watched at each stage (Continuation-task accuracy from compressed state, State-field accuracy vs source/backend, Compression ratio and cost/turn), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for context compression / summarisation on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for context compression / summarisation from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about context compression / summarisation to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Exact state, approximate story: separate the two.
- Fidelity = continuation accuracy, not summary readability.
- Negations, numbers, attribution are the failure classes.
- Provenance survives compression; re-fetch beats carrying.
- Persistent state needs user visibility and correction.

## Sources

- Anthropic, Context engineering for AI agents — https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- Wang et al., LongMemEval / memory evaluation resources — https://arxiv.org/abs/2410.10813
- OpenAI platform documentation — https://platform.openai.com/docs
- Liu et al., Lost in the Middle (2023) — https://arxiv.org/abs/2307.03172
- LangChain memory documentation — https://python.langchain.com/docs/
