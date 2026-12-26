---
title: Reasoning models and test-time compute
group: TRACK B — AI Product Management (core to frontier)
order: 110
---
# Reasoning models and test-time compute
> Thinking budgets: when extra inference compute buys accuracy, and when it only buys latency and cost.
## Thesis: what this is and why it decides products

Reasoning models spend inference-time compute — long internal chains of thought, search, self-verification — to buy accuracy on multi-step problems. This moves the scaling frontier from training time to test time: quality becomes a dial you set per request via thinking budgets, rather than a fixed property of the model. The PM skill is allocation. Reasoning pays where errors are expensive and steps are verifiable (maths, code, complex analysis, multi-constraint planning); it wastes money and latency on extraction, classification, routing, and fluent writing, and can actively hurt through overthinking, sycophantic rationalisation, and timeout risk. Mature products route by difficulty, cap budgets per task class, stream progress, and measure accuracy per unit of thinking token — yield per token, not raw benchmark score.

## Core concepts, in the order you should reason about them

### 1. Chain-of-thought and why it works

Generating intermediate steps lets the model use serial compute and its own output as working memory, turning one hard prediction into many easier ones. Few-shot CoT (Wei et al.) unlocked arithmetic and commonsense reasoning in base models; reasoning models are then trained (often with RL on verifiable rewards) to produce long, self-correcting chains natively. The chain is compute, not a faithful transcript of internal computation — do not present it to users or auditors as an explanation of record.

### 2. Test-time compute scaling

Accuracy on hard tasks improves with more inference compute: longer chains, multiple samples with majority vote (self-consistency), tree search over partial solutions, verifier-guided selection. Returns diminish roughly logarithmically, so the first doubling of budget buys the most. This creates a quality–cost–latency frontier per task that PMs can navigate explicitly — if they measure it on their own eval set rather than trusting vendor curves.

### 3. Thinking budgets as a product control

APIs expose effort levels or token budgets for reasoning. Budget is a policy decision: a fraud-investigation copilot may spend 20,000 thinking tokens; an autocomplete may spend zero. Set budgets by task class and error cost, enforce hard caps with graceful degradation (answer with best-so-far, or escalate), and alert on budget-exhaustion rates — a rising exhaustion rate signals distribution shift or a prompt defect, not a need for unlimited budget.

### 4. When reasoning helps

Multi-step maths and logic, code generation and debugging, document analysis with cross-references, planning under constraints, and any task where intermediate verification is possible. Gains are largest when the model is near the capability frontier: too easy and reasoning adds nothing; too hard and longer chains wander. Verifiability is the predictor — if a checker, test suite, or rubric can score intermediate steps, test-time compute compounds.

### 5. When reasoning hurts

Simple extraction, classification, and routing (slower, costlier, sometimes less accurate as the model talks itself out of the obvious answer); latency-critical surfaces (voice, autocomplete, inline suggestions); high-volume cheap tasks where cost per success explodes; and open-ended writing where 'reasoning' becomes rationalisation of a first draft. Overthinking also increases sycophancy risk: a long chain can construct an elaborate defence of the user's false premise.

### 6. Self-consistency, search, and verifiers

Sampling k chains and taking the majority answer trades k-times cost for robustness; tree-of-thoughts explores branching plans; process reward models score steps, outcome reward models score finals. For product use, a cheap verifier (tests, schema checks, a small judge model) plus best-of-k often beats one giant chain. Design the generate–verify loop explicitly; do not assume a single long chain self-verifies reliably.

### 7. Latency shape and UX

Reasoning latency is variable and right-tailed: p95 can be many times p50. UX must stream status, show progress, allow cancellation, and set expectations ('analysing…' with honest timing). Synchronous request–response with a 60-second tail breaks timeouts, retries, and user trust. Async patterns — submit, notify, review — fit deep-reasoning features better than chat bubbles.

### 8. Reasoning traces: privacy and audit

Thinking traces may contain sensitive data, intermediate speculation, and policy-relevant content. Decide retention, access, and disclosure deliberately: traces are logs with legal discoverability, not free debugging exhaust. Summarised reasoning for users, full traces (if kept) under the same controls as prompts and outputs, with retention limits.

## The mathematics that matters

$$
\mathrm{Acc}(B)\approx A_{\infty}-c\,B^{-\alpha}, \qquad \text{yield}=\frac{\Delta \mathrm{Acc}}{\Delta \text{thinking tokens}}, \qquad \mathbb{E}[\text{cost}]=p_{\text{in}}T_{\text{in}}+p_{\text{think}}\mathbb{E}[T_{\text{think}}]+p_{\text{out}}T_{\text{out}}
$$

Accuracy as a function of thinking budget $B$ saturates: each doubling buys less. The PM metric is marginal yield — accuracy gained per additional thousand thinking tokens, converted to money via error cost. Expected cost must use the distribution of thinking tokens, not the cap: a budget of 16k with mean usage 3k and p95 14k prices and latencies very differently from uniform usage. Measure the distribution per task class before setting price or SLA.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Reasoning models and test-time compute diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Classify difficulty</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Set thinking budget</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Reason / search</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Verify</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Answer or escalate</tspan></text></svg><figcaption>Reasoning models and test-time compute — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): routing a mixed workload by difficulty

Hypothetical: 100,000 daily requests — 70% extraction/routing, 20% standard analysis, 10% hard multi-step cases. Error cost: USD 2, USD 15, USD 120 respectively. Option 1, reasoning model for all at mean 4,000 thinking tokens (USD 8 per million): thinking cost alone is $100000\times4000\times8/10^6=$ USD 3,200/day, plus latency tails on trivial tasks. Option 2, routed: small model, no reasoning for extraction (accuracy 97% vs 97.5% reasoning — extra error cost $70000\times0.005\times2=$ USD 700/day, against thinking saving $70000\times4000\times8/10^6=$ USD 2,240/day on that segment — routing wins by USD 1,540/day there alone). Standard analysis gets a 2,000-token budget; hard cases get 16,000 plus verifier best-of-3. Total thinking spend falls ~70% while hard-case accuracy — where error cost concentrates — rises. The lesson: allocate compute where error cost times marginal accuracy gain is highest, and prove it with segment-level evals, not aggregate scores.

## Code sketch

```python
BUDGETS = {"extract": 0, "analyse": 2000, "investigate": 16000}
def run(task, prompt):
    budget = BUDGETS[classify_difficulty(task)]   # cheap router first
    resp = client.responses.create(model="reasoning-model",
        reasoning={"effort": "high" if budget > 8000 else "medium"},
        max_output_tokens=budget + 800, input=prompt, timeout=90)
    if resp.status == "incomplete":               # budget exhausted
        return escalate_or_answer_best_so_far(resp)
    return verify(resp.output_text)               # tests / schema / judge
```

The router, budget table, timeout, incomplete-handling, and verifier are the product. The reasoning model is a component whose spend you govern per task class, with exhaustion treated as a signal, not an exception.

## Trade-offs at a glance

| Task class | Reasoning budget | Why |
|---|---|---|
| Extraction / routing / classification | None–minimal | Accuracy saturated; latency and cost dominate |
| Summarisation / drafting | Low | Fluency task; long chains rationalise |
| Standard analysis | Medium (1–4k) | Cross-referencing benefits; verify outputs |
| Code / maths / investigation | High (8–32k) + verifier | Verifiable steps; error cost high |
| Voice / autocomplete | Zero synchronous | TTFT budget forbids serial thinking |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Accuracy by budget tier | Golden-set accuracy at each thinking budget, per task class | Aggregate curves hide where reasoning stops paying |
| Thinking tokens p50/p95 | Distribution of actual spend vs cap | Mean-only reporting hides tail cost and latency |
| Budget-exhaustion rate | Share hitting cap without finishing | Rising rate = distribution shift or prompt defect |
| Cost per successful resolution | All-in cost divided by verified successes | Per-request cost rewards cheap failure |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Accuracy by budget tier, Thinking tokens p50/p95, Budget-exhaustion rate watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Reasoning model for everything.** Trivial tasks get slow, expensive, occasionally worse. Route by difficulty; default to the cheapest model that clears the quality bar.
- **Uncapped budgets.** Tail latency and runaway cost, especially in agent loops. Hard caps, timeouts, and graceful degradation are launch requirements.
- **Treating traces as explanations.** Chains are generated text, not faithful introspection. Do not show them as audit rationale; build explanations from verified facts and tool results.
- **Overthinking simple answers.** Long chains talk the model out of correct obvious answers and into sycophantic rationalisations. Test low-budget accuracy on easy segments.
- **Synchronous UX for deep reasoning.** 60-second spinner, timeouts, duplicate submissions. Stream status or go async with notify-and-review.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse reasoning model for everything in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Publish a budget table by task class in the PRD, with error-cost justification and exhaustion behaviour.
- Require accuracy-by-budget curves on your golden set before adopting a reasoning model; vendor benchmarks set priors, not budgets.
- Spec p95 latency and cost per success per tier; alert on exhaustion rate and thinking-token drift.
- Decide trace retention/disclosure with legal and security before launch, not after the first subpoena-shaped question.
- Prefer verifier + best-of-k designs where checking is cheap (code, structured analysis) over single maximal chains.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Segment tasks by difficulty and error cost.
2. Measure accuracy vs budget per segment on a golden set.
3. Set budgets where marginal yield exceeds marginal cost; cap hard.
4. Design latency UX (streaming/async) and exhaustion handling.
5. Monitor spend distribution and exhaustion; re-tune quarterly or on model change.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Accuracy by budget tier, Thinking tokens p50/p95, Budget-exhaustion rate by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: When does test-time compute beat a bigger model?** A: When tasks are hard, verifiable, and error-expensive but volume is moderate: extra thinking/search on a mid model can exceed a larger model's single pass, at controllable per-request cost. At high volume or low difficulty, the bigger-or-smaller single pass usually wins on cost per success.

**Q2: How do you set a thinking budget?** A: Segment by difficulty and error cost, measure accuracy-by-budget on a golden set, fund budget where marginal accuracy gain times error cost exceeds token and latency cost, cap hard, and monitor exhaustion rate.

**Q3: Does chain-of-thought explain the model's decision?** A: Not faithfully; it is generated text that aids computation and correlates with the answer. For audit, explain from inputs, tool results, and verified steps — not from the trace.

**Q4: Reasoning model made our classifier worse. Why?** A: Overthinking: long chains rationalise away the obvious label, and latency/cost rise. Classification is usually saturated at low budget; route it to a small model or classifier.

## Practice problems (with solutions)

**P1.** Budget doubles from 2k to 4k tokens, accuracy 88%→90%; error cost USD 50, thinking USD 8/M tokens. Fund it? **Solution:** Gain per request $0.02\times50=$ USD 1.00; extra cost $2000\times8/10^6=$ USD 0.016. Fund it — yield is ~60x cost, before latency.

**P2.** Self-consistency k=5 at 1k tokens each vs one 5k chain: when prefer k=5? **Solution:** When errors are diverse and majority vote is meaningful (discrete answers); prefer single long chain when steps must build sequentially and verification is step-wise.

**P3.** p50 latency 4s, p95 55s on a chat surface. Product fix? **Solution:** Route easy tasks out, cap budgets, stream status, move deep tasks async; do not just raise timeouts.

**P4.** Accuracy flat from 4k to 16k budget on your eval. Conclusion? **Solution:** Saturation for this task/model: cap at 4k, spend savings on retrieval, verifier, or data quality; re-test on harder segments.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Classify difficulty → Set thinking budget → Reason / search → Verify → Answer or escalate — naming the metric watched at each stage (Accuracy by budget tier, Thinking tokens p50/p95, Budget-exhaustion rate), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for reasoning models and test-time compute on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for reasoning models and test-time compute from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about reasoning models and test-time compute to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Reasoning = buying accuracy with serial inference compute; returns diminish.
- Allocate by difficulty × error cost; route trivial tasks away.
- Budgets are policy: cap, timeout, exhaustion handling, alerts.
- Verifiable tasks compound; fluency tasks waste.
- Traces are compute, not explanations or free logs.

## Sources

- Wei et al., Chain-of-Thought Prompting (2022) — https://arxiv.org/abs/2201.11903
- Wang et al., Self-Consistency (2022) — https://arxiv.org/abs/2203.11171
- Yao et al., Tree of Thoughts (2023) — https://arxiv.org/abs/2305.10601
- OpenAI, Reasoning models documentation — https://platform.openai.com/docs/guides/reasoning
- Anthropic, Extended thinking documentation — https://docs.anthropic.com/en/docs/build-with-claude/extended-thinking
