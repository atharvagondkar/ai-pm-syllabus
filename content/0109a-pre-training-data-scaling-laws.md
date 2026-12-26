---
title: Pre-training deep dive: data, scaling laws, capability
group: TRACK B — AI Product Management (core to frontier)
order: 109.1
---
# Pre-training deep dive: data, scaling laws, capability
> Split page from 0109: how base-model capability and limits are set before any alignment.
## Thesis: what this is and why it decides products

Pre-training is where a model's capability ceiling, knowledge snapshot, language coverage, and many biases are determined: trillions of tokens, next-token loss, scaling-law-guided allocation of compute between parameters and data. Everything downstream — instruction tuning, preference alignment, prompting, retrieval — works within or around what pre-training built. PMs need pre-training literacy to read model releases critically: data mixture claims, cutoff dates, multilingual coverage, contamination controls, and compute scale predict product behaviour better than parameter headlines. This split page goes deep on data curation, scaling laws, training dynamics, and evaluation of base models.

## Core concepts, in the order you should reason about them

### 1. Data mixture is destiny

Web text, books, code, scientific papers, multilingual corpora, synthetic data: proportions decide reasoning strength, language quality, domain depth, toxicity baselines. Code-heavy mixtures improve structured reasoning; multilingual share decides whether Hindi or Bahasa quality is first-class or residual. Ask vendors for mixture character and per-language evaluation, not just total tokens.

### 2. Curation: filtering, deduplication, quality scoring

Raw web data is duplicated, toxic, SEO-spammed, and machine-generated. Pipelines filter by quality classifiers, deduplicate near-identical documents, remove PII, and balance domains. Curation quality often separates models of similar scale. Dedup also reduces memorisation and benchmark contamination, though neither is eliminated.

### 3. Scaling laws and compute-optimal training

Kaplan et al. showed loss falls as power laws in parameters, data, compute; Chinchilla corrected allocation: many models were undertrained, and compute-optimal training uses roughly 20 tokens per parameter. Inference economics now push beyond Chinchilla: smaller models trained longer are cheaper to serve, so production models often overtrain deliberately.

### 4. Training dynamics and instability

Loss spikes, gradient explosions, data-order sensitivity at scale; checkpointing and restart discipline decide whether a run survives. Emergent abilities appear at thresholds unpredictably in detail. For PMs: capability claims need empirical evals because training curves do not certify product behaviour.

### 5. Knowledge cutoff and memorisation

Parametric knowledge freezes at cutoff, lossily. Frequently repeated text is memorised verbatim (copyright and privacy implications); rare facts are confabulated. Retrieval supplies freshness and provenance; pre-training supplies priors. Cutoff date plus retrieval design must be specified together.

### 6. Base model evaluation

Perplexity, few-shot benchmarks, contamination-aware suites. Base models complete documents rather than follow instructions; evaluating them as assistants misleads. Capability comparisons require matched harnesses and decontamination disclosure.

### 7. Synthetic data in pre-training

Model-generated textbooks, code, and reasoning traces augment scarce high-quality data, with collapse risk if synthetic distribution narrows diversity. Provenance and mixture caps for synthetic share are quality controls vendors should disclose.

## The mathematics that matters

$$
L(N,D)\approx E+\frac{A}{N^{\alpha}}+\frac{B}{D^{\beta}}, \qquad C\approx 6ND, \qquad D_{\text{Chinchilla}}\approx 20N
$$

Loss decomposes into irreducible entropy plus parameter and data terms; compute $C$ scales with parameters times tokens. Chinchilla-optimal allocation balances the terms; inference-cost-aware training overtrains smaller models beyond that point. Reading release claims through these equations separates scale theatre from allocation competence.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Pre-training deep dive: data, scaling laws, capability diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Curate data mixture</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Scale per laws +</tspan><tspan x="288" dy="16">inference economics</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Train with</tspan><tspan x="478" dy="16">checkpointing</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Evaluate base</tspan><tspan x="668" dy="16">capability</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Hand to alignment</tspan><tspan x="858" dy="16">stages</tspan></text></svg><figcaption>Pre-training deep dive: data, scaling laws, capability — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): reading a model release critically

Hypothetical release: 70B parameters, 15T tokens (214 tokens/param — heavily overtrained versus Chinchilla), cutoff March 2026, mixture claims emphasising code and multilingual data. Inference: serving cost optimised for deployment, expect strong small-model efficiency; multilingual claims require per-language golden-set verification, especially lower-resource languages; cutoff requires retrieval for anything post-March; contamination controls undisclosed, so public benchmark gains discounted. Product decision: bake off on Hindi/English support tasks with tool use, price cost per success, and treat benchmark deltas as priors. Pre-training literacy converted a press release into a test plan.

## Code sketch

```python
# Scaling arithmetic for release analysis
def chinchilla_tokens(params_B): return 20 * params_B  # billions of tokens
for p, tokens_T in [(7, 2), (70, 15), (405, 15)]:
    print(p, "B params,", tokens_T, "T tokens,",
          round(tokens_T * 1000 / p), "tokens/param")
# >>20 tokens/param = inference-optimised overtraining; ~20 = Chinchilla.
```

Tokens-per-parameter is a one-line diagnostic of training allocation strategy and serving economics.

## Trade-offs at a glance

| Signal | Interpretation | Verify by |
|---|---|---|
| Tokens/param >> 20 | Inference-optimised overtraining | Cost per success bake-off |
| Multilingual mixture claims | Possible language strength | Per-language golden sets |
| Recent cutoff | Fresher parametric knowledge | Retrieval still required for private/current |
| Undisclosed decontamination | Benchmark inflation risk | Private evals only |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Per-language task success | Mixture reality check | Aggregate multilingual claims |
| Cost per successful resolution | Overtraining payoff | Parameter-count comparisons |
| Memorisation/regurgitation tests | Copyright/privacy exposure | Assuming filtering solved it |
| Contamination-aware eval deltas | Benchmark credibility | Vendor harness numbers |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Per-language task success, Cost per successful resolution, Memorisation/regurgitation tests watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Parameter-headline selection.** Allocation and data decide quality. Bake off on tasks.
- **Cutoff amnesia.** Stale facts answered confidently. Retrieval for freshness.
- **Multilingual assumption.** Residual language quality. Per-language evals.
- **Contamination credulity.** Inflated benchmarks. Private golden sets.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse parameter-headline selection in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Ask mixture, cutoff, decontamination, per-language evidence in vendor reviews.
- Price inference-optimised models on cost per success, not size.
- Pair cutoff disclosure with retrieval freshness design.
- Discount benchmark gains without decontamination disclosure.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Extract scale/mixture/cutoff claims from release.
2. Form testable hypotheses per claim.
3. Bake off on segment golden sets.
4. Decide on cost per success and segment quality.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Per-language task success, Cost per successful resolution, Memorisation/regurgitation tests by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: Chinchilla in one minute?** A: Compute-optimal training balances parameters and data (~20 tokens/param); earlier models were undertrained. Inference economics now favour overtraining smaller models.

**Q2: Data mixture product implications?** A: Code share affects reasoning, multilingual share language quality, filtering bias/toxicity baselines. Verify per segment.

**Q3: Knowledge cutoff handling?** A: Retrieval/tools for fresh/private facts; cutoff is a design input, not a footnote.

## Practice problems (with solutions)

**P1.** 8B params, 4T tokens. Tokens/param and implication? **Solution:** 500 tokens/param: heavily overtrained, inference-optimised small model.

**P2.** Loss terms: doubling data vs parameters when data term dominates? **Solution:** Fund data; allocation follows marginal loss reduction per compute.

**P3.** Benchmark jump, decontamination undisclosed. Response? **Solution:** Discount; private golden-set bake-off decides.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Curate data mixture → Scale per laws + inference economics → Train with checkpointing → Evaluate base capability → Hand to alignment stages — naming the metric watched at each stage (Per-language task success, Cost per successful resolution, Memorisation/regurgitation tests), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for pre-training deep dive: data, scaling laws, capability on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for pre-training deep dive: data, scaling laws, capability from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about pre-training deep dive: data, scaling laws, capability to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Mixture, curation, allocation set capability ceiling.
- Chinchilla ~20 tokens/param; production overtrains for inference.
- Cutoff + retrieval designed together.
- Per-language verification, always.

## Sources

- Kaplan et al., Scaling Laws (2020) — https://arxiv.org/abs/2001.08361
- Hoffmann et al., Chinchilla (2022) — https://arxiv.org/abs/2203.15556
- Touvron et al., Llama 2 (2023) — https://arxiv.org/abs/2307.09288
- Brown et al., GPT-3 (2020) — https://arxiv.org/abs/2005.14165
