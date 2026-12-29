---
title: 'Corpus authority and conflict policy as a product decision: manuals vs tickets vs policies — which source wins, effective dates, and when to abstain or escalate'
group: Latest — Dec 2026 update
order: 507
---

# Corpus authority and conflict policy as a product decision: manuals vs tickets vs policies — which source wins, effective dates, and when to abstain or escalate

> Advanced RAG hybrid search · AI PM

## Definition

A corpus authority and conflict policy is the product specification that decides, when retrieved evidence disagrees, which source wins, what the user is shown, and when the product must abstain or escalate to a human instead of answering. In an enterprise support corpus the sources are heterogeneous by design: approved policies and manuals carry authority and effective dates, resolved incident tickets carry recency and real-world fixes, wikis and drafts carry neither reliably. Hybrid retrieval — BM25 for exact error codes and policy numbers, dense vectors for paraphrase, reciprocal rank fusion, cross-encoder reranking — ranks passages by relevance to the query. Relevance is not authority. The most similar passage to "what is the refund window" is often a stale ticket that granted an exception, and an answer built on it is confidently wrong with a citation attached, which is worse than no answer because the citation manufactures trust.

> Evidence note: seed post by Sujan Kumar Reddy Vuyyuru, 2026-12-27 (enterprise support hybrid BM25+dense, RRF, rerank, ACL, citations, abstain); creator claims are author-claimed/unverified. Hypothetical numbers are labelled.

## Intuition

Think of the copilot as a new support hire with perfect recall and no judgment about seniority. It has read every policy ever written, including the superseded ones, every ticket including the one-off goodwill exceptions, and every draft nobody approved. Asked a question, it answers from whatever it read most recently or whatever sounds most like the question. A human manager fixes this not with better memory but with rules: the current policy beats an old ticket, an exception is not a rule, if two current policies disagree you ask the policy owner, and you never quote a document the customer is not allowed to see. Those rules are the authority policy, and they are a product decision — owned by the PM with legal, support operations and the document owners — not a prompt-engineering detail. Engineering implements the policy in metadata, ranking and generation gates; the PM decides what the tiers are, what counts as a material conflict, and what abstention costs versus a wrong answer.

## How it works / Formal framework

- **Trust tiers by source type, written down.** A typical ordering: current approved policy or manual, approved runbook, resolved ticket, internal wiki, draft or chat. Tiers are adjusted by applicability first — a policy for another region, product version or customer tier does not compete at all, however authoritative. Applicability gates, then tier compares.
- **Effective-date and superseded-by precedence.** Within a tier, the source in force on the relevant date wins. Expired or superseded evidence is excluded or explicitly demoted before generation, never silently mixed with current evidence. Every chunk therefore carries effective-from/to dates, version and superseded-by links as ingestion metadata, and "stale-source citation rate" becomes a measurable product metric.
- **Conflict surfacing as UX.** Three behaviours, chosen by policy: resolve silently when precedence is clear (current policy over old ticket) but cite the winner; answer with the conflict labelled when stakes are low or the loser is informative (policy says 14 days, tickets show goodwill exceptions — say both, labelled); abstain and escalate when same-tier current sources materially conflict or the action is high-stakes (money movement, safety, compliance). Silent resolution of a material conflict is the failure mode; the user cannot audit a choice they cannot see.
- **Abstain/escalate policy with an owner.** Abstention is a designed output with a next step: route to the policy owner, open a ticket with an evidence pack (both conflicting sources cited), or hand to a human agent. Abstention wording must never confirm that restricted documents exist — "in the documents you have access to" is the scoped phrasing. Measure abstention precision (of abstentions, how many were correct) against answer coverage, so tightening the policy shows its cost.
- **Slice metrics by source type and conflict.** Aggregate answer quality hides authority failures. Dashboard by source type cited, conflict rate, stale-source citation rate, escalation rate and resolution time, and golden conflict cases — curated questions where sources deliberately disagree with a known expected answer/abstain/escalate outcome — run on every corpus or ranking change.

$$ \text{precedence} = \text{applicability gate} \;\succ\; \text{trust tier} \;\succ\; \text{effective date} \;\succ\; \text{relevance score} \qquad \text{material same-tier conflict} \Rightarrow \text{abstain + escalate} $$

The ordering in that formula is the whole lesson: relevance, the thing retrieval optimises, is the last tiebreaker, not the first. A PM review for a knowledge product should therefore ask for the authority table (source type by applicability by effective-date rule by conflict behaviour), the golden conflict set, and the slice dashboard — three artefacts. If the team can only show aggregate recall and a demo, the authority policy does not exist yet, whatever the retrieval stack looks like.

## Diagram

```text
Query -> ACL-filtered hybrid retrieval (BM25 + dense, RRF, rerank)
              |
              v
     Applicability gate (product / region / version / tier)
              |
              v
     Effective-date gate (expired / superseded excluded or demoted)
              |
              v
     Trust-tier precedence (policy > runbook > ticket > wiki > draft)
              |
      +-------+--------+----------------+
      |                |                |
  clear winner    low-stakes       material same-tier
      |            conflict         conflict / high stakes
      v                v                v
  answer, cite    answer with      abstain + escalate
  the winner      conflict         with evidence pack
                  labelled         (both sources cited)
```

## Worked example

Hypothetical numbers, labelled as such: a refund question retrieves the expired 2024 policy (30-day window), the current 2026 EU policy (14 days) and three resolved tickets granting 30 days as goodwill. Applicability gates to EU sources, the effective-date gate excludes the 2024 policy, tier precedence puts the current policy above tickets, and the answer cites the 2026 policy while labelling ticket goodwill as exception, not rule. Had two current same-tier policies conflicted, the copilot would abstain and escalate to the policy owner with both cited. In the team's eval, stale-source citation rate falls from a hypothetical 6% to under 1% after effective-date gating, while abstention precision is tracked so the coverage cost of caution stays visible. Numbers are invented; precedence-before-generation is the lesson.

## Comparisons & trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Pure relevance ranking | Homogeneous, current corpus | Heterogeneous sources; stale tickets outrank policy |
| Authority policy in code/metadata | Auditable precedence, testable golden cases | Needs metadata discipline at ingestion |
| LLM judges conflicts in prompt | Fast to prototype, low stakes | Sampling-dependent, unauditable, untestable |
| Authoritative corpus only (drop tickets) | Policy fully covers the domain | Loses error-code fixes and long-tail resolutions |

## Traps

- Treating citation presence as correctness — a cited stale ticket is still wrong.
- Storing effective dates as metadata but never enforcing them in ranking or generation.
- Letting abstention wording leak that restricted documents exist.
- Optimising aggregate answer quality while stale-source citations concentrate in high-stakes slices.
- Leaving tier ownership undecided, so every conflict becomes an engineering judgment call.

## Follow-ups

**1. Who owns the authority table?** The PM with document owners, support operations and legal/compliance; engineering implements and instruments it. Unowned tiers drift into prompt folklore.

**2. When is silent resolution acceptable?** When precedence is unambiguous and stakes are low — current policy over old ticket — with the winner cited. Material or same-tier conflict is surfaced or escalated.

**3. How do you measure whether the policy works?** Golden conflict cases, stale-source citation rate, abstention precision vs coverage, escalation rate and slice metrics by source type.

**4. What metadata must ingestion guarantee?** Source type/tier, applicability (product/region/version/customer tier), effective dates, superseded-by links, owner and ACLs on every chunk.

**5. Tickets contradict policy because policy is wrong. Then what?** Escalation is also a feedback channel: repeated ticket-over-policy conflicts flag the policy for owner review; the copilot still answers from policy until it changes.

## Mastery check

Write the authority table for one support corpus — source type, applicability, effective-date rule, conflict behaviour — plus three golden conflict cases with expected answer, labelled-conflict and abstain/escalate outcomes, and name the slice metrics that would prove the policy holds in production.

## Sources

- Seed post, Sujan Kumar Reddy Vuyyuru, 2026-12-27 — https://lnkd.in/p/duFyEhSJ (author-claimed/unverified)
- Ritesh Singh (slug-derived name), manuals + tickets + policies + versions framing — https://www.linkedin.com/posts/ritesh-singh-3604b5b7_rag-advancedrag-agenticai-activity-7502763021220564992-T14o (author-claimed/unverified)
- WeaveAI Labs (company page), citation-checked refusal as designed output — https://www.linkedin.com/posts/weaveai-labs_rag-groundedai-aiengineering-activity-7510588517719257088--Z6t (author-claimed/unverified)
- Cormack, Clarke & Büttcher, Reciprocal Rank Fusion, SIGIR 2009 — https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf
