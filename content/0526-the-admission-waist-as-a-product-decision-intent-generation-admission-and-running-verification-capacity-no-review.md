---
title: 'The admission waist as a product decision: intent, generation, admission and running — verification capacity, no-review tiers, signed approval and paying only for admitted outcomes'
group: Latest — Dec 2026 update
order: 526
---
# The admission waist as a product decision: intent, generation, admission and running — verification capacity, no-review tiers, signed approval and paying only for admitted outcomes

> Agent product strategy · AI PM

## Definition

The **admission waist** is the stage between *generation* and *running* where a proposed change — a pull request, a tool call, a support resolution, a payment, a claim decision — is either admitted into the estate that customers and regulators can hold you to, or sent back. The four-stage map is **intent → generation → admission → running**. Generation is now cheap and elastic: agents produce drafts, diffs and answers at machine rate. Admission is not elastic, because it consumes the scarce resource — **verification capacity**: reviewer minutes, CI and judge compute, and the judgement of a named human or policy that signs. The product decision is therefore not "how much can agents generate?" but "what change is allowed to be admitted, on what evidence, and who signs?" If a team cannot answer that per change class, it has not built an agent product; it has built a suggestion box with a budget. Anti-slop economics (0480), approval fatigue (0512), human-in-the-loop gates (0154), outcome pricing (0204c) and agent identity (0337) each cover one control; this lesson is the integrated frame that decides where each control attaches and what it costs.

> Evidence note: triggered by a seed post (Gonçalo Borrêga, 2026-12-29, https://lnkd.in/p/dGG9D2u9). The four-stage frame is the author's synthesis, not a measured finding, and several of its statistics do not survive primary-source checking — corrections are taught inline below and must not be propagated in their original form: AAIF's 89% is members who *use or are evaluating* MCP, not who run it in production; Uber's >70% is PRs involving local *or* cloud agents, with the background agent around 15%, not "most PRs start with a background agent"; signed agent identity is an MCP roadmap item, not shipped protocol; Intercom Fin is priced per *outcome*, not per resolution, and an outcome includes assumed resolution when the customer goes silent. GitHub, LinearB and Faros numbers are vendor telemetry with denominator traps, labelled as such wherever used.

## Intuition

Think of a factory whose machines suddenly produce ten times as many parts, while the inspection bench stays the same size. Output does not rise tenfold. Either parts pile up in front of inspection (review wait), inspectors wave parts through unread (no-review merges, rubber-stamping), or the factory quietly ships uninspected parts and pays later in recalls (escaped defects, incidents). The only honest responses are to widen the bench, inspect smarter (automated checks that genuinely cover a class), or slow the machines (backpressure). Agent products face exactly this: generation scaled, admission did not, and every roadmap item that adds generation without admission capacity is borrowing against quality.

## How it works / Formal framework

- **Budget verification capacity as a first-class resource.** The planning unit is not tokens or agent seats; it is *admitted changes per week at a stated escape rate*. Review minutes per admitted change, pickup wait (open → first review start), and the percentage admitted without human review *by tier* are the headline metrics — never lines generated or PRs opened.
- **Define evidence per industry and risk class, as a product spec.** "Verified" means different things by domain, and the definition is a product decision, not an engineering detail: a code change is admitted on tests, evals and a diff hash; a support resolution on the customer confirming, or not reopening within a window; an insurance claim on a decision record that survives audit; a banking KYC decision on a reviewer signing against named documents. A signature alone proves a click, not judgement — the evidence bundle must let a third party reconstruct what the signer saw.
- **Design no-review tiers explicitly, with entry and exit criteria.** A tier that admits without human review is legitimate only for proven low-risk classes: bounded blast radius, reversible, automated checks with measured catch rates, sampled human audit, and automatic demotion when escaped defects breach a threshold. Tier creep — classes quietly widening because nothing broke lately — is the standard failure.
- **Make signed approval the accountability artefact.** Admission produces an attestation binding agent identity, approver (human or policy version), artefact hash, evidence bundle and timestamp. This is what makes "who let this in?" answerable months later, and what outcome pricing settles against.
- **Attach outcome pricing to admission, with revocation.** Pay on the *admitted* outcome, and claw back when admitted work is reverted, reopened or overturned. The definition of the outcome is the pricing model: if silence counts as resolution, silent give-ups bill at the same rate as verified fixes, and effective cost per verified outcome is higher than the headline price.
- **Apply backpressure to generation.** When the admission queue saturates, throttle or pause generation (WIP limits per team, per agent fleet) rather than letting wait times explode or review thin out. Unbounded generation into a fixed waist converts directly into inventory, staleness and skipped review.
- **Read vendor numbers with their denominators.** GitHub's ">40% of PRs started with an agent's first draft" (Octoverse 2026, up from 17% in March, 110M in September alone) counts *detectable* agents — a floor, and first draft is not merged-code share. LinearB's 17.6h vs 3.4h is p75 *pickup* wait (queueing/ownership), not review duration, from its customer base, correlational. Faros's +441.5% is median time *in review* and +31% is a *relative* rise in unreviewed merges, low- vs high-adoption periods inside customer orgs — not shares or probabilities.

$$ \lambda = \text{generated changes/week} \qquad \mu = \text{admission capacity/week} \qquad \rho = \frac{\lambda}{\mu} $$

$$ \text{cost per admitted change} = \frac{\text{generation} + \text{verification} + \text{escape cost}}{\text{admitted changes}} \qquad \text{effective price} = \frac{\text{price per outcome}}{\text{verified share of outcomes}} $$

If $\rho > 1$ sustained, the queue grows without bound: wait, skipping, or escapes must absorb the difference. There is no fourth option.

## Diagram

```text
Intent (spec, ticket, request)
   |
   v
Generation (agents: drafts, diffs, answers)  -- cheap, elastic
   |  backpressure: WIP limits when waist saturates
   v
ADMISSION WAIST (scarce: verification capacity)
   |-- Tier 0 auto-admit: proven class, checks + sampled audit
   |-- Tier 1 sampled review: evidence bundle + spot human sign
   |-- Tier 2 mandatory review: named human signs attestation
   |-- Reject / return: evidence insufficient, intent rework
   v
Running estate (merged code, sent answers, settled outcomes)
   |  revert / reopen / overturn --> revocation + clawback + tier demotion
   v
Outcome pricing settles on admitted, un-revoked outcomes only
```

## Worked example

Hypothetical (illustrative numbers only): a 40-engineer org admits 200 PRs/week with 25 reviewer-hours/week of real review capacity, i.e. about 7.5 reviewer-minutes per admitted change. Coding agents triple generation to 600 candidate PRs/week ($\lambda = 600$, $\mu = 200$ at current staffing, $\rho = 3$). Leadership asks for no-review merges to "keep up". The admission-waist answer tiers the flow instead: 45% of candidates are docs/tests/config in proven classes with deterministic checks and a measured 0.4% escape rate — Tier 0 auto-admit with 5% sampled audit. 35% are ordinary feature diffs — Tier 1, evidence bundle plus sampled review at 1-in-3. 20% touch payments, auth or migrations — Tier 2, mandatory named sign-off, no exceptions. Human review load becomes $600 \times (0.45 \times 0.05 + 0.35/3 + 0.20) \approx 600 \times 0.34 \approx 204$ reviews/week — roughly the old load, now covering 3x generation, with escapes measured per tier and Tier 0 demoted automatically if its escape rate doubles. Vendor-pricing check in the same org: a support vendor charges a hypothetical \$0.99 per outcome; audit shows 30% of billed outcomes are assumed resolutions (customer silent) and 10% are procedure handoffs to humans, so verified share is 60% and effective price per verified resolution is $\$0.99 / 0.60 = \$1.65$ — the number to negotiate on, with silence and handoffs either excluded or priced separately. This mirrors the real trap: Intercom Fin is \$0.99 per *outcome* (renamed from resolutions in March 2026), and outcomes include assumed resolution and procedure handoffs.

## Failure modes

- **Generation-first roadmap:** shipping more agent surface while admission capacity is flat; wait, skipping or escapes absorb the difference invisibly.
- **Stat stacking:** quoting GitHub, LinearB and Faros numbers as one wall of proof despite incompatible denominators (all PRs vs p75 pickup vs relative rises), all vendor telemetry, all correlational.
- **Inflated adoption claims:** repeating "89% run MCP in production" (actually use-or-evaluating among surveyed AAIF members, n≈186) or "most Uber PRs start with background agents" (background ≈15%; >70% includes local editor agents).
- **Protocol fantasy:** assuming MCP already provides signed agent identity and mandatory approval before destructive action. The spec says human-in-loop SHOULD, annotations are untrusted hints, OAuth names user/client not the agent instance; signed identity is roadmap. Admission lives in your host, gateway and policy today.
- **Outcome-definition capture:** accepting a vendor's outcome definition where silence and handoffs bill as resolutions; the definition is the pricing model.
- **Tier creep and silent demotion failure:** no-review classes widening without re-proving catch rates; escapes discovered by customers, not by sampled audit.
- **Signature theatre:** approver names recorded without the evidence they saw, so accountability cannot be reconstructed.

## Decision table

| Situation | Product call | Why |
|---|---|---|
| Generation up, review wait tripling | Tier admission + backpressure, not more reviewers alone | $\rho > 1$ cannot be staffed away at agent growth rates |
| Proven low-risk class, checks catch seeded faults | Tier 0 auto-admit with sampled audit + demotion rule | Human minutes belong where judgement changes outcomes |
| Regulated / irreversible change class | Tier 2 mandatory named sign-off, evidence bundle retained | Audit and liability need a reconstructable decision |
| Vendor prices per outcome incl. silence/handoffs | Renegotiate definition or price on verified share | Effective price, not headline price, is the cost |
| Claim rests on vendor telemetry | Label vendor, sample, percentile, correlation; seek primary source | Denominator traps invert conclusions |
| MCP tool can take destructive action | Enforce approval in host/gateway policy, not protocol annotations | Annotations are untrusted hints; SHOULD is not MUST |

## Sources

- Seed trigger: Gonçalo Borrêga, 2026-12-29, https://lnkd.in/p/dGG9D2u9 — admission-waist frame; statistics corrected as noted above, author claims otherwise unverified.
- Primary: AAIF, "Turns One" (9 Dec 2026) — 89% use or are evaluating MCP; 51% run agentic AI in production at scale. https://aaif.io/blog/aaif-turns-one-the-people-building-the-internet-of-agents
- Primary: Intercom pricing — Fin $0.99 per outcome, outcome includes assumed resolution and procedure handoff. https://www.intercom.com/pricing
- Primary: MCP specification, tools — human-in-loop SHOULD, annotations untrusted. https://modelcontextprotocol.io/specification/draft/server/tools ; 2026-07-28 release/authorization: https://blog.modelcontextprotocol.io/posts/2026-07-28-release-candidate/
- Vendor telemetry (labelled): LinearB benchmarks https://linearb.io/library/engineering-benchmarks-and-research ; Faros AI Engineering Report 2026 https://www.faros.ai/blog/ai-acceleration-whiplash-takeaways ; Ramp background agent https://builders.ramp.com/post/why-we-built-our-background-agent ; Uber agent attribution https://www.uber.com/ie/en/blog/uber-swe-benchmark/
- Cross-links in this site: [anti-slop economics](0480-anti-slop-economics-review-capacity-autonomy-without-accountability-and-software-factory-q.html), [approval fatigue](0512-approval-fatigue-is-measurable-human-catch-rates-auto-mode-classifiers-and-the-autonomy-dial-as-a-product-deci.html), [human-in-the-loop gates](0154-human-in-the-loop-and-approval-gates.html), [outcome pricing](0204c-outcome-pricing-for-ai.html), [agent identity](0337-agent-identity-delegation-chains-accountability-across-vendors.html).
- Cross-site companions: engineering gate, https://atharvagondkar.github.io/ai-engineering-syllabus/0557-building-the-admission-gate-in-code-evidence-bundles-signed-approval-attestations-and-no-review-merge-tiers.html ; system design, https://atharvagondkar.github.io/system-design-syllabus/0536-design-the-admission-plane-for-agent-generated-change-verification-capacity-evidence-store-signed-attestations.html ; interview questions, https://atharvagondkar.github.io/ai-interview-questions/0332-agents-generate-10x-pull-requests-review-wait-tripled-no-review-merges-design-the-admission-waist.html and https://atharvagondkar.github.io/ai-interview-questions/0333-vendor-charges-per-verified-outcome-define-outcome-evidence-and-who-pays-when-admitted-work-is-reverted.html
