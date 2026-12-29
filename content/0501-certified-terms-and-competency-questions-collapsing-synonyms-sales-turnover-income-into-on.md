---
title: 'Certified terms and competency questions: collapsing synonyms (sales/turnover/income) into one owned definition agents may use — and refusing when no certified term matches'
group: Latest — Dec 2026 update
order: 501
---
# Certified terms and competency questions: collapsing synonyms (sales/turnover/income) into one owned definition agents may use — and refusing when no certified term matches

> L2. Context, memory & data products (2026)

## Definition

A certified term is a domain concept with exactly one owned, versioned definition that agents are allowed to use when answering or acting: a stable identifier (an IRI, not just a label), a preferred label, admitted synonyms, an explicit definition with inclusions and exclusions, an owner, a status (draft, certified, deprecated), and the competency questions it exists to answer. Competency questions (CQs) are the questions the system must be able to answer — "What was recognised revenue last quarter, by segment, excluding intercompany transfers?" — written before modelling, each converted into an executable test with fixture data and an expected answer. The seed framing is pillar 1 of Anurag Karuparti's five ontology pillars: name the domain things, collapse synonyms such as sales, turnover and income into one certified term, keep one name per concept, and reuse existing standards before minting new ones. Certification is a policy decision, not a modelling nicety: it says which definition is permitted to answer, and — equally important — that the agent must refuse or escalate when no certified term matches the question, instead of silently picking the nearest column.

> Evidence note: built from the public seed post paraphrased 2026-12-29 and primary W3C / ontology-engineering sources. Author claims are labelled unverified. Worked examples use hypothetical numbers, labelled as such, unless a source is named.

## Intuition

Agents can read your data; they cannot guess what your business means by it. Three systems calling three different quantities "sales" is not a data-quality bug an LLM can prompt its way around — it is an undecided product question. Which quantity may an executive answer cite? Who decided? What happens when the definition changes? A glossary page nobody enforces answers none of these. Certification turns meaning into a product surface: a registry users and agents query, a backlog ranked by decision value, an ambiguity experience (clarify, show both definitions, or refuse), and adoption metrics. Competency questions keep the registry honest and small: a term with no question it serves does not belong yet, and a question with no certified term is a visible gap rather than a hallucination waiting to happen. Start with one recurring decision and ten to twenty CQs, not an enterprise-wide big bang.

## How it works / Formal framework

- **One concept, one identifier, many labels.** SKOS gives the vocabulary layer: one `skos:prefLabel` per language, synonyms as `skos:altLabel`, broader/narrower relations, and mapping properties to external schemes. The IRI is identity; the label is display. Renaming a label must never change what the term denotes.
- **Definition with edges.** Every certified term states what counts, what is excluded, the grain, the time basis, and known near-miss terms it is *not*. "Revenue" that silently includes or excludes returns, taxes and intercompany transfers is three terms wearing one label.
- **Competency questions as acceptance tests.** Each CQ maps to a query or entailment test over fixture data with an expected answer, run in CI on every ontology change. A CQ is not itself a query; it is the requirement the query proves. Scope is exactly the set of CQs the release claims to answer.
- **Ownership and lifecycle.** A named owner approves certification, changes and deprecation. Status transitions (draft → certified → deprecated) are versioned releases with changelogs, never silent edits to a wiki page.
- **Refusal path as a feature.** When a question matches no certified term, or matches two with different definitions, the agent clarifies or refuses with the candidate definitions shown. Refusal rate, clarification rate and certified-answer share are product metrics, reviewed like accuracy.
- **Reuse before minting.** Check schema.org, Dublin Core and relevant industry vocabularies first; every minted term is a fork you maintain forever, and alignments to standards are part of the deliverable.

The quantitative spine is:

$$\text{certified-answer share}=\frac{\text{answers citing a certified term version}}{\text{all agent answers}}\qquad \text{scope}=\{\text{CQs with passing tests}\}$$

A term earns certification when its CQs pass, its owner signs, and its exclusions are written; coverage grows CQ by CQ, not by importing a thousand-term taxonomy.

## Diagram

```text
Business question
      |
      v
Competency question + fixture + expected answer
      |
      v
Certified term registry (IRI, owner, version, synonyms)
      |                         |
  match found               no / ambiguous match
      |                         |
      v                         v
Answer cites term version   Clarify or refuse, log the gap
```

## Worked example

Hypothetical worked example (illustrative only). A finance copilot keeps answering "sales" three ways: CRM bookings, ERP invoiced turnover, and warehouse-recognised income. The PM writes twelve CQs from real executive questions, then certifies one term, *RecognisedRevenue*, defined as revenue recognised under the accounting policy, net of returns, excluding intercompany transfers, at month grain; bookings and invoiced turnover become separate certified terms with their own owners, and "sales" becomes an altLabel that triggers clarification because it maps to all three. Each CQ becomes a fixture test: given a small synthetic ledger, the expected monthly figure is known, and CI fails if a definition change moves it. Hypothetical outcome after one quarter: certified-answer share rises from 41% to 87%, refusal-plus-clarification is 9% (mostly genuine ambiguity, now visible), and the remaining gap log becomes the next certification backlog, ranked by how often executives actually ask. The numbers are illustrative; the transferable part is that ambiguity moved from silent wrong answers into a measured product surface.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Certified-term registry + CQs | One owned meaning, testable scope, honest refusal | Governance effort; slower first answers | Agents answering consequential business questions |
| Glossary wiki page | Cheap, familiar | Unenforced; agents cannot cite a version; drift invisible | Human reference only, no agents |
| Semantic / metrics layer alone | Certified calculations at runtime | Fixes arithmetic, not entity or concept mismatch | Metric computation once concepts are settled |
| Let the LLM infer from schema | Zero upfront work | Picks plausible wrong columns; unauditable | Demos and low-stakes exploration |

This page builds on existing semantic-layer, text-to-SQL safety and governed-context lessons; its addition is the concept layer above metrics — who owns meaning, how scope is proven by competency questions, and why refusal is a designed outcome rather than a failure.

## Failure modes & traps

- Certifying the label instead of the concept, so "sales" is approved while its three meanings survive underneath.
- Writing CQs after modelling, as documentation, instead of as tests that can fail a release.
- No exclusions in the definition; every boundary dispute becomes an agent error.
- Treating refusal as a defect to eliminate, which trains the system back into guessing.
- Importing a huge external taxonomy with no CQs, owners or mappings — coverage theatre.
- Silent definition edits: same term, new meaning, no version bump, historical answers unexplainable.

## Interview follow-ups

**1. How do you decide which terms to certify first?**
Rank by decision value times question frequency times current disagreement. Start where executives ask often, systems disagree, and a wrong answer costs money or trust; ten to twenty CQs for one recurring decision beats a thousand unowned terms.

**2. Certified term versus certified metric — what is the difference?**
A term certifies meaning (what counts as revenue, at what grain, excluding what); a metric certifies a calculation over settled concepts. A precise metric over mismatched entities is still wrong, so concept certification comes first or alongside.

**3. What should the agent do when two certified terms match?**
Clarify with both definitions shown, or answer with the distinction made explicit — never pick silently. Log the ambiguity; repeated collisions mean the labels or altLabels need governance work.

**4. How do you measure whether certification is working?**
Certified-answer share, refusal and clarification rates with reasons, CQ test pass rate in CI, definition-change lead time, and wrong-definition incidents. Rising refusals early on usually mean hidden ambiguity becoming visible, which is progress.

**5. Who owns a term when finance and sales disagree?**
One accountable owner per term, with the disagreement recorded as separate terms if both meanings are legitimate. Shared ownership with no tie-breaker is how three meanings kept one label.

## Mastery check

- Define a certified term with IRI, preferred label, synonyms, inclusions, exclusions, owner and version.
- Write competency questions for one decision and convert each into a fixture test with an expected answer.
- Design the clarify-or-refuse experience and the metrics that prove it is working.
- Explain why a metrics layer cannot substitute for concept certification.

## Sources

- Anurag Karuparti, 2026-12-28, seed post: the 5 pillars that turn messy enterprise data into something AI agents can trust — https://lnkd.in/p/dJn2Z-2v (author framing; paraphrased, claims unverified)
- W3C, SKOS Simple Knowledge Organization System Reference, W3C Recommendation 18 August 2009 — https://www.w3.org/TR/skos-reference/
- Noy & McGuinness, Ontology Development 101 (Stanford): scope via competency questions, reuse, classes to instances — https://www.cin.ufpe.br/~in1116/aulas/ontology101.pdf
- W3C, OWL 2 Web Ontology Language Structural Specification, W3C Recommendation 11 December 2012 — https://www.w3.org/TR/owl-syntax/
