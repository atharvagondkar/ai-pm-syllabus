---
title: Serving-stack landscape awareness: SGLang, TensorRT-LLM, Dynamo, llama.cpp vs vLLM
group: Latest — Dec 2026 update
order: 397
---
# Serving-stack landscape awareness: SGLang, TensorRT-LLM, Dynamo, llama.cpp vs vLLM

> L11. Inference economics & vLLM for PMs (2026)

## Definition
The LLM serving-stack landscape includes vLLM (broad open-source serving), SGLang (optimised for structured generation and complex prompting programs), TensorRT-LLM (NVIDIA's high-performance inference library), NVIDIA Dynamo (datacentre-scale orchestration of disaggregated serving), and llama.cpp (efficient local/edge inference, including CPU and consumer GPUs). PM awareness means knowing each niche well enough to challenge engineering and vendor choices, and to benchmark on your workload rather than trusting published charts.

## Intuition
These are vehicle classes, not rivals for one job: a delivery van, a race car, a fleet-management system, and a bicycle. Asking "which is best?" without the route — model, hardware, latency SLO, workload shape — guarantees a confident wrong answer.

## Diagram

```text
vLLM | SGLang | TensorRT-LLM | Dynamo | llama.cpp (edge)
  choose on: model support, latency/throughput, ops burden, licence
```

## How it works / Formal theory
Differentiate on dimensions a PM can interrogate. Model support breadth and day-one lag for new architectures: broad engines cover more models sooner; optimised stacks may lag or require conversion. Hardware affinity: TensorRT-LLM and Dynamo assume NVIDIA datacentre GPUs and extract maximum performance there; llama.cpp targets CPUs, Apple silicon, and consumer GPUs with aggressive quantisation formats. Workload fit: SGLang's strengths include structured/constrained generation and program-like prompting with shared prefixes; vLLM is the general-purpose default with strong batching, paging, and prefix caching; Dynamo-class systems orchestrate disaggregated prefill/decode and KV-aware routing across large fleets. Operational surface: deployment complexity, observability hooks, autoscaling integration, community/maintenance health, and hiring familiarity. The evaluation method is invariant across stacks:

```
benchmark = your model + your prompt/output length distribution + your concurrency
report    = TTFT/TPOT percentiles, throughput at SLO, cost per successful task,
            quality parity check (kernels/quantisation can shift outputs)
```

Vendor charts typically use favourable sequence lengths, batch sizes, and precision; a 2× claim at batch 256 and short outputs may invert at your batch 24 with long documents. Lock-in assessment: model format conversions, custom kernels, and orchestration dependencies raise switching costs; OpenAI-compatible APIs at the boundary contain application-level lock-in even when the engine differs. Roadmap risk cuts both ways: betting on a fast-moving stack gains features early and absorbs breaking changes; the PM tracks release cadence and support model as product risk.

## Worked example
Hypothetical: a team must choose serving for two products. Product A: cloud chat on NVIDIA GPUs, high concurrency, strict TPOT — vLLM and TensorRT-LLM are benchmarked on production-like traffic; TensorRT-LLM shows 18% higher throughput at SLO but requires model conversion steps that delayed a recent model upgrade by two weeks in a sister team. Product B: offline desktop assistant — llama.cpp with INT4 quantisation runs acceptably on target laptops, something no datacentre stack addresses. Decision: vLLM for A (operational simplicity and model agility outweigh 18% throughput at current scale, revisit at 5× volume), llama.cpp for B. The decision record states the revisit trigger, so the choice is a dated hypothesis, not tribal loyalty.

## Comparisons & trade-offs
| Stack | Niche | Strength | Watch out |
|---|---|---|---|
| vLLM | General cloud serving | Broad models, batching, prefix cache, community | Peak performance may trail vendor stacks |
| SGLang | Structured generation, complex prompts | Constrained decoding, prefix sharing | Smaller ecosystem than vLLM |
| TensorRT-LLM | NVIDIA datacentre performance | Maximum throughput/latency on NVIDIA | Conversion workflow, NVIDIA lock-in |
| Dynamo-class | Fleet orchestration, disaggregation | Datacentre-scale efficiency | Complexity justified only at scale |
| llama.cpp | Edge/local/CPU | Runs anywhere, quantised formats | Datacentre throughput not the goal |

## Failure modes & traps
- **Chart-driven selection:** vendor benchmarks at alien batch/sequence settings deciding a fleet architecture.
- **Ignoring model-support lag:** chosen stack cannot serve the next model for weeks after release.
- **Quality drift by kernel:** quantisation/kernel differences shift outputs; rerun eval gates per stack.
- **Lock-in by conversion:** proprietary model formats and orchestration making exit a re-platforming project.
- **Scale mismatch:** datacentre orchestration adopted for a handful of GPUs, or edge engine stretched into fleet serving.

Team capability is part of the stack decision: an engine nobody on the team has operated carries ramp-up and on-call risk that belongs in the comparison alongside throughput. Community health matters similarly — release cadence, issue responsiveness, and the breadth of models supported predict whether next quarter's model works on day one. Revisit the choice on triggers rather than anniversaries: volume multiplying, new hardware generation, a model architecture your stack supports late, or structured-generation requirements emerging. A serving stack is a renewable decision, and the benchmark harness you built for selection becomes the regression test for every future switch.

## Interview follow-ups
**Q: How do you choose a serving stack?** A: Benchmark candidates on your model, length distribution, and concurrency at your latency SLO; compare cost per successful task, model-support lag, operations, and lock-in; record revisit triggers.
**Q: vLLM versus TensorRT-LLM?** A: General-purpose breadth and agility versus NVIDIA-optimised peak performance with conversion overhead; scale and upgrade cadence decide.
**Q: Where does SGLang fit?** A: Structured/constrained generation and program-like multi-call prompting where its runtime optimisations shine.
**Q: When llama.cpp?** A: On-device/edge/local inference, CPU or consumer hardware, privacy/offline requirements.
**Q: What is Dynamo-class tooling for?** A: Orchestrating disaggregated serving across large GPU fleets; complexity pays at datacentre scale.

## Cheat sheet
- Niches: vLLM general, SGLang structured, TensorRT-LLM NVIDIA peak, Dynamo fleet orchestration, llama.cpp edge.
- Benchmark your workload at your SLO; vendor charts do not transfer.
- Compare cost per successful task, model-support lag, ops burden, lock-in.
- OpenAI-compatible boundary contains application lock-in.
- Record decision + revisit trigger (volume, hardware, model change).
