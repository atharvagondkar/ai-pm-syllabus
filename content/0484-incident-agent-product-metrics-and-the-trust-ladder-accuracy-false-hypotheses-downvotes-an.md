---
title: 'Incident-agent product metrics and the trust ladder: accuracy, false hypotheses, downvotes and earned autonomy'
group: Latest — Dec 2026 update
order: 484
---
# Incident-agent product metrics and the trust ladder: accuracy, false hypotheses, downvotes and earned autonomy

> Incident / RCA agents (2026)

## Definition

An incident agent investigates production alerts and proposes a root cause, and sometimes a remediation, before or alongside the on-call engineer. Its product metrics are not generic agent metrics. The headline number everyone quotes — root-cause accuracy — is meaningless without its denominator: which alerts, what ground truth, diagnosis only or diagnosis plus acceptable fix, lab or live production. Meesho's Khoj.AI is the clearest public case: V1 scored about 38% root-cause accuracy, so on-call engineers redid the investigation anyway; V2 reached 80–85% live, delivered in the Slack alert thread before anyone opened a dashboard, per the Meesho engineering blog and builder Shubham Sharma's post. Around it sit time-to-first-hypothesis, false-hypothesis rate, downvote rate, coverage, cost per investigation, and the trust ladder: which actions the agent may take alone, propose, or never touch, promotion earned per action class.

> Evidence note: built from the Meesho Khoj.AI engineering blog (primary source) plus public LinkedIn posts paraphrased 2026-12-29. Accuracy, MTTR and hours-saved figures are author/vendor-reported and are **not comparable** across systems — ground truth, alert mix, lab vs production, and diagnosis vs remediation all differ. Worked examples are hypothetical unless a source is named.

## Intuition

Think of the agent as a junior on-call whose work a senior either trusts, checks, or redoes. At 38% accuracy the senior redoes everything, so the product value is near zero however fast it answers — speed multiplied by distrust is still distrust. Somewhere around four correct investigations in five, behaviour flips: the senior starts from the agent's hypothesis and verifies instead of starting from zero, and only then do MTTR and hours-saved claims become real. That flip is why accuracy gates early, and a confident wrong answer is worse than honest abstention. The trust ladder extends the same logic from diagnosis to action. Reading telemetry is reversible and cheap; restarting a service, rolling back a deploy or raising a connection pool is not. Each action class earns autonomy separately, after repeated approved successes, and loses it on recurrence or failure — autonomy is a per-action evidence balance, not a product-wide setting.

## How it works / Formal framework

- **Define accuracy before quoting it.** State the denominator in every report: alert population, ground-truth source (human vote, postmortem, outcome monitor), diagnosis-only vs diagnosis-plus-fix, live vs replay. A vendor 94%, an in-house 80% and a public benchmark 25% can all be honest numbers about different tasks.
- **Track the trust-flip metrics.** Time-to-first-hypothesis, share of investigations the on-call started from vs redid, false-hypothesis rate, abstention rate when evidence is thin. Redo rate is the metric that tells you whether accuracy has crossed the behavioural threshold.
- **Use downvotes as a quality signal, not a vanity metric.** Khoj built its evaluation truth set from downvoted investigations and weights memory by human votes. But rating rates are low — one vendor reports only about 2% of investigations ever rated — so pair votes with outcome monitoring and sampled expert review, and watch for selection bias in who bothers to vote.
- **Run a trust ladder per action class.** Read-only investigation by default; propose-with-evidence next; approve-then-act; act-and-report only for reversible, blast-radius-bounded actions with repeated approved history. Promotion and demotion criteria are written down before launch, per action class.
- **Price the investigation.** Cost per investigation and cost per correct diagnosis, by alert severity. Deep investigation of every duplicate alert is a product choice, not an engineering default; triage depth follows alert value.

The quantitative spine of the decision is:

$$\text{value per incident}\approx P(\text{correct})\times\text{minutes saved}-P(\text{confidently wrong})\times\text{minutes wasted}-\text{cost per investigation}$$

The second term is why abstention beats guessing: a wrong-but-confident hypothesis has negative value, so the agent should say 'insufficient evidence, here is what I checked' whenever its posterior is low. Accuracy improvements that come from converting confident-wrong into abstentions still raise value.

## Diagram

```text
Alert fires, investigation starts in the alert thread
        |
        v
Hypothesis with evidence, or honest abstention
        |
        v
On-call verifies, votes, or redoes
        |
        v
Votes + outcomes feed eval truth set and memory
        |
        v
Action classes climb or fall on the trust ladder
```

## Worked example

Hypothetical worked example (illustrative numbers only). An internal incident agent handles 300 alerts a month. At 40% measured accuracy (postmortem-confirmed root cause, live alerts), on-call engineers report starting from the agent's hypothesis in only 15% of incidents; median time-to-root-cause is unchanged because verification of a usually-wrong answer costs as much as investigating. The team resists adding remediation and instead fixes investigation quality: change-first checks, typed telemetry tools, memory from past incidents. Accuracy on the same denominator rises to 78%, start-from-hypothesis rises to 70%, and median time-to-root-cause falls from 55 to 31 minutes. Only then does the trust ladder move: 'restart a stateless worker pod' is promoted to act-and-report after 40 consecutive approved proposals with zero recurrences, while 'rollback a deploy' stays approve-first because its blast radius is larger and its approval history thinner. A later recurrence demotes that action class automatically, reported alongside promotions. Sequence: accuracy first, behaviour second, autonomy third.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Accuracy-first (Khoj-style) | Crosses the trust flip; eval truth set compounds | Slower to demo; needs labelling discipline | In-house agents where on-call trust is the product |
| Volume/hours-saved first | Easy adoption story, big numbers fast | No correctness denominator; redo rate invisible | Early pilots, with honesty about what is unmeasured |
| Autonomy-first (auto-remediate) | Dramatic MTTR claims | One bad action destroys trust for quarters | Narrow, reversible action classes only |
| Benchmark-led buying | Independent tasks, comparable denominators | Benchmark tasks differ from your alert mix | Vendor shortlists, then replay on your own incidents |

Accuracy without redo-rate is a lab number; hours-saved without accuracy is marketing; autonomy without per-action evidence is a liability. Report correctness, behaviour and autonomy together, or the organisation optimises whichever one you do report.

## Failure modes & traps

- Quoting accuracy without the denominator, or comparing your live number with a vendor's lab number or a public benchmark's vague-prompt number as if they were one scale.
- Treating downvotes as ground truth without asking who votes: angry engineers on hard incidents over-represent failure, and a 2% rating rate cannot carry an eval alone.
- Promoting autonomy product-wide ('the agent is now autonomous') instead of per action class with written promotion and demotion criteria.
- Optimising time-to-first-hypothesis while false-hypothesis rate rises — faster wrong answers have negative value.
- Counting investigations run as impact when alert-storm duplicates inflate the numerator; one incident, one investigation, one outcome.

## Interview follow-ups

**1. Your agent is 80% accurate but MTTR has not moved. What do you check?**
Redo rate and start-from-hypothesis rate first: if on-call still re-investigates, trust has not flipped, whatever the eval says. Then check whether accuracy is measured on easy alerts while Sev1s route elsewhere, and whether the hypothesis arrives where engineers actually work.

**2. When may the agent remediate without approval?**
Per action class: reversible, blast-radius-bounded, repeatedly approved with no recurrences, auto-rollback and audit in place — and demotion on first correlated failure. Diagnosis accuracy alone never earns action autonomy.

**3. How do you evaluate when engineers almost never rate investigations?**
Combine sparse votes with outcome monitoring (did the issue resolve, was the proposed fix the applied fix), sampled expert review, and shadow replay of past incidents with the clock pinned to incident time; expired data scores inconclusive, not wrong.

**4. A vendor claims 94% and a benchmark says 25%. Who is lying?**
Probably neither: different denominators. Ask each for alert population, ground truth, diagnosis vs fix, prompt specificity and lab vs live, then replay both on your own incident history before buying.

**5. What is your north-star metric for an incident agent?**
Correct-and-used investigations per incident, weighted by severity, minus confidently-wrong ones — with cost per correct diagnosis as the efficiency guardrail. Volume and latency are supporting metrics, not the star.

## Mastery check

- Define accuracy with an explicit denominator and refuse cross-system comparisons without one.
- Instrument redo rate, false-hypothesis rate, abstention rate and downvote bias alongside accuracy.
- Write promotion/demotion criteria per remediation action class before launch.
- Explain why confident-wrong has negative value and where abstention belongs in the product.

## Sources

- Meesho engineering blog (primary): From hypothesis to answer — how we took Khoj.AI to 80% accuracy — https://www.meesho.io/blog/from-hypothesis-to-answer-how-we-took-khoj-ai-to-80-accuracy
- Khushal Kumar, seed explainer post on Khoj.AI — https://lnkd.in/p/dtut_Run
- Shubham Sharma (Meesho, builder), Khoj.AI V2 post — https://www.linkedin.com/posts/shubham-sharma-b1054373_from-hypothesis-to-answer-how-we-took-khojai-activity-7500076897469493248-pXbb
- Creator posts above are starting points, not authority: re-verify fast-changing vendor, protocol and pricing claims against primary documentation, and treat reported numbers as author claims until replicated.
