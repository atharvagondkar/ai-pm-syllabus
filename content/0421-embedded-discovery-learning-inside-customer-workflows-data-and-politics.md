---
title: Embedded discovery: learning inside customer workflows, data and politics
group: Latest — Dec 2026 update
order: 421
---
# Embedded discovery: learning inside customer workflows, data and politics

## Definition

Embedded discovery is learning inside the customer's actual workflow, data and politics rather than from requirements documents: shadowing users, mapping the real process against the documented one, inspecting data quality firsthand, and identifying champions, blockers and budget owners. For a forward deployed PM it is the first phase of an engagement, typically the opening two weeks, ending with a scoped problem, a prototype aimed at the hardest unknown, and stakeholder alignment on what success means. Discovery quality determines whether the deployment solves a valuable problem or automates a fiction.

## Intuition

Every organisation has two processes: the one in the handbook and the one that actually gets work done, held together by spreadsheets, chat messages and one veteran who knows which fields lie. AI deployed against the handbook process fails politely — accurate output nobody uses. Embedded discovery means sitting where work happens, watching exceptions accumulate, and asking who gets blamed when the process breaks. Politics is data too: the team whose budget shrinks if automation works will find reasons it cannot, and discovering that in week one is cheaper than discovering it at rollout.

## Diagram

```text
sit in customer workflow --> observe workarounds + politics
        |  map data, owners, incentives, blockers
        v
discovery evidence (not stakeholder opinions) --> use-case bets
```

## How it works / Formal theory

Run discovery as a structured sprint. Days 1-3: stakeholder map — sponsor, champion, end users, data owners, blockers — and workflow shadowing across roles and shifts. Days 3-7: process mapping of the real flow including exceptions, handoffs and waiting time; data inspection for completeness, label quality, access paths and refresh cadence. Week 2: prototype against the riskiest unknown — usually data quality or integration, not model capability — and test it with real users on real cases. Close with a findings readout: quantified pain, scoped use case, success metric, risks and a pilot proposal.

Quantify what you observe:

```
process_cost_per_case = touch_time_minutes x loaded_rate + rework_rate x rework_cost
exception_rate        = cases_leaving_standard_path / total_cases   # often 20-40%
data_readiness        = required_fields_present_and_trusted / required_fields
```

High exception rates change the design: the agent must handle or gracefully escalate the long tail, and eval sets must sample exceptions proportionally. Track discovery cycle time, prototype validation rate and stakeholder coverage — have you met every group that can veto adoption?

## Worked example (hypothetical)

Hypothetical: a bank asks for an agent to speed loan-document checks, estimating two days per file. Shadowing reveals touch time is only 35 minutes; the two days are queueing between three teams, and 30% of files bounce back for missing documents. The valuable intervention is not faster checking but an intake agent that validates completeness at submission and routes exceptions to the right team. Data inspection shows document types are mislabelled in 18% of historical files, so the prototype targets classification first. Two weeks of embedded discovery redirected the project from a marginal summariser to a cycle-time reduction worth modelling in the business case.

Access negotiation is part of discovery craft. Requesting to shadow users, inspect production data and interview sceptics can alarm sponsors who expected a requirements workshop. Frame each request by the decision it informs and the risk it retires, offer confidentiality handling for sensitive observations, and share early findings quickly so the customer sees value before the formal readout. Trust earned here compounds through the whole deployment.

## Comparisons & trade-offs

| Method | Reveals | Watch out for |
| --- | --- | --- |
| User shadowing | Real workflow, workarounds, exceptions | Hawthorne effect; sample across shifts |
| Process mapping | Handoffs, queues, rework loops | Documented process presented as real |
| Data inspection | Completeness, label quality, access | Demo datasets cleaner than production |
| Stakeholder interviews | Champions, blockers, incentives | Sponsor's view mistaken for consensus |
| Rapid prototype | Feasibility of hardest unknown | Polished demo hiding data problems |

## Failure modes & traps

- **Requirements-document discovery:** building to the handbook process while real work happens elsewhere.
- **Sponsor-only access:** never meeting end users or blockers until rollout resistance appears.
- **Clean-data illusion:** prototyping on curated samples; production data quality then sinks the pilot.
- **Exception blindness:** designing for the standard path when 30% of cases leave it.
- **Discovery without end:** weeks of interviews, no prototype, no quantified problem, momentum lost.

## Interview follow-ups

**Q: Enter a customer with fuzzy goals — first two weeks?** A: Stakeholder map and shadowing, real-process mapping with exception rates, data inspection, prototype on the riskiest unknown, then a quantified readout with scoped pilot proposal.

**Q: How do you find blockers?** A: Ask who loses budget, headcount or status if this works; meet them early, understand their legitimate concerns, and design roles for them in the new process.

**Q: What do you prototype first?** A: The hardest unknown — usually data quality, integration or user trust — on real cases, not a polished demo on clean data.

**Q: How do you know discovery is done?** A: Quantified pain, named users and owners, data readiness assessed, success metric agreed and prototype evidence on the key risk.

## Cheat sheet

- Two processes exist: documented and real; deploy against the real one.
- Two-week sprint: stakeholders, shadowing, process map, data inspection, prototype, readout.
- Quantify touch time, queue time, exception rate, data readiness.
- Politics is data: map champions, blockers and budget owners early.
- Prototype the riskiest unknown on real cases.
