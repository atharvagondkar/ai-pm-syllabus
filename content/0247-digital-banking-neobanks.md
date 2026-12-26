---
title: Digital banking/neobanks
group: TRACK D — Fintech Domain and Regional Depth
order: 247
---
# Digital banking/neobanks

## Definition

Digital banking and neobanks deliver banking primarily through mobile and web channels without branch networks. Neobanks/challenger banks typically hold their own banking licence or operate under a partner bank's licence, offering accounts, cards, payments, and increasingly lending, savings, and investing in one app. Incumbent banks' digital arms pursue the same experience with existing licences and balance sheets. The business model rests on low cost-to-serve, interchange and subscription revenue, interest margin on deposits and lending, and cross-sell — against the hard economics of acquiring customers who may keep their salary and savings elsewhere.

## Intuition

A beautiful app wins downloads; primary-account status wins economics. The customer who receives salary, pays bills, and holds savings generates balances, interchange, and lending data; the customer with a travel-money side account generates costs. Neobank history is the struggle to convert the second into the first while funding compliance, support, and fraud operations that do not shrink just because branches do. Product strategy therefore obsesses over salary-account capture, everyday payment habits, and trust signals — deposit protection clarity, reliability, human support when money is stuck.

## Diagram

```text
Neobank: app + licence/partner bank -> deposits, cards, payments
Revenue/user vs servicing + fraud/credit + acquisition amortisation
```

## How it works / Formal theory

Revenue per active user decomposes as interchange on card spend, net interest margin on deposits lent or placed, subscription tiers, FX and payment fees, and lending/insurance distribution. Costs decompose as acquisition (marketing, incentives), onboarding/KYC, card issuing and processing, support, fraud and credit losses, compliance, and core-banking technology — increasingly rented from BaaS/core providers rather than built. Unit economics only work when primary-account share and balances rise faster than servicing cost per account.

```
Revenue per user = interchange + deposit margin + subscriptions + fees + lending share
Contribution     = revenue - servicing - fraud/credit losses - amortised acquisition
Primary-account rate = users receiving regular income / active users
```

Licence choice shapes everything: own licence brings deposit-taking, lending margin, and credibility, plus capital requirements and full regulatory burden; partner-bank models launch faster but share margin and inherit sponsor risk. Trust and safety operations — scam prevention, dispute handling, outage communication — are retention features, not back-office detail, because a single frozen-account story travels further than any feature launch.

## Worked example

Hypothetical: a neobank has 1 million registered users, 400,000 monthly active, and 80,000 receiving salary. Card spend averages $500 monthly per active user; at an assumed 1.5% interchange the bank earns $7.50 per active user before scheme/processing costs. Average balances are $1,200, earning an assumed 2% net margin, about $2 monthly. Subscriptions convert 5% at $8, adding $0.40 averaged. Total revenue near $9.90 per active user monthly against assumed servicing, support, fraud, and compliance costs of $7 — thin contribution that turns healthy only if salary-account share doubles balances and spend. Hence product investment in salary switching, bill-pay reliability, and savings automation outranks novelty features.

Partnership strategy shapes neobank trajectories as much as product. Card issuing processors, core-banking providers, KYC vendors, and sponsor banks each introduce dependency and margin share; negotiating portability and exit rights early preserves optionality as volumes grow. Distribution partnerships — employers for salary accounts, platforms for embedded accounts, telcos or retailers for acquisition — can lower customer-acquisition cost below paid marketing. International expansion multiplies licensing and localisation work, so successful neobanks typically deepen primary-account penetration at home before replicating abroad. The strategic question throughout is whether each partnership builds durable balances, spend, and trust, or merely rents growth that churns when incentives end.

## Comparisons & trade-offs

| Model | Strengths | Weaknesses | Watch metric |
|---|---|---|---|
| Licensed neobank | Full margin, deposit trust | Capital, regulatory burden | Primary-account rate, balances/user |
| Partner-bank (BaaS) | Fast launch, lower fixed cost | Margin share, sponsor dependency | Revenue share, sponsor health |
| Incumbent digital arm | Existing customers, balance sheet | Legacy tech, cannibalisation politics | Digital active rate, cost-to-serve |
| Niche/segment bank | Focused needs, community trust | Small addressable market | Retention within segment |
| Super-app finance | Distribution, frequent engagement | Complexity, regulatory perimeter | Finance attach rate |

## Failure modes & traps

- Vanity metrics: registered users and downloads celebrated while active and primary rates stagnate.
- Free-everything pricing that trains users to extract FX/interchange value while holding balances elsewhere.
- Support and dispute operations underfunded until frozen-account stories define the brand.
- Growth through weak onboarding that imports fraud, mule accounts, and later remediation.
- Lending launched for revenue before underwriting and collections capability exists.
- Sponsor-bank dependency discovered as existential only when the partner exits.

## Interview follow-ups

**Q: How does a neobank make money?**
A: Interchange, deposit margin, subscriptions, fees, and lending share — viable only with primary-account behaviour: salary in, everyday spend, growing balances. Quote revenue and cost per active user.

**Q: Own licence versus partner bank?**
A: Licence captures margin and trust at capital and compliance cost; partner model buys speed and lower fixed cost with margin share and sponsor risk. Scale and strategy decide.

**Q: What feature most increases primary-account conversion?**
A: Reliable salary capture and bill payment, instant notifications, savings automation, and trustworthy support — boring reliability beats novelty for money's home base.

**Q: Why do neobanks struggle with profitability?**
A: Acquisition cost, low balances per user, interchange dependence, and fixed compliance/support costs that do not scale down with app-only distribution.

## Cheat sheet

- Economics hinge on primary-account rate: salary, spend, balances per active user.
- Revenue: interchange + deposit margin + subscriptions + fees + lending share.
- Costs: acquisition, KYC, processing, support, fraud/credit, compliance, core tech.
- Licence = margin + burden; BaaS = speed + sponsor dependency.
- Trust operations (disputes, scams, outages) are retention features.
- Registered users are vanity; active/primary/balance metrics are truth.
