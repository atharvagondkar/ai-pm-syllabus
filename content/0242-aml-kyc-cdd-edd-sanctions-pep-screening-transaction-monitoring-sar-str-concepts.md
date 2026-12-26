---
title: AML/KYC (CDD/EDD, sanctions/PEP screening, transaction monitoring, SAR/STR concepts)
group: TRACK D — Fintech Domain and Regional Depth
order: 242
---
# AML/KYC (CDD/EDD, sanctions/PEP screening, transaction monitoring, SAR/STR concepts)

## Definition

AML (anti-money-laundering) and KYC (know your customer) are the controls that prevent financial services being used to launder criminal proceeds or finance terrorism. KYC/CDD (customer due diligence) verifies identity and understands the customer's expected activity; EDD (enhanced due diligence) applies deeper scrutiny to higher-risk customers. Sanctions and PEP (politically exposed person) screening checks customers and transactions against watchlists. Transaction monitoring detects suspicious patterns in account activity. SAR/STR (suspicious activity/transaction reports) are the confidential filings made to the financial intelligence unit when suspicion cannot be dispelled.

## Intuition

Money laundering moves through placement (dirty money enters the system), layering (obscuring its origin through transactions), and integration (re-entering the economy as apparently clean funds). Controls map to those stages: onboarding checks who is placing money, monitoring watches layering behaviour, and reporting hands intelligence to authorities. The product tension is friction versus risk: every additional document request loses legitimate customers, while every gap invites criminals who specifically probe for the weakest onboarding in the market. Risk-based design — light checks for low-risk, deep checks where signals demand — is the only sustainable answer.

## Diagram

```text
Onboard: KYC/CDD-EDD + sanctions/PEP screening -> risk rating
Ongoing: transaction monitoring -> alerts -> investigate -> SAR/STR
```

## How it works / Formal theory

CDD collects and verifies identity (document checks, liveness, database verification), beneficial ownership for businesses (typically owners above a threshold such as 25%), purpose of account, and expected activity profile. Risk rating combines customer type, geography, product, and channel to set review frequency and monitoring intensity. Screening runs at onboarding and continuously as lists update — sanctions lists (OFAC, UN, EU, local), PEP databases, adverse media — with fuzzy name matching tuned between missing true matches and drowning analysts in false positives. Transaction monitoring scenarios detect structuring (splitting transactions below reporting thresholds), rapid movement of funds, dormant-account activation, high-risk geography flows, and activity inconsistent with profile; alerts are investigated and either closed with rationale or escalated to SAR/STR filing within regulatory deadlines. Tipping off the customer about a report is prohibited. Record retention typically runs five years or more after relationship end.

```
Alert precision = true suspicious cases / total alerts investigated
False-positive burden = analyst hours per confirmed case
Risk rating = f(customer, geography, product, channel, behaviour)
```

## Worked example

Hypothetical: a digital bank onboards 50,000 customers monthly with automated identity verification passing 92% straight through; the rest need document review or fail. Screening generates name-match alerts on 1.5% of onboardings, of which analysts confirm 2% as true matches requiring action — precision work (better matching, date-of-birth and nationality disambiguation) matters more than analyst headcount. In monitoring, a structuring scenario fires 3,000 alerts monthly with 1% becoming SARs; tuning thresholds and adding profile context cuts alerts 40% while SAR count holds, freeing analysts for complex layering investigations. The metrics that matter are detection quality and investigation timeliness, not alert volume.

Quality assurance and governance close the loop on AML operations. Independent testing samples closed alerts and filed reports to measure decision consistency; scenario governance reviews whether monitoring rules still match current typologies and the firm's risk assessment; and management information tracks alert ageing, backlog, SAR timeliness, and training completion for the board and regulators. Technology change — new screening vendors, AI-assisted investigation, data migrations — requires validation that detection coverage did not silently degrade, typically through parallel running and back-testing against known cases. The firms that pass regulatory examinations treat AML as a measured control system with owners, metrics, and evidence, rather than a team of analysts and a vendor contract.

## Comparisons & trade-offs

| Control | When | Catches | Cost/friction |
|---|---|---|---|
| CDD/KYC | Onboarding | Anonymous/fake identity, unknown ownership | Document friction, drop-off |
| EDD | High-risk customers | PEP corruption risk, complex structures | Slow, intrusive, expensive |
| Sanctions/PEP screening | Onboarding + continuous + payments | Listed persons/entities | False-positive investigations |
| Transaction monitoring | Ongoing | Layering, structuring, mule activity | Alert volume, analyst cost |
| SAR/STR filing | On suspicion | Feeds law-enforcement intelligence | Confidential, deadline-bound |
| Periodic review | Risk-based cycle | Changed circumstances | Customer re-contact burden |

## Failure modes & traps

- Onboarding growth targets overriding CDD quality; remediation programmes years later cost multiples.
- Screening tuned so loosely that analysts rubber-stamp alerts, missing true sanctions matches in the noise.
- Monitoring scenarios never tuned after launch, generating alert floods with near-zero SAR conversion.
- Beneficial ownership taken on trust for layered corporate structures.
- Tipping off customers during investigations or account exits, a criminal offence in many regimes.
- Exiting whole customer categories (de-risking) without individual assessment, pushing activity to less visible channels and harming legitimate users.

## Interview follow-ups

**Q: How do you balance onboarding conversion against AML risk?**
A: Risk-based tiering: automated verification and low limits for low-risk profiles, step-up checks as limits and risk signals grow, and measured drop-off by step so friction is spent where risk actually is.

**Q: Alert volumes are overwhelming analysts. What do you fix first?**
A: Scenario tuning and data quality — thresholds, profile context, duplicate suppression, better screening match logic — measuring SAR conversion and missed-case sampling before adding headcount.

**Q: What makes a good SAR?**
A: Clear narrative of who, what, when, why it is suspicious, amounts and instruments, and supporting documents — filed on time, without tipping off. Quality over defensive volume.

**Q: Why screen continuously, not just at onboarding?**
A: Lists change, customers become PEPs, and risk profiles evolve; a clean onboarding check decays immediately.

## Cheat sheet

- Laundering stages: placement → layering → integration; controls map to each.
- CDD verifies identity/ownership/purpose; EDD for high-risk; risk rating drives intensity.
- Screening: sanctions/PEP/adverse media at onboarding, continuously, and on payments.
- Monitoring scenarios catch structuring, rapid movement, profile inconsistency.
- SAR/STR: confidential, deadline-bound, never tip off.
- Tune for precision and detection quality, not alert counts.
