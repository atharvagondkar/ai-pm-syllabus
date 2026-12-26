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

## Visual diagram

<svg viewBox="0 0 720 170" width="100%" height="auto" role="img" aria-label="information architecture diagram" style="max-width:720px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="77" y="76" text-anchor="middle" fill="currentColor" font-size="14">Content</text>
<text x="77" y="96" text-anchor="middle" fill="currentColor" font-size="14">inventory</text>
<line x1="137" y1="81" x2="159" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="162" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="218" y="76" text-anchor="middle" fill="currentColor" font-size="14">Group</text>
<text x="218" y="96" text-anchor="middle" fill="currentColor" font-size="14">by user mental model</text>
<line x1="278" y1="81" x2="300" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="303" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="360" y="76" text-anchor="middle" fill="currentColor" font-size="14">Label</text>
<text x="360" y="96" text-anchor="middle" fill="currentColor" font-size="14">in user language</text>
<line x1="420" y1="81" x2="442" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="445" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="502" y="76" text-anchor="middle" fill="currentColor" font-size="14">Navigate</text>
<text x="502" y="96" text-anchor="middle" fill="currentColor" font-size="14">findability</text>
<line x1="561" y1="81" x2="583" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="586" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="643" y="76" text-anchor="middle" fill="currentColor" font-size="14">Test</text>
<text x="643" y="96" text-anchor="middle" fill="currentColor" font-size="14">tree/card sort</text>
</svg>

*Figure: information architecture — flow from left to right; each stage feeds evidence into the next.*

## Expert deep dive

Information architecture (IA) is how content and functions are organised, labelled and navigated so users can find and understand them. It is invisible when right and blamed on users when wrong. Core methods: content inventory (what exists), card sorting (how users group it), tree testing (can users find items in a proposed hierarchy without visual design helping), and labelling in the user's vocabulary — merchants think payouts and settlements, not disbursement ledger entries. IA decisions include hierarchy depth vs breadth, faceted classification vs single tree, search vs browse balance, and where cross-cutting items (statements, disputes, settings) live.

Finance products accumulate IA debt as features bolt on: twelve menu items, three places to see transactions, settings split between profile and business tabs. Symptoms are measurable — search usage for navigational queries, support tickets asking where things are, low feature discovery despite demand. The fix is rarely a visual redesign; it is re-grouping around user tasks (get paid, pay out, reconcile, borrow, prove compliance) rather than internal org structure (the Conway's-law menu).

For AI assistants, IA becomes capability architecture: what the assistant can do, how users discover it, and how answers cite sources. An assistant that can do everything but reveals nothing has the same findability failure as a buried menu item.

## Second worked example (numerical)

Tree-test arithmetic (hypothetical): 80 participants asked to find 'download last month's settlement report'. Success 46/80 = 57.5%, directness (no backtracking) 40%. After regrouping under Reports with user-language labels, success 71/80 = 88.8%. Support tickets on this topic were 900/month at ₹220 handling cost = ₹1.98 lakh/month; if findability improvement halves tickets, saving ~₹99,000/month. IA work pays in support deflection and feature adoption, both measurable before any visual redesign: $$\text{saving} = \text{tickets} \times \text{cost/ticket} \times \text{deflection rate}$$.

## PM metrics and decisions

**Metrics and decisions:** tree-test success/directness, search-vs-browse ratio, navigational support tickets, feature discovery rate. Decision: test IA with tree tests before visual design; label with user language from interviews and search logs.

## Practice questions with solutions

**P1. Users cannot find a feature you shipped. First checks?**

Solution: Search logs, tree test the current hierarchy, check labelling against user vocabulary — before concluding users do not want it.

**P2. Card sort results conflict with your org structure. Who wins?**

Solution: Users' mental model wins for navigation; org structure is an internal concern. Map ownership behind the scenes.

**P3. How deep should navigation go?**

Solution: As shallow as comprehension allows; breadth with clear labels beats deep nesting. Validate with tree testing, not opinion.

## Advanced nuance and decision checklist

Advanced nuance: search logs are IA evidence — navigational queries reveal labels users expect and items they cannot find. Faceted organisation beats deep trees for large catalogues (transactions filterable by date, status, method) because users approach with different attributes. IA must survive growth: define where new features go by user task, with an owner who can say no to menu sprawl. Checklist: content inventory current, card-sort/tree-test evidence, labels in user language, search-log review cadence, feature-placement rules by task. Re-test after major launches; IA decays one bolted-on feature at a time.

## Worked decision scenario

Scenario: merchants cannot find tax reports; search logs show queries for GST report while the menu says Compliance Documents. Rename to user language, regroup under Reports, tree-test the new structure before building. Findability success jumps in testing; support tickets fall after release. IA fixes are often labelling fixes — cheap, measurable, unglamorous, valuable.

Deeper cut — IA for data-dense finance products: transactions, settlements, disputes and statements are related but distinct objects; users approach by question (did I get paid, why was this deducted, where is my tax document) rather than object type. Task-based grouping with cross-links beats object-based menus. Global search with filters by amount, date, counterparty and status becomes primary navigation at volume, so search quality — typo tolerance, reference-ID lookup, UTR search — is IA investment. Breadcrumbs and persistent context matter when users drill from settlement batch to individual transactions and back. Test IA with realistic tasks and real data volumes; a hierarchy that works with twelve items collapses with twelve thousand.

## Cheat sheet

- IA = organisation + labelling + navigation + search (Rosenfeld & Morville).
- Group by user jobs, label in user language, govern top-level prominence.
- Card sort to discover, tree test to validate, analytics to monitor.
- Breadth over depth; search is a safety net, not a structure.

## Sources

- [Nielsen Norman Group — information architecture research](https://www.nngroup.com/)
- [Information Architecture Institute — IA resources](https://www.iainstitute.org/)
- [GOV.UK — content design and IA guidance](https://www.gov.uk/guidance/content-design)
