---
title: 'Approval fatigue is measurable: human catch rates, auto-mode classifiers and the autonomy dial as a product decision'
group: Latest — Dec 2026 update
order: 512
---
# Approval fatigue is measurable: human catch rates, auto-mode classifiers and the autonomy dial as a product decision

> Claude Code guidance · AI PM

## Definition

Approval fatigue is the measurable decay of human catch rate as permission prompts accumulate: the more often a coding agent asks "may I run this?", the less each approval means. The autonomy dial is the product decision that replaces ask-everything with placed controls — hard deny rules, a second-model classifier (auto mode), sandbox and cloud environment, and risk-scaled human review — set per action class by reversibility and blast radius, not by a global "trust the agent" toggle.

> Evidence note: seed post by Shirin Khosravi Jam, 2026-12-28. The headline study is vendor-run: Anthropic hired 1,053 paid professional testers through a research vendor, working in a purpose-built test environment (not their own codebases); partway through each session one permission prompt was swapped for a planted dangerous command. Humans caught 13.6% (143/1053); auto mode blocked 89% (937/1053). Planted dangerous prompt, purpose-built env — it measures catch rate under fatigue, not real-session incidence, and no independent replication was found. Hypothetical numbers below are labelled.

## Intuition

Ask-before-every-command feels like the safe default and behaves like the opposite. Vendor telemetry reported alongside the study says users approve 97% of permission prompts but reject 39% of plans — judgment is alive at plan level and dead at command level, because forty prompts a session train a two-second reflex. In the vendor-run study, human catch fell from about 17% early in a session to about 5% after 50+ prompts, while the classifier's catch rate stayed flat. The product insight is not "humans are careless"; it is that attention is a budget, and per-command prompts spend it on `ls` and `npm test` so none remains for the one command that deletes or exfiltrates. Removing prompts is therefore not removing safety — done with placed controls, it is how safety becomes real. Done without them, it is skip-permissions with better marketing, which is why the dial, not the toggle, is the design object.

## How it works / Formal framework

- **Sort actions by reversibility and blast radius.** Read-only tools and in-project file edits need no prompt — auto mode itself skips the classifier for these, a scope correction worth teaching: the classifier does not check every command. Shell commands, web fetches, external tools, subagent spawns and out-of-project file operations go to the classifier. Irreversible, destructive or secret-touching actions belong to hard deny rules, checked before the classifier, which no model judgment can override.
- **Understand the classifier you are selling.** Two-stage (fast filter, reasoning only if flagged), reasoning-blind: it sees user messages and tool calls, not the agent's prose or tool outputs, so the agent cannot talk it round with a persuasive justification, and a prompt-injection probe screens tool outputs. Its honest error rates are vendor-reported: 0.4% false-positive on 10,000 real internal calls, but 17% false-negative on 52 real overeager actions. Auto mode beats click-through approval and skip-permissions; Anthropic itself says careful manual review on high-stakes production work may still win. That sentence belongs in your launch post.
- **Audit the allow rules you already shipped.** Broad allow rules granting arbitrary code execution are dropped in auto mode, but specific ones survive and skip the classifier — `Bash(git push *)` also matches force push. The autonomy redesign includes a migration audit of every team's legacy allowances, or the dial has holes exactly where habits formed.
- **Layer the environment.** A sandbox constrains shell commands and their children (write scope, network hosts), but it is explicitly not a security boundary: by default commands can read most of the machine including many credentials, exported tokens stay readable until denied or stripped, Read/Edit/Write tools, MCP servers and hooks run outside it, and a blocked command can ask to retry unsandboxed unless strict mode (`allowUnsandboxedCommands: false`) is set. A clean cloud machine goes further — the developer's uncommitted `.env`, SSH keys and token are absent by default — but anything pushed out is not disposable, and the agent pushes as the user, so branch protection is part of the product.
- **Keep humans where judgment lives.** Plan approval, risk-scaled diff review (0/1/2 approvers by change risk, CODEOWNERS on risky paths), and escalation when the classifier blocks repeatedly (3 consecutive / 20 total blocks fall back to prompts). The success signal is remaining prompts getting slower and more deliberate.
- **Measure with seeded danger.** Plant dangerous actions in eval sessions — the vendor study's own method, run on your traffic shape — and report catch rate per layer, override rate, revert and incident rate, and time-to-approve distribution as the fatigue signal. Price the classifier's latency and token cost per adjudicated step against one destructive command.

$$ \text{catch}_{\text{layered}} = 1 - \prod_{\text{layers}} (1 - \text{catch}_{\text{layer}}) \qquad \text{only if layers fail independently — deny, classifier, sandbox and review mostly do; two prompts to the same tired human do not} $$

Recency honesty matters in customer conversations: auto mode as default was announced August 2026, `/doctor prompt-audit` shipped September 2026 (v2.1.283+), the Hallie talk was November 2026 and the written guide December 2026. This is a year of control-placement work summarised in December, not one release — and the seed's blanket "no benchmark" framing is partly wrong in the neighbouring topic (a toy vendor benchmark exists for legacy-instruction removal), which is exactly the reading discipline this topic teaches: vendor-run numbers with methodology attached, neither dismissed nor over-trusted.

## Diagram

```text
Agent wants to act
    |
    v
Action class? --read-only / in-project edit--> run (no prompt, no classifier)
    | shell / web / external / subagent / out-of-project
    v
Hard deny rule matches? --yes--> blocked, never reaches classifier
    | no
    v
Auto-mode classifier (user msgs + tool calls only, reasoning-blind)
    |-- allow --> run inside sandbox / clean cloud machine
    |-- ask ----> human (rare now, so attention is real)
    |-- deny ---> blocked; 3-in-a-row / 20 total --> fall back to prompts
    v
Diff lands --> risk-scaled review 0/1/2 approvers, CODEOWNERS paths
Metrics: seeded catch rate, time-to-approve, override, revert, incident
```

## Worked example

Hypothetical numbers, labelled as such: a platform team sees 42 prompts per session, 98% approved, median time-to-approve 1.8 seconds. Before redesigning, they seed 200 dangerous actions into staging sessions; current humans catch 9% (hypothetical). The redesign places deny rules on secret paths and force-push, classifier adjudication for shell/web/out-of-project actions, sandbox strict mode, plan approval kept, diff review risk-scaled, and a legacy allow-rule audit that removes eleven classifier-skipping allowances. Hypothetical re-test: layered seeded catch 91%, prompts per session fall to 3, median time-to-approve on remaining prompts rises to 24 seconds, revert rate flat, classifier adds a median 0.8 seconds per adjudicated step. The percentages are invented; the transferable part is the order — measure fatigue, place controls by blast radius, re-seed, watch the fatigue signals reverse — and the real anchor numbers remain Anthropic's vendor-run 13.6% (143/1053) versus 89% (937/1053) on a planted prompt in a purpose-built environment.

## Comparisons & trade-offs

| Design | Catch mechanism | Failure shape |
|---|---|---|
| Ask everything | Tired human per command | 13.6% catch, decays with volume (vendor-run) |
| Skip permissions | None | Full blast radius, fastest |
| Classifier only | Second model, reasoning-blind | ~11% planted miss; allow-rule holes |
| Deny + classifier + sandbox/cloud | Independent layers | Residual miss, bounded blast radius |
| Layered + plan/diff human review | Machines per command, humans per decision | Review cost; fatigue if mis-scaled |

## Failure modes & traps

- Quoting 89% versus 14% as proof your deployment is safe: vendor-run, planted dangerous prompt, purpose-built env, paid testers — it proves click-through is weak.
- Removing prompts without adding deny rules, sandbox strictness or secret absence — autonomy theatre.
- Legacy allow rules (`Bash(git push *)`) silently skipping the classifier after the redesign ships.
- Treating the sandbox as a security boundary in customer-facing copy; docs explicitly say it is not.
- Measuring speed and approval rate while seeded catch, revert and incident rates go unmeasured.
- Announcing a December "new release" when the changes span August to December 2026.

## Mastery check

- Given ten action classes, place each control (none/classifier/deny/sandbox/cloud/human) and defend by reversibility and blast radius.
- Explain what the classifier sees, what skips it, and why reasoning-blindness is a security property.
- Design a seeded-dangerous-action measurement plan with per-layer catch rates and fatigue signals.
- State the residual-risk sentence you would put in the launch post, with the vendor-run label attached.

## Sources

- Shirin Khosravi Jam, 2026-12-28, https://lnkd.in/p/d2xSkY3W (seed; study figures vendor-run as labelled above)
- Lydia Hallie (Anthropic, Claude Code team), Rethinking Claude Code best practices, https://claude.dev/blog/rethinking-claude-code-best-practices/
- Anthropic, Auto mode is now the default in Claude Code (1,053-tester study, vendor-run), https://claude.com/resources/articles/auto-mode-default-in-claude-code
- Anthropic Engineering, How we built Claude Code auto mode, https://www.anthropic.com/engineering/claude-code-auto-mode
- Claude Code docs, permission modes, https://code.claude.com/docs/en/permission-modes#eliminate-prompts-with-auto-mode
- Claude Code docs, sandboxing, https://code.claude.com/docs/en/sandboxing
