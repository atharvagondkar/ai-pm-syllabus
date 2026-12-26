---
title: citations and groundedness
group: TRACK B — AI Product Management (core to frontier)
order: 135
---
# Citations and groundedness

## Definition

Groundedness is the degree to which a model's answer is supported by the evidence provided to it — retrieved passages, tool results, user-supplied documents — rather than by training memory or invention. Citations are the visible mechanism: markers linking claims in the answer to specific sources, ideally at claim or sentence level with links to the exact passage. Together they convert an answer from "trust me" into "check me", which in finance, legal, medical, and enterprise contexts is the difference between a usable product and a liability.

## Intuition

A research report with footnotes can be verified, challenged, and corrected at the exact point of disagreement. The same report without footnotes is an opinion, however confident. Citations do not make claims true — the source might be wrong or misread — but they make errors findable, and findable errors are fixable errors.

## How it works

Design choices: citation granularity (per answer, per paragraph, per claim), format (numbered references, inline links, quoted spans), and behaviour when evidence is insufficient — the grounded answer to "not in the sources" must be an explicit abstention, not a quiet fall-back to memory. Generation should be constrained to the evidence: instruct the model to answer only from provided passages, cite each factual claim, and flag conflicts between sources rather than blending them.

Verification can be automated. Citation accuracy checks whether cited passages actually support the claims attached to them — via entailment models or LLM judges sampling production answers. Faithfulness metrics in RAG evaluation decompose answers into claims and score the fraction supported by context. Hallucinated citations — references to sources that do not exist or do not say that — are a distinct failure class needing its own detection, especially when the model generates citation-like text from memory.

```
grounded answer pipeline:
retrieve -> generate with claim-level citations -> verify citations support claims
        -> if unsupported: revise, caveat, or abstain -> render sources for user
metrics: faithfulness (supported claims / total claims), citation precision/recall,
         abstention correctness, user click-through to sources
```

UX matters as much as metrics. Citations should open the exact passage, highlighted, with source title, date, and owner visible — authority cues users need to judge. Over-citing every clause makes answers unreadable; under-citing makes them unverifiable. In high-stakes flows, show quoted evidence beside the claim; in casual flows, compact reference markers suffice. Also design for source quality: citing a superseded policy perfectly is still a wrong answer, so groundedness sits on top of ingestion freshness and authority.

## Diagram

```text
        [Retrieved passages cited]
            |
            v
        [Model answers from sources]
            |
            v
        [Claims mapped to citations]
            |
            v
        [Groundedness checked]
            |
            v
        [Unsupported claim removed/flagged]
```

## Worked example

Hypothetical: a compliance assistant answers regulatory questions. Version 1 cites documents at answer level; audit of 200 answers finds 11% contain at least one claim unsupported by the cited document, and 3% cite a superseded version. Version 2 requires claim-level citations with quoted spans, abstention when evidence is absent, and automated citation verification sampling 10% of production answers with alerts. Unsupported-claim rate falls to 2.5%, abstentions rise appropriately on out-of-scope questions, and auditors can verify an answer in under a minute. Hypothetical numbers; auditability is the product requirement driving design.

Citation design also shapes user behaviour over time. When users learn that claims link to checkable passages, they verify selectively and trust appropriately; when citations are decorative, they learn to ignore them and trust collapses at the first visible error. Measure citation click-through, verification time in audit workflows, and correction reports per thousand answers. In feedback design, let users flag a specific claim and its citation together — that pair is the most actionable training and evaluation signal a grounded system can collect, far richer than a thumbs-down on the whole answer.

## Comparisons & trade-offs

| Approach | Strength | Weakness | Use when |
|---|---|---|---|
| No citations | Clean UX | Unverifiable, untrusted | Creative, low-stakes drafting |
| Answer-level sources | Simple | Claims not traceable | Casual knowledge features |
| Claim-level citations | Auditable, correctable | Verbose, generation burden | Finance, legal, enterprise |
| Quote-then-answer | Strongest grounding | Long, rigid | High-stakes verification |

## Failure modes & traps

- Decorative citations: real sources attached to claims they do not support.
- Hallucinated references generated from memory in citation format.
- Grounded in stale or unauthorised sources — perfectly cited, wrong answer.
- No abstention path, so missing evidence becomes invented evidence.
- Citation UX that dumps users at a document homepage instead of the passage.
- Measuring citation presence instead of citation correctness.

## Interview follow-ups

**Q1. What is groundedness?** The fraction of answer claims supported by provided evidence; citations make that support inspectable per claim.

**Q2. How do you enforce it?** Retrieve well, constrain generation to evidence with claim-level citations, verify citations automatically, and abstain when evidence is absent.

**Q3. Citations present but wrong — how detected?** Entailment/judge checks that cited passages support attached claims, sampled in production with alerting.

**Q4. How much citation is enough?** Matched to stakes: claim-level with quotes for regulated answers, compact references for casual ones.

**Q5. Grounded but still wrong — how?** Stale, unauthorised, or low-authority sources; groundedness depends on ingestion freshness and source selection.

## Cheat sheet

- Groundedness = supported claims ÷ total claims.
- Claim-level citations with passage links for high-stakes answers.
- Abstain explicitly when evidence is absent.
- Verify citations support claims; presence is not correctness.
- Show source title, date, owner — authority cues for users.
