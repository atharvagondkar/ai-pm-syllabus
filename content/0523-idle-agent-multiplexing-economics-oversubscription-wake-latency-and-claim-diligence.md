---
title: 'Idle-agent multiplexing economics: oversubscription, wake latency and claim diligence — what 100 agents on 20 workers does and does not prove'
group: Latest — Dec 2026 update
order: 523
---
# Idle-agent multiplexing economics: oversubscription, wake latency and claim diligence — what 100 agents on 20 workers does and does not prove

> Agent platform economics · AI PM

## Definition

**Idle-agent multiplexing** is running many mostly-idle, stateful agent sessions (**actors**) on a much smaller pool of execution slots (**workers**) by snapshotting an actor's memory and files when it goes idle, freeing its worker for someone else, and restoring the snapshot onto any available worker when the actor's next turn arrives. The product problem it solves is real: a coding or research agent works in bursts — a turn takes seconds to minutes, then the human reads, thinks, or goes to lunch — so a dedicated machine per agent reserves memory for waiting, not working. The reference implementation in the seed is **Agent Substrate** (Google-origin, donated to CNCF Sandbox, Apache-2.0, 1.0/GA on GKE): actors run in gVisor or Cloud Hypervisor microVM sandboxes, suspended snapshots live in storage, and a warm worker pool serves whoever wakes next. Logical checkpointing of agent state is covered elsewhere in this syllabus; this lesson is the product economics of the physical layer underneath it — density, wake latency as a user-facing SLO, snapshot storage as a cost line, and how to diligence the headline claims ("100 agents, 20 workers", "designed for millions", "100% open source") before putting them in a roadmap or a pricing page.

> Evidence note: triggered by the seed post (Shubham Saboo, 2026-12-29, https://lnkd.in/p/dnzJcezb) and its linked demo repo, which documents the 100/20 experiment in detail. Mechanism and limit claims below rest on primary documentation (Agent Substrate repo, GKE docs, E2B/Daytona/Modal/Fly docs), not on the seed post. Vendor numbers are labelled vendor claims; hypothetical numbers are labelled.

## Intuition

Think of a hotel that sells 100 rooms but only builds 20 beds, because guests are out sightseeing most of the day and staff can perfectly pack and unpack a guest's room — furniture arrangement included — in under a second. That works until checkout time, when everyone returns at once. Every multiplexing claim is really two claims: an *average* claim (most agents are idle most of the time, so average demand is a small fraction of registered sessions) and a *burst* claim (when many wake together, the queue, the wait, and the failure mode are acceptable). The demo proves the packing works. The product questions — what active fraction to plan for, what wake latency users tolerate, what happens at the burst, and what the packed rooms cost to store — are yours to answer with your own workload data, and they decide whether "80% fewer slots" becomes a lower bill, a lower price, or a support ticket.

## How it works / Formal framework

- **Oversubscription is the headline ratio; active fraction is the planning input.** If $N$ actors share $W$ workers, oversubscription is $N/W$. Workers needed are driven by the fraction of actors active at once, $a$, times a headroom factor $h$ for bursts and imbalance. Sizing to the mean active count guarantees queueing half the time; sizing to a high percentile of concurrent actives is the actual capacity decision, and it is a product decision because it sets wake-wait SLOs.
- **Little's law connects turns to workers.** If actors start active turns at rate $\lambda$ and each turn holds a worker for $T$ seconds on average, mean concurrent actives are $L = \lambda T$. This is how you convert product telemetry (turns per session per day, turn duration) into infrastructure (workers), and how you sanity-check a vendor's density claim against your own usage shape.
- **Snapshot storage is the rent you pay for density.** Every suspended actor stores an effective snapshot size $S_{\text{eff}}$ (after compression/deduplication) for as long as the session lives. Storage cost scales with registered sessions and retention, not with activity — so session TTL and snapshot retention are pricing decisions, and "free while paused" is a vendor subsidy or a storage bill someone is absorbing.
- **Wake latency is a user-visible SLO with a physics floor.** Restoring a snapshot takes at least snapshot bytes divided by restore bandwidth, plus scheduling and runtime overhead. Sub-second resume claims imply cached, delta, or lazily-loaded snapshots and modest workspace sizes; a multi-gigabyte workspace restored cold from object storage cannot beat the bandwidth arithmetic. Quote wake latency by snapshot-size bucket, never as one number.
- **Idle detection is your product logic, not the runtime's.** Agent Substrate explicitly never suspends an actor automatically — the application decides idleness and calls suspend. Suspend too eagerly and users pay wake latency mid-thought; too late and density evaporates. Background jobs and timers freeze on suspend, and open network connections do not survive it, so "pause" semantics leak into product behaviour (a long-running tool call, a database session, an MCP connection all need a reconnect story).
- **Claim diligence: separate the three scales.** (1) The *demo*: 100 synthetic Antigravity SDK agents on 20 worker slots, 110/110 turns, 10/10 designed cross-worker handoffs preserving files and conversation, on a kind cluster on one cloud VM — documented in the repo, capacity only, explicitly not cost/latency/quality. (2) The *design claim*: Google documents Substrate as designed for tens to millions of concurrent agents with millions of suspended snapshots — a vendor design target. (3) The *vendor benchmark*: Google separately reported ~1M RL sandboxes (a <28s burst run with ephemeral settings, and a durable simulated multi-turn run) — vendor-reported, a different workload from long-lived personal coding agents. Merging (1) and (3) into "proven at millions" is the contamination to refuse in reviews and marketing copy.
- **Layer honesty on "open source" and "works with X".** The Substrate runtime and the demo are Apache-2.0; the recorded demo run used Gemini Helium, a proprietary per-token model, on Google Cloud — so "100% open source" is false end-to-end for the stack that produced the headline. Substrate is framework-agnostic and lists Claude Code, Codex and Antigravity, but the fleet demo itself ran Antigravity SDK + Gemini Helium (or a scripted no-model mode); Codex/Claude Code were **untested in that demo**. Runtime compatibility is not demo coverage.

$$ \text{oversubscription} = \frac{N}{W} \qquad W \;\ge\; N \cdot a \cdot h \qquad L = \lambda T $$

$$ \text{snapshot storage cost} = N \cdot S_{\text{eff}} \cdot p_{\text{GB-month}} \qquad t_{\text{wake}} \;\ge\; \frac{S_{\text{eff}}}{B_{\text{restore}}} + t_{\text{schedule}} $$

## Diagram

```text
100 registered actors (sessions, files, conversation)
   |  most idle most of the time: snapshot -> storage, worker freed
   v
+-------------------+      wake request      +------------------+
| Snapshot storage  | ---------------------> | Router / parking |
| (memory + files)  |   restore on any       | queue; 503 if no |
+-------------------+   warm worker          | worker frees up  |
                                             +--------+---------+
                                                      v
                              20 workers (sandboxes) serve whoever is active
                              active fraction a decides if 20 is plenty or a queue
```

## Worked example

Documented demo (not hypothetical): 100 agents, 20 worker slots, oversubscription $100/20 = 5{:}1$, i.e. 80% fewer slots than one-per-agent; 110 turns (100 saves + 10 follow-ups) all finished; all 10 returning agents resumed on a *different* worker by design and passed a row-level file check. The repo states this "measures capacity only" — no cost, latency, or quality claim follows from it.

Hypothetical sizing (illustrative numbers only, labelled as such): a product with $N = 100{,}000$ registered agent sessions, each active 3 minutes per hour on average ($a = 0.05$), turn arrivals $\lambda = 100{,}000/3600 \approx 27.8$ turns/sec, mean turn $T = 180$s. Little's law: $L = 27.8 \times 180 \approx 5{,}000$ mean concurrent actives — consistent with $N \cdot a$. With headroom $h = 1.5$ for bursts, provision $W = 7{,}500$ workers: oversubscription $100{,}000/7{,}500 \approx 13{:}1$, a 92.5% slot reduction versus resident-per-session — *if* the 5% active fraction and its burst shape hold in production. Snapshot storage: at an effective $S_{\text{eff}} = 0.5$ GB per suspended session, storage is $50{,}000$ GB; at an illustrative $p = \$0.02$/GB-month that is $\$1{,}000$/month before requests and egress — small next to 92,500 avoided resident slots, but it grows linearly with registrations and retention even if nobody ever wakes up. Wake floor: restoring 0.5 GB at 1 GB/s effective bandwidth is $\ge 0.5$s before scheduling — so a "<500ms resume" promise needs cache hits, deltas, or lazy loading, and must be measured at your snapshot sizes. Burst check: if 10,000 sessions wake in the same minute (a deploy, a timezone-aligned workday start), demand exceeds 7,500 workers and the excess parks in a queue — Substrate returns HTTP 503 if no worker frees within a configurable limit — so the product needs a stated behaviour: queue with honest wait UX, shed load, or pay for more headroom.

## Failure modes

- **Capacity cosplay:** quoting "80% fewer slots" as "80% lower cost" — the demo itself says capacity only; storage, egress, model tokens, and headroom decide the bill.
- **Scale laundering:** presenting a 100-agent synthetic demo plus a vendor's separate million-sandbox benchmark as one proven result.
- **Average-only sizing:** planning workers from mean active fraction with no burst percentile, then discovering the Monday-morning wake queue.
- **Free-pause pricing:** promising indefinite paused sessions with no TTL while snapshot storage and retention/compliance deletion costs scale with registrations.
- **Wake-latency overpromise:** advertising sub-second resume measured on small cached snapshots to users with multi-gigabyte workspaces.
- **Layer confusion in claims:** "100% open source" for a stack whose headline run used a proprietary model and cloud; "works with Codex/Claude Code" for a demo that tested neither.
- **Invisible pause semantics:** suspending under users with open connections, background jobs, or timers, so "resume exactly where it left off" breaks in ways support cannot explain.

## Decision table

| Primitive | What is preserved | Resume behaviour | Vendor-documented limits to diligence |
|---|---|---|---|
| Filesystem snapshot | Files only (e.g. Fly Sprites checkpoints) | Restart with files; processes/connections fresh | "Resume where it left off" overstates it; restore can be destructive |
| Memory snapshot | Files + memory/processes (E2B pause; Daytona VM-class only; Modal memory snapshots alpha) | Processes continue; network connections drop | Class/alpha restrictions; pause can be refused while a snapshot finishes |
| Actor multiplexing | Memory + files, many actors per worker pool (Agent Substrate) | Restore on any warm worker; request parking, then 503 | App decides idleness; connections/external volumes outside snapshot; self-hosted runtime, not a managed API |
| Logical checkpoint | Application state you serialise (framework checkpointers) | Replay/continue from state; machine is new | You own schema/versioning; in-flight tool/process state is lost |

## Sources

- Seed trigger: Shubham Saboo, 2026-12-29, https://lnkd.in/p/dnzJcezb — 100 Antigravity agents, 20 workers, Sofia/Daniel cross-worker handoff; demo repo https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/advanced_ai_agents/multi_agent_apps/agent_substrate_fleet (recorded run, synthetic names/signups, "measures capacity only"; scripted mode default, Gemini Helium mode billable). The "experiment with a Google engineer" line is author-asserted and uncorroborated in the repo.
- Primary: Agent Substrate repo (Apache-2.0; actor/worker multiplexing, gVisor/microVM, framework-agnostic incl. Claude Code/Codex/Antigravity, ~250 actors/8 pods demo, 10x–30x oversubscription and <500ms resume as vendor claims). https://github.com/agent-substrate/substrate
- Primary: Google Cloud Blog, 2026-11-05 — Substrate/gVisor/OpenRL donated to CNCF Sandbox; 1.0/GA on GKE. https://cloud.google.com/blog/products/containers-kubernetes/open-infrastructure-for-autonomous-agents-comes-to-cncf
- Primary: GKE Agent Substrate docs — suspend snapshots RAM + local files, restore on shared warm pool; never auto-suspends; connections not preserved; external volumes outside snapshot; request parking → 503. https://cloud.google.com/kubernetes-engine/ai-ml/about-agent-substrate
- Primary (vendor limits): E2B persistence https://docs.e2b.dev/sandbox/persistence ; Daytona persistence (memory pause is VM-class only) https://www.daytona.io/docs/en/persistence/ ; Modal sandbox snapshots (memory alpha) https://modal.com/docs/guide/sandbox-snapshots ; Fly Sprites checkpoints (filesystem only) https://docs.fly.io/sprites/concepts/checkpoints
- Vendor benchmark, labelled as such: Google Cloud, 2026-12-17, ~1M RL sandboxes, burst vs durable runs kept separate. https://www.linkedin.com/posts/google-cloud_today-were-expanding-open-source-agent-activity-7539390216684474368-H2Oi
- Cross-site companions: machine-snapshot semantics in AI Engineering, https://atharvagondkar.github.io/ai-engineering-syllabus/0554-machine-snapshot-semantics-filesystem-vs-memory-vs-actor-multiplexing-what-breaks-on-resume.html ; substrate design in System Design, https://atharvagondkar.github.io/system-design-syllabus/0535-design-the-agent-sandbox-substrate-snapshot-hibernate-multiplex-100k-idle-sessions-aws-gcp-azure.html
