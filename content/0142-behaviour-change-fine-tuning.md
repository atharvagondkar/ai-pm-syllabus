---
title: Behaviour change: fine-tuning
group: TRACK B — AI Product Management (core to frontier)
order: 142
---
# Behaviour change: fine-tuning
> When tuning beats prompting/retrieval: data design, methods, evaluation, and maintenance.
## Thesis: what this is and why it decides products

Fine-tuning changes model behaviour — format, tone, classification, domain style, tool-use patterns — by training on examples. It does not reliably install fresh facts, permissions, or reasoning ceilings. The decision sequence: prompt and schema first, retrieval for facts, distillation/fine-tuning when behaviour must be consistent at volume, latency/cost demands smaller models, or prompting hits measured ceilings. Fine-tuning is a data product: example quality and coverage, held-out evaluation, versioning, drift monitoring, and retraining cadence determine success more than training hyperparameters. Budget the full lifecycle or do not start.

## Core concepts, in the order you should reason about them

### 1. What fine-tuning changes

Behavioural dispositions: output format adherence, tone/register, domain terminology usage, classification boundaries, refusal style, tool-call patterns. Weights shift toward demonstration distribution. Knowledge in examples is memorised unevenly and stales; facts belong in retrieval.

### 2. SFT data design

Demonstrations covering intent distribution, edge cases, refusal/allow pairs, format variants. Quality over quantity; deduplication; label consistency; decontamination from eval sets. Data composition is the product spec — review it like one, with coverage matrices by segment.

### 3. Methods: full, LoRA/adapters, distillation

Full fine-tuning maximises change at compute/forgetting risk; LoRA/adapters train small low-rank updates — cheaper, composable, less catastrophic forgetting; distillation trains small student from large teacher outputs for cost/latency. Method follows model access, volume economics, and change magnitude.

### 4. Preference tuning after SFT

DPO/RLHF-style tuning on preference pairs refines disposition beyond demonstrations: helpfulness/safety trade-offs, verbosity, sycophancy control. Requires preference data quality and twin evals (must-refuse/must-allow).

### 5. Evaluation and regression

Held-out golden sets never trained on, segment breakdowns, capability-retention checks (general tasks), safety suites. Compare tuned vs prompted baseline on accuracy, cost, latency. Tuning that wins target task and breaks general behaviour needs scoping (routing) or rejection.

### 6. Serving and versioning

Tuned model versions pinned, rolled out via canary, rolled back like releases. Adapter management, base-model upgrade path (re-tune on new base), and vendor fine-tune export limitations affect exit strategy.

### 7. Drift and retraining cadence

Task distribution, products, language drift; tuned behaviour stales. Monitoring segment accuracy, scheduled retraining with fresh data, data pipeline ownership. Unmaintained fine-tunes become legacy behaviour nobody dares touch.

### 8. Privacy in training data

Customer data in training sets creates memorisation, erasure, and consent obligations. Minimise, de-identify, govern retention; deletion from trained weights is not reliably possible — decide before training.

## The mathematics that matters

$$
\text{tune if } (\Delta\mathrm{Acc}\times V\times C_{\text{error}})+(\text{latency/cost saving}\times V) > C_{\text{data}}+C_{\text{train}}+C_{\text{maintain}}
$$

Volume $V$ amortises data/training/maintenance costs. Low-volume or fast-changing tasks rarely justify tuning; high-volume stable behaviour tasks often do, especially via distillation to small models. Include maintenance and re-tuning on base upgrades in the right-hand side.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Behaviour change: fine-tuning diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Prompt/schema</tspan><tspan x="98" dy="16">baseline</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Design demonstration</tspan><tspan x="288" dy="16">data</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Train</tspan><tspan x="478" dy="16">(SFT/LoRA/distil)</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Eval vs baseline +</tspan><tspan x="668" dy="16">safety</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Canary, monitor,</tspan><tspan x="858" dy="16">retrain</tspan></text></svg><figcaption>Behaviour change: fine-tuning — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): distillation for extraction at volume

Hypothetical: document extraction, 3M docs/month, frontier prompted model accuracy 94%, cost USD 0.021/doc. Prompt/schema iterations plateau. Distillation: frontier labels 120k docs, human-verified 8k gold subset, small model fine-tuned: accuracy 93.6% overall, 95.1% on top-5 document types (82% volume), cost USD 0.0016/doc, latency p95 400ms vs 2.8s. Routing: small model default, low-confidence 7% escalates to frontier; blended accuracy 94.8%, blended cost ~USD 0.0031/doc. Monthly saving ~USD 53,700, funding data pipeline and quarterly retraining. Fine-tuning paid because behaviour was stable, volume high, and evaluation honest.

## Code sketch

```python
# Fine-tuning data record: coverage and provenance are the spec
record = {"input": doc_text, "output": verified_extraction,
          "segment": {"doc_type": "invoice", "language": "hi"},
          "source": "teacher+human_verified", "split": "train"}  # never eval
# Training: LoRA adapter on base model; held-out golden set untouched.
# Ship gate: tuned >= prompted baseline by segment + safety suite pass.
```

Segment tags, verification source, train/eval separation in every record. Data governance is visible in the schema.

## Trade-offs at a glance

| Need | Intervention | Not fine-tuning because |
|---|---|---|
| Fresh/private facts | Retrieval/tools | Weights stale, uncitable |
| Format consistency at volume | SFT/distillation | Prompting variance/cost |
| Tone/domain style | SFT on demonstrations | Rules describe, examples teach |
| Classification boundaries | Fine-tuned classifier | Bounded decision, calibration |
| Reasoning ceiling | Bigger/reasoning model | Tuning does not raise ceiling much |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Target-task accuracy by segment vs prompted baseline | Tuning justification | Aggregate-only improvement |
| Capability retention + safety suites | Forgetting/side effects | Target-task-only eval |
| Cost/latency per success | Volume economics | Accuracy without unit cost |
| Drift rate / retraining need | Maintenance reality | One-time training assumption |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Target-task accuracy by segment vs prompted baseline, Capability retention + safety suites, Cost/latency per success watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Tuning for facts.** Stale memorised knowledge, no citations. Retrieval for facts.
- **Eval contamination.** Training on test cases inflates results. Strict split discipline.
- **Unmaintained fine-tune.** Behaviour stales, base upgrades blocked. Retraining cadence and ownership.
- **Customer data memorisation.** Erasure impossible from weights. Minimise/de-identify/govern before training.
- **Vendor tune lock-in.** Non-exportable tuned models. Exit terms in selection.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse tuning for facts in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Require prompted baseline and volume economics before approving fine-tuning.
- Review training-data coverage/composition as product spec; enforce eval split discipline.
- Gate on segment accuracy, capability retention, and safety suites versus baseline.
- Budget retraining, drift monitoring, and base-upgrade re-tuning in TCO.
- Govern training-data privacy/consent/erasure implications before collection.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Baseline prompting/schema; measure ceiling and unit cost.
2. Design demonstration data with segment coverage; verify labels.
3. Train SFT/LoRA/distillation; evaluate held-out vs baseline.
4. Canary rollout with rollback; monitor drift by segment.
5. Retrain on cadence; re-tune on base-model upgrades.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Target-task accuracy by segment vs prompted baseline, Capability retention + safety suites, Cost/latency per success by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: Fine-tuning vs RAG?** A: Tuning changes behaviour/format; retrieval supplies fresh, private, citable facts. Confusing them wastes quarters.

**Q2: When does fine-tuning pay?** A: Stable behaviour at volume: consistency, latency, cost via distillation. Low-volume/fast-changing tasks favour prompting.

**Q3: LoRA vs full fine-tuning?** A: LoRA trains small adapters: cheaper, less forgetting, composable. Full tuning for maximal change with more compute/risk.

**Q4: Fine-tuning data quality rules?** A: Coverage by segment, verified labels, deduplication, eval decontamination, privacy governance — composition is the spec.

## Practice problems (with solutions)

**P1.** Saving USD 0.018/doc, volume 200k/month, tuning lifecycle USD 4k/month. Pay? **Solution:** Saving USD 3,600/month < lifecycle cost; not yet — revisit at higher volume or cheaper pipeline.

**P2.** Tuned model +3pt target task, −8pt general tasks. Options? **Solution:** Route only target task to tuned model, reduce training intensity/LoRA, or reject.

**P3.** Accuracy decays 0.4pt/month post-tuning. Planning? **Solution:** Retraining cadence ~quarterly with fresh data; drift alerts by segment.

**P4.** Training data includes customer PII. Pre-training decisions? **Solution:** De-identify/minimise, consent/legal review, erasure implications — weights cannot reliably forget.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Prompt/schema baseline → Design demonstration data → Train (SFT/LoRA/distil) → Eval vs baseline + safety → Canary, monitor, retrain — naming the metric watched at each stage (Target-task accuracy by segment vs prompted baseline, Capability retention + safety suites, Cost/latency per success), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for behaviour change: fine-tuning on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for behaviour change: fine-tuning from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about behaviour change: fine-tuning to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Tuning = behaviour; retrieval = facts; tools = state.
- Volume amortises data/training/maintenance or do not tune.
- Data composition is the spec; eval split discipline absolute.
- Gate vs prompted baseline by segment plus safety/retention.
- Drift and retraining are lifecycle costs, budgeted upfront.

## Sources

- Hu et al., LoRA (2021) — https://arxiv.org/abs/2106.09685
- Ouyang et al., InstructGPT (2022) — https://arxiv.org/abs/2203.02155
- Rafailov et al., DPO (2023) — https://arxiv.org/abs/2305.18290
- OpenAI fine-tuning documentation — https://platform.openai.com/docs/guides/fine-tuning
- Hugging Face PEFT documentation — https://huggingface.co/docs/peft/
