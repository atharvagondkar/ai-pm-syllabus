---
title: Fraud typologies (card-not-present, account takeover, synthetic identity, first-party misuse, scams/social engineering,
group: TRACK D — Fintech Domain and Regional Depth
order: 238
---
# Fraud typologies (card-not-present, account takeover, synthetic identity, first-party misuse, scams/social engineering,

## Definition

Fraud typologies are the recurring patterns by which payments fraud is committed. Card-not-present (CNP) fraud uses stolen card details online where no physical card is presented. Account takeover (ATO) compromises a victim's account credentials to transact or change payout details. Synthetic identity fraud fabricates a person from real and invented data to open accounts and build credit before busting out. First-party misuse (often called friendly fraud) is the genuine customer disputing a legitimate transaction. Scams and social engineering manipulate the victim into authorising payment themselves. Merchant fraud involves fake or collusive merchants laundering transactions or vanishing with settlement funds.

## Intuition

Each typology attacks a different assumption. CNP attacks "possession of card details equals the cardholder". ATO attacks "correct password equals the account owner". Synthetic identity attacks "this applicant is a real person who will repay". First-party misuse attacks "the customer is honest". Scams attack "authorised means intended". Merchant fraud attacks "the business is genuine". Defences only work when matched to the broken assumption — stronger card authentication does little against a victim being coached through a payment by a scammer, and the product metrics must separate these categories or improvements in one hide deterioration in another.

## Diagram

```text
Fraud types: card-not-present | account takeover | synthetic identity
  | first-party misuse | scams; loss rate (bps) vs false positives
```

## How it works / Formal theory

CNP fraud monetises breached or phished card data, often tested with small transactions then scaled; defences are tokenisation, 3-D Secure, velocity checks, and ML scoring. ATO uses credential stuffing from breach corpora, phishing, and SIM-swap to defeat OTPs; defences are MFA, device recognition, breached-password screening, and step-up checks on sensitive changes like new payees or payout accounts. Synthetic identity exploits thin-file credit systems, aging accounts with small good behaviour before maxing out (bust-out); defences are identity-graph analytics, document/liveness verification, and bureau header data. First-party misuse hides inside dispute systems; defences are clear descriptors, easy refunds/cancellation, and evidence-based representment. Scams (investment, romance, impersonation, authorised push payment) exploit urgency and authority; defences are payee-name confirmation, warnings tuned to scam type, cooling-off periods, and behavioural analytics. Merchant fraud includes transaction laundering (processing for hidden businesses) and bust-out merchants; defences are KYB, category monitoring, and reserves.

```
Fraud loss rate (bps) = fraud losses / processed volume x 10,000
Detection trade-off:   catch rate vs false-positive (good customers blocked)
```

## Worked example

Hypothetical: a payments firm sees fraud losses of 18 bps of volume. Decomposition shows CNP at 7 bps, ATO-driven payout fraud at 5 bps, first-party misuse at 4 bps, and scams at 2 bps. A single "tighten the ML threshold" project would cut CNP but raise false declines. Instead: 3-D Secure with risk-based exemptions targets CNP; device binding plus step-up verification on payout-account changes targets ATO; descriptor and cancellation fixes target first-party misuse; payee confirmation and scam warnings target authorised scams. Each intervention has its own metric, so the firm can see total loss fall to an assumed 11 bps without approval rates collapsing.

## Comparisons & trade-offs

| Typology | Broken assumption | Primary defence | Metric to watch |
|---|---|---|---|
| CNP fraud | Card details = cardholder | Tokenisation, 3DS, ML scoring | CNP fraud bps, approval rate |
| Account takeover | Password = owner | MFA, device signals, step-up | ATO rate, credential-stuffing blocks |
| Synthetic identity | Applicant is real | Identity graph, doc/liveness checks | Bust-out losses, thin-file approvals |
| First-party misuse | Customer is honest | Descriptors, easy refunds, evidence | Dispute rate by reason code |
| Scams/APP | Authorised = intended | Payee confirmation, warnings, delays | Scam losses, warning override rate |
| Merchant fraud | Business is genuine | KYB, monitoring, reserves | Merchant loss, laundering signals |

## Failure modes & traps

- One blended fraud rate hiding typology shifts — attackers move to whichever door is unwatched.
- Defences that punish good customers (blanket challenges, hard declines) while fraud adapts around them.
- Treating scam victims as careless users rather than designing friction at the moment of manipulation.
- OTP-only security against SIM-swap and real-time phishing kits that relay codes instantly.
- Synthetic-identity losses booked as ordinary credit losses, so fraud controls never see the pattern.
- Merchant onboarding speed prioritised until laundering or bust-out losses force abrupt terminations.

## Interview follow-ups

**Q: Fraud is up 30% quarter on quarter. First moves?**
A: Decompose by typology, channel, geography, and entry point; check for a single attack campaign or control change; measure false-positive impact alongside losses before tightening anything globally.

**Q: Why doesn't 3-D Secure stop scams?**
A: The victim authenticates willingly under manipulation. Scam defence needs payee confirmation, contextual warnings, behavioural signals, and sometimes deliberate delay — friction aimed at the deception, not identity.

**Q: How do you distinguish first-party misuse from true fraud?**
A: Evidence: device/account history, delivery and usage records, prior undisputed transactions, and dispute patterns. Then fix causes — descriptors, cancellation — before labelling customers.

**Q: What makes synthetic identity hard to catch at onboarding?**
A: The identity has no victim to complain and may have a manufactured credit file. Detection relies on data inconsistencies, shared attributes across applications, and behaviour over time.

## Cheat sheet

- Typologies: CNP, ATO, synthetic identity, first-party misuse, scams/APP, merchant fraud.
- Each breaks a different assumption; match defence and metric to typology.
- Fraud rate in bps of volume; always pair with approval/false-positive rates.
- Authorised ≠ intended: scams need anti-manipulation friction, not just authentication.
- Attackers shift typologies; blended metrics hide the movement.
