---
title: Model families and selection criteria
group: TRACK B — AI Product Management (core to frontier)
order: 111
---
# Model families and selection criteria
> Choosing models like infrastructure: capability, context, latency, cost, modality, residency, licence.
## Thesis: what this is and why it decides products

Model selection is an infrastructure decision with product consequences: capability on your tasks, context and modality fit, latency distribution, token economics, data residency and retention, licence and deployment options, rate limits, and vendor viability. The failure mode is choosing by leaderboard or demo, then discovering the model cannot meet residency, cannot be called at your concurrency, or costs ten times the budget at p95 output length. Treat selection as a bake-off on your golden set with total cost of ownership — including eval, migration, guardrail, and human-escalation costs — and keep an abstraction layer so the decision stays reversible. Models are components with a half-life; your evals, data, and workflow integration are the durable assets.

## Core concepts, in the order you should reason about them

### 1. Capability: on your distribution, not the leaderboard

Public benchmarks saturate, leak into training data, and measure tasks unlike yours. Capability means task success on your golden set: your intents, languages, document types, tool schemas, and failure costs, split by segment. Include adversarial, out-of-scope, and must-refuse cases. A model two points worse on MMLU may be five points better on Hindi support tickets with your tools — only your eval knows.

### 2. Context, modality, and tool support

Context window, tokeniser fertility for your languages, structured-output reliability, function-calling quality, vision/audio/document input, and embedding companions are hard constraints that filter the field before scoring. Test schema adherence and tool-call correctness explicitly; marketing claims of 'supports tools' hide wide variance in argument accuracy and parallel-call behaviour.

### 3. Latency: distribution under concurrency

TTFT and decode rate at your prompt/output lengths, under your concurrency, in your region. Rate limits (requests and tokens per minute) are capacity planning inputs, not fine print: a model that cannot sustain peak traffic is not selected, whatever its quality. Queueing, retries, and fallback routing belong in the selection design, with p95/p99 budgets per surface.

### 4. Token economics and total cost

Input, output, cached-input, reasoning, and tool-result tokens price differently; output length distribution drives variance. Total cost adds eval infrastructure, guardrails, human escalation from error rates, engineering for quirks, and migration cost at renewal. The cheapest token frequently produces the most expensive successful resolution once error handling is counted.

### 5. Data residency, retention, and compliance

Where prompts are processed and stored, retention period, training-use opt-out, sub-processors, certifications (SOC 2, ISO 27001), and sector rules (banking outsourcing, health, PDPA/GDPR) are gating criteria in regulated industries. Regional endpoints, VPC/private deployment, and zero-retention agreements change the feasible set. Verify contractually; do not rely on marketing pages.

### 6. Licence and deployment freedom

Closed API, open-weight with permissive licence, open-weight with restrictions, and source-available are different strategic positions: fine-tuning rights, self-hosting, redistribution, and exit cost. Licence review is a selection step, especially for open weights with acceptable-use or revenue thresholds.

### 7. Vendor risk and roadmap

Model deprecation policy, version pinning, changelog discipline, status history, and financial viability. Silent model updates behind a stable name are a quality risk; pinned versions plus regression gates convert vendor change into managed change. Dual-vendor or abstraction-layer strategies price insurance against outage, price rises, and policy shifts.

### 8. Family strategy: tiered routing

Mature products rarely pick one model: a small fast model routes and extracts, a mid model handles standard work, a frontier or reasoning model takes hard cases, specialised models embed, rerank, and guard. Selection is portfolio design with routing rules and per-tier evals — the family and the router together are the architecture.

## The mathematics that matters

$$
\mathrm{TCO}=\sum_{\text{tiers}} N_t\left(p_{\text{in}}T_{\text{in}}+p_{\text{out}}T_{\text{out}}\right)+N\cdot e\cdot C_{\text{error}}+C_{\text{eval}}+C_{\text{ops}}
$$

Total cost of ownership: token spend per tier plus expected error-handling cost (volume $N$, error rate $e$, cost per error $C_{error}$) plus evaluation and operations. The error term is routinely the largest and the most ignored in vendor comparisons. A model 20% cheaper per token with a 3-point higher error rate loses whenever $0.03\times C_{error}$ exceeds the token saving — in finance support, almost always.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Model families and selection criteria diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Hard constraints</tspan><tspan x="98" dy="16">filter</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Golden-set bake-off</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Load + latency test</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">TCO + contract</tspan><tspan x="668" dy="16">review</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Tiered rollout</tspan></text></svg><figcaption>Model families and selection criteria — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): three-model bake-off for a support copilot

Hypothetical: 1M conversations/month, mean 2,000 input and 250 output tokens. Model A (frontier): USD 5/15 per million in/out, task success 94%, error cost USD 6. Token cost per conversation $=0.010+0.00375=$ USD 0.01375; expected error cost $0.06\times6=$ USD 0.36. Model B (mid): USD 1/3, success 92%: tokens USD 0.00275, error USD 0.48. Model C (small): USD 0.2/0.6, success 86%: tokens USD 0.00055, error USD 0.84. Totals per conversation: A USD 0.374, B USD 0.483, C USD 0.841 — the 'expensive' model is cheapest per resolution. But routing changes it again: send the 70% easy intents (where B matches A at 96%) to B and hard intents to A; blended success ~94% at roughly 40% lower token spend and better latency. Selection answer: a portfolio with a router, justified by segment-level evals — not a single winner.

## Code sketch

```python
# Bake-off harness: same golden set, same prompts, scored identically
for model in CANDIDATES:
    results = [run(model, case) for case in golden_set]      # pinned versions
    report(model, success=score(results), p95_latency=p95(results),
           cost_per_success=total_cost(results) / successes(results),
           by_segment=segment_breakdown(results))
# Gate: hard constraints (residency, licence, rate limits) filter first;
# only survivors enter the bake-off. No leaderboard numbers allowed.
```

The harness is the selection process made executable: pinned versions, identical prompts and tools, segment breakdowns, and cost per success. Re-run it on every model release; selection is a recurring decision, not a one-time procurement.

## Trade-offs at a glance

| Criterion | Evidence to demand | Red flag |
|---|---|---|
| Capability | Your golden set, by segment | Leaderboard screenshots |
| Latency/capacity | p95 at your lengths + concurrency, rate limits | Single-request demo timing |
| Cost | Cost per successful resolution, TCO | Per-token price alone |
| Data terms | Contract: residency, retention, training use | Marketing-page assurances |
| Licence/exit | Licence text, deprecation policy, abstraction layer | Unpinned 'latest' model name |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Task success by segment | Golden-set success per intent/language/difficulty | Aggregate winner loses your largest segment |
| Cost per successful resolution | TCO divided by successes | Token price without error cost |
| p95 TTFT / total latency under load | At production concurrency and lengths | Lab latency at concurrency one |
| Schema/tool-call validity rate | Structured output and tool argument correctness | 'Supports tools' without measurement |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Task success by segment, Cost per successful resolution, p95 TTFT / total latency under load watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Leaderboard selection.** Benchmarks leak, saturate, and mismatch your distribution. Bake off on your golden set or do not claim evidence.
- **Ignoring rate limits and tail latency.** Peak traffic queues or fails; p95 breaks the UX. Capacity-test selection, design fallbacks.
- **Unpinned model versions.** Silent vendor updates change behaviour under your product. Pin, regression-test, upgrade deliberately.
- **Residency discovered late.** Legal blocks launch after integration. Hard constraints filter before the bake-off, not after.
- **Single-model architecture.** One tier is simultaneously too slow, too expensive, and not smart enough. Design the portfolio and router.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse leaderboard selection in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Write hard constraints (residency, retention, licence, modality, rate limits) into the selection doc as filters, then bake off survivors.
- Own the golden set and harness as product assets; vendor-provided evals are marketing inputs.
- Negotiate version pinning, deprecation notice, price protection, and data terms before integration deepens lock-in.
- Budget TCO including error handling, evals, guardrails, and migration — present cost per successful resolution to leadership.
- Re-run selection quarterly or on major releases; model half-life is short and switching cost falls if you abstract early.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. List hard constraints; filter the field.
2. Build/refresh golden set with segment and adversarial coverage.
3. Bake off pinned candidates: quality, latency under load, cost per success.
4. Review contract, licence, deprecation, and exit terms.
5. Roll out tiered routing with fallback; schedule re-selection.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Task success by segment, Cost per successful resolution, p95 TTFT / total latency under load by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: How do you choose a model for a banking assistant?** A: Hard filters first: residency, retention, licence, rate limits. Then a bake-off on our golden set — success by segment, groundedness, refusal behaviour, p95 latency under load, cost per successful resolution including error handling. Then contract terms: pinning, deprecation, data use. Likely a tiered portfolio, not one model.

**Q2: Cheapest model or best model?** A: Neither in isolation: minimise cost per successful resolution. Error handling usually dominates token price, so a pricier accurate model — or routing easy work to a cheap tier — wins.

**Q3: Why not trust public benchmarks?** A: Contamination, saturation, and distribution mismatch. They set priors for a shortlist; selection evidence comes from your tasks, prompts, tools, and languages.

**Q4: How do you avoid vendor lock-in?** A: Abstraction layer, pinned versions, portable prompts/evals, dual-vendor bake-off cadence, and contract terms on deprecation and data export. Lock-in is managed, not wished away.

## Practice problems (with solutions)

**P1.** Model X: tokens USD 0.004/conv, success 90%. Model Y: USD 0.012, success 95%. Error cost USD 8. Choose. **Solution:** X total $0.004+0.10\times8=0.804$; Y $0.012+0.05\times8=0.412$. Y wins by ~half per conversation.

**P2.** Peak 300 req/s, vendor limit 100 req/s. Options? **Solution:** Negotiate limits, multi-region/multi-vendor routing, queue with async UX, or select another model — capacity is a hard constraint, not a tuning knob.

**P3.** Golden set 200 cases, A 92%, B 90%. Significant? **Solution:** Standard error ~2 points each; difference is within noise. Enlarge set, use paired analysis, or decide on cost/latency/terms.

**P4.** Vendor offers zero-retention but no regional endpoint; regulator requires in-country processing. Decision? **Solution:** Fails hard constraint; excluded regardless of quality. Consider regional deployment or open-weight self-hosting.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Hard constraints filter → Golden-set bake-off → Load + latency test → TCO + contract review → Tiered rollout — naming the metric watched at each stage (Task success by segment, Cost per successful resolution, p95 TTFT / total latency under load), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for model families and selection criteria on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for model families and selection criteria from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about model families and selection criteria to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Filter by hard constraints, then bake off on your golden set.
- Cost per successful resolution beats price per token.
- Latency and rate limits are selection criteria, tested under load.
- Pin versions; re-run selection on a cadence.
- Portfolio + router beats single-model thinking.

## Sources

- Liang et al., HELM holistic evaluation (2022) — https://arxiv.org/abs/2211.09110
- Anthropic, Building effective agents — https://www.anthropic.com/engineering/building-effective-agents
- OpenAI platform documentation — https://platform.openai.com/docs
- Hugging Face model cards documentation — https://huggingface.co/docs/hub/model-cards
- NIST AI Risk Management Framework — https://www.nist.gov/itl/ai-risk-management-framework
