---
title: Serving-stack landscape awareness: SGLang, TensorRT-LLM, Dynamo, llama.cpp vs vLLM
group: Latest — Dec 2026 update
order: 397
---

# Serving-stack landscape awareness: SGLang, TensorRT-LLM, Dynamo, llama.cpp vs vLLM

> Expert rewrite (Dec 2026). Bundled sub-concepts are split and treated separately below. Hypothetical numbers are labelled as such; verify fast-moving product facts against the primary sources at the end before making commitments.

## 1. Definition
The LLM serving-stack landscape includes vLLM (broad open-source serving), SGLang (optimised for structured generation and complex prompting programs), TensorRT-LLM (NVIDIA's high-performance inference library), NVIDIA Dynamo (datacentre-scale orchestration of disaggregated serving), and llama.cpp (efficient local/edge inference, including CPU and consumer GPUs). PM awareness means knowing each niche well enough to challenge engineering and vendor choices, and to benchmark on your workload rather than trusting published charts.

## 2. Intuition
These are vehicle classes, not rivals for one job: a delivery van, a race car, a fleet-management system, and a bicycle. Asking "which is best?" without the route — model, hardware, latency SLO, workload shape — guarantees a confident wrong answer.

## 3. Split the bundle: sub-concepts treated separately
This topic bundles distinct concepts that fail independently and must be measured independently. Conflating them is the most common source of vague roadmaps and un-diagnosable quality problems.

| Sub-concept | What it owns | Failure if neglected |
|---|---|---|
| vLLM | Broad hardware/model support, PagedAttention, OpenAI-compatible serving; the default open baseline. | See failure table in section 9 |
| SGLang / TensorRT-LLM | SGLang: structured generation and prefix-heavy workloads; TensorRT-LLM: NVIDIA-optimised performance, tighter coupling. | See failure table in section 9 |
| Dynamo / llama.cpp | Dynamo: datacentre-scale disaggregated orchestration; llama.cpp: CPU/edge/local inference. | See failure table in section 9 |

### 3.1 vLLM
Broad hardware/model support, PagedAttention, OpenAI-compatible serving; the default open baseline. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.2 SGLang / TensorRT-LLM
SGLang: structured generation and prefix-heavy workloads; TensorRT-LLM: NVIDIA-optimised performance, tighter coupling. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

### 3.3 Dynamo / llama.cpp
Dynamo: datacentre-scale disaggregated orchestration; llama.cpp: CPU/edge/local inference. In design reviews, require a named owner, a metric and an eval or acceptance test for this sub-concept specifically; a green aggregate score must never be allowed to certify it implicitly.

## 4. Diagram
<svg viewBox="0 0 800 150" width="100%" role="img" aria-label="Serving-stack landscape awareness: SGLang, TensorRT-LLM, Dynamo, llama.cpp vs vLLM diagram"><rect x="10" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="95" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="95" dy="0">vLLM</tspan></text><text x="188" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="205" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="290" y="62" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="290" dy="0">SGLang /</tspan><tspan x="290" dy="15">TensorRT-LLM</tspan></text><text x="383" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="400" y="35" width="170" height="80" rx="10" fill="#1f6feb"/><text x="485" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="485" dy="0">Dynamo / llama.cpp</tspan></text><text x="578" y="82" font-size="20" fill="currentColor">&#8594;</text><rect x="595" y="35" width="170" height="80" rx="10" fill="#238636"/><text x="680" y="72" text-anchor="middle" font-size="13" fill="#ffffff"><tspan x="680" dy="0">Measured outcome</tspan></text></svg>

Read left to right: each stage can cap the outcome independently, so instrumentation and eval gates belong at every arrow, not only at the final answer.

## 5. How it works
Differentiate on dimensions a PM can interrogate. Model support breadth and day-one lag for new architectures: broad engines cover more models sooner; optimised stacks may lag or require conversion. Hardware affinity: TensorRT-LLM and Dynamo assume NVIDIA datacentre GPUs and extract maximum performance there; llama.cpp targets CPUs, Apple silicon, and consumer GPUs with aggressive quantisation formats. Workload fit: SGLang's strengths include structured/constrained generation and program-like prompting with shared prefixes; vLLM is the general-purpose default with strong batching, paging, and prefix caching; Dynamo-class systems orchestrate disaggregated prefill/decode and KV-aware routing across large fleets. Operational surface: deployment complexity, observability hooks, autoscaling integration, community/maintenance health, and hiring familiarity. The evaluation method is invariant across stacks:

```
benchmark = your model + your prompt/output length distribution + your concurrency
report    = TTFT/TPOT percentiles, throughput at SLO, cost per successful task,
            quality parity check (kernels/quantisation can shift outputs)
```

Vendor charts typically use favourable sequence lengths, batch sizes, and precision; a 2× claim at batch 256 and short outputs may invert at your batch 24 with long documents. Lock-in assessment: model format conversions, custom kernels, and orchestration dependencies raise switching costs; OpenAI-compatible APIs at the boundary contain application-level lock-in even when the engine differs. Roadmap risk cuts both ways: betting on a fast-moving stack gains features early and absorbs breaking changes; the PM tracks release cadence and support model as product risk.

## 6. Deep mechanism: what experts actually manage
Serving stacks differ in optimisation target, not just speed. vLLM is the generalist baseline with wide model/hardware coverage. SGLang emphasises structured outputs, constrained decoding and RadixAttention-style prefix reuse for programmatic LLM workloads. TensorRT-LLM extracts maximum NVIDIA performance with engine compilation, at portability and iteration-speed cost. NVIDIA Dynamo orchestrates disaggregated prefill/decode and KV routing at datacentre scale. llama.cpp targets CPU and edge devices with aggressive quantisation. PM evaluation should benchmark on your workload shape — prompt/output lengths, concurrency, structured-output share, prefix reuse — and weigh operational maturity, licence, hiring familiarity and exit cost alongside tokens/second.

Inference serving converts model quality into delivered product under latency, throughput and cost constraints. The governing physics: prefill is compute-bound, decode is memory-bandwidth-bound, KV cache consumes the memory that determines concurrency. Every serving technique — paging, batching, caching, speculation, quantisation, disaggregation — trades among quality, latency, throughput and operational complexity. PM fluency means reading the frontier curves for your workload shape and choosing operating points per product tier, not quoting vendor peak tokens per second.

## 7. Formal model (KaTeX)
$$
\text{Stack score}=\sum_i w_i \cdot \text{score}_i,\quad i\in\{\text{perf, quality, ops, portability, ecosystem}\}
$$

Weighted scoring with weights set by product constraints before benchmarking, so the fastest stack does not win by default.

Use the model live: state assumptions, plug in segment numbers, and show sensitivity. A formula recited without numbers is decoration; a formula with your traffic, quality and cost inputs is a decision tool. Inline, the same discipline applies to $\text{cost per success} = \text{attempt cost} / P(\text{success})$ — always divide by success, never quote attempt cost alone.

## 8. Worked examples
### 8.1 Worked example
Hypothetical: a team must choose serving for two products. Product A: cloud chat on NVIDIA GPUs, high concurrency, strict TPOT — vLLM and TensorRT-LLM are benchmarked on production-like traffic; TensorRT-LLM shows 18% higher throughput at SLO but requires model conversion steps that delayed a recent model upgrade by two weeks in a sister team. Product B: offline desktop assistant — llama.cpp with INT4 quantisation runs acceptably on target laptops, something no datacentre stack addresses. Decision: vLLM for A (operational simplicity and model agility outweigh 18% throughput at current scale, revisit at 5× volume), llama.cpp for B. The decision record states the revisit trigger, so the choice is a dated hypothesis, not tribal loyalty.

### 8.2 Second worked example (hypothetical, arithmetic shown)
Hypothetical evaluation for a structured-extraction workload (JSON outputs, shared 3k prefix, batch 64): SGLang throughput 1.35x vLLM with constrained decoding eliminating 4% parse failures; TensorRT-LLM 1.5x vLLM but engine rebuild per model update adds 2 days to release cycle; llama.cpp irrelevant at this scale, chosen separately for an offline desktop feature. Decision: SGLang for extraction service, vLLM retained as general platform, TensorRT-LLM revisited if volume triples. Benchmarks run on production-shaped traffic; vendor numbers used only for shortlisting.

## 9. Comparisons, trade-offs and failure modes
| Stack | Niche | Strength | Watch out |
|---|---|---|---|
| vLLM | General cloud serving | Broad models, batching, prefix cache, community | Peak performance may trail vendor stacks |
| SGLang | Structured generation, complex prompts | Constrained decoding, prefix sharing | Smaller ecosystem than vLLM |
| TensorRT-LLM | NVIDIA datacentre performance | Maximum throughput/latency on NVIDIA | Conversion workflow, NVIDIA lock-in |
| Dynamo-class | Fleet orchestration, disaggregation | Datacentre-scale efficiency | Complexity justified only at scale |
| llama.cpp | Edge/local/CPU | Runs anywhere, quantised formats | Datacentre throughput not the goal |

### Failure modes: detection and mitigation

| Failure | Description | Detection | Mitigation |
|---|---|---|---|
| Chart-driven selection | **Chart-driven selection:** vendor benchmarks at alien batch/sequence settings deciding a fleet architecture. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Ignoring model-support lag | **Ignoring model-support lag:** chosen stack cannot serve the next model for weeks after release. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Quality drift by kernel | **Quality drift by kernel:** quantisation/kernel differences shift outputs; rerun eval gates per stack. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Lock-in by conversion | **Lock-in by conversion:** proprietary model formats and orchestration making exit a re-platforming project. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |
| Scale mismatch | **Scale mismatch:** datacentre orchestration adopted for a handful of GPUs, or edge engine stretched into fleet serving. | Slice metric / audit / eval case named for this failure | Owner assigned; regression case added before fix is claimed |

- **Chart-driven selection:** vendor benchmarks at alien batch/sequence settings deciding a fleet architecture.
- **Ignoring model-support lag:** chosen stack cannot serve the next model for weeks after release.
- **Quality drift by kernel:** quantisation/kernel differences shift outputs; rerun eval gates per stack.
- **Lock-in by conversion:** proprietary model formats and orchestration making exit a re-platforming project.
- **Scale mismatch:** datacentre orchestration adopted for a handful of GPUs, or edge engine stretched into fleet serving.

Team capability is part of the stack decision: an engine nobody on the team has operated carries ramp-up and on-call risk that belongs in the comparison alongside throughput. Community health matters similarly — release cadence, issue responsiveness, and the breadth of models supported predict whether next quarter's model works on day one. Revisit the choice on triggers rather than anniversaries: volume multiplying, new hardware generation, a model architecture your stack supports late, or structured-generation requirements emerging. A serving stack is a renewable decision, and the benchmark harness you built for selection becomes the regression test for every future switch.

## 10. Decision table

| Situation | Expert move | Trap avoided |
|---|---|---|
| Latency SLO missed at peak | Batch/chunk settings, capacity headroom, tier separation | Throughput benchmarks hiding queueing |
| Cost/token above plan | Utilisation, cache hit rate, output length, retries | Buying GPUs to fix prompt architecture |
| Context-length feature requested | KV arithmetic, quantisation, concurrency impact | Promising context the fleet cannot serve |
| New serving technique proposed | Benchmark on own workload shape at SLO | Adopting peak-number marketing |

## 11. Code / artefact

```python
# Capacity maths every AI PM should be able to run live
def kv_gb_per_sequence(layers, kv_heads, head_dim, tokens, bytes_per_elem=2):
    return 2 * layers * kv_heads * head_dim * tokens * bytes_per_elem / 1e9

def gpus_needed(peak_tok_s, tok_s_per_gpu_at_slo, target_utilisation):
    import math
    return math.ceil(peak_tok_s / (tok_s_per_gpu_at_slo * target_utilisation))

def cost_per_success(attempt_cost, success_rate):
    return attempt_cost / success_rate

# Example: 40 layers, 8 KV heads, head_dim 128, 32k context, FP16
print(round(kv_gb_per_sequence(40, 8, 128, 32768), 2), "GB KV per sequence")
```

Treat this as a specification sketch: adapt names to your stack, but keep the invariants — slice-level reporting, version attribution, explicit gates and cost accounting are not optional extras.

## 12. PM decisions and metrics

| Metric | Why it matters | Review cadence |
|---|---|---|
| throughput on own workload shape | Directly tied to vllm and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| structured-output failure rate | Directly tied to sglang / tensorrt-llm and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| model-update lead time | Directly tied to dynamo / llama.cpp and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| operational incidents by stack | Directly tied to vllm and to user/business outcome | Weekly in build/pilot; monthly in steady state |
| portability/exit assessment | Directly tied to sglang / tensorrt-llm and to user/business outcome | Weekly in build/pilot; monthly in steady state |

PM ownership checklist: define quality and thresholds before building; instrument attribution (user, segment, version, cost) from day one; pre-commit expand/iterate/stop rules; publish slice results including the worst slice; and revisit the decision when model, price or traffic mix changes materially. The roadmap item is never just the feature — it is feature plus eval plus instrumentation plus rollout and rollback plan.

## 13. Interview questions with model answers and follow-ups
**Q: How do you choose a serving stack?** A: Benchmark candidates on your model, length distribution, and concurrency at your latency SLO; compare cost per successful task, model-support lag, operations, and lock-in; record revisit triggers.
**Q: vLLM versus TensorRT-LLM?** A: General-purpose breadth and agility versus NVIDIA-optimised peak performance with conversion overhead; scale and upgrade cadence decide.
**Q: Where does SGLang fit?** A: Structured/constrained generation and program-like multi-call prompting where its runtime optimisations shine.
**Q: When llama.cpp?** A: On-device/edge/local inference, CPU or consumer hardware, privacy/offline requirements.
**Q: What is Dynamo-class tooling for?** A: Orchestrating disaggregated serving across large GPU fleets; complexity pays at datacentre scale.

**Q: Why does decode speed depend on batch size?** A: Decode is bandwidth-bound: weights are loaded per step and amortised across batch sequences. Larger batches raise throughput while per-user token rate falls past saturation.

**Q: When does self-hosting beat APIs on cost?** A: Above break-even volume at achievable utilisation, fully loaded with operations and idle capacity. Below it, justify by control/privacy/customisation explicitly.

**Q: What breaks first as context grows?** A: KV memory and prefill latency: concurrency collapses and TTFT rises. Price context features with KV arithmetic before committing.

Follow-up discipline: expect the interviewer to change one variable — volume x10, stakes regulated, latency halved, budget cut — and re-run your arithmetic live. Practise stating assumptions first, then numbers, then the decision and its reversal trigger.

## 14. Practice problems with solutions
**Problem 1.** TTFT 0.8s, TPOT 45ms, output 600 tokens. Total latency?

**Solution.** About 0.8 + 0.045x600 = 27.8s. Suitable for async generation, not interactive chat; shorten output, stream with partial value, or cut TPOT.

**Problem 2.** Attempt cost USD 0.020, success 70% versus rival USD 0.013, success 52%. Cheaper per success?

**Solution.** First: 0.020/0.70 = USD 0.0286. Rival: 0.013/0.52 = USD 0.0250. Rival wins per success despite lower reliability — if retry UX and severe-error rates allow.

**Problem 3.** Peak 24,000 tok/s, per-GPU 3,000 tok/s at SLO, target utilisation 60%. Fleet?

**Solution.** 24,000/(3,000x0.6) = 13.3, so 14 GPUs peak; then model trough utilisation and autoscaling economics.

**Problem 4 (topic-specific).** Using the formal model in section 7, insert your own segment numbers for serving-stack landscape awareness and identify which variable has the largest sensitivity.

**Solution.** Vary one variable at a time across its plausible range; the variable whose range swings the decision is where measurement investment belongs. If no variable swings the decision, the decision is robust — say so and move on.

## 15. Cheat sheet
- Niches: vLLM general, SGLang structured, TensorRT-LLM NVIDIA peak, Dynamo fleet orchestration, llama.cpp edge.
- Benchmark your workload at your SLO; vendor charts do not transfer.
- Compare cost per successful task, model-support lag, ops burden, lock-in.
- OpenAI-compatible boundary contains application lock-in.
- Record decision + revisit trigger (volume, hardware, model change).
- Split the bundle: vLLM; SGLang / TensorRT-LLM; Dynamo / llama.cpp — own and measure each separately.
- Gate on slices and lower confidence bounds, not aggregates and point estimates.
- Quote cost per successful outcome at a latency/quality SLO, never raw attempt cost.

## 16. Mastery check
- Explain each sub-concept in section 3 without notes, with one failure example each.
- Reproduce the section 8.2 arithmetic with different inputs and state the sensitivity.
- Name the metric that would first reveal each failure in section 9, and its owner.
- State the expand/iterate/stop rule you would pre-commit for a pilot of this capability.

## Sources
- Kwon et al., Efficient Memory Management for Large Language Model Serving with PagedAttention, SOSP 2023 (arXiv:2309.06180).
- vLLM documentation (docs.vllm.ai) — serving configuration, prefix caching, speculative decoding, metrics; verify flags against your installed version.
- Leviathan et al., Fast Inference from Transformers via Speculative Decoding, ICML 2023 (arXiv:2211.17192).
- Orca (Yu et al., OSDI 2022) — iteration-level scheduling lineage for continuous batching.
- Hypothetical examples in this page are illustrative arithmetic, not reported customer results.
