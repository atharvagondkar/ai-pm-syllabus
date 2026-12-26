---
title: Knowledge graphs and GraphRAG
group: TRACK B — AI Product Management (core to frontier)
order: 138
---
# Knowledge graphs and GraphRAG
> Entities, relationships, community summaries: when graph structure beats flat chunk retrieval.
## Thesis: what this is and why it decides products

Flat chunk retrieval answers local questions ('what does this clause say?') but struggles with global and relational ones ('how are these entities connected?', 'what are the themes across 10,000 reports?'). Knowledge graphs model entities and relationships explicitly; GraphRAG builds a graph from documents with LLM extraction, detects communities, and summarises them hierarchically for global sensemaking, while local search traverses entity neighbourhoods. The costs are real: extraction quality, entity resolution, graph maintenance, and indexing expense. Graph approaches earn their place on relational/global workloads with measured gains over strong flat-RAG baselines — not as fashion upgrades to working retrieval.

## Core concepts, in the order you should reason about them

### 1. Knowledge graph basics

Nodes (entities: people, organisations, products, accounts), edges (typed relationships), properties, and provenance. Graphs answer multi-hop relational queries by traversal that chunk similarity cannot: 'suppliers of suppliers exposed to region X'. Schema design — entity/relation types — is domain modelling with product consequences.

### 2. Graph construction from documents

LLM extraction of entities/relationships from chunks, entity resolution/deduplication (same entity, many mentions), relationship typing, provenance to source chunks. Extraction errors compound into graph errors; precision/recall of extraction measured on labelled samples gates trust.

### 3. GraphRAG local search

Query entities matched to graph nodes; neighbourhood traversal gathers connected entities, relationships, and source chunks for context. Excels at entity-centric, multi-hop questions where relevant evidence is scattered across documents mentioning connected entities.

### 4. GraphRAG global search

Community detection clusters the graph; LLM-generated community summaries at multiple levels answer corpus-wide thematic questions ('main risks across these reports') by map-reduce over summaries. This addresses the global-sensemaking gap flat RAG cannot, at significant indexing cost.

### 5. Hybrid graph + vector retrieval

Graph traversal for structure, vector search for text relevance, combined ranking. Most production designs hybridise: graph narrows/expands candidate entities, chunks provide citable evidence. Citations still anchor to source text, not graph assertions alone.

### 6. Graph maintenance and freshness

Documents change; entities merge/split; relationships expire. Incremental graph updates, provenance-based retraction, and community re-summarisation are operating costs. Stale graphs answer confidently about dissolved relationships.

### 7. When graphs are wrong choice

Simple factoid Q&A over stable documents, small corpora, weak entity structure, tight latency/cost budgets. Strong hybrid flat RAG with reranking is the baseline GraphRAG must beat on labelled relational/global queries to justify itself.

## The mathematics that matters

$$
\text{local context}=\bigcup_{e\in \text{query entities}} \mathcal{N}_h(e)\ \cup\ \text{source chunks}, \qquad \text{global answer}=\mathrm{Reduce}\left(\{\mathrm{summary}(c):c\in \text{communities}\}\right)
$$

Local search expands h-hop neighbourhoods around query entities plus citable chunks; global search reduces over community summaries. Indexing cost scales with extraction calls per chunk plus summarisation — budget it against measured accuracy gain on relational/global query sets.

## System diagram

<figure class="diagram"><svg viewBox="0 0 960 176" role="img" aria-label="Knowledge graphs and GraphRAG diagram" xmlns="http://www.w3.org/2000/svg"><rect x="10" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="98" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="98" dy="0">Extract entities +</tspan><tspan x="98" dy="16">relations</tspan></text><path d="M188 88 L198 88 M193 83 L198 88 L193 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="200" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="288" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="288" dy="0">Resolve entities,</tspan><tspan x="288" dy="16">build graph</tspan></text><path d="M378 88 L388 88 M383 83 L388 88 L383 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="390" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="478" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="478" dy="0">Detect communities +</tspan><tspan x="478" dy="16">summarise</tspan></text><path d="M568 88 L578 88 M573 83 L578 88 L573 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="580" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="668" y="80" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="668" dy="0">Local traversal /</tspan><tspan x="668" dy="16">global reduce</tspan></text><path d="M758 88 L768 88 M763 83 L768 88 L763 93" stroke="currentColor" fill="none" stroke-width="1.5"/><rect x="770" y="38" width="176" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="858" y="88" text-anchor="middle" font-size="13" fill="currentColor"><tspan x="858" dy="0">Cite source chunks</tspan></text></svg><figcaption>Knowledge graphs and GraphRAG — end-to-end flow. Every stage is a place to measure, gate, and fail safely.</figcaption></figure>

Read the diagram left to right as a contract chain: each stage consumes the previous stage's output plus explicit state, and each arrow is an interface you can log, test, and version. When quality drops in production, localise the failing arrow before changing anything — most teams waste weeks tuning the last stage for a defect introduced in the first. The diagram is also the unit of ownership: every box needs an owner, a metric, a latency and cost budget, and a defined behaviour when its input is missing, stale, or adversarial.

## Worked example (hypothetical numbers, real arithmetic): relational workload justification

Hypothetical: investigations team queries across 60,000 documents: 'entities connected to X through shared directors and addresses', 'themes in fraud reports this quarter'. Flat hybrid RAG: relational query accuracy 52%, global theme quality rated 2.6/5 by analysts. GraphRAG pilot on subset: extraction precision 91%/recall 84% on labelled sample, local search relational accuracy 78%, global summaries rated 4.1/5. Indexing cost: extraction plus summarisation ~USD 0.09/document one-time, refresh pipeline for new documents. Decision: GraphRAG for investigations workload, flat RAG retained for policy Q&A where it already scores 93%. Workload-shaped adoption, baseline-beating evidence, hybrid estate.

## Code sketch

```python
# GraphRAG sketch: extraction -> graph -> local/global search
for chunk in corpus:
    ents, rels = llm_extract(chunk)          # typed entities/relationships
    graph.upsert(resolve_entities(ents), rels, provenance=chunk.id)
communities = detect_communities(graph)
summaries = [llm_summarise(c) for c in communities]     # global search corpus
def answer(query):
    if is_global(query): return map_reduce(summaries, query)
    seeds = match_entities(query)
    ctx = traverse(graph, seeds, hops=2) + source_chunks(seeds)
    return generate(query, ctx, cite_chunks=True)
```

Extraction quality, entity resolution, and provenance decide graph trust; citations remain anchored to source chunks.

## Trade-offs at a glance

| Workload | Flat hybrid RAG | GraphRAG |
|---|---|---|
| Factoid policy Q&A | Excellent, cheap | Overkill |
| Multi-hop entity questions | Weak (scattered evidence) | Strong (traversal) |
| Corpus-wide themes | Cannot synthesise globally | Community summaries |
| Small/static corpus | Sufficient | Indexing cost unjustified |
| Rapidly changing corpus | Incremental index | Graph maintenance burden |

## Measurement and evaluation plan

Measure this capability the way you would measure a payments flow: define the unit of success before launch, instrument every stage, and never let a single aggregate score hide a failing segment. The table below is the minimum viable measurement set. Each metric needs a named owner, a golden dataset or production sample it is computed on, a segment breakdown (at minimum by user type, language or region, and input difficulty), and a pre-agreed threshold that blocks release or triggers rollback. Report confidence intervals, not just point estimates: on a 200-case eval set, a two-point difference is usually noise, and shipping decisions made on noise are how quality silently rots.

| Metric | What it tells you | Guardrail / how it can mislead |
|---|---|---|
| Extraction precision/recall | Graph trust foundation | Assuming LLM extraction is clean |
| Relational/global query accuracy vs flat baseline | Justification evidence | Demo queries without baseline |
| Indexing + refresh cost per document | Operating economics | Query-time cost only |
| Citation support from source chunks | Auditability of graph answers | Graph assertions without provenance |

In practice, run three loops. The **offline loop** scores every candidate change on a frozen golden set before merge; it is fast and comparable, but it only covers cases you imagined. The **shadow loop** runs the candidate on live traffic without showing its output, which exposes distribution shift and latency under real load. The **online loop** is a phased rollout with Extraction precision/recall, Relational/global query accuracy vs flat baseline, Indexing + refresh cost per document watched against control, plus a human-review sample of failures each week. A change graduates only when all three loops agree; when they disagree, the disagreement itself is the finding — usually a stale golden set, a segment the aggregate hides, or a metric that rewards the wrong behaviour. Keep the golden set versioned and append production failures to it permanently, so every incident becomes a regression test rather than a story.

## Failure modes and traps

- **GraphRAG as fashion upgrade.** Indexing cost without workload need. Beat flat baseline on labelled relational/global queries first.
- **Extraction errors compounding.** Wrong entities/relations poison traversal. Precision/recall gates, human audit samples.
- **Entity resolution neglect.** Same entity fragmented across nodes. Resolution quality measured explicitly.
- **Stale graph, dissolved relationships.** Confident answers about expired structure. Incremental updates, provenance retraction.
- **Uncited graph assertions.** Unauditable answers. Citations anchor to source chunks.

The pattern behind most of these failures is the same: a probabilistic component was given an implicit contract — about input shape, freshness, permissions, or acceptable error — that nobody wrote down or tested. Write the contract, test the contract, and make violations loud (a metric, an alert, a refused request) rather than silent (a plausible-looking wrong answer). In particular, rehearse graphrag as fashion upgrade in a game-day before launch: inject the failure, watch which dashboards move, and confirm the user-visible behaviour is the graceful one you designed, not an accident of implementation.

## PM playbook: decisions, specs, and questions

- Adopt graph approaches per workload with baseline-beating evidence on labelled queries.
- Gate on extraction precision/recall and entity-resolution quality before scaling.
- Budget indexing and refresh costs; design incremental update pipelines.
- Keep citations anchored to source text for auditability.
- Retain flat RAG where it wins; hybrid estates are normal.

**Decision procedure.** Work these steps in order; skipping ahead is how teams buy capability they cannot operate:

1. Classify workload: factoid vs relational vs global.
2. Strong flat-RAG baseline on labelled relational/global set.
3. Pilot graph extraction; measure precision/recall, resolution quality.
4. Compare local/global accuracy and TCO versus baseline.
5. Adopt per workload; build refresh/provenance operations.

**Design-review checklist.** Before approving a launch or a vendor, be able to answer, with evidence rather than assertion: What is the unit of success and its current measured value, by segment? Which stage in the diagram fails first under load, stale data, or adversarial input, and what does the user see? What is the cost and latency per successful outcome at p50 and p95, not per request? What data leaves our boundary, under what retention and residency terms, and how is deletion proven? What is the rollback trigger, who can pull it, and how long does rollback take? Which failures are acceptable, which are escalated to a human, and which must be impossible by construction? If any answer is 'we will find out in production', that is the roadmap item — schedule it before launch, not after the incident review.

## Operating cadence after launch

Launch is the start of measurement, not the end of design. **Weekly**, review a human-labelled sample of production failures, clustered by cause, and check Extraction precision/recall, Relational/global query accuracy vs flat baseline, Indexing + refresh cost per document by segment against the release thresholds; append every confirmed failure to the golden set with its segment tags so it can never silently regress. **Monthly**, re-examine cost per successful resolution and the latency distribution at current traffic mix, because prompt growth, new intents, and vendor changes move unit economics without any code change on your side. **Quarterly**, re-run the full evaluation — golden set, adversarial set, and a fresh production sample — and re-justify the design against the current model landscape; capabilities and prices move fast enough that last quarter's optimum is this quarter's legacy. Assign each cadence an owner and a written decision log: what changed, what evidence supported it, and what would trigger reversal. Teams that skip the cadence discover drift from users and regulators; teams that keep it discover drift from dashboards while it is still cheap.

## Interview questions with model answers

**Q1: When does GraphRAG beat flat RAG?** A: Relational multi-hop and corpus-wide global questions: traversal and community summaries versus chunk similarity. Must beat strong flat baseline on labelled queries to justify indexing cost.

**Q2: Graph construction risks?** A: Extraction errors, entity resolution fragmentation, stale relationships. Precision/recall gates, provenance, incremental maintenance.

**Q3: Local vs global GraphRAG search?** A: Local traverses entity neighbourhoods plus source chunks; global map-reduces community summaries for thematic questions.

**Q4: Citations in graph answers?** A: Anchor claims to source chunks via provenance, not graph assertions alone.

## Practice problems (with solutions)

**P1.** Policy Q&A accuracy 93% flat RAG; GraphRAG proposal cost 5x indexing. Decision? **Solution:** Decline for that workload; graph value is relational/global, not factoid.

**P2.** Extraction precision 78%. Proceed to scale? **Solution:** No: graph poisoning risk. Improve extraction/schema, audit samples, re-measure.

**P3.** Global theme questions rated poorly with flat RAG. Options? **Solution:** Community-summary GraphRAG or map-reduce summarisation; compare cost/quality on labelled global set.

**P4.** Entities duplicated under name variants. Metric and fix? **Solution:** Entity-resolution precision/recall; canonicalisation rules plus embedding/LLM matching with audit.

## Annotated walkthrough: applying this under review pressure

Imagine the design review where this topic is challenged by a sceptical stakeholder asking why the team should invest here rather than in a larger model. The strong answer walks the diagram stage by stage — Extract entities + relations → Resolve entities, build graph → Detect communities + summarise → Local traversal / global reduce → Cite source chunks — naming the metric watched at each stage (Extraction precision/recall, Relational/global query accuracy vs flat baseline, Indexing + refresh cost per document), the failure that stage is known for, and the evidence that the current design controls it. It distinguishes what was measured from what was assumed, states the cost and latency consequences in per-success terms, and identifies the reopening conditions that would change the decision. Weak answers cite vendor benchmarks, demo quality, or aggregate scores without segment breakdowns. Preparing the strong answer in advance is not presentation polish; it is the forcing function that reveals missing instrumentation, unowned failure modes, and unpriced operating costs while they are still cheap to fix. Teams that can walk their system this way ship fewer surprises and defend roadmap choices with evidence when priorities compete.

## Failure-drill playbook

Rehearse failure before users do it for you. For each named failure mode above, run a drill: inject the failure in a staging or shadow environment, observe which metrics move and how quickly, verify the user-visible behaviour matches the designed degradation, and confirm the on-call owner can execute rollback or escalation without improvisation. Drills expose the gaps dashboards hide — alerts wired to the wrong segment, runbooks referencing retired dashboards, rollback paths that require the one engineer on leave. Record drill outcomes in the decision log with dates and owners, and repeat after major model, prompt, data, or vendor changes, because each change silently invalidates previous rehearsals. A system whose failure behaviour has been rehearsed can be trusted with autonomy and traffic; a system whose failure behaviour is theoretical should be launched like it is — cautiously, in phases, with humans close by.

## Implementation roadmap: first 30/60/90 days

**Days 0–30: evidence before build.** Establish the baseline for knowledge graphs and graphrag on a labelled set that reflects real traffic, including edge and adversarial cases, and record segment-level results with intervals. Identify the limiting stage with diagnostics rather than opinion, and write the decision criteria — quality thresholds, cost and latency budgets, safety gates — before evaluating options. Prototype the simplest sufficient approach and measure it against the baseline; most programmes discover here that the expensive option is unnecessary, or that a data problem must be fixed before any model work pays off. **Days 31–60: harden the winner.** Build the production path with observability, failure handling, security review, and rollback. Run shadow or canary evaluation against control, rehearse the named failure modes, and close gaps in evaluation coverage that production sampling reveals. **Days 61–90: operate and improve.** Ship in phases with pre-agreed success and rollback thresholds, review failure clusters weekly, append production failures to regression sets, and re-justify the design against current model and price landscape. By day 90 the team should own a measured system with an operating cadence, not a launched demo with unknown tail behaviour.

## Questions to ask in review

Use these questions to stress-test any proposal in this area before approving scope or spend. What is the measured baseline, on which labelled set, split by which segments? Which stage of the system limits quality today, and what diagnostic proves it? What is the cheapest intervention that addresses that stage, and what evidence would make us stop or reverse it? What breaks first at ten times volume, with a new language, or under adversarial input? Who owns the operating cadence — eval refresh, failure review, cost monitoring — after the launch announcement? Proposals that answer these crisply are engineering; proposals that answer with model names and demo screenshots are marketing, and should be priced accordingly in roadmap decisions.

## Decision log: what to record and revisit

Keep a short decision log for knowledge graphs and graphrag from the first prototype. Record the options considered, the evidence available at the time, the criteria and thresholds applied, the decision taken, and the conditions that would reopen it — a model release, a price change, a segment regression, a regulatory update, or a volume threshold. This log does three jobs. It prevents relitigating settled questions without new evidence, which is where AI roadmaps quietly burn quarters. It makes reversals cheap and honourable: changing course when a reopening condition fires is execution of the plan, not an admission of failure. And it creates the audit trail that enterprise customers, risk teams, and regulators increasingly expect for AI systems that touch money, health, or access to services. Review the log on the operating cadence above; a decision whose reopening condition fired months ago and was never revisited is technical debt with a date on it.

## Evidence standard for claims in this area

Hold every claim about knowledge graphs and graphrag to the same standard you would apply to a payments change. A claim needs a defined population (which users, languages, and input types), a denominator, a comparison baseline, and an uncertainty statement; 'accuracy improved' without those four elements is an anecdote. Prefer paired comparisons on identical cases over independent samples, because pairing removes case-difficulty variance and resolves smaller differences with fewer labels. Separate exploratory analysis, where you hunt for failure clusters, from confirmatory evaluation on a frozen set, where you test whether a fix worked — reusing the hunting set for confirmation overstates improvement. Finally, record negative results with the same care as wins: the approaches that failed, on which segments, and why, are the institutional memory that stops the next team repeating the experiment at full price.

## Cheat sheet

- Graphs for relational/global; flat RAG for factoid.
- Extraction + resolution quality gates graph trust.
- Local traversal, global community summaries.
- Citations anchor to source chunks.
- Beat the flat baseline on labelled queries or do not adopt.

## Sources

- Edge et al., From Local to Global: GraphRAG (2024) — https://arxiv.org/abs/2404.16130
- Microsoft GraphRAG documentation — https://microsoft.github.io/graphrag/
- Hogan et al., Knowledge Graphs survey (2021) — https://arxiv.org/abs/2003.02320
- Neo4j GraphRAG resources — https://neo4j.com/labs/genai-ecosystem/
- Lewis et al., RAG (2020) — https://arxiv.org/abs/2005.11401
