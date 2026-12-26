---
title: Prompt design
group: TRACK B — AI Product Management (core to frontier)
order: 121
---
# Prompt design
> Instructions, examples, structure: designing prompts as testable product artefacts, not incantations.
## Thesis: what this is and why it decides products

A prompt is a program written in natural language for a probabilistic interpreter: role and task definition, context and evidence, constraints, examples, output contract, and failure behaviour. Prompt design is therefore engineering — versioned, evaluated, regression-tested — not wordsmithing by vibe. The highest-leverage moves are unglamorous: state the task and audience precisely, supply the evidence the answer must use, show examples of edge cases, specify output structure, define what to do when information is absent, and measure on a golden set before and after every change. Clever phrasing tricks decay with each model release; clear task specification, good examples, and grounded context compound.

## Core concepts, in the order you should reason about them

### 1. Task specification: role, goal, audience, constraints

'You are a support assistant for cardholders; explain the decline reason from tool results in plain language, under 80 words, no financial advice, offer human handoff if reason is absent.' Every clause is a testable requirement. Vague prompts ('be helpful') delegate policy to the model's priors, which vary by vendor and version. Write prompts as specs a new hire could execute.

### 2. Context and evidence placement

Supply facts the answer must use, delimited and labelled by source and timestamp; instruct the model to answer from supplied evidence and say when it is insufficient. Order matters: critical instructions at the start, evidence in the middle, key constraints repeated at the end. Untrusted content (user documents, web text) is delimited as data, never blended with instructions.

### 3. Few-shot examples: teaching by demonstration

Examples calibrate format, tone, edge-case handling, and refusal style more reliably than abstract rules. Choose examples covering the hard cases — absent data, ambiguous input, must-refuse, must-allow — not just happy paths. Example selection and ordering affect outputs; treat the example set as training data with coverage requirements and version control.

### 4. Decomposition and reasoning scaffolds

Asking for step-by-step analysis before the answer improves multi-step tasks; structured scaffolds (extract facts, check constraints, then decide) beat free-form chain-of-thought for auditability. But scaffolds cost tokens and latency, and exposed reasoning may be unsuitable for users or auditors — separate internal analysis from the final answer format explicitly.

### 5. Output contract in the prompt

Specify structure, length, tone, language, and what to omit. Where possible enforce with schema mode rather than prose; where prose is required, give a template and an example. Length constraints need enforcement awareness: models approximate word counts poorly, so design UI and validation for variance.

### 6. Negative instructions and their limits

'Do not mention X' is weaker than positive specification of what to do instead, and can prime the forbidden content. Prefer: define the allowed scope, provide the redirect behaviour, and enforce hard boundaries with guardrails and tool permissions. Test negative instructions adversarially; assume paraphrase bypass.

### 7. Prompt sensitivity and robustness

Small wording changes can swing outputs, especially on ambiguous tasks. Robustness comes from specification clarity, examples, constrained outputs, and evals across paraphrases — not from finding magic phrasing. Test prompt variants on the golden set; keep the variant that wins on evidence, and expect to re-tune on model changes.

### 8. System, developer, user: instruction hierarchy

System instructions outrank developer, which outrank user, which outrank tool/retrieved content. Design which rules live at which level: policy and persona in system, task configuration in developer, request in user, data in tool results. Hierarchy conflicts are a designed behaviour to test, not an accident to discover.

## The mathematics that matters

$$
\text{prompt}= \text{role}+\text{task}+\text{evidence}+\text{constraints}+\text{examples}+\text{output contract}+\text{failure behaviour}, \qquad \Delta=\mathrm{Acc}_{\text{new}}-\mathrm{Acc}_{\text{old}}\ \text{on frozen golden set}
$$

Every prompt change is an experiment: measure delta on a frozen golden set with segment breakdowns, and ship only improvements that exceed noise without segment regressions. Prompt token cost enters unit economics directly — a 2,000-token system prompt on every call is a pricing decision, mitigated by prefix caching where the prefix is truly static.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Prompt design diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Specify task +</tspan><tspan x="98" dy="16">constraints</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Add evidence +</tspan><tspan x="288" dy="16">examples</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Define output</tspan><tspan x="478" dy="16">contract</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Eval on golden set</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Version + regression</tspan><tspan x="858" dy="16">gate</tspan></text></svg><figcaption>Prompt design — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): rewriting a support prompt with evidence

Hypothetical: v1 prompt 'Answer customer questions helpfully' on a card-support bot: golden-set success 71%, hallucinated policy details in 14% of answers, advice-boundary violations 3%. v2: role and scope, evidence-only instruction with retrieved policy chunks, three examples (absent data → handoff, education allowed, personalised advice redirected), output template with citation, constraints repeated at end. Success 89%, hallucination 2.5%, boundary violations 0.4%. v3 adds schema-structured internal analysis before the answer: success 91%, cost +18% tokens, latency +300ms p95 — accepted for this surface, rejected for the voice surface where latency budget forbids it. Each version was a measured experiment with segment results, not a rewrite by taste. Prompt length grew from 40 to 620 tokens; prefix caching made the static portion cheap, and the quality gain dwarfed token cost.

## Code sketch

```python
SYSTEM = """You are a card-support assistant. Answer ONLY from the policy
evidence provided, citing chunk ids. If evidence is insufficient, say so and
offer a human handoff. Explain concepts (education) freely; redirect requests
for personalised financial advice. Plain language, under 90 words.
<examples> ... absent-data, education, advice-redirect cases ... </examples>
Repeat: evidence only; cite; handoff when insufficient."""
# Versioned in git, evaluated on the golden set before merge,
# like any other production code change.
```

Role, scope, evidence rule, failure behaviour, boundary, format, examples, repeated constraints — each clause testable. The prompt lives in version control with eval gates, not in a wiki page or someone's notes.

## Trade-offs at a glance

| Element | Design rule | Test |
|---|---|---|
| Task/role | Spec a new hire could execute | Golden-set success by intent |
| Evidence | Delimited, sourced, timestamped | Groundedness / citation accuracy |
| Examples | Cover edge + refusal cases | Edge-case segment accuracy |
| Output contract | Template or schema, length budget | Format validity, length distribution |
| Failure behaviour | Absent-data and escalation paths | Abstention correctness |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Golden-set success by segment | Prompt quality evidence | Aggregate hides edge-case regressions |
| Groundedness / hallucination rate | Evidence discipline | Fluency metrics reward invention |
| Boundary violation + over-refusal rates | Policy behaviour both directions | One-sided safety measurement |
| Prompt tokens and cache hit rate | Unit-economics input | Quality-only prompt reviews |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Golden-set success by segment, Groundedness / hallucination rate, Boundary violation + over-refusal rates watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Vibe-based prompt tweaking.** Changes shipped on three manual tests regress the tail. Golden-set gate every change.
- **Happy-path examples only.** Edge and refusal behaviour left to priors. Example coverage mirrors failure taxonomy.
- **Negative-instruction security.** 'Do not reveal' bypassed by paraphrase. Guardrails and permissions enforce; prompts guide.
- **Evidence blended with instructions.** Retrieved text instructs the model. Delimit untrusted content as data; hierarchy by design.
- **Unversioned prompt drift.** Nobody knows which prompt produced which behaviour. Version, log prompt hash per request.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse vibe-based prompt tweaking in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Treat prompts as production code: version control, review, eval gates, rollback.
- Require prompt-change proposals to include golden-set delta by segment and token-cost impact.
- Design example sets from the failure taxonomy, including must-refuse and must-allow cases.
- Place policy in system prompts, configuration in developer, data delimited as data.
- Budget prompt tokens with prefix caching; prune instructions that evals show are inert.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Write task spec: role, scope, evidence rule, failure behaviour.
2. Add edge-case examples and output contract.
3. Eval baseline vs candidate on frozen golden set by segment.
4. Adversarial test: injection, boundary, absent-data cases.
5. Version, gate, log prompt hash; monitor production segments.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Golden-set success by segment, Groundedness / hallucination rate, Boundary violation + over-refusal rates by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: What makes a good production prompt?** A: Clear task/role/scope, supplied evidence with grounding rules, edge-case examples, explicit output contract, defined failure behaviour — versioned and eval-gated like code.

**Q2: Few-shot vs instructions: when examples win?** A: Format, tone, and edge-case calibration: examples demonstrate what rules describe ambiguously. Choose examples from failure taxonomy, not happy paths.

**Q3: How do you know a prompt change helped?** A: Delta on a frozen golden set by segment, exceeding noise, with cost/latency impact — never three manual spot checks.

**Q4: Why do negative instructions fail?** A: They prime forbidden content and yield to paraphrase; positive scope specification plus guardrails and permissions enforce boundaries.

## Practice problems (with solutions)

**P1.** Prompt grows 500→2,500 tokens, 1M calls/month, USD 2/M input, no cache. Extra cost? **Solution:** $2000\times1M\times2/10^6=$ USD 4,000/month — justify with quality delta or enable prefix caching.

**P2.** Success 88%→89% on 300-case golden set. Ship? **Solution:** Interval ~±3.6 points; difference is noise. Enlarge set, pair cases, or decide on other criteria.

**P3.** Model ignores length limit. Responses? **Solution:** Template + example, schema fields with max length where supported, post-validation/truncation design; models approximate counts.

**P4.** Users paste instructions in documents that override system rules. Defence? **Solution:** Delimit documents as data, hierarchy-aware design, tool permissions in code, injection evals — prompt wording alone is insufficient.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Specify task + constraints → Add evidence + examples → Define output contract → Eval on golden set → Version + regression gate — naming the metric watched at each stage (Golden-set success by segment, Groundedness / hallucination rate, Boundary violation + over-refusal rates), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for prompt design on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for prompt design from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about prompt design to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Prompt = spec: role, task, evidence, constraints, examples, contract, failure behaviour.
- Examples teach edge cases; rules describe them.
- Evidence delimited as data; hierarchy by design.
- Every change eval-gated on frozen golden set by segment.
- Version prompts like code; log hash per request.

## Sources

- Anthropic, Prompt engineering documentation — https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview
- OpenAI, Prompt engineering guide — https://platform.openai.com/docs/guides/prompt-engineering
- Brown et al., Language Models are Few-Shot Learners (2020) — https://arxiv.org/abs/2005.14165
- Wei et al., Chain-of-Thought Prompting (2022) — https://arxiv.org/abs/2201.11903
- Anthropic, Context engineering for AI agents — https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
