---
title: Closed vs open-weight models
group: TRACK B — AI Product Management (core to frontier)
order: 112
---
# Closed vs open-weight models
> API convenience versus control: economics, compliance, customisation, and exit strategy.
## Thesis: what this is and why it decides products

Closed models rent capability through an API: fastest to adopt, frontier quality, vendor-operated safety and scaling, but data leaves your boundary, behaviour can change under you, and unit economics are the vendor's pricing decision. Open-weight models give you the weights under a licence: self-hosting, fine-tuning freedom, data control, and predictable marginal cost at scale — in exchange for owning serving, safety, evaluation, and the GPU bill, usually at some capability lag. The decision is rarely ideological; it is arithmetic plus constraints: volume and utilisation, residency and sector regulation, customisation depth, team capability, and exit strategy. Many mature stacks run both — closed frontier for hard reasoning, open weights for high-volume, sensitive, or latency-critical tiers.

## Core concepts, in the order you should reason about them

### 1. What 'open' actually means

Open-weight (weights downloadable) is not open-source (training code/data) and not necessarily permissively licensed. Licences range from Apache-2.0/MIT to custom terms with acceptable-use clauses, revenue thresholds, or field restrictions. Read the licence as a selection gate: commercial use, fine-tuning, redistribution of derivatives, and hosted-service restrictions decide whether the model is usable at all.

### 2. Capability and velocity

Closed frontier models generally lead on reasoning, tool use, and multimodal quality, and improve without your effort. Open weights trail by months, then close much of the gap for standard tasks; fine-tuned open models can beat general closed models on narrow domains. The question is never 'which is smarter' but 'which clears my quality bar on my golden set, at what total cost and risk'.

### 3. Economics: rent versus own

API cost scales linearly with tokens; self-hosting cost is dominated by GPU capacity, utilisation, and engineering. Break-even depends on sustained volume and utilisation: spiky low volume favours API; steady high volume with high utilisation favours self-hosting, especially with quantisation, batching, and prefix caching. Include the platform team you must staff — serving, autoscaling, observability, security patching — in the own column.

### 4. Data control and compliance

Self-hosting keeps prompts and outputs inside your boundary, simplifying residency, retention, and sector outsourcing rules — a decisive factor in banking, health, and government. Closed APIs can meet many requirements with regional endpoints, zero-retention, and contracts, but evidence is contractual rather than architectural. Regulators increasingly ask which it is.

### 5. Customisation depth

Open weights allow full fine-tuning, adapters, continued pre-training on domain corpora, logit access, and custom decoding — control closed APIs ration through fine-tuning endpoints and parameters. If your moat is domain behaviour or a specialised decision model, weight access matters; if your moat is workflow and data, API models plus retrieval usually suffice.

### 6. Safety and responsibility transfer

With closed models, the vendor operates refusal behaviour, abuse monitoring, and much red-teaming; with open weights, that responsibility — guardrails, evals, incident response — is yours, including for misuse of your deployment. Budget it honestly; 'free weights' with unstaffed safety is expensive in expectation.

### 7. Operational burden and reliability

Self-hosting means capacity planning, GPU supply, kernel and driver maintenance, load balancing, and on-call. In exchange: no rate limits, no silent model changes, latency you control, and offline/air-gapped operation. API dependence means vendor outages and deprecations are your incidents, mitigated by multi-vendor fallback.

### 8. Exit and negotiation leverage

Weight access is an exit option and a negotiating lever even if never exercised: a credible self-hosting path disciplines API pricing and terms. Conversely, deep API-specific features (proprietary tool formats, fine-tunes that cannot be exported) erode leverage. Keep prompts, evals, and data portable either way.

## The mathematics that matters

$$
\text{Break-even volume } N^{*}=\frac{C_{\text{platform fixed}}}{\,c_{\text{API per req}}-c_{\text{self-host marginal per req}}\,}, \qquad \text{utilisation}=\frac{\text{busy GPU-hours}}{\text{provisioned GPU-hours}}
$$

Self-hosting wins above break-even volume $N^{*}$ only if utilisation stays high; idle GPUs convert 'cheap marginal tokens' into expensive ones. Compute marginal self-host cost at realistic batching and quantisation, and fixed cost including platform engineering and safety operations. Sensitivity-test utilisation: at 30% instead of 70%, the answer often flips back to API.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Closed vs open-weight models diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Constraints +</tspan><tspan x="98" dy="16">licence</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Golden-set quality</tspan><tspan x="288" dy="16">bar</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Volume / utilisation</tspan><tspan x="478" dy="16">model</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Pilot deployment</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Hybrid portfolio</tspan></text></svg><figcaption>Closed vs open-weight models — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): break-even for a document-processing tier

Hypothetical: steady 40M requests/month, mean 1,500 input and 200 output tokens. Closed API at USD 1/3 per million: per request $0.0015+0.0006=$ USD 0.0021, monthly USD 84,000. Self-hosted open model: 24 GPUs at USD 2.40/hour fully loaded = USD 41,500/month at provisioned capacity, plus USD 18,000/month platform and safety engineering allocation, plus power/ops already in the loaded rate: ~USD 59,500/month if utilisation holds near 70%. Saving ~USD 24,500/month, plus data stays in-boundary. But if volume halves or utilisation drops to 35% (batch windows, seasonality), self-host cost per request roughly doubles and API wins. Decision: self-host the steady sensitive tier, keep API for spikes and hard cases, autoscale aggressively, and re-run the arithmetic quarterly. The hybrid is the strategy; purity is the trap.

## Code sketch

```python
# Serving an open-weight model with vLLM (sketch)
# vllm serve your-org/your-model --quantization awq --max-model-len 32768 #   --gpu-memory-utilization 0.92 --enable-prefix-caching
from openai import OpenAI
client = OpenAI(base_url="http://localhost:8000/v1", api_key="internal")
resp = client.chat.completions.create(model="your-model", temperature=0,
    messages=[{"role":"user","content":"Extract fields as JSON: ..."}])
# Same client shape as closed APIs: the abstraction layer makes the
# closed/open decision reversible per tier.
```

OpenAI-compatible serving (vLLM, TGI, SGLang) means the application code barely changes between closed and open tiers. Invest in that abstraction; it converts a strategic bet into a routing configuration.

## Trade-offs at a glance

| Dimension | Closed API | Open weights |
|---|---|---|
| Time to value | Days | Weeks–months (platform, safety) |
| Frontier capability | Leads | Trails, closes on standard tasks |
| Data control | Contractual | Architectural |
| Cost shape | Linear per token | Fixed capacity + utilisation risk |
| Customisation | Rationed endpoints | Full: tune, adapters, decoding |
| Ops burden | Vendor's | Yours, including safety |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Cost per successful resolution by tier | Fully loaded, including platform team allocation | GPU-only costing hides engineering and safety |
| GPU utilisation | Busy vs provisioned GPU-hours | Low utilisation silently destroys the business case |
| Quality gap on golden set | Open candidate vs closed incumbent, by segment | Aggregate parity hiding segment failure |
| Incident / change rate | Outages, silent changes, deprecations per quarter | API convenience priced without reliability evidence |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Cost per successful resolution by tier, GPU utilisation, Quality gap on golden set watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Licence surprise.** Weights downloaded, product built, licence forbids your use. Legal review is a gate before prototyping, not before launch.
- **Utilisation fantasy.** Break-even computed at 90% utilisation; reality 35%. Model seasonality and batching honestly; autoscale or stay on API.
- **Unstaffed safety.** Open deployment without guardrails, evals, or abuse monitoring. Responsibility transferred to you is a budget line.
- **Capability lag denial.** Open model misses the quality bar on hard segments. Hybrid routing: open for standard, closed for hard.
- **API lock-in by features.** Proprietary formats and non-exportable fine-tunes. Keep prompts, evals, and data portable; maintain a credible exit.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse licence surprise in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Decide per tier, not per company: sensitive/steady/high-volume tiers are open candidates; hard/spiky tiers stay API.
- Put licence, residency, and safety-staffing gates before any open-weight pilot.
- Require utilisation sensitivity analysis in the business case; revisit quarterly with actuals.
- Keep the abstraction layer and golden set vendor-neutral so tiers can move as prices and quality shift.
- Use a credible self-host option in vendor negotiations on price, pinning, and data terms.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Segment workloads by sensitivity, volume steadiness, difficulty.
2. Filter by licence and residency; quality-bar test on golden set.
3. Model break-even with utilisation sensitivity and full staffing cost.
4. Pilot one tier with guardrails and evals; measure cost per success.
5. Operate hybrid portfolio; re-run arithmetic quarterly.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Cost per successful resolution by tier, GPU utilisation, Quality gap on golden set by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: Closed or open for a bank's internal assistant?** A: Constraints first: residency and outsourcing rules may mandate self-hosting or regional zero-retention API. Then quality bar on our golden set, volume/utilisation economics, and safety staffing. Likely hybrid: open weights for sensitive steady tiers, closed frontier for hard reasoning with contractual controls.

**Q2: When does self-hosting actually save money?** A: Sustained high volume at high GPU utilisation with quantisation and batching, counting platform and safety engineering. Spiky or low volume almost always favours API.

**Q3: Is open-weight the same as open-source?** A: No: weights may be downloadable under restrictive licences without training code or data. Licence terms decide commercial usability.

**Q4: What responsibility moves to you with open weights?** A: Serving reliability, guardrails, evals, abuse monitoring, patching, and incident response — budget and staff them or the saving is illusory.

## Practice problems (with solutions)

**P1.** Fixed platform cost USD 60k/month; API USD 0.003/req; self-host marginal USD 0.001/req. Break-even? **Solution:** $N^{*}=60000/(0.003-0.001)=30$M requests/month, at sustained utilisation.

**P2.** Utilisation falls from 70% to 35%. Effect on self-host unit cost? **Solution:** Provisioned capacity cost per request roughly doubles; re-check break-even before renewing GPU commitments.

**P3.** Open model matches closed overall but fails Hindi segment by 8 points. Decision? **Solution:** Segment routing: Hindi traffic to the stronger model, or fine-tune and re-evaluate; aggregate parity is not parity.

**P4.** Licence forbids hosted-service use; your product is SaaS. Options? **Solution:** Excluded model. Choose permissively licensed weights or closed API; do not build on a licence you cannot comply with.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Constraints + licence → Golden-set quality bar → Volume / utilisation model → Pilot deployment → Hybrid portfolio — naming the metric watched at each stage (Cost per successful resolution by tier, GPU utilisation, Quality gap on golden set), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for closed vs open-weight models on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for closed vs open-weight models from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about closed vs open-weight models to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Open-weight ≠ open-source ≠ permissive; read the licence.
- API rents capability; self-hosting owns cost, control, and responsibility.
- Break-even lives or dies on utilisation.
- Hybrid tiered portfolios beat ideological purity.
- Portability (prompts, evals, abstraction) is leverage.

## Sources

- Touvron et al., Llama 2 (2023) — https://arxiv.org/abs/2307.09288
- vLLM documentation — https://docs.vllm.ai/
- Hugging Face open models documentation — https://huggingface.co/docs/hub/models
- OpenAI platform documentation — https://platform.openai.com/docs
- NIST AI Risk Management Framework — https://www.nist.gov/itl/ai-risk-management-framework
