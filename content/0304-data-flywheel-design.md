---
title: Data flywheel design
group: Latest — Dec 2026 update
order: 304
---

# Data flywheel design

A data flywheel is a product loop in which usage generates signals — corrections, selections, outcomes, labels — that improve the model, evals or retrieval, which improves the product, which attracts more usage. Designing one means deciding what feedback to capture, at what friction cost, how it is labelled and quality-checked, how it refreshes eval sets and training data, and what rights and consent cover its use. A flywheel is an asset only if the data is proprietary, relevant, consented and actually fed back into improvements on a cadence.

Retrieval is no longer one technique with a vector database attached. By late 2026 the design space spans hybrid lexical-plus-dense search, graph and schema-constrained reasoning, cache-preloaded corpora, personal memory, table and API augmentation, and agentic search that plans its own retrieval — each fixing a different failure of naive chunk-and-embed RAG and each importing a different operational burden. The PM skill is matching the knowledge architecture to the question type, freshness, permission model and cost envelope, then proving the match with retrieval and answer evals rather than demos.

## 1. Intuition and mental model

<svg viewBox="0 0 640 150" width="100%" height="auto" role="img" aria-label="Data flywheel design flow diagram" style="max-width:640px;display:block;margin:1rem auto;color:inherit"><defs><marker id="arr" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker></defs><rect x="20" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="85" dy="0">Usage signals</tspan></text><line x1="150" y1="70" x2="175" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="175" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="240" dy="0">Label + curate</tspan></text><line x1="305" y1="70" x2="330" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="330" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="395" dy="0">Improve model</tspan></text><line x1="460" y1="70" x2="485" y2="70" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/><rect x="485" y="35" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="62" text-anchor="middle" fill="currentColor" font-size="12.5"><tspan x="550" dy="0">Better product</tspan></text><path d="M550,105 L550,132 L85,132 L85,108" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" marker-end="url(#arr)"/><text x="320" y="146" text-anchor="middle" fill="currentColor" font-size="11.5">feedback: evals, traces, failures, cost</text></svg>

*Figure 1: A data flywheel converts usage into proprietary improvement — if signal quality, consent and curation keep pace. The dashed return path is the point most designs omit: production evidence must flow back into evals, budgets and policy, or the system cannot improve safely.*

Most "flywheels" in pitch decks are circles drawn around a database. The real question is whether each turn makes the next answer measurably better in a way competitors cannot copy by buying the same foundation model. Implicit signals (clicks, edits, acceptance) are abundant but noisy and biased toward what the current model already surfaces; explicit labels are clean but expensive. The PM's craft is harvesting high-information signals at moments users naturally provide them — an edit, a rejection with reason, a resolved ticket — without taxing the experience.

Separate four questions that demos blur together: is the right evidence in the corpus, can the retriever find it, does the generator use it faithfully, and is the user allowed to see it? Each has a different fix and a different metric. Architectures in this family differ in where they spend computation — at indexing time, at query time, or in a cache — and in what structure they impose on knowledge before the model ever sees it.

## 2. Split the bundle: the subtopics, one by one

This topic is often taught as one lump, which hides the decisions. Split it into the parts below; each part has its own owner, metric and failure mode, and a design review should be able to point at exactly one part when something breaks.

### Signal design

Acceptance, edits, overrides, escalations and outcomes are labels of differing strength. Instrument the strongest available signal, ideally verified outcomes over clicks.

### Consent and rights

Usage data rights, purpose limitation and customer data boundaries decide whether the flywheel is legal and sellable, especially in enterprise contracts.

### Curation and labelling

Deduplication, decontamination from eval sets, quality filtering and human review where labels are weak. Raw volume without curation spins the wheel backwards.

### Feedback loops and bias

The model shapes what users see and accept, which shapes training data. Monitor diversity, segment coverage and self-confirming drift.

### Moat mechanics

Flywheels compound only if the data is proprietary, relevant and faster than competitors' learning. Public or purchasable data is a feature, not a moat.

### Cold start

Seed with synthetic data, expert labels or adjacent products; design early UX to elicit high-value corrections from first users.

## 3. How it works, formally

Loop stages: capture (events with full context: input, model/version, output, user action, outcome), label (human review, outcome ground truth, LLM-assisted pre-labelling with human audit), curate (dedupe, balance, decontaminate from eval sets, PII scrubbing), improve (fine-tune, retrieval index, prompt/rubric updates, routing rules), evaluate (held-out golden set refreshed from recent production), ship, repeat.

Signal quality hierarchy: verified outcomes (payment succeeded, ticket stayed resolved, code merged and survived) > expert labels > user edits/corrections > thumbs up/down > clicks/dwell. Edit distance between model draft and user-sent version is a rich, free label. Beware feedback bias:

```
observed_feedback = f(model_output, user_effort, UI_position)  # not pure quality
```

Users only rate what they were shown; acceptance can mean "good enough" or "too tired to fix." Counter with random exploration, sampled human review of unrated traffic, and outcome metrics independent of the UI. Rights and consent: terms must cover training use, enterprise customers often forbid it, regional law (GDPR, DPDP) constrains purpose and retention; segment data by consent status from day one because retrofitting is near-impossible. Cadence matters: weekly eval refresh and monthly model/prompt updates beat an annual retrain. Track flywheel health: labelled examples per week, label cost, golden-set freshness, quality delta per loop iteration, percentage of traffic with outcome labels.

Economics decide whether the loop is a moat or a cost centre. Labelling budgets should be allocated by expected quality gain per rupee: hard, high-volume, high-value slices first; easy cases the model already nails add little. Active learning — labelling examples where the model is uncertain or where versions disagree — concentrates spend. Also count the hidden costs: storage, PII review, consent management, and the engineering to keep pipelines reproducible. A flywheel that cannot show a measured quality delta per iteration is just data collection with good branding.

The quantitative core can be written compactly:

$$
\text{Flywheel gain per cycle} \approx \text{usable labelled examples} \times \text{signal quality} - \text{drift and bias cost}
$$

Volume is the visible term; signal quality and drift decide sign. A flywheel fed by biased acceptance data can entrench errors faster than a static model accumulates them. Measure quality delta per data cycle on held-out slices, including segments the product underserves.

Read the formula as a sensitivity map, not decoration. Each term is a lever a PM can fund, cap or trade: ask which term dominates at your operating point, what happens when it doubles, and which term you are implicitly assuming stays constant. The most common expert error is optimising the visible term while a hidden term — retries, verification, human review, cache misses, grader error — quietly sets the real cost or risk. Put the dominant term on the dashboard and the assumption in the PRD.

## 4. Worked examples

### 4.1 Scenario walkthrough

Hypothetical: a support-copilot drafts replies; agents edit before sending. The team captures draft, edit, send, and 7-day reopen outcome. Edit distance plus reopen gives a quality label on 100% of traffic at zero extra agent effort. Weekly, 300 heavily-edited cases go to human labellers; recurring failure classes become new golden-set cases and retrieval fixes. Over a hypothetical quarter, draft acceptance without major edit rises from 44% to 61%, and reopen rate falls 12%. The moat is not the base model — competitors rent the same one — but 1.2M outcome-labelled, domain-specific reply pairs no one else has, collected under consent terms negotiated with customers.

### 4.2 Quantitative drill (hypothetical teaching numbers)

Hypothetical: 200,000 monthly interactions yield 30,000 accepted outputs, but acceptance is a weak label: audited precision 82%. Adding edit-distance and outcome verification produces 9,000 high-quality examples at 96% precision. Training on the smaller verified set lifts held-out quality 2.1 points; training on all accepted data lifts it 0.4 and degrades a minority segment. Curation beat volume by 5x on the metric that matters.

## 5. Code and artefacts

```python
def harvest(interactions, policy):
    examples = []
    for x in interactions:
        if not policy.consent_allows(x): continue
        label, strength = label_from_outcome(x)   # verified > accepted > clicked
        if strength < policy.min_strength: continue
        if contaminated(x, eval_sets): continue   # protect measurement
        examples.append(example(x, label, provenance=x.id))
    return dedupe_and_balance(examples)
```

Consent, label strength, eval decontamination and balancing are the flywheel's engineering core. Keep provenance per example so a bad data cycle can be rolled back and a deletion request can be honoured in training corpora.

## 6. Options, comparisons and trade-offs

| Signal source | Volume | Label quality | Bias risk | Cost |
|---|---|---|---|---|
| Verified outcomes | Medium | Highest | Low | Instrumentation effort |
| User edits/corrections | High | High | Effort bias | Near zero |
| Thumbs/ratings | Low (1–3% rate) | Medium | Extreme-opinion bias | UI friction |
| Clicks/dwell | Very high | Low | Position/model bias | Near zero |
| Paid expert labelling | Low | High | Guideline drift | High per example |
| Synthetic generation | Unlimited | Variable | Model's own blind spots | Compute + validation |

Use the table as a decision rule, not a catalogue. Start from the constraint that hurts most — latency, cost, reliability, permissioning, freshness or team capacity — eliminate options that violate it, and only then optimise quality among the survivors. Revisit the choice when the constraint moves: a model price cut, a protocol version bump or a new eval slice can legitimately flip the answer, and a good PM records the trigger that would reopen the decision rather than defending the original choice forever.

## 7. Failure modes and traps

- **Consent gap:** training on enterprise or personal data without rights; legal exposure and customer churn.
- **Eval contamination:** production data leaking into the golden set, inflating scores.
- **Feedback-loop bias:** model amplifies its own suggestions; diversity and quality collapse.
- **Vanity collection:** logging everything, labelling nothing, improving nothing.
- **Stale loop:** data from an old product version teaching obsolete behaviour.
- **PII in the pipeline:** raw transcripts in training sets without scrubbing or retention limits.

Operationally, convert each failure mode into three artefacts before launch: a detection signal you can alert on, a containment action that bounds harm while you investigate, and a regression case that proves the fix. Failures that are only described in prose recur; failures captured as eval cases, traces and runbooks compound into reliability. Assign an owner and a review cadence, because the distribution will drift toward whichever failure you stopped watching.

## 8. PM decisions, metrics and launch gates

Design signal capture into UX from day one, negotiate data rights explicitly in enterprise deals, and report flywheel gain per cycle with segment slices. Kill vanity data-volume metrics; fund curation and verification where label quality binds.

| Metric | What it proves | Gate or guardrail |
|---|---|---|
| Quality delta per data cycle | Flywheel actually turning | Held-out slices, never training data |
| Label precision by signal type | Signal quality | Audit acceptance labels regularly |
| Segment coverage balance | Drift and bias | Alert on shrinking minority coverage |
| Consent-eligible share of usage | Legal headroom | Contract terms decide enterprise flywheel |

Set launch gates as thresholds on slices, not averages: a quality floor on the highest-risk slice, a cost ceiling per successful task, a latency budget at p95, and a rollback trigger named in advance. Ship in shadow or canary first when the blast radius allows it, compare against the incumbent on the same traffic, and keep the gate evidence — dataset version, grader version, sample sizes — attached to the launch decision so a later regression can be attributed instead of debated.

Operating cadence: monitor retrieval recall, faithfulness, freshness lag and permission tests continuously; review unanswered-question clusters with content owners monthly; and re-run architecture ablations when corpus, embedding model or question mix changes materially. Knowledge products rot from the corpus inward, so freshness and gap analytics deserve the same meeting time as answer quality.

Decision checklist for this topic:

- Verify quality delta per data cycle — flywheel actually turning; enforce: held-out slices, never training data.
- Verify label precision by signal type — signal quality; enforce: audit acceptance labels regularly.
- Verify segment coverage balance — drift and bias; enforce: alert on shrinking minority coverage.
- Verify consent-eligible share of usage — legal headroom; enforce: contract terms decide enterprise flywheel.
- Confirm every subtopic above has a named owner, a metric and a failure mode with a detection signal.
- Record the decision, the evidence, the trade-off accepted and the trigger that would reopen it.

Red flags in reviews of this topic: claims without slice sizes or version pins; averages hiding a failing high-risk segment; cost quoted per token or per attempt instead of per successful outcome; autonomy promised beyond measured reliability; failure modes listed without detection signals or owners; and roadmaps that add complexity before error analysis identifies the dominant failure class. Any one of these should pause approval until evidence replaces assertion. Conversely, green flags are pre-registered thresholds, ablations that isolate each component's contribution, honest abstention or degradation behaviour, and rollback triggers named before launch.

## 9. Interview questions with model answers

Practice-style questions unless tagged otherwise; no company attribution. Answer with a decision, a number, a trade-off and a failure mode — then expect the follow-up.

**Q1. Is our data a moat?**

Model answer: Only if proprietary, relevant to the task, refreshed faster than rivals and legally usable for improvement. Test by asking what a competitor with the same model but without your data cannot match in 6 months.

Follow-up to expect: What weakens it? Weak labels, consent limits, distribution shift, public equivalents.

**Q2. Flywheel degrades a user segment. Mechanism and fix?**

Model answer: Acceptance bias and coverage imbalance: the model serves the majority better, harvests more majority data, and drifts. Balance sampling, segment eval gates and targeted labelling fix it.

Follow-up to expect: Detection? Per-segment quality delta per cycle, not aggregate.

### Rapid-fire follow-ups

**Q1. Design a flywheel for an AI support product.** A: Capture draft/edit/outcome, label by reopen and edit distance, human-review hard cases, refresh golden set weekly, ship retrieval/prompt/model fixes, measure acceptance and reopen deltas.

**Q2. Is your flywheel a moat?** A: Only if data is proprietary, consented, outcome-labelled and compounding faster than rivals; otherwise it is table stakes.

**Q3. Thumbs-down rate is 2%. Useful?** A: As a smoke alarm, not a label set; pair with edits, outcomes and sampled human review to avoid bias.

**Q4. Enterprise customer forbids training use.** A: Segment by consent, exclude from training, still allow their own private adaptation/evals; price accordingly.

**Q5. How do you prove the loop works?** A: Quality delta per iteration on a clean held-out set, label volume/cost, time from failure discovery to fix shipped.

## 10. Practice problems with solutions

**Problem 1.** 1M clicks at 60% label precision vs 50k verified at 97%. Prefer?

Solution: Verified set for training; clicks for ranking or filtering with caution.

**Problem 2.** Eval scores rise while user complaints rise. Suspect?

Solution: Eval contamination from harvested data or distribution narrowing. Decontaminate and refresh held-out sets.

**Problem 3.** Enterprise customer forbids training on their data. Flywheel impact?

Solution: Segment the flywheel: learn from consented segments, sell isolation as a feature, never blur the boundary.

## 11. Cheat sheet

- Capture context + output + user action + verified outcome, or the signal is weak.
- Edits and outcomes beat ratings; ratings beat clicks.
- Consent-segment data from day one; scrub PII; decontaminate evals.
- Refresh golden sets from recent production on a cadence.
- Moat test: proprietary, consented, outcome-labelled, measurably compounding.

## 12. Mastery check

You have mastered this lesson when you can, without notes: explain each subtopic separately (Signal design, Consent and rights, Curation and labelling, Feedback loops and bias, Moat mechanics, Cold start); write the formula above and say which term dominates at a stated operating point; redo the quantitative drill with different numbers; name the top three failure modes with a detection signal and containment action for each; state the launch gates you would enforce, including the slice and sample size behind each threshold; and defend the main trade-off against a sceptical follow-up. If any item feels shaky, redo the drill and the practice problems rather than re-reading — this material is learned by computing and deciding.

## Sources

- Anthropic, Demystifying Evals for AI Agents: [https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- Sculley et al., Hidden Technical Debt in Machine Learning Systems: [https://papers.nips.cc/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html](https://papers.nips.cc/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html)
- NIST, AI Risk Management Framework: [https://www.nist.gov/itl/ai-risk-management-framework](https://www.nist.gov/itl/ai-risk-management-framework)
