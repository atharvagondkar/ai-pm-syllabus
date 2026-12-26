---
title: How LLMs work
group: TRACK B — AI Product Management (core to frontier)
order: 108
---
# How LLMs work
> LLM fluency: next-token prediction, decoding, context, and why truth must be engineered around the model.
## Thesis: what this is and why it decides products

A large language model is a decoder-only Transformer trained to predict the next token, then instruction-tuned and preference-aligned so that continuation behaves like assistance. That single sentence explains almost every product property: fluency is native because the objective rewards plausible continuation; factual reliability is not, because no term in the loss checks the world. The model has no database, clock, calculator, or permission system — those are properties of the system you build around it: retrieval for facts, tools for state and arithmetic, guardrails for policy, evals for evidence, and UX that assumes occasional wrongness. PMs who internalise this stop asking 'is the model smart enough?' and start asking 'which stage of my system supplies grounding, authority, and verification?' — the question that actually determines launch quality, unit cost, and regulatory exposure in finance and other high-stakes domains.

## Core concepts, in the order you should reason about them

### 1. Tokens are the unit of everything

Text is split by a tokeniser (usually byte-pair encoding) into subword tokens; roughly 0.75 words per token in English, far fewer per token in many Indian and Southeast Asian languages, code, and numbers. Tokens are simultaneously the unit of context capacity, pricing, latency, and truncation risk. A PM who budgets in words or characters will misprice non-English traffic and silently truncate documents. Always measure tokens-per-document and tokens-per-conversation on real data, per language, before committing to a model or a price point.

### 2. Embeddings and the residual stream

Each token becomes a vector; stacked Transformer blocks refine these vectors through self-attention (tokens pull information from other tokens) and feed-forward networks (per-token transformation where much factual knowledge is stored). The residual stream is the shared workspace every layer reads and writes. You do not need the linear algebra daily, but you need the consequence: capability is distributed and contextual, not stored as retrievable records — so the model cannot cite its weights, delete a fact on request, or guarantee a memorised fact is current.

### 3. Next-token prediction and cross-entropy

Training minimises cross-entropy: the negative log-probability assigned to the true next token. Perplexity is its exponential. This objective, run over trillions of tokens, produces grammar, facts, reasoning patterns, and style as side effects of compression. It also produces hallucination: when knowledge is absent or ambiguous, the most probable continuation is still fluent. Calibration — knowing what it does not know — is not directly trained, so expressed confidence is a style, not a measurement. Design abstention and escalation explicitly.

### 4. Decoding: temperature, top-p, and determinism

At inference the model emits logits; softmax turns them into probabilities; decoding selects the next token. Temperature rescales logits before softmax: near 0 for extraction and classification consistency, higher for creative diversity. Top-p (nucleus) sampling restricts choice to the smallest set covering probability mass p. Even at temperature 0, batching and hardware nondeterminism can flip near-tie tokens, so 'deterministic' is approximate — idempotency, caching, and regression tests must tolerate small variation in any workflow that writes state.

### 5. Prefill, decode, KV cache: why latency and price behave as they do

Prefill processes the prompt in parallel and is compute-bound; decode generates one token at a time and is memory-bandwidth-bound, reusing cached keys/values (the KV cache) for past tokens. Hence output tokens cost several times input tokens, time-to-first-token grows with prompt length, and streaming hides decode latency but not prefill. Spec TTFT and tokens-per-second separately; a single 'latency' number cannot be engineered against, priced, or put in an SLA.

### 6. Context window: capacity, not comprehension

The context window bounds input plus output tokens, but usable comprehension degrades well before the limit: lost-in-the-middle effects, distraction from irrelevant passages, and instruction dilution all grow with length. Advertised context (128k, 1M) is a capacity claim, often achieved by position-encoding stretching; quality at 50% and 90% of the window is an empirical question. Treat context as scarce working memory to be curated — retrieval, compression, ordering — not as a bucket to fill because it fits.

### 7. Parametric knowledge, cutoff, and grounding

Weights encode a frozen, lossy snapshot up to a knowledge cutoff, with no provenance. Anything fresh, private, permissioned, or auditable must enter through context: retrieval, tool results, or user-provided documents. The architectural rule for finance-grade products is simple: the model may reason and phrase, but facts about accounts, prices, policies, and people come from systems of record, are cited, and are checked. Fine-tuning changes behaviour and format; it does not reliably install current facts.

### 8. Emergence, scaling, and why evals govern claims

Capability improves predictably in aggregate with scale (scaling laws) and surprisingly in detail, as abilities appear at thresholds. Prompt sensitivity, sycophancy, and bias are emergent too. The product consequence: never extrapolate a demo. Capability claims require evals on your distribution, with your prompts, tools, and failure costs — and re-evaluation on every model, prompt, or data change, because each can move behaviour in ways intuition does not predict.

## The mathematics that matters

$$
P(x_1,\dots,x_n)=\prod_{i=1}^{n} P(x_i \mid x_{<i}), \qquad \mathcal{L}=-\frac{1}{n}\sum_i \log P(x_i \mid x_{<i}), \qquad p_j=\frac{e^{z_j/T}}{\sum_k e^{z_k/T}}
$$

The first equation is the whole model: a joint distribution factorised into next-token conditionals. The loss rewards probability mass on the true token; perplexity $e^{\mathcal{L}}$ reads as the effective number of choices the model is torn between. The third equation is decoding: temperature $T$ divides logits $z_j$, sharpening ($T<1$) or flattening ($T>1$) the distribution. Note what is absent: no truth predicate, no freshness term, no permission check. Every product control you add compensates for a term that is not in these equations.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="How LLMs work diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Tokenise prompt</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Transformer blocks +</tspan><tspan x="288" dy="16">KV cache</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Next-token</tspan><tspan x="478" dy="16">distribution</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Sample / tool call</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Stop, verify,</tspan><tspan x="858" dy="16">respond</tspan></text></svg><figcaption>How LLMs work — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): a card-decline assistant that must not invent reasons

Hypothetical: 200,000 decline explanations per month. Design A, bare LLM: average 900 input and 220 output tokens. Design B, tool-grounded: the model calls authorised transaction and decline-reason APIs, averaging 2,400 input (system prompt, tool schemas, results) and 180 output tokens. At hypothetical prices of USD 2 per million input tokens and USD 8 per million output tokens, A costs $900\times2/10^6 + 220\times8/10^6 = $ USD 0.00356 per conversation; B costs USD 0.00624 — 75% more per conversation. But golden-set evaluation (1,000 cases) shows A invents a wrong decline reason in 11% of cases versus 0.4% for B, and each wrong reason generates a complaint and a repeat contact costing a hypothetical USD 6 to handle. Expected handling cost: A adds $0.11\times6=$ USD 0.66 per conversation; B adds USD 0.024. The 'expensive' grounded design is roughly 25 times cheaper per resolved contact. This is the canonical LLM business case: token cost is visible and small; error cost is diffuse and dominant. Optimise cost per correct resolution, never cost per token in isolation.

## Code sketch

```python
from openai import OpenAI
client = OpenAI()
resp = client.chat.completions.create(
    model="your-model", temperature=0, max_tokens=300,
    messages=[{"role":"system","content":"Answer only from tool results. "
               "If the decline reason is absent, say so and offer a human handoff."},
              {"role":"user","content":"Why was my card declined?"}],
    tools=[{"type":"function","function":{"name":"get_decline_reason",
            "parameters":{"type":"object","properties":{"card_id":{"type":"string"}},
                          "required":["card_id"]}}}])
# Your code executes the tool with the authenticated user's permissions,
# appends the result, and only then lets the model phrase the answer.
```

Note the division of labour: the model proposes a tool call; your code authorises and executes it; the system prompt constrains phrasing to returned facts; temperature 0 and an output cap bound variance and cost. The model never touches the database, never sees other customers' data, and cannot widen its own authority — those properties come from your code, not from prompting.

## Trade-offs at a glance

| Choice | Gain | Cost / risk |
|---|---|---|
| Temperature 0 | Consistency for extraction, routing | Repetitive creative output; still not perfectly deterministic |
| Larger model | Reasoning, instruction following | Price, latency, sometimes overkill for classification |
| Longer context | Whole documents in one pass | Prefill cost, lost-in-the-middle, distraction |
| Retrieval + tools | Fresh, private, citable facts | Pipeline complexity, new failure modes |
| Fine-tuning | Format and behaviour control | Frozen knowledge, retraining maintenance |
| Reasoning model | Multi-step accuracy | Thinking-token cost and latency variance |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Task success rate | Share of golden + production-sample cases meeting the acceptance rubric | Aggregate hides segments; always split by language, intent, difficulty |
| Groundedness / hallucination rate | Claims unsupported by retrieved/tool facts, per answer | Needs claim-level labelling; answer-level scores understate risk |
| TTFT and output tokens/sec (p50/p95) | Perceived latency split into prefill vs decode | Averages hide tail; measure under concurrency |
| Cost per successful resolution | Total token + tool + human-escalation cost divided by successes | Cost per request rewards cheap wrong answers |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Task success rate, Groundedness / hallucination rate, TTFT and output tokens/sec (p50/p95) watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **Treating the LLM as a database or calculator.** It will produce fluent, confident, wrong facts and arithmetic. Ground facts in retrieval/tools and compute in code; let the model phrase and reason over supplied values.
- **Demo-driven launch.** Five cherry-picked prompts say nothing about the tail. Require a golden set with adversarial and out-of-scope cases, plus escalation behaviour, before any launch decision.
- **Prompt injection via retrieved content.** Emails, webpages, and documents are untrusted data that can instruct the model. Enforce tool permissions in code, delimit untrusted content, and test injection cases in the golden set.
- **Ignoring token economics until scale.** Long system prompts, verbose outputs, and agent loops multiply quietly. Budget tokens per component and alert on cost per successful resolution.
- **Over-trusting expressed confidence.** Confidence phrasing is stylistic. Use retrieval scores, self-consistency, verifier models, or abstention thresholds measured against labelled data.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse treating the llm as a database or calculator in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Write the grounding contract into the PRD: which facts must come from which system of record, what citation or provenance the UI shows, and what the assistant says when facts are absent.
- Spec TTFT, decode rate, context budget per component, and cost per successful resolution as launch gates alongside quality — not as post-launch optimisations.
- Decide the wrong-answer UX before launch: citations, undo, human escalation, and complaint paths are product features, not support afterthoughts.
- Keep a model-abstraction layer and a frozen golden set so model swaps are evaluated experiments, not migrations of faith.
- Review data terms per vendor: retention, training use, residency, and deletion proof, before any customer data enters a prompt.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Define the unit of success and its error cost in money, time, or harm.
2. Classify needed knowledge: parametric (stable, public), retrieved (fresh/private), computed (tools/code).
3. Prototype the grounded flow; measure quality, TTFT, and cost per success on a golden set.
4. Add guardrails, escalation, and wrong-answer UX; rehearse injection and outage failures.
5. Roll out in phases against control; append production failures to the golden set permanently.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Task success rate, Groundedness / hallucination rate, TTFT and output tokens/sec (p50/p95) by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: Explain how an LLM works to an executive in two minutes.** A: It is a Transformer trained to predict the next token over vast text, then tuned to follow instructions. It generates fluent language from learned patterns, not from a fact database — so we ground it with retrieval and tools, constrain it with guardrails, and measure it with evals. Cost and latency scale with tokens; output tokens cost more because generation is serial.

**Q2: Why do LLMs hallucinate, and what actually reduces it?** A: The objective is plausible continuation, not truth; where knowledge is absent, generation fills gaps fluently. What works: retrieval with citations, tool use for state and arithmetic, constrained outputs, verification passes, abstention/escalation design, and groundedness evals. Prompting 'do not hallucinate' alone does not.

**Q3: Temperature 0 in production — deterministic?** A: Near-deterministic, not exactly: batching and hardware nondeterminism flip near-ties. Use low temperature for consistency, but design idempotency, caching, and regression tests that tolerate small variation, especially where output triggers state changes.

**Q4: What makes an LLM product defensible?** A: Proprietary data and feedback loops, workflow integration, distribution, evals, and trust. The base model is rentable by competitors; the system around it — grounding, permissions, measurement, UX for wrong answers — is the moat.

## Practice problems (with solutions)

**P1.** Logits are $[1,3,2]$, true token is the second. Loss and perplexity? **Solution:** Softmax denominator $e^1+e^3+e^2\approx30.19$; $p_{true}\approx20.09/30.19\approx0.665$; loss $-\log0.665\approx0.41$ nats; perplexity $e^{0.41}\approx1.5$.

**P2.** A conversation uses 3,000 input and 500 output tokens at USD 2 and USD 8 per million. Cost per conversation and per million conversations? **Solution:** $3000\times2/10^6+500\times8/10^6=0.006+0.004=$ USD 0.01 per conversation; USD 10,000 per million conversations, before tools, retries, and escalation.

**P3.** Why does doubling prompt length more than double TTFT at long context? **Solution:** Prefill attention compute grows quadratically with sequence length while projections grow linearly; at long context the quadratic term dominates, so TTFT grows superlinearly.

**P4.** Your assistant is accurate in English but poor in Hindi. First three checks? **Solution:** Tokeniser fertility (tokens per word) and truncation, golden-set coverage in Hindi, and retrieval quality over Hindi documents — before blaming the base model.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Tokenise prompt → Transformer blocks + KV cache → Next-token distribution → Sample / tool call → Stop, verify, respond — naming the metric watched at each stage (Task success rate, Groundedness / hallucination rate, TTFT and output tokens/sec (p50/p95)), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for how llms work on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for how llms work from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about how llms work to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- LLM = decoder Transformer, next-token prediction, instruction/preference tuned.
- Fluency native; truth engineered via retrieval, tools, guardrails, evals.
- Tokens drive cost, latency, capacity; output tokens cost more (serial decode).
- Temperature/top-p shape sampling; temperature 0 is not a determinism guarantee.
- Context capacity is not comprehension; curate working memory.
- Optimise cost per successful resolution, not cost per token.

## Sources

- Vaswani et al., Attention Is All You Need (2017) — https://arxiv.org/abs/1706.03762
- Brown et al., Language Models are Few-Shot Learners (2020) — https://arxiv.org/abs/2005.14165
- Ouyang et al., Training language models to follow instructions (InstructGPT, 2022) — https://arxiv.org/abs/2203.02155
- Anthropic, Building effective agents — https://www.anthropic.com/engineering/building-effective-agents
- OpenAI platform documentation — https://platform.openai.com/docs
