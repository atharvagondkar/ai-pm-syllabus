---
title: MAG (Memory Augmented Generation) & personal-memory retrieval products
group: Latest — Dec 2026 update
order: 358
---

# MAG (Memory Augmented Generation) & personal-memory retrieval products

Memory-augmented generation (MAG) retrieves from a user's or agent's long-term memory — facts, preferences, past decisions, interaction history — rather than from a document corpus, and uses those memories to personalise generation. The product system around it decides what is remembered (explicit user statements, inferred preferences, episodic events), how memories are stored and retrieved (structured profile, vector store over episodes, graph of entities), and how users inspect, correct and delete them. It is retrieval where the corpus is a person, with all the consent and sensitivity that implies.

Retrieval is no longer one technique with a vector database attached. By late 2026 the design space spans hybrid lexical-plus-dense search, graph and schema-constrained reasoning, cache-preloaded corpora, personal memory, table and API augmentation, and agentic search that plans its own retrieval — each fixing a different failure of naive chunk-and-embed RAG and each importing a different operational burden. The PM skill is matching the knowledge architecture to the question type, freshness, permission model and cost envelope, then proving the match with retrieval and answer evals rather than demos.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="MAG (Memory Augmented Generation) &amp; personal-memory retrieval products flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Capture memory</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Consolidate +</tspan><tspan x="240" dy="15">rank</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Retrieve</tspan><tspan x="395" dy="15">personally</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="55" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Control +</tspan><tspan x="550" dy="15">forget</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: MAG and personal-memory retrieval products ground answers in a user's own history under consent and control. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

A good assistant remembers you take your coffee black, your daughter's name, and that last quarter's launch slipped because of legal review — and uses that context without being re-briefed. A creepy assistant remembers things you never told it, surfaces them at odd moments, and cannot be corrected. The line between the two is not memory capacity; it is consent, transparency, accuracy and control. Personal-memory products live or die on that line, because one unsettling recall can cost more trust than a hundred helpful ones earn.

Separate four questions that demos blur together: is the right evidence in the corpus, can the retriever find it, does the generator use it faithfully, and is the user allowed to see it? Each has a different fix and a different metric. Architectures in this family differ in where they spend computation — at indexing time, at query time, or in a cache — and in what structure they impose on knowledge before the model ever sees it.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Personal corpus

Messages, documents, preferences and history as retrieval source with per-user isolation. Cross-user leakage is an existential defect.

### Memory ranking

Relevance, recency and importance weighting tuned per product; personal relevance differs from topical similarity.

### Consolidation

Extracting durable facts and preferences from raw history with confidence, provenance and conflict handling.

### Consent and control

Capture scopes, inspection, correction, deletion and purpose limitation as core UX, not settings archaeology.

### Cold start and sparsity

New users have thin memory; graceful fallback to non-personal answers without pretending to know them.

### Evaluation

Personalised golden sets, correction rates, memory-attributed errors and privacy tests including cross-user probes.

## 3. How it works, formally

Memory pipeline: capture (extract candidate facts from interactions), consolidation (deduplicate, resolve contradictions, expire volatile facts), storage (structured fields for stable facts, embeddings for episodic recall, provenance and timestamps on everything), retrieval (relevance to current task, recency, confidence), and use (inject into context with clear separation from instructions). Write policy is the critical design: explicit user instructions to remember are safe; inferred sensitive attributes are not. Read policy matters too — memory relevant to one context (work) may be inappropriate in another (shared device, different app surface).

```
memory-hit usefulness = retrievals users rate helpful / total retrievals
correction rate       = memories edited/deleted by users / active memories
stale-memory errors   = actions on superseded facts / memory-using actions
precision of capture  = stored facts confirmed true / facts sampled
value = personalisation lift - (privacy risk + staleness errors + creepiness)
```

Contradiction handling deserves explicit design: "I live in Pune" then later "moved to Singapore" must supersede, not coexist, and the system should know which is current. Forgetting is a feature: decay for episodic detail, expiry for time-bound facts, and hard deletion that actually propagates to indexes and backups per policy. Evaluation combines task lift (does memory improve outcomes?) with trust metrics (corrections, deletions, privacy complaints, opt-out rate).

The quantitative core can be written compactly:

$$
\text{Personal answer quality} = P(\text{right memory retrieved}) \times P(\text{faithful use}) \times P(\text{permitted purpose})
$$

Purpose permission is a multiplicative term: technically correct recall used outside consented purpose is a trust and compliance failure. Consent scopes belong in retrieval filters.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

Review memory behaviour with the same rigour as a privacy feature launch. Sample stored memories for sensitive-category leakage, audit retrieval for context-inappropriate surfacing, and track correction and deletion rates as first-class quality metrics. Test deletion end-to-end — store, index, summaries, backups — on a schedule, with evidence retained for compliance. Give users periodic, low-friction memory reviews rather than burying controls in settings; people who can see and prune memory trust the system more and correct it earlier. When expanding capture categories, stage the rollout and watch opt-outs as the guardrail metric.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a personal productivity assistant with memory. V1 remembers everything extractable, retrieves aggressively. Task completion improves 6 points, but correction rate is 11%, privacy complaints spike after the assistant mentions a health detail from months earlier in a work summary, and opt-outs reach 9%. V2: capture limited to explicit preferences, projects, people and decisions; sensitive categories excluded by policy; every memory visible in a "what I remember" page with edit/delete; retrieval scoped by context (work vs personal); volatile facts expire. Hypothetical result: task lift 5 points retained, correction rate 2.5%, opt-outs 1.8%, and memory-page visits correlate with higher retention — transparency converting suspicion into engagement.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: assistant with email and calendar memory answers 'when did I last meet Priya about pricing' by retrieving the right thread and event. Correction rate 4 per 100 memory answers, cross-user probe tests pass, deletion propagates in under an hour. Those three numbers — correction, isolation, deletion — are the product's trust dashboard.

## 5. Code and artefacts

```python
def recall(user, query, purpose):
    memories = store.search(user.id, query,
                            consent_scope=purpose)     # purpose-bound
    ranked = rank(memories, relevance=0.5, recency=0.3, importance=0.2)
    return [m for m in ranked if m.confidence >= 0.7][:8]
# Every memory-influenced answer logs memory ids used.
```

Purpose-bound consent in the search filter, confidence floors and usage logging for audit and correction. Isolation tests probe cross-user retrieval adversarially before launch and on every index change.

## 6. Options, comparisons and trade-offs

| Memory design | Personalisation | Privacy risk | Accuracy control | Fits |
|---|---|---|---|---|
| No memory, session only | None | Minimal | N/A | Sensitive, shared contexts |
| Structured profile fields | Medium, predictable | Low | User-editable | Preferences, facts |
| Vector episodic memory | High, fuzzy | Medium–high | Hard to audit | Conversational recall |
| Graph memory | High, relational | Medium | Provenance possible | People/projects |
| User-curated memory | Medium | Lowest | Full user control | Trust-first products |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Creepy recall:** surfacing sensitive or context-inappropriate memories unprompted.
- **Stale facts acted on:** old address, old job, old preference treated as current truth.
- **Inference creep:** storing inferred health, political or financial attributes users never stated.
- **Uncorrectable memory:** no inspection/edit/delete surface; errors become permanent personality.
- **Cross-context leakage:** personal memories appearing in work/shared surfaces or other users' sessions.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Ship memory controls before expanding capture; gate launches on correction rate, isolation tests and deletion propagation. Market memory as user-owned asset with export, not lock-in.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Correction rate per 100 memory answers | Memory accuracy | Gate capture expansion |
| Cross-user isolation test pass rate | Privacy floor | Adversarial probes, zero tolerance |
| Deletion propagation time | User control reality | Across indexes and caches |
| Memory-attributed task success | Value | Versus no-memory baseline |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: monitor retrieval recall, faithfulness, freshness lag and permission tests continuously; review unanswered-question clusters with content owners monthly; and re-run architecture ablations when corpus, embedding model or question mix changes materially. Knowledge products rot from the corpus inward, so freshness and gap analytics deserve the same meeting time as answer quality.

Decision checklist for this topic:

- Verify correction rate per 100 memory answers — memory accuracy; enforce: gate capture expansion.
- Verify cross-user isolation test pass rate — privacy floor; enforce: adversarial probes, zero tolerance.
- Verify deletion propagation time — user control reality; enforce: across indexes and caches.
- Verify memory-attributed task success — value; enforce: versus no-memory baseline.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Personal memory or document RAG?**

Model answer: Memory is consolidated personal state with write policy and consent; document RAG is evidence retrieval. Products compose both with separate rules.

Follow-up to expect: Conflation risk? Inferred preferences cited as facts.

**Q2. User asks to forget a topic. System behaviour?**

Model answer: Delete source memories, derived facts and index entries; verify with probe queries; confirm completion with scope stated.

Follow-up to expect: Derived profiles? Included in deletion scope or explicitly disclosed.

### Rapid-fire follow-ups

**Q: What should an assistant remember by default?** A: Explicit preferences, ongoing projects, people and decisions relevant to its job — with sensitive categories excluded and everything inspectable and deletable.

**Q: How do you handle contradictions?** A: Timestamped provenance, supersession rules, confidence decay, and asking the user when a high-impact fact conflicts.

**Q: How do you measure memory quality?** A: Hit usefulness, correction/deletion rates, stale-memory errors, capture precision from audits, plus opt-out and complaint rates as trust guardrails.

**Q: Structured profile versus vector memory?** A: Structured for stable facts users should control; vector episodic for fuzzy recall; most products need both with different policies.

**Q: How does deletion work technically?** A: Remove from store, indexes and caches, propagate to derived summaries, honour backup-expiry policy, and confirm to the user.

## 10. Practice problems with solutions

**Problem 1.** Memory confidence 0.55, consequential answer. Use?

Solution: No, or surface uncertainty and ask; confidence floors by stakes.

**Problem 2.** New user, no memory. UX?

Solution: Honest non-personal answers, capture consent offered with clear value exchange.

**Problem 3.** Correction submitted. Propagation?

Solution: Update memory, derived facts and future retrieval; log affected prior answers where feasible.

## 11. Cheat sheet

- MAG retrieves from personal long-term memory, not documents; consent is the product.
- Capture policy: explicit and job-relevant by default; sensitive inferences excluded.
- Provenance, timestamps, supersession and expiry on every memory.
- Inspect/edit/delete surface is mandatory, and builds trust.
- Metrics: hit usefulness, corrections, stale errors, opt-outs, complaints.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Personal corpus, Memory ranking, Consolidation, Consent and control, Cold start and sparsity, Evaluation); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Packer et al., MemGPT: [https://arxiv.org/abs/2310.08560](https://arxiv.org/abs/2310.08560)
- Park et al., Generative Agents: [https://arxiv.org/abs/2304.03442](https://arxiv.org/abs/2304.03442)
- Anthropic, Effective Context Engineering for AI Agents: [https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
