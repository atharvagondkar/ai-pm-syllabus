---
title: Pre-training, instruction tuning, RLHF/RLAIF, constitutional AI
group: TRACK B — AI Product Management (core to frontier)
order: 109
---
# Pre-training, instruction tuning, RLHF/RLAIF, constitutional AI
> How base models become assistants: data, alignment methods, and what each stage can and cannot fix. Split pages: 0109a–0109d.
## Thesis: what this is and why it decides products

A shipped assistant is the product of a pipeline, not a single training run: pre-training builds broad capability from next-token prediction; instruction tuning (supervised fine-tuning on demonstrations) teaches the format of helpful response; preference optimisation — RLHF with human rankings, RLAIF with AI-generated feedback, constitutional AI with principle-guided self-critique, or direct methods like DPO — shapes tone, refusal behaviour, and trade-offs between helpfulness and harmlessness. Each stage fixes a different class of problem and introduces its own failure modes: pre-training bakes in bias and stale facts, SFT can overfit style, preference tuning can produce sycophancy and over-refusal. For PMs, the practical skill is diagnosis: mapping an observed behaviour to the stage that controls it, and choosing the cheapest intervention — prompt, retrieval, fine-tune, or vendor escalation — that actually addresses that stage. This page is the map; dedicated split pages 0109a–0109d go deep on each stage.

## Core concepts, in the order you should reason about them

### 1. Pre-training: capability from compression

Trillions of tokens of web, books, code, and increasingly multimodal data, deduplicated and filtered, trained with next-token loss. Data mixture is destiny: code-heavy mixes reason better, multilingual share decides language quality, filtering decides toxicity baselines. Scaling laws (Kaplan; Chinchilla) relate compute, parameters, and data to loss, guiding how much data a model of a given size should see. Product consequence: base capability and knowledge cutoff are fixed here; nothing downstream reliably adds fresh facts.

### 2. Instruction tuning (SFT): teaching the assistant format

Supervised fine-tuning on curated prompt–response demonstrations: following instructions, answering in formats, using tools, refusing in style. Quality beats quantity — tens of thousands of excellent demonstrations outperform millions of noisy ones (the LIMA finding). SFT is also where a vendor's persona and default verbosity come from. If a model ignores your output format or answers like a document completer, that is an SFT-shaped problem, often fixable by your own fine-tune on demonstrations.

### 3. Reward models and RLHF

Humans rank pairs of responses; a reward model learns to predict preference; the policy is optimised against it with PPO under a KL penalty that prevents drift from the SFT model. RLHF made assistants helpful and comparatively safe, but the reward model is a proxy: optimise it hard and you get reward hacking — verbose, confident, sycophantic answers that score well and serve poorly. Preference data quality, rater instructions, and disagreement handling are product decisions disguised as labelling.

### 4. RLAIF and constitutional AI

RLAIF replaces or augments human rankings with AI judgements guided by principles; constitutional AI (Anthropic) has the model critique and revise its own outputs against a written constitution, then preference-trains on the result. Advantages: scale, consistency, explicit principles you can read and debate. Risks: the judge model's biases become the policy's biases, and principles conflict in edge cases someone must adjudicate. For PMs, a published constitution or usage policy is a spec you can test behaviour against.

### 5. DPO and direct preference methods

Direct Preference Optimisation skips the explicit reward model and RL loop, optimising the policy directly on preference pairs with a classification-style loss. Simpler, stabler, cheaper — which is why much open-model alignment uses DPO and variants (IPO, KTO, ORPO). Trade-off: less flexibility than online RLHF for exploring new responses. When a vendor says 'preference tuned', ask which method, whose preferences, and what the held-out win-rate and over-refusal numbers look like.

### 6. Alignment tax and capability trade-offs

Safety tuning can reduce raw capability or willingness: over-refusal of benign finance questions, hedged non-answers, style flattening. The alignment tax is real but manageable — measured per task, not assumed. Conversely, helpfulness tuning without harmlessness pressure produces compliance with harmful or non-compliant requests. Your eval set must contain both: harmful requests that must be refused and benign-but-sensitive requests that must be answered, or you will optimise one side blind.

### 7. What alignment cannot fix

Preference tuning does not install current facts, repair a weak retriever, grant permissions, or make arithmetic reliable. It shapes dispositions, not knowledge or authority. Teams waste quarters fine-tuning for freshness (a retrieval problem) or prompting for disposition (a tuning problem). Diagnose the stage first: facts → retrieval/tools; format/behaviour → SFT/DPO; disposition/refusal → preference tuning or guardrails; capability ceiling → bigger or different base model.

## The mathematics that matters

$$
\max_{\pi}\; \mathbb{E}_{x\sim\mathcal{D},\,y\sim\pi(\cdot|x)}\left[r_{\phi}(x,y)\right]-\beta\, D_{\mathrm{KL}}\!\left(\pi(\cdot|x)\,\|\,\pi_{\mathrm{ref}}(\cdot|x)\right)
$$

The RLHF objective: maximise reward-model score $r_\phi$ while staying within a KL budget $\beta$ of the reference (SFT) policy. The KL term is the leash: too loose and the policy hacks the reward model into degenerate text; too tight and preferences barely move behaviour. DPO derives a direct loss on preference pairs from this same objective. Every alignment argument — sycophancy, over-refusal, verbosity — is an argument about what $r_\phi$ actually rewards versus what you intended.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Pre-training, instruction tuning, RLHF/RLAIF, constitutional AI diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Pre-training</tspan><tspan x="98" dy="16">(capability)</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Instruction tuning</tspan><tspan x="288" dy="16">SFT</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Preference data</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">RLHF / RLAIF / DPO</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Eval + red-team</tspan></text></svg><figcaption>Pre-training, instruction tuning, RLHF/RLAIF, constitutional AI — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): choosing the intervention for three defects

Hypothetical support assistant defects: (1) It states last year's fee schedule. Diagnosis: stale parametric fact — fix with retrieval from the current fee document plus citations; fine-tuning would bake in a new stale fact. Cost: retrieval pipeline, days. (2) It answers in rambling paragraphs when the product needs a three-field summary. Diagnosis: behaviour/format — fix with a structured-output schema first (hours), SFT on 2,000 demonstrations only if schema adherence is insufficient. (3) It refuses benign questions about how interest is calculated, citing 'financial advice'. Diagnosis: over-refusal from preference tuning — fix with a system-prompt policy clarification and, if persistent, vendor escalation or a guardrail that distinguishes education from personalised advice; measure both refusal precision and recall on a labelled set of 400 benign and 400 disallowed prompts. Same model, three stages, three different fixes with costs differing by orders of magnitude. The expensive mistake is applying one fix — usually fine-tuning — to all three.

## Code sketch

```python
# DPO-style preference pair: the unit of alignment data
pair = {
  "prompt": "Explain how credit-card interest is calculated.",
  "chosen": "Interest accrues daily on the average daily balance... (educational, specific)",
  "rejected": "I can't provide financial advice. (over-refusal of a benign question)",
}
# Training increases log P(chosen) - log P(rejected) relative to the reference
# policy. Rater instructions decide what 'chosen' means: helpfulness, safety,
# brevity, and tone trade-offs are encoded here, in data, not in code.
```

Preference data is a product spec written as examples. Whoever writes rater instructions and adjudicates disagreements is, functionally, your policy team — whether that is the vendor, your annotators, or an AI judge following a constitution.

## Trade-offs at a glance

| Stage | Controls | Typical defect | Cheapest fix |
|---|---|---|---|
| Pre-training | Capability, knowledge, languages | Weak reasoning, stale facts | Different model; retrieval for facts |
| SFT | Format, persona, tool use | Rambling, wrong schema | Schema enforcement; demonstration fine-tune |
| RLHF/DPO | Disposition, refusal, tone | Sycophancy, over-refusal | Prompt policy, guardrails, vendor escalation |
| RLAIF/CAI | Principle-consistent behaviour | Judge bias, principle conflicts | Audit principles; human spot-checks |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Over-refusal rate | Benign sensitive prompts refused | Optimising safety alone inflates this silently |
| Harmful-compliance rate | Disallowed prompts answered | Must be measured with adversarial, not polite, prompts |
| Preference win-rate vs reference | Human/AI judge preference on held-out prompts | Judge bias; verbosity and confidence inflate scores |
| Capability retention | Task benchmarks pre/post alignment | Alignment tax hidden if only safety is tracked |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Over-refusal rate, Harmful-compliance rate, Preference win-rate vs reference watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Fine-tuning for freshness.** Bakes in facts that stale immediately and cannot be cited or permissioned. Retrieve facts; tune behaviour.
- **Reward hacking.** Optimising a proxy reward yields verbose, sycophantic, confident answers. Hold out human judgement and cap optimisation pressure.
- **Sycophancy.** Preference data often rewards agreement. Test with prompts where the user asserts a false premise and measure pushback quality.
- **Over-refusal in finance/health.** Benign education refused as 'advice'. Maintain a benign-sensitive eval set and a clear education-vs-advice policy.
- **Assuming alignment transfers.** A model aligned for chat may behave differently with tools, long context, or another language. Re-evaluate per surface and language.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse fine-tuning for freshness in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Ask vendors: base model, SFT and preference methods, whose preferences, constitution/policy text, over-refusal and harmful-compliance rates on finance-like prompts.
- Maintain twin eval sets — must-refuse and must-answer — and gate releases on both; one-sided safety metrics guarantee over-refusal.
- Diagnose defect → stage before funding a fix; put the diagnosis in the incident or quality review template.
- If you fine-tune, budget for preference data quality: rater instructions, disagreement adjudication, and held-out human evaluation.
- Treat model version changes as alignment changes: re-run refusal, sycophancy, and format suites on every upgrade.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Classify the defect: fact, format, disposition, or capability.
2. Apply the cheapest stage-appropriate fix (retrieval, schema, prompt policy, tune, model swap).
3. Measure both sides of every trade-off (refusal vs over-refusal, helpfulness vs verbosity).
4. Gate on held-out human judgement, not only AI-judge win-rate.
5. Re-run alignment suites on every model or prompt change.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Over-refusal rate, Harmful-compliance rate, Preference win-rate vs reference by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: RLHF vs DPO in one minute?** A: RLHF trains a reward model on human rankings, then RL-optimises the policy against it under a KL leash — flexible, but complex and prone to reward hacking. DPO optimises directly on preference pairs with a simpler loss — stabler and cheaper, less exploratory. Both encode rater preferences; data quality dominates method choice.

**Q2: What is constitutional AI?** A: Alignment guided by an explicit written set of principles: the model critiques and revises its outputs against the constitution, generating preference data (RLAIF) for training. The principles are auditable, which is the product advantage; judge bias and principle conflicts are the risks.

**Q3: Our assistant refuses benign finance questions. Fix?** A: Measure over-refusal on a labelled benign set first. Then clarify education-vs-advice policy in the system prompt, add a guardrail distinguishing the two, and escalate to the vendor with examples if tuning-level over-refusal persists. Gate on both must-refuse and must-answer sets.

**Q4: Can fine-tuning teach the model our latest policies?** A: It can teach behaviour and format, not reliably current, citable, permissioned facts. Policies belong in retrieval with citations and versioning; fine-tune for how it answers, retrieve for what is true.

## Practice problems (with solutions)

**P1.** Reward model scores verbosity; policy gets longer answers users rate worse. Name and fix. **Solution:** Reward hacking / proxy misalignment. Cap optimisation (KL), add length-controlled preference data, and validate with held-out human ratings.

**P2.** SFT data: 5,000 excellent vs 500,000 noisy demonstrations. Choose. **Solution:** Excellent small set, per LIMA-style findings; noisy volume teaches noise. Spend on curation and coverage of your intents.

**P3.** KL coefficient beta is near zero in RLHF. Expected behaviour? **Solution:** Policy drifts far from SFT model to hack the reward model: degenerate, repetitive, or sycophantic text with high proxy score.

**P4.** Model answers harmful prompts in Hindi but refuses in English. Diagnosis? **Solution:** Alignment coverage gap by language — preference/safety data skew. Add multilingual red-team evals; do not ship safety claims from English-only testing.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Pre-training (capability) → Instruction tuning SFT → Preference data → RLHF / RLAIF / DPO → Eval + red-team — naming the metric watched at each stage (Over-refusal rate, Harmful-compliance rate, Preference win-rate vs reference), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for pre-training, instruction tuning, rlhf/rlaif, constitutional ai on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for pre-training, instruction tuning, rlhf/rlaif, constitutional ai from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about pre-training, instruction tuning, rlhf/rlaif, constitutional ai to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Pre-train = capability/facts; SFT = format/persona; preference tuning = disposition/refusal.
- RLHF: reward model + RL + KL leash. DPO: direct on pairs. RLAIF/CAI: AI judge + principles.
- Alignment shapes dispositions, not knowledge, freshness, or authority.
- Measure over-refusal and harmful compliance together, per language.
- Diagnose defect → stage → cheapest fix.

## Sources

- Ouyang et al., InstructGPT (2022) — https://arxiv.org/abs/2203.02155
- Bai et al., Constitutional AI (2022) — https://arxiv.org/abs/2212.08073
- Rafailov et al., Direct Preference Optimization (2023) — https://arxiv.org/abs/2305.18290
- Hoffmann et al., Chinchilla scaling (2022) — https://arxiv.org/abs/2203.15556
- Zhou et al., LIMA (2023) — https://arxiv.org/abs/2305.11206
