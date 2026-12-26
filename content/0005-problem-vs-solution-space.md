---
title: problem vs solution space
group: TRACK A — Product Management Core (fundamentals, no gaps)
order: 5
---
# problem vs solution space

> A1. Product fundamentals and discovery [P0/L2]

## Definition

The problem space is everything about the customer's world before your product enters it: who they are, what job they are trying to get done, where it hurts, how often, what it costs them, and what they do today instead. The solution space is everything you might build in response: features, workflows, pricing, channels, partnerships. Dan Olsen's product-market fit pyramid puts target customer and underserved needs (problem space) below value proposition, feature set and UX (solution space). The discipline is to explore and validate the problem space first, and to keep solution ideas explicitly labelled as hypotheses until evidence connects them.

A problem statement names a segment, a situation, a pain and a consequence, with no product nouns in it. "Mid-size merchants lose sales when settlement reports arrive two days late, so they cannot reconcile daily" is a problem. "Merchants need a real-time dashboard" is a solution wearing a problem's clothes.

## Intuition

A doctor who prescribes before diagnosing occasionally gets lucky and often harms. Teams that jump to solutions fall in love with the first prescription: every interview becomes a demo, every objection becomes a feature request, and six months later they have built an elegant answer to a question nobody asked. Staying in the problem space longer feels slower and is faster, because you avoid building the wrong thing well.

## How it works / Formal theory

Jobs To Be Done (Christensen, Ulwick) frames problems as jobs with functional, emotional and social dimensions: "when I close the month, help me prove every rupee to my auditor, so I feel safe." Opportunity scoring (Ulwick's ODI) quantifies problem severity:

```text
Opportunity = Importance + max(Importance - Satisfaction, 0)
# both scored 1-10 by customers; scores >10 signal underserved outcomes
Problem worth = frequency x severity x segment size x willingness to pay
```

Work the spaces in order: (1) define segment and job; (2) map current workarounds and their costs in time, money and anxiety; (3) rank pains by frequency × severity, evidenced by behaviour, not opinions; (4) only then diverge on solutions, ideally three or more genuinely different options; (5) test the riskiest assumption of the leading option. Teresa Torres's opportunity solution tree enforces this ordering visually: outcome at top, opportunities (problems) below, solutions under opportunities, tests under solutions.

The "five whys" and asking "what did you do last time this happened?" pull conversations from solution requests back to problem facts. A customer asking for "export to Excel" may reveal the real problem: "my auditor only trusts files she can re-sort" — which might be solved better by an auditor view with immutable logs.

## Diagram

```text
        [Problem space: job + pains]
            |
            v
        [Evidence: frequency x severity]
            |
            v
        [Opportunity ranking]
            |
            v
        [Solution space: 3+ options]
            |
            v
        [Test cheapest assumption]
```

## Worked example

Hypothetical: a B2B payments team hears "we need WhatsApp payment links" from 9 of 12 interviewed clinics. Problem-space digging shows the job is collecting advance deposits before appointments; no-shows cost each clinic roughly ₹38,000 a month (hypothetical), staff currently chase by phone, and patients ignore links from unknown numbers. Frequency: 60–90 deposits a week. Severity is high, but trust in the sender is the blocker, not the link mechanism. Solutions considered: WhatsApp links from the clinic's verified number, UPI collect requests inside the appointment reminder, and card pre-authorisation. A two-week test of reminder-embedded collect requests lifts deposit completion from 34% to 57% (hypothetical) with no new channel build. The requested solution would have shipped; the problem framing shipped something better and cheaper.

## Comparisons & trade-offs

| Aspect | Problem space | Solution space |
|---|---|---|
| Question | Who hurts, when, how badly? | What might we build or change? |
| Evidence | Behaviour, workarounds, costs, frequency | Prototype tests, feasibility, pricing tests |
| Artefacts | Job stories, opportunity map, segment definition | Concepts, wireframes, experiments |
| Failure if skipped | Building unwanted product efficiently | Endless research, no product |
| Who leads | PM + designer research | Whole triad, engineering included |

Trade-off: problem exploration has diminishing returns. Once severity, frequency and segment are evidenced and a testable solution exists, more interviews mostly repeat themselves; switch to solution tests and let behaviour arbitrate.

## Failure modes & traps

- Solution in disguise: "users need a mobile app" as the problem statement, pre-deciding channel and form.
- Feature-request laundering: copying sales or support tickets into the roadmap without asking what job sits behind each request.
- One customer's problem, everyone's roadmap: the loudest enterprise client defines the problem space for a segment of thousands.
- Pain without willingness to pay: severe but rare, or severe but already solved free by a spreadsheet; check frequency and current spend.
- Premature convergence: one solution idea, defended in every review, alternatives never generated.
- Problem tourism: months of research, beautiful maps, no decision or test scheduled.

## Interview follow-ups

**Q1: A stakeholder brings you a solution. How do you respond?** A: Thank them, ask what customer problem and evidence sit behind it, restate it as a problem, and agree to test the underlying assumption before committing build capacity. Keep their solution as one candidate, not the brief.

**Q2: How do you know a problem is worth solving?** A: Frequency × severity × segment size, current workaround cost, willingness to pay, and fit with strategy and our right to win. I want behavioural evidence: money or time already being spent.

**Q3: When do you stop exploring the problem space?** A: When new interviews stop changing the ranking of pains, the segment and job are crisp, and I have a riskiest assumption I can test this week.

**Q4: Give an example of reframing a request.** A: "Add PDF export" became "auditors distrust our numbers" and shipped as a read-only auditor role with change history, which also cut support tickets. (Present your own real example in an interview.)

**Q5: How does JTBD differ from personas here?** A: Personas describe who; jobs describe the progress they seek in a situation. The same person hires different products for different jobs, so problem space is organised by job and circumstance.

## Visual diagram

<svg viewBox="0 0 720 170" width="100%" height="auto" role="img" aria-label="problem vs solution space diagram" style="max-width:720px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="77" y="76" text-anchor="middle" fill="currentColor" font-size="14">Problem</text>
<text x="77" y="96" text-anchor="middle" fill="currentColor" font-size="14">space</text>
<line x1="137" y1="81" x2="159" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="162" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="218" y="76" text-anchor="middle" fill="currentColor" font-size="14">Evidence</text>
<text x="218" y="96" text-anchor="middle" fill="currentColor" font-size="14">of pain</text>
<line x1="278" y1="81" x2="300" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="303" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="360" y="76" text-anchor="middle" fill="currentColor" font-size="14">Options</text>
<text x="360" y="96" text-anchor="middle" fill="currentColor" font-size="14">generated</text>
<line x1="420" y1="81" x2="442" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="445" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="502" y="76" text-anchor="middle" fill="currentColor" font-size="14">Solution</text>
<text x="502" y="96" text-anchor="middle" fill="currentColor" font-size="14">space</text>
<line x1="561" y1="81" x2="583" y2="81" stroke="currentColor" stroke-width="1.6" marker-end="url(#arr)"/>
<rect x="586" y="45" width="114" height="72" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="643" y="76" text-anchor="middle" fill="currentColor" font-size="14">Test</text>
<text x="643" y="96" text-anchor="middle" fill="currentColor" font-size="14">cheapest</text>
</svg>

*Figure: problem vs solution space — flow from left to right; each stage feeds evidence into the next.*

## Expert deep dive

Problem space is everything about the customer's world: who they are, the job they are trying to do, constraints, workarounds, costs of failure. Solution space is everything you might build. Most product failure is premature solution commitment: a stakeholder arrives with a feature, the team estimates it, and the underlying problem is never examined — so even perfect delivery misses. The discipline is to stay in problem space long enough to define the problem measurably (frequency, severity, current workaround cost, segment size), then generate multiple solution options before converging.

A practical technique is the problem statement template: for [segment], when [situation], they struggle to [job], currently using [workaround], which costs [time/money/risk]; success looks like [measurable outcome]. If you cannot fill the cost and outcome slots, you do not yet have a problem, you have a topic. Conversely, endless problem exploration is its own trap; the exit criterion is enough evidence to rank this problem against others and to design a cheap solution test.

Jobs-to-be-done language helps because it separates the stable job (get paid by overseas clients without anxiety) from changing solutions (wire transfer, fintech app, stablecoin). Interviewers listen for whether candidates ask about the job and workaround before sketching screens. In AI products the same split applies: the problem is rarely needs a chatbot; it is reconciliation takes finance teams six hours, or fraud analysts drown in false positives.

## Second worked example (numerical)

Sizing a problem before solutions (hypothetical): 20,000 SME exporters each lose 5 hours/month reconciling foreign receipts; loaded cost ₹600/hour. Annual problem cost $$= 20{,}000 \times 5 \times 600 \times 12 = ₹720{,}000{,}000$$ (₹72 crore). Capturing even 10% of that value as fees implies ₹7.2 crore revenue potential — now solution options (auto-matching rules, LLM document extraction, bank-feed integration) can be compared against a sized prize instead of opinions.

## PM metrics and decisions

**Metrics and decisions:** problem frequency × severity × segment size, workaround cost, evidence count per problem (interviews, tickets, data), number of solution options considered before commitment. Decision rule: no solution enters the roadmap without a sized problem statement and at least two alternatives considered, including do-nothing.

## Practice questions with solutions

**P1. Stakeholder: Build an AI chatbot. Your response?**

Solution: Ask which user job, what current cost/failure, and what outcome would improve; propose discovery to size the problem, then compare chatbot vs workflow, search or human-assist options.

**P2. How long should you stay in problem space?**

Solution: Until you can rank the problem against alternatives and design a falsifiable solution test — typically days to a few weeks, not quarters. State the exit criterion up front.

**P3. Give a problem statement for failed payments.**

Solution: For first-time bill payers, when a payment fails they cannot tell if money left their account, so they call support and avoid retrying; success is status clarity that lifts 30-day repeat rate.

## Advanced nuance and decision checklist

Advanced nuance: problem space work has its own deliverables — sized problem statements, evidence maps, opportunity trees — and should be timeboxed like any investment. A useful ranking score is frequency × severity × segment size × strategic fit, discounted by evidence strength. Beware solution-shaped problems ('users need a dashboard') which smuggle one answer into the problem statement; rewrite as the decision the user cannot make today. Also distinguish problems users feel from problems the business feels (fraud losses, cost-to-serve): both are legitimate, but they need different evidence and different success metrics, and confusing them produces features users resent. Checklist: problem statement with cost, segment, workaround, outcome; at least two solution options; cheapest test for the riskiest assumption.

## Cheat sheet

- Problem statement: segment + situation + pain + consequence, zero product nouns.
- Opportunity = Importance + max(Importance − Satisfaction, 0).
- Evidence order: behaviour and workaround cost before opinions and requests.
- Diverge on at least three solutions; test the riskiest assumption first.

## Sources

- [Product Talk — problem vs solution space in discovery](https://www.producttalk.org/)
- [Clayton Christensen Institute — jobs to be done](https://www.christenseninstitute.org/)
- [SVPG — opportunity assessment](https://www.svpg.com/)
