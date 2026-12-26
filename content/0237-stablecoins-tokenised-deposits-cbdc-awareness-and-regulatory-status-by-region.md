---
title: stablecoins/tokenised deposits/CBDC awareness and regulatory status by region
group: TRACK D — Fintech Domain and Regional Depth
order: 237
---
# stablecoins/tokenised deposits/CBDC awareness and regulatory status by region

## Definition

Stablecoins are crypto tokens designed to hold a stable value, usually pegged 1:1 to a fiat currency and backed by reserves of cash and short-term government securities held by the issuer. Tokenised deposits are commercial-bank deposits represented on a blockchain or distributed ledger, remaining liabilities of the issuing bank. Central bank digital currencies (CBDCs) are digital liabilities of the central bank itself, in retail form for the public or wholesale form for interbank settlement. The three look similar on a screen — a digital unit worth one dollar — but differ in whose promise stands behind it, which is the entire regulatory and risk question.

## Intuition

Money is a claim on an issuer, and these instruments change the issuer and the rail, not the need for trust. A stablecoin is a claim on a private issuer and its reserve management; a tokenised deposit is a claim on a regulated bank, like the deposit you already hold; a CBDC is a claim on the central bank, like cash. The technology promises 24x7 transfer, programmability, and settlement in minutes across borders. The product questions are redemption rights at par, reserve quality and transparency, what happens in issuer failure, and whether regulation in each market treats the instrument as e-money, a security, or something prohibited.

## Diagram

```text
Stablecoin -> private issuer reserves | tokenised deposit -> bank
  balance sheet | CBDC -> central bank balance sheet (claim differs)
```

## How it works / Formal theory

A fiat-backed stablecoin issuer takes dollars, mints tokens, invests reserves in Treasury bills and bank deposits, publishes attestations, and redeems at par for verified customers; secondary-market price holds near par through arbitrage. Risks concentrate in reserve composition, banking access, and run dynamics if holders doubt redemption. Tokenised deposits keep funds inside the banking system: the token moves on-ledger, the deposit liability transfers between banks or within one bank's books, and existing deposit insurance and prudential rules apply. Wholesale CBDC pilots focus on interbank and cross-border settlement with central-bank money finality; retail CBDCs raise design questions about holding limits, privacy, offline use, and disintermediating bank deposits. Regulatory status varies sharply by region and keeps evolving: some jurisdictions license stablecoin issuers with reserve and redemption rules (for example the EU's MiCA e-money token regime and Singapore's MAS stablecoin framework for single-currency stablecoins), others restrict or ban certain uses, and bank regulators generally treat tokenised deposits under existing deposit rules while scrutinising the technology risk.

```
Value claim:  stablecoin -> private issuer reserves
              tokenised deposit -> commercial bank balance sheet
              CBDC -> central bank balance sheet
Run risk rises as reserve liquidity/quality and redemption rights weaken.
```

## Worked example

Hypothetical: a cross-border payroll firm pays contractors in a corridor where bank transfers take 3 days and cost 4%. Paying in a regulated dollar stablecoin settles in minutes at low network cost, and contractors convert locally. The saving is real, but the firm now holds issuer risk between purchase and payout, contractors bear conversion spreads and local regulatory uncertainty, and finance must account for tokens, screen wallets for sanctions exposure, and prove redemption at par under stress. A tokenised-deposit or CBDC rail would keep claims inside regulated banking/central-bank money — preferable for treasury — but coverage is limited to participating banks and pilot corridors, so the firm chooses per corridor with eyes open.

## Comparisons & trade-offs

| Instrument | Issuer/claim | Regulation | Settlement | Main risk |
|---|---|---|---|---|
| Fiat stablecoin | Private issuer, reserves | Licensing emerging (MiCA, MAS frameworks) | 24x7, minutes | Reserve/run, banking access |
| Tokenised deposit | Commercial bank | Existing deposit/prudential rules | On-ledger, bank hours vary | Bank credit, interoperability |
| Wholesale CBDC | Central bank | Central-bank operated | Final, programmable | Limited availability |
| Retail CBDC | Central bank | Public policy design | Instant, possibly offline | Privacy, bank disintermediation |
| Correspondent banking | Bank chain | Mature | Hours-days | Cost, opacity, cut-offs |

## Failure modes & traps

- Treating all "dollar tokens" as equivalent; reserve quality and redemption rights differ enormously between issuers.
- Assuming peg stability in calm markets proves run resilience; attestations are snapshots, not guarantees.
- Ignoring sanctions/AML obligations because transfers are on-chain; wallet screening and travel-rule duties still apply.
- Building customer balances on an instrument that local regulation then restricts, forcing abrupt migration.
- Confusing tokenised deposits with stablecoins in customer disclosures — insurance and claim rights differ.
- Programmability features (freezing, blacklists) surprising users who expected cash-like bearer properties.

## Interview follow-ups

**Q: Stablecoin versus tokenised deposit — what is the core difference?**
A: The claim. A stablecoin is a claim on a private issuer's reserves; a tokenised deposit is a claim on a regulated bank, with deposit protections and prudential oversight. The rail technology can be identical.

**Q: Where do stablecoins genuinely beat existing rails today?**
A: 24x7 cross-border transfer in corridors with slow, expensive banking, and programmable settlement — provided issuer, reserve, and local regulatory risks are managed.

**Q: What would you diligence before building on a stablecoin?**
A: Reserve composition and attestations, redemption rights and timelines, licensing status per market, banking partners, freeze/blacklist policy, and wind-down behaviour.

**Q: Why are central banks cautious with retail CBDC?**
A: Bank-deposit flight in stress, privacy design, operational resilience at national scale, and unclear demand where instant payments already work well.

## Cheat sheet

- Same screen, different claim: private issuer vs commercial bank vs central bank.
- Stablecoin safety = reserve quality/liquidity + redemption at par + licensing.
- Tokenised deposits stay inside bank regulation and insurance frameworks.
- CBDC: wholesale = interbank finality; retail = public policy trade-offs.
- Regulation differs by region and evolves; verify status per market before building.
- AML/sanctions duties follow the value, whatever the rail.
