---
title: Structured outputs and JSON mode
group: TRACK B — AI Product Management (core to frontier)
order: 116
---
# Structured outputs and JSON mode
> Schema-constrained generation: validity guarantees, constrained decoding, and validation layers.
## Thesis: what this is and why it decides products

Production systems need machine-readable output: fields, types, enums, nested objects. Structured outputs constrain generation to a JSON Schema — via constrained decoding that masks invalid tokens, or post-hoc parsing and repair — turning a probabilistic text generator into a component with a contract. The PM-relevant distinctions: JSON mode (valid JSON, any shape) versus schema enforcement (valid against your schema); syntactic validity versus semantic correctness (a perfectly valid JSON can contain a wrong amount); and schema design as API design, where field names, enums, and nullability shape model behaviour. Structured output is foundational infrastructure for extraction, routing, tool calling, and agent state — and its failure modes move from parse errors to silent semantic errors, which are harder and must be evaluated differently.

## Core concepts, in the order you should reason about them

### 1. JSON mode vs schema enforcement

JSON mode guarantees parseable JSON; schema mode (strict structured outputs) guarantees conformance to your schema: required fields, types, enums, nested structure. Prefer schema enforcement wherever available; JSON mode plus hope is how pipelines break at 3 a.m. on a missing field. Verify provider semantics precisely — 'structured outputs' implementations differ in supported schema subsets.

### 2. Constrained decoding: how the guarantee works

At each step, the decoder masks tokens that would violate the schema grammar, so invalid continuations have zero probability. This is a hard syntactic guarantee, unlike prompting. Costs: some latency, schema-subset limits (recursion, complex patterns), and occasional quality effects when the constraint fights the model's preferred phrasing — measure task accuracy with constraints on, not assumed equal.

### 3. Schema design is prompt design

Field names, descriptions, enum values, and ordering steer the model: 'decline_reason_code' with an enum beats 'reason' free text; descriptions act as instructions; required-but-unknown fields invite fabrication, so nullable fields with explicit null semantics ('null if absent') reduce hallucinated values. Design schemas like APIs: minimal, typed, versioned, with examples in descriptions where ambiguity lives.

### 4. Semantic validation beyond syntax

Schema-valid output still needs business validation: amounts within range, dates plausible, IDs exist, cross-field consistency, totals reconcile. Layer validators in code, reject-and-retry with error feedback, and route persistent failures to humans. The contract is schema plus validators plus retry policy — specify all three in the PRD.

### 5. Retries, repair, and fallback

Even with constraints, providers time out, schemas reject, semantics fail. Design bounded retries with error messages fed back, a repair path for near-valid output (when not using strict mode), and a fallback (smaller model, rules, human queue). Log failure classes separately: syntax, schema, semantic, timeout — each has a different fix and owner.

### 6. Streaming structured output

Partial JSON streaming complicates UX and validation: fields arrive incrementally, early fields can render while later ones generate. Decide whether UI consumes partial objects (with provisional states) or waits for complete validation — in finance, never display an unvalidated amount as final.

### 7. Versioning schemas

Schema changes are API changes: adding fields is usually safe, renaming/removing/retyping breaks consumers and evals. Version schemas, run golden-set regression on every change, and treat enum additions as behaviour changes requiring eval coverage for the new values.

## The mathematics that matters

$$
P(\text{valid output})=\prod_i P(x_i\mid x_{<i})\cdot \mathbb{1}[x_i\in \mathcal{V}(\text{schema state})], \qquad \text{usable}=P(\text{syntax})\times P(\text{schema})\times P(\text{semantic}\mid\text{schema})
$$

Constrained decoding zeroes probability outside the schema-valid token set $\mathcal{V}$, making syntactic validity ~1 by construction. Usable output still multiplies by semantic correctness, which constraints do not guarantee. Report the three rates separately in evals; a dashboard showing only parse success hides the semantic failures that reach users.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Structured outputs and JSON mode diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Define schema +</tspan><tspan x="98" dy="16">validators</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Constrained</tspan><tspan x="288" dy="16">generation</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Parse + schema check</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Semantic validation</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Retry / escalate</tspan></text></svg><figcaption>Structured outputs and JSON mode — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): extraction pipeline economics

Hypothetical: 2M documents/month, extracting 9 fields. Prompt-only JSON: parse success 96.5%, schema conformance 94%, semantic field accuracy 91%; failures trigger retries (mean 1.18 calls/doc) and 1.2% go to human review at USD 1.40 each = USD 33,600/month. Strict schema mode: parse/schema ~100%, semantic accuracy 92.5% (nullable fields cut fabrication), retries 1.03, human review 0.5% = USD 14,000/month. Token spend is nearly identical; the saving is failure handling. Adding semantic validators (amount ranges, date plausibility, ID existence) catches a further share before downstream systems consume wrong values. Lesson: structured outputs pay through reduced repair and review, and semantic validation is where correctness is actually defended.

## Code sketch

```python
from pydantic import BaseModel
from typing import Optional
class Extraction(BaseModel):
    amount: Optional[float]        # null if absent: do not fabricate
    currency: Optional[str]
    decline_reason_code: Optional[str]  # enum in production schema
resp = client.chat.completions.create(model="your-model", temperature=0,
    messages=[{"role":"user","content":f"Extract from: {doc}"}],
    response_format={"type":"json_schema","json_schema":{
        "name":"extraction","strict":True,
        "schema":Extraction.model_json_schema()}})
data = Extraction.model_validate_json(resp.choices[0].message.content)
assert data.amount is None or 0 < data.amount < 10_000_000  # semantic check
```

Schema from typed models, strict enforcement, nullable fields to prevent fabrication, then semantic assertions in code. Each layer catches a different failure class; none substitutes for the others.

## Trade-offs at a glance

| Approach | Guarantee | Failure mode |
|---|---|---|
| Prompt-only JSON | None | Parse errors, missing fields, drift |
| JSON mode | Parseable JSON | Wrong shape, wrong fields |
| Strict schema mode | Schema conformance | Semantic errors remain |
| Schema + validators + retry | Contract with enforcement | Residual semantic tail → human review |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Parse / schema / semantic success rates | Three separate rates, by document type | Parse success alone hides semantic failure |
| Field-level accuracy | Per-field precision/recall on labelled docs | Document-level accuracy hides critical-field errors |
| Retry rate and human-review rate | Failure-handling load and cost | Retries mask quality problems as latency |
| Fabrication rate on absent fields | Non-null values where source has none | Required fields force invention |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Parse / schema / semantic success rates, Field-level accuracy, Retry rate and human-review rate watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Required fields forcing fabrication.** Model invents absent values to satisfy schema. Make fields nullable with explicit null semantics; measure fabrication rate.
- **Schema-valid, semantically wrong.** Valid JSON, wrong amount. Semantic validators and reconciliation checks are mandatory in finance flows.
- **Over-complex schemas.** Deep nesting and huge enums degrade accuracy and hit provider subset limits. Flatten, split calls, simplify.
- **Unversioned schema changes.** Consumers and evals break silently. Version, regression-test, treat enum additions as behaviour changes.
- **Displaying partial streamed values.** Unvalidated amounts shown as final. Provisional UI states until validation completes.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse required fields forcing fabrication in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Specify schema, validators, retry policy, and human-review routing as one contract in the PRD.
- Require field-level accuracy and fabrication rates in evals, split by document type and language.
- Design schemas with engineering: nullable semantics, enums over free text, descriptions as instructions.
- Budget failure handling (retries, review queue) in unit economics; it is where structured output pays.
- Version schemas and gate changes on golden-set regression.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Define output contract: schema + semantic validators + retry/escalation.
2. Prototype strict schema mode; measure syntax/schema/semantic rates separately.
3. Tune schema design (nullability, enums, descriptions) against field accuracy.
4. Load-test failure handling; size human-review queue.
5. Version and regression-gate schema changes.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Parse / schema / semantic success rates, Field-level accuracy, Retry rate and human-review rate by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: JSON mode vs structured outputs?** A: JSON mode guarantees parseable JSON of any shape; strict structured outputs guarantee conformance to your schema via constrained decoding. Neither guarantees semantic correctness — validators and evals handle that layer.

**Q2: How does constrained decoding work?** A: The decoder masks tokens that would violate the schema grammar at each step, so invalid continuations cannot be sampled. Syntactic guarantee by construction; quality effects measured, not assumed.

**Q3: Model fabricates missing fields. Fix?** A: Nullable fields with 'null if absent' semantics, fabrication-rate evals, and semantic validators. Required fields are an instruction to invent.

**Q4: Schema design tips that move accuracy?** A: Descriptive field names, enums over free text, descriptions as instructions, flat over deeply nested, examples for ambiguous fields, minimal required set.

## Practice problems (with solutions)

**P1.** Parse 100%, schema 100%, semantic field accuracy 90% across 9 fields. Fully-correct documents? **Solution:** Assuming independence, $0.9^9\approx39\%$ — field accuracy compounds; report document-level correctness too.

**P2.** Retry rate 18% at USD 0.004/call, 2M docs. Extra monthly cost? **Solution:** $2M\times0.18\times0.004=$ USD 1,440 plus latency — usually smaller than human-review cost it avoids.

**P3.** Enum grows from 6 to 40 values; accuracy drops. Responses? **Solution:** Hierarchical classification, two-stage routing, or retrieval of candidate values; huge flat enums degrade selection.

**P4.** Provider supports only a schema subset; your schema uses recursion. Options? **Solution:** Flatten/redesign schema, split into multiple calls, or validate post-hoc with repair — decide before architecture lock-in.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Define schema + validators → Constrained generation → Parse + schema check → Semantic validation → Retry / escalate — naming the metric watched at each stage (Parse / schema / semantic success rates, Field-level accuracy, Retry rate and human-review rate), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for structured outputs and json mode on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for structured outputs and json mode from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about structured outputs and json mode to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- JSON mode = parseable; schema mode = conformant; neither = correct.
- Constrained decoding masks invalid tokens: syntax by construction.
- Nullable fields prevent fabrication; enums beat free text.
- Semantic validators + retry + human review complete the contract.
- Report parse/schema/semantic rates separately.

## Sources

- OpenAI, Structured outputs documentation — https://platform.openai.com/docs/guides/structured-outputs
- Anthropic, Tool use documentation — https://docs.anthropic.com/en/docs/build-with-claude/tool-use
- JSON Schema specification — https://json-schema.org/
- Willard & Louf, Efficient Guided Generation (2023) — https://arxiv.org/abs/2307.09702
- Pydantic documentation — https://docs.pydantic.dev/
