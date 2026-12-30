---
title: 'AlphaEvolve-style discovery products: verifier-guided search as the product — evaluator moats, claims diligence and where discovery positioning breaks'
group: Latest — Dec 2026 update
order: 520
---
# AlphaEvolve-style discovery products: verifier-guided search as the product — evaluator moats, claims diligence and where discovery positioning breaks

> Discovery / optimisation products · AI PM

## Definition

A **discovery product** sells search over candidate solutions — programs, designs, schedules, molecules, configurations — where a machine-checkable **evaluator** (verifier) scores each candidate and an LLM-driven evolutionary loop proposes improved variants. DeepMind's AlphaEvolve is the reference system: an ensemble of Gemini models proposes code changes, automated evaluators score them, and an evolutionary algorithm keeps what works, reportedly finding improved algorithms and optimisations across mathematics and computing infrastructure. The PM definition that matters: the product is not the model and not the candidates; the product is the *loop* — proposer, evaluator, selection — and its value is bounded by the evaluator. Where a cheap, exact, hard-to-game evaluator exists, this loop can genuinely discover things humans missed. Where evaluation is slow, noisy, subjective, or gameable, the same loop produces confident garbage at scale. Positioning, pricing, and claims diligence all follow from that boundary. The engineering mechanics are taught in the AI Engineering syllabus (AlphaEvolve / FunSearch); this lesson is the product altitude.

> Evidence note: triggered by the seed study list (Simranjeet Singh, 2026-12-29, https://lnkd.in/p/dXXiGcvG) naming AlphaEvolve; copy flag — a near-identical list was posted earlier by Akshaya Panigrahi (2026-12-23), so the list is a circulating community list, opinion not curriculum. AlphaEvolve itself is documented in a DeepMind blog post (May 2025) and a white paper (arXiv:2506.13131, submitted 2025-06-16); it is a closed system, so its results are attestable from the paper but not directly reproducible by outsiders, and the white paper is not peer-reviewed. Treat headline discovery claims as vendor-reported until independently replicated. Hypothetical numbers are labelled.

## Intuition

Most AI products generate; discovery products *select*. The intuition to internalise is that the LLM is the least defensible part of the stack — proposers commoditise with each model generation — while the evaluator is the moat: the proprietary test suite, simulator, dataset, or scoring function that knows what "better" means in the customer's world, plus the archive of evaluated candidates that compounds. A discovery product without an evaluator advantage is a wrapper around someone else's model doing random search. The second intuition is about trust: customers cannot eyeball whether a discovered algorithm, schedule, or design is actually better the way they can eyeball a drafted email. They trust the evaluator's verdict and the provenance record. So the product surface is really an evidence surface: what was searched, what scored what, what the baseline was, and what would falsify the claim.

## How it works / Formal framework

- **The evaluator-first test (product selection).** Before building or buying, score the problem: (1) Is there an evaluator that is cheap relative to candidate value, fast enough for thousands of iterations, and exact or near-exact? (2) Is it hard to game — can the proposer exploit loopholes instead of improving the real objective? (3) Does the search space contain headroom — is the incumbent solution known-suboptimal? (4) Is a verified improvement worth much more than the search cost? Four yeses is a discovery product; a no on (1) or (2) is a research project wearing product clothes. Classic fits: code optimisation against tests/benchmarks, scheduling against a simulator, chip/layout or kernel tuning against measured performance, algorithm search against a formal objective. Classic misfits: brand copy, strategy documents, anything whose quality is taste.
- **Moat accounting.** Rank the assets: evaluator quality and coverage, proprietary evaluation data, candidate archive (every scored attempt is training/selection signal), integration into the customer's verification workflow, and only lastly proposer quality. Roadmap implication: invest in evaluator coverage and anti-gaming before proposer upgrades; a better model on a leaky evaluator discovers exploits faster.
- **Claims diligence — reading a vendor "discovery" result.** Ask, in order: What exactly was the evaluator, and who wrote it? What was the baseline — state of the art, or a strawman? How much compute/search budget, and what does the improvement cost to reproduce? Is the result verified independently, or only inside the vendor's harness? Does the improvement generalise outside the benchmark (held-out instances, real workloads)? AlphaEvolve's own reporting is the worked example of the genre: specific, checkable claims in mathematics and systems, inside a closed system — credible as reported results, not as a product a customer can run. Apply the same ladder to any vendor, including your own marketing.
- **Pricing follows verified value, not tokens.** Discovery value is lumpy: one verified improvement can be worth a year of fees, and a thousand failed candidates are worth nothing except information. Pricing shapes that fit: platform fee plus success fee on verified improvement, per-search-campaign pricing with a compute budget, or outcome licensing of discovered artefacts. Per-token pricing misaligns everything — it charges for the waste the loop is designed to produce. The contract needs the evaluator definition, baseline, and verification protocol written down; that document *is* the product spec.
- **Human roles move to evaluator design and adjudication.** Domain experts stop hand-crafting solutions and start specifying objectives, constraints, and test coverage, then adjudicating borderline or surprising candidates. Product surface: evaluator authoring tools, constraint management, candidate provenance and diff views, and an audit trail a sceptical customer (or regulator) can replay.
- **Failure economics.** Search cost is certain; discovery is probabilistic. Sell and plan in portfolios: many campaigns, expected hit rate, budget caps with stopping rules, and kill criteria agreed in advance. A discovery roadmap that promises a specific breakthrough by a date is mis-sold; one that promises a searched space, a verified best-so-far, and an evidence pack is honest.

$$ \text{expected value of a campaign} = P(\text{verified improvement}) \times V(\text{improvement}) - C(\text{search}) - C(\text{verification}) $$

$$ \text{evaluator leverage} = \frac{\text{value of a correct selection}}{\text{cost per evaluation}} \qquad \text{search is viable only while leverage} \gg 1 $$

## Diagram

```text
Customer problem
  |
  v
Evaluator-first test: cheap? exact? hard to game? headroom?
  |--- no ---> not a discovery product (research / assistive AI)
  v yes
Proposer (LLM) -> candidates -> Evaluator (tests / simulator / scorer)
  ^                                    |
  |                                    v
  +---- selection + archive <---- verified scores + provenance
  |
  v
Evidence pack: baseline, search budget, best candidate,
held-out verification, falsification conditions
  |
  v
Pricing on verified improvement, not tokens
Moat = evaluator + evaluation data + archive, not the proposer
```

## Worked example

Hypothetical worked example (illustrative numbers only): a vendor pitches a discovery product for warehouse slotting optimisation, claiming "AI-discovered layouts, 18% faster picking". Diligence: the evaluator is the vendor's own simulator, tuned on the same order history used to report the gain; the baseline is the customer's current layout with no conventional optimisation applied; no held-out period was tested. The PM response is not rejection, it is re-specification: baseline becomes a competent heuristic optimiser, evaluation moves to a held-out quarter of orders plus a live A/B in one aisle, the simulator's assumptions (picker travel, congestion) get customer sign-off, and pricing shifts from per-seat to a campaign fee plus a success fee on verified pick-rate improvement. Under the re-specified contract the honest claim shrinks — say a verified 6% on held-out data — but it becomes a claim the customer can bank, renew on, and expand. Contrast a second pitch, brand-voice "discovery" with a vibe-scored evaluator: no exact evaluator exists, so it is repositioned as assistive generation with human selection, priced per seat. Same underlying loop, opposite product — the evaluator decided.

## Failure modes

- **Evaluator gaming:** the proposer finds loopholes — overfitting the benchmark, exploiting simulator bugs — and "discoveries" collapse on contact with reality.
- **Strawman baselines:** improvement measured against an unoptimised incumbent instead of the best conventional method.
- **Closed-system claims sold as product:** reported research results (AlphaEvolve included) marketed as if customers can run the system.
- **Token pricing for search:** charging for candidate volume instead of verified value; incentives point at waste.
- **Breakthrough-by-date roadmaps:** promising a specific discovery on a schedule when only search effort and evidence are controllable.
- **Taste problems in discovery clothing:** subjective quality forced through a proxy scorer, producing optimised mediocrity.
- **No provenance:** candidates without search history, scores, or falsification conditions; the first sceptical customer ends the deal.
- **Evaluator neglect:** roadmap spent on proposer upgrades while evaluator coverage — the actual moat — stagnates.

## Decision table

| Situation | Positioning | Pricing | Proof required |
|---|---|---|---|
| Cheap exact evaluator, known headroom | Discovery product | Campaign + success fee on verified gain | Baseline vs best conventional method, held-out verification |
| Evaluator exists but gameable | Discovery with anti-gaming roadmap | Platform fee, success fee after hardening | Exploit audit, held-out / live verification |
| Slow or expensive evaluation | Assisted search, human-in-loop | Per campaign with compute budget | Expected-value maths per campaign |
| Subjective quality (taste) | Assistive generation, not discovery | Per seat | Human preference studies, not scorer claims |
| Vendor research result, closed system | Evidence of possibility, not a product | n/a — diligence input | Independent replication or checkable artefacts |

## Sources

- Seed trigger only: Simranjeet Singh, 2026-12-29, https://lnkd.in/p/dXXiGcvG — study list naming AlphaEvolve; opinion, not curriculum. Copy flag: near-identical earlier list by Akshaya Panigrahi, 2026-12-23, https://www.linkedin.com/posts/aiwithakshaya_aiengineering-llm-aiagents-activity-7541491533888540673-AlWr .
- Primary: DeepMind, "AlphaEvolve: a Gemini-powered coding agent for designing advanced algorithms", https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms — vendor-reported results; closed system.
- Primary (white paper, not peer-reviewed): AlphaEvolve paper, arXiv:2506.13131, submitted 2025-06-16, https://arxiv.org/abs/2506.13131 — evolutionary coding agent with automated evaluators; results attestable from the paper, not directly reproducible externally.
