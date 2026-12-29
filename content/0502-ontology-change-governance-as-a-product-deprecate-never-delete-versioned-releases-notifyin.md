---
title: 'Ontology change governance as a product: deprecate-never-delete, versioned releases, notifying agents and consumers, and breaking-change policy'
group: Latest — Dec 2026 update
order: 502
---
# Ontology change governance as a product: deprecate-never-delete, versioned releases, notifying agents and consumers, and breaking-change policy

> L4. AI economics, strategy & governance (2026)

## Definition

Ontology change governance is the product discipline that lets shared meaning evolve without breaking the agents, dashboards and decisions built on it. Its core contract, pillar 5 of Anurag Karuparti's five pillars, is: change request → owner review → validation tests → versioned release; deprecate, never delete; notify consumers, including agents; and treat breaking changes and unowned terms as defects. A deprecated term keeps its identifier forever, is marked deprecated (for example `owl:deprecated`), points to its replacement or states that none exists, and remains resolvable so historical answers stay explainable. Versioning follows semantic-versioning logic: a meaning change or removal of permitted use is a major release, an additive term or synonym is minor, and a wording clarification that changes no referents is a patch. If the set of things a term denotes changes, that is a new term with a new identifier, not an edit to the old one.

> Evidence note: built from the public seed post paraphrased 2026-12-29 and primary W3C / ontology-engineering sources. Author claims are labelled unverified. Worked examples use hypothetical numbers, labelled as such, unless a source is named.

## Intuition

An ontology is an API whose payload is meaning. Deleting a term is like deleting a published API field that forty clients still call — except the clients are agents that will not file a ticket; they will improvise a replacement and answer confidently with the wrong concept. Governance is therefore a consumer contract, not paperwork: consumers pin a version, producers announce changes with migration windows, and every release says what changed, who is affected, what to do, and by when. The PM's job is to make the safe path the easy path — a registry agents actually query, deprecation notices machines can consume, usage telemetry showing who still depends on a term, and a backlog where unowned terms are visibly risky. Without this, the ontology quietly becomes the raw-tables problem one level up: shared, but untrustworthy.

## How it works / Formal framework

- **Change request with impact analysis.** Every proposal names the term, the change type (add, clarify, split, merge, deprecate), affected competency questions, and known consumers from usage telemetry. Owner review is a product decision with a decision log, not a modelling preference.
- **Tests before release.** Validation shapes, reasoner consistency and competency-question fixture tests run in CI on the proposed version. A release that breaks a CQ test is a breaking change whether or not anyone intended it.
- **Deprecate-never-delete.** The identifier persists, status flips to deprecated, a replacement pointer or explicit no-replacement note is attached, and the old definition stays readable. Deletion destroys provenance: last quarter's answer cited that term version, and auditors will ask what it meant.
- **Notify agents, not just humans.** Deprecation events are published to a registry or event stream agents subscribe to, with old term, replacement, effective date and migration guidance. Agents pinned to the old version keep working during the window and surface a warning; unpinned agents get the new version deliberately, not by accident.
- **Version pinning and migration windows.** Consumers declare the ontology version they were evaluated against. Major releases carry a migration window sized by consumer count and criticality; usage telemetry, not hope, decides when the window can close.
- **Ownership hygiene.** Every term has an owner and a review cadence. Orphan terms — no owner, no competency question, no consumers — are candidates for deprecation, and their count is a governance health metric.

The quantitative spine is:

$$\text{breaking risk}=\text{consumers on old version}\times\text{meaning delta}\qquad \text{window closes}\iff \text{old-version usage}\to 0$$

Governance succeeds when meaning delta is explicit, consumer count is measured, and no release surprises a pinned consumer.

## Diagram

```text
Change request
      |
      v
Owner review + impact analysis (consumers, CQs)
      |
      v
CI: SHACL shapes + reasoner + CQ fixture tests
      |
      v
Versioned release (major / minor / patch)
      |
      +--> Notify agents + dashboards (replacement, date)
      +--> Deprecated term stays resolvable forever
      +--> Telemetry watches old-version usage to zero
```

## Worked example

Hypothetical worked example (illustrative only). A retailer splits the certified term *Customer* into *AccountHolder* and *Shopper* after discovering agents conflate billing identity with browsing identity. Forty agents and twelve dashboards cite *Customer*. The PM ships it as a major release: *Customer* is deprecated with pointers to both replacements and a note that no exact equivalent exists, so consumers must choose; a ninety-day migration window opens; deprecation events go to the agent registry; telemetry tracks citations of the old term weekly. Hypothetical trajectory: old-version usage falls from 100% to 18% by day sixty, the long tail is three agents whose owners had left — reassigned from the orphan list — and the window closes at day ninety with two stragglers pinned and warned rather than broken. Historical answers citing *Customer* v4 remain explainable because the deprecated definition never disappeared. Numbers are illustrative; the transferable mechanics are replacement honesty, machine-readable notice, and telemetry-gated closure.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Deprecate-never-delete + notify + pin | Historical answers explainable; consumers migrate safely | Registry and telemetry to build and run | Shared semantics with many agent consumers |
| Edit definitions in place | Fast, no migration work | Silent meaning drift; past answers unexplainable | Single-team prototype with no consumers |
| Delete and replace | Clean model on paper | Breaks every citation and pinned consumer at once | Never for published terms |
| Freeze the ontology | Zero breaking changes | Meaning rots as the business changes; shadow vocabularies appear | Short-lived, truly stable domains only |

This page builds on existing API-versioning, schema-evolution and agent-lifecycle lessons; its addition is the semantics-specific delta — meaning changes, replacement honesty, and notifying agents as first-class consumers.

## Failure modes & traps

- Deleting or redefining a term in place, so the same identifier means two things across time.
- Marking a term deprecated with no replacement pointer and no migration guidance; consumers improvise.
- Notifying humans by email while agents, the actual consumers, learn nothing.
- No version pinning, so every agent silently upgrades on release day and evals become unrepeatable.
- Closing the migration window by calendar while telemetry shows live consumers still on the old version.
- Unowned terms accumulating until nobody can approve a change and the model freezes by neglect.

## Interview follow-ups

**1. Why never delete a term?**
Identifiers are cited by answers, dashboards and audits. Deletion breaks resolution and provenance; deprecation preserves history while steering new use to the replacement.

**2. What counts as a breaking change in an ontology?**
Any change to what a term denotes, its permitted relationships or cardinality, or removal of a synonym agents rely on. Additions are minor; wording that changes no referents is a patch. When in doubt, the CQ tests decide.

**3. How do agents consume a deprecation notice?**
Through the registry or event stream: old identifier, replacement or none, effective date, migration guidance. Pinned agents warn and keep working during the window; owners get a task with telemetry showing their usage.

**4. A term splits into two with no exact replacement. How do you communicate that?**
Say so explicitly. A false exact-replacement pointer is worse than none, because consumers migrate confidently to a wrong meaning. Provide a decision guide and examples for choosing between the successors.

**5. How do you keep governance from becoming a bottleneck?**
Tier the process: patches and additive minors flow through lightweight review and CI; majors get impact analysis and windows. Measure change lead time and orphan-term count, and staff ownership like any other product surface.

## Mastery check

- Write a deprecation notice with replacement honesty, effective date, affected consumers and migration guidance.
- Classify ontology changes as major, minor or patch and defend each with competency-question tests.
- Design version pinning and a telemetry-gated migration window for agent consumers.
- Explain why deleting a published term breaks provenance even if no current consumer uses it.

## Sources

- Anurag Karuparti, 2026-12-28, seed post: the 5 pillars that turn messy enterprise data into something AI agents can trust — https://lnkd.in/p/dJn2Z-2v (author framing; paraphrased, claims unverified)
- W3C, OWL 2 Web Ontology Language Structural Specification (ontology IRI vs version IRI, deprecation), W3C Recommendation 11 December 2012 — https://www.w3.org/TR/owl-syntax/
- W3C, SKOS Simple Knowledge Organization System Reference, W3C Recommendation 18 August 2009 — https://www.w3.org/TR/skos-reference/
- Noy & McGuinness, Ontology Development 101 (Stanford) — https://www.cin.ufpe.br/~in1116/aulas/ontology101.pdf
