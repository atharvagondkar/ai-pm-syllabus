---
title: information architecture
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 21
---
# information architecture

> A2. Product sense, design and UX [P0/L2]

## Definition

Information architecture (IA) is how content and functionality are organised, labelled and navigated so users can find what they need and understand where they are. The term comes from Rosenfeld and Morville's *Information Architecture for the World Wide Web* (1998): organisation systems (how items are grouped), labelling systems (what things are called), navigation systems (how users move), and search systems. IA is the skeleton beneath visual design; a beautiful interface over a confusing structure still fails, because users cannot find the feature that exists.

For a PM, IA decisions are product decisions: what gets top-level prominence is a statement of strategy, and every added feature taxes findability of everything else.

## Intuition

A supermarket's IA is its aisle signs and layout: milk at the back, snacks at the checkout, "world foods" as a category. Shoppers succeed when the store's mental model matches theirs; they fail when an item is shelved by supplier logic instead of meal logic. Apps fail identically when navigation mirrors the org chart — "Cards", "Loans", "Wealth" as departments — instead of user jobs like "Pay", "Borrow", "Grow".

## How it works / Formal theory

Methods: **card sorting** (open: users group items and name groups; closed: users place items into given categories) reveals mental models; **tree testing** validates findability of a proposed hierarchy without visual design — give tasks, measure success rate, directness and time; **first-click testing** checks whether the first navigation choice is right, which strongly predicts eventual success. Analytics (search terms with zero results, navigation paths, feature discovery rates) show IA failure in production.

```text
Findability = f(label clarity, grouping match to mental model,
                depth vs breadth, search quality)
Rules of thumb: breadth beats depth for findability;
  top level ~4-7 items for primary nav (mobile often 4-5 tabs);
  labels in user language, tested, not internal jargon
```

Structure types: hierarchical (tree), sequential (wizard/checkout), matrix (faceted browse, e-commerce filters), and hub-and-spoke. Cross-linking, breadcrumbs, consistent placement and search as a safety net complete the system. IA must also handle growth: a structure that works for 20 features collapses at 200 unless grouping principles and governance (who may add a top-level item?) are explicit.

In fintech, IA carries trust and compliance load: statements, fees, grievance redressal and regulatory disclosures must be findable, not buried; burying them is both a dark pattern and a regulatory risk.

## Diagram

```text
[Top-level sections (strategy)]
  +-- [Grouped tasks / content]
  +-- [Labels in user language]
  +-- [Navigation + search]
  +-- [Findability tested]
```

## Worked example

Hypothetical: a banking app's features grew to 140; support tickets show "where is my statement?" and feature adoption is low. Card sorting with 24 customers produces groups named "My money", "Pay someone", "Borrow", "Help" — not the bank's department names. A proposed tree is tree-tested: task "download last month's statement" success rises from 41% (current structure) to 86% (new), median time from 52s to 18s (hypothetical). Navigation shrinks from 9 top-level items to 5, search gets synonym handling ("statement", "passbook", "history"), and rarely used features move under contextual entry points. Post-launch, statement-related tickets fall 57% and two buried features (auto-pay, tax reports) see adoption double without any feature change.

## Comparisons & trade-offs

| Approach | Strength | Weakness |
|---|---|---|
| Job-based IA ("Pay, Borrow, Grow") | Matches mental models, cross-sells naturally | Harder ownership across product silos |
| Org-chart IA (department tabs) | Clear internal ownership | Users must know your structure to succeed |
| Search-first IA | Scales to huge catalogues | Fails users who cannot name what they need |
| Flat/broad structure | Fewer clicks, scannable | Overwhelming if labels are weak |
| Deep hierarchy | Tidy, scales content volume | Buried features, lost users |

Trade-off: prominence is zero-sum. Every stakeholder's feature cannot be top-level; IA governance is prioritisation by another name.

## Failure modes & traps

- Org-chart navigation that exports internal structure to users.
- Jargon labels ("Value-added services", "Relationship summary") users cannot decode; test labels, do not debate them.
- Feature dumping: each release adds a menu item, none are ever removed or regrouped.
- Burying fees, statements, cancellation or grievance paths — trust and compliance damage.
- Designing IA in a workshop of employees who already know where everything is; card-sort and tree-test with real users.
- Search as an excuse for broken structure, with zero-result queries unmonitored.

## Interview follow-ups

**Q1: How would you improve findability in our app?** A: Audit analytics and support tickets for failed finding, card-sort with users to learn mental models, tree-test alternatives, fix labels and top-level grouping, and strengthen search synonyms. Measure task success before and after.

**Q2: How many top-level nav items?** A: As few as the jobs allow — typically 4–5 tabs on mobile, up to about 7 on desktop — because each addition taxes scanning and dilutes prominence. Test, do not recite a magic number.

**Q3: Stakeholder demands top-level placement. Response?** A: Show findability data and the zero-sum cost, offer contextual placement where the job arises, and agree the metric that would earn promotion.

**Q4: Card sort vs tree test?** A: Card sorting discovers how users group and label; tree testing validates whether a proposed hierarchy lets them find things. Sequence: sort, design, tree-test.

**Q5: IA for a product that will grow 10x in features?** A: Group by stable user jobs, set governance for new items, invest in search and cross-linking, and review analytics quarterly for dead ends.

## Cheat sheet

- IA = organisation + labelling + navigation + search (Rosenfeld & Morville).
- Group by user jobs, label in user language, govern top-level prominence.
- Card sort to discover, tree test to validate, analytics to monitor.
- Breadth over depth; search is a safety net, not a structure.
