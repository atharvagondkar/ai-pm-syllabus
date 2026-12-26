---
title: Computer Vision: Classification, Detection & Segmentation — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 104.1
---

# Computer Vision: Classification, Detection & Segmentation — Complete Deep Dive

Computer vision tasks form a granularity ladder: classification labels whole image, detection localises objects with bounding boxes, segmentation labels every pixel (semantic/instance/panoptic), pose/keypoints locate landmarks. CNNs brought locality/translation inductive bias; Vision Transformers brought attention scaling; modern detectors (YOLO, DETR family) balance accuracy/latency for real-time use. This lesson derives convolution, IoU/mAP evaluation, anchor-free detection, segmentation metrics, data augmentation/annotation economics, domain shift (camera, lighting, geography), edge deployment, and slice evaluation across conditions and demographics where relevant. OCR/document AI and face/liveness KYC follow as specialised lessons 0104b/c.

This lesson is written to expert depth for an AI product manager: intuition first, then the formal core with derivations in KaTeX, a fully worked numerical example, runnable-style code, comparisons, failure modes, product decisions, interview questions with model answers, practice problems with solutions, and a cheat sheet. Read it actively — recompute every number, and for each formula ask what decision it changes, what assumption it hides, and what breaks when that assumption fails in production data.

## 1. Intuition and mental model

Classification: 'cat in image?' Detection: 'where are cats, boxes?' Segmentation: 'which pixels are each cat?' Finer granularity costs annotation, compute, evaluation complexity — choose coarsest output product decision needs. Convolution slides learned filters detecting edges/textures/parts everywhere, weight sharing sample efficient. ViT splits image patches as tokens, attention relations global, data hungry pretraining. Real systems cascade: detect region, classify crop, segment mask, track across video frames. Failure concentrated conditions: night, occlusion, small objects, rare classes, camera shift.

<svg viewBox="0 0 640 170" width="100%" height="auto" role="img" aria-label="Flow diagram: Image / video frames to CNN / ViT backbone to Class / boxes / masks to Evaluate IoU &amp; slices" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="85" dy="0">Image / video</tspan><tspan x="85" dy="16">frames</tspan></text>
<line x1="152" y1="80" x2="171" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="175" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="240" dy="0">CNN / ViT</tspan><tspan x="240" dy="16">backbone</tspan></text>
<line x1="307" y1="80" x2="326" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="330" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="395" dy="0">Class / boxes /</tspan><tspan x="395" dy="16">masks</tspan></text>
<line x1="462" y1="80" x2="481" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="485" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="550" dy="0">Evaluate IoU &amp;</tspan><tspan x="550" dy="16">slices</tspan></text>
</svg>

*Figure 1: The working flow for computer vision classification, detection and segmentation — Image / video frames → CNN / ViT backbone → Class / boxes / masks → Evaluate IoU & slices. Keep this chain in mind: most production failures are a break in one link, not a mysterious property of the model.*

## 2. Formal core and derivations

$$(I*K)_{ij}=\sum_{u,v} I_{i+u,j+v}K_{uv}$$

Convolution cross-correlation: filter $K$ slides image $I$, feature maps detect patterns translation-equivariantly. Pooling/striding downsamples, receptive field grows depth.

$$\text{IoU}=\frac{|A\cap B|}{|A\cup B|}$$

Intersection over union box/mask overlap; detection TP at IoU threshold (0.5, COCO 0.5:0.95 averaged). Localisation quality strictness product-dependent.

$$\text{mAP}=\frac{1}{C}\sum_c \int_0^1 P_c(R)\,dR$$

Mean average precision: per-class precision-recall area averaged classes/IoU thresholds. Small/rare class performance hidden aggregate — per-class AP slices.

$$\text{Dice}=\frac{2|A\cap B|}{|A|+|B|}, \qquad \text{Pixel accuracy misleading under background dominance}$$

Segmentation Dice/IoU per class; background 99% pixels makes accuracy meaningless rare foreground. Boundary metrics where precision matters.

$$\text{Latency budget: capture+preprocess+inference+NMS/postprocess}\le\text{frame SLA}$$

Real-time detection pipeline: non-maximum suppression removes duplicate boxes; edge hardware/quantisation/resolution trade accuracy-latency-power.

### Derivation / step-by-step reasoning

1. CNN hierarchy: conv-ReLU-pool blocks, receptive field growth, residual connections deep training, pretrained backbone transfer (ImageNet→domain).
2. Detection formulation: classification + box regression, anchors/proposals (Faster R-CNN), single-stage dense prediction (YOLO/RetinaNet), set prediction transformer (DETR) bipartite matching.
3. NMS: sort confidence, suppress overlapping boxes IoU>threshold; crowded scenes NMS errors suppress true neighbours.
4. Segmentation: encoder-decoder U-Net skip connections, Mask R-CNN instance masks, SAM promptable segmentation foundation model.
5. Evaluation: mAP/IoU thresholds, per-class/size/condition slices, latency/FPS/power edge, calibration confidence thresholds operating point.

Notice what the derivation buys you as a PM. It tells you which quantities are estimated from data, which are chosen by you (thresholds, costs, hyperparameters, label definitions), and which are assumptions you are silently making about the world. In model reviews, separate those three buckets explicitly: arguments about data are settled with diagnostics, arguments about choices are settled with costs and strategy, and arguments about assumptions are settled with experiments or monitoring. Conflating them is how teams talk past each other for weeks.

## 3. Mechanism in depth

### Annotation economics and quality

Boxes cheaper than masks, masks cheaper than dense keypoints; annotation guidelines boundary/occlusion/truncation rules; label noise caps mAP. Active learning/pretrained pseudo-labels reduce cost.

**Product implication.** Granularity matched decision; annotation budget/agreement in project plan.

**Watch out.** Pixel masks requested when box suffices; budget consumed annotation not product.

### Augmentation and domain shift

Crop/flip/colour/mosaic/mixup invariances; camera/lighting/geography/season shift production. Synthetic data simulation gap. Test conditions representative deployment.

**Product implication.** Condition slices: night/rain/occlusion/small/rare; field data collection plan.

**Watch out.** Benchmark dataset accuracy claimed field performance different cameras/conditions.

### Small/rare/occluded objects

mAP drops small objects, rare classes, crowd occlusion. Resolution, feature pyramids, class balancing, focal loss, tiling inference mitigations.

**Product implication.** Per-size/class AP operating thresholds; recall at capacity review.

**Watch out.** Aggregate mAP hides safety-critical rare/small failure.

### Video and tracking

Frame detection + tracking IDs across time, temporal smoothing, action recognition. Latency/throughput, identity switches, privacy retention.

**Product implication.** Tracking metrics ID switches/fragmentation, not frame mAP alone.

**Watch out.** Frame model deployed video without temporal consistency/latency design.

### Edge deployment

Model size, quantisation int8, pruning/distillation, resolution, hardware accelerator, power/thermal. Cloud vs edge latency/privacy/connectivity trade-offs.

**Product implication.** Accuracy-latency-power measured target device, not datacentre GPU.

**Watch out.** Datacentre benchmark, edge device thermal throttling production.

### Bias and demographic slices

Face/person detection performance varies skin tone, age, gender presentation, disability aids, clothing/culture. Dataset representation/annotation bias.

**Product implication.** Slice evaluation lawful/ethical, mitigation data/threshold/policy, human fallback.

**Watch out.** Aggregate detection accuracy hiding demographic failure in safety/access product.

### Confidence calibration and abstention

Detector confidence ranking vs probability; threshold operating point precision/recall/capacity; uncertain frames human review/active learning.

**Product implication.** Threshold by cost/capacity, calibration check, review queue design.

**Watch out.** Default confidence 0.5 threshold arbitrary operating point.

## 4. Worked numerical example

Detection: predicted box area100, ground truth100, intersection70, union130. Class APs car0.92 pedestrian0.78 cyclist0.55. Segmentation foreground Dice computation A=1000 B=900 intersection850.

1. IoU $=70/130=0.538$: TP at IoU0.5 threshold, FN+FP at IoU0.75 strict localisation. Product tolerance decides threshold relevance.
2. mAP mean $(0.92+0.78+0.55)/3=0.75$ hides cyclist weakness safety-critical; per-class operating decisions/thresholds/data investment targeted cyclist.
3. Dice $=2\\times850/(1000+900)=1700/1900=0.895$; IoU mask $=850/(1000+900-850)=850/1050=0.810$. Dice numerically higher, report metric definition.
4. Latency: preprocess5ms inference25ms NMS3ms =33ms/frame ≈30FPS edge target; resolution increase accuracy vs FPS/power measured device.

**Interpretation.** Vision quality granularity, IoU strictness, class/condition slices, latency/power target device — aggregate mAP alone insufficient product evidence.

Redo this calculation with the numbers changed by roughly twenty percent in each direction. If your decision flips under small perturbations, the honest output is not a point answer but a sensitivity statement: here is the range over which the decision holds, and here is the measurement that would narrow it. That habit — reporting the stability of a conclusion, not just the conclusion — is what separates expert product judgment from dashboard reading.

## 5. Code

```python
# Detection evaluation sketch: IoU + per-class AP slices
def iou(a,b):
    x1,y1=max(a[0],b[0]),max(a[1],b[1]); x2,y2=min(a[2],b[2]),min(a[3],b[3])
    inter=max(0,x2-x1)*max(0,y2-y1)
    area=lambda r:(r[2]-r[0])*(r[3]-r[1])
    return inter/(area(a)+area(b)-inter)
print(round(iou([0,0,10,10],[2,0,12,10]),3))  # inter80 union120 =0.667
# Production: pretrained backbone fine-tune, augmentation, NMS threshold sweep,
# per-class/size/condition AP, latency/FPS/power on target edge device.
# Confidence threshold chosen cost/capacity, calibration checked.
```

- IoU threshold definition in every mAP claim; COCO mAP@[.5:.95] stricter than mAP@0.5.
- Annotation guideline boundary/occlusion rules versioned; agreement sampled.
- Target-device latency/power measurement, quantisation accuracy regression.

Treat the code as a specification, not a demo. Every line encodes a decision a PM should be able to defend: what data is allowed in, what is held out, what metric is computed, and what would be logged in production so the same calculation can be repeated after launch. If a prototype cannot be re-run on next month's data with the same semantics, it is not evidence yet — it is an anecdote with syntax.

## 6. Comparisons and trade-offs

| Task | Output | Metric | Annotation cost |
|---|---|---|---|
| Classification | Image label | Accuracy/macro-F1, calibration | Low |
| Detection | Boxes+class+confidence | mAP IoU thresholds, per-class AP | Medium |
| Semantic segmentation | Pixel class mask | mIoU/Dice per class | High |
| Instance segmentation | Per-object masks | Mask mAP | High |
| Pose/keypoints | Landmark coordinates | PCK/OKS | Medium-high |
| Tracking | IDs over time | MOTA/IDF1, ID switches | High video |

Coarsest granularity decision needs, pretrained backbone transfer, condition/class slices, edge economics. Vision systems fail conditions and rare cases aggregate metrics hide.

### Diagnostics checklist

Before trusting any result on computer vision classification, detection and segmentation, run five diagnostics. First, slice performance by segment, time period and input source; aggregates conceal concentrated failure. Second, compare against the simplest credible baseline and state the improvement in business units, not only in metric points. Third, inspect the worst errors individually — twenty read failures teach more than a fourth decimal of aggregate score. Fourth, test sensitivity: perturb thresholds, costs, prevalence or horizon and report where the decision flips. Fifth, verify the production path end to end — feature freshness, latency, logging, fallback behaviour — because a correct model behind a broken pipeline is a broken product. Record all five in the launch review; absence of a diagnostic is itself a finding.

Record the comparison as a decision, not a preference: options considered, evidence for each, costs assumed, operating region or population where the choice holds, and the trigger that would reopen it. Future teams inherit the context that made the choice rational, and can tell whether changed conditions invalidate it or whether it still stands. This decision record — a short paragraph in the launch review — prevents both cargo-culting the choice into unsuitable settings and relitigating it from scratch every quarter. Where evidence is thin, say so explicitly and size the rollout to the uncertainty: shadow mode, canary, or limited segment first, with the measurement that will resolve the open question named in advance.

## 7. Failure modes and traps

**Aggregate mAP hiding rare class.** Per-class/size/condition AP gates.

**Domain shift cameras/conditions.** Field representative test, augmentation, adaptation.

**Annotation boundary inconsistency.** Guidelines/agreement, IoU threshold realism.

**Edge latency/power surprise.** Target device measurement quantisation.

**Demographic slice failure.** Lawful slice evaluation, mitigation/human fallback.

**Benchmark overfitting.** Tuning to public dataset conditions, classes and cameras while production distribution differs; private field evaluation set is the launch evidence that matters.

## 8. PM decisions, metrics and launch judgment

- Granularity matched decision, annotation budget explicit.
- Per-class/size/condition/demographic slices launch gates.
- Target-device latency/FPS/power/cost measured.
- Confidence threshold cost/capacity, review routing.
- Field data/drift monitoring camera/condition changes.
- Maintain a hard-case evaluation set refreshed from production failures: night, occlusion, small objects, rare classes, new cameras and demographic slices, because benchmark datasets systematically underrepresent the conditions where deployed vision systems actually lose money or create safety risk.

Frame the launch decision before seeing results: primary metric, guardrails, minimum improvement worth shipping, evaluation population, and rollback trigger. Pre-committing prevents the most common self-deception in AI products — searching across metrics, segments and thresholds until something looks good, then narrating that as the plan. If the result misses the bar, the options are improve, narrow the scope, add a human in the loop, or kill; quietly moving the bar is not on the list.

In a launch or interview setting, present computer vision classification, detection and segmentation as a decision package rather than a model description: the decision being changed, the population and period it applies to, the baseline policy it must beat, the primary metric in business units, guardrails by segment, operating constraints such as latency, capacity and review staffing, and the rollback trigger if realised performance diverges from the offline estimate. State the largest uncertainty explicitly and name the cheapest measurement that would reduce it, whether that is a labelled audit sample, a shadow deployment, a canary experiment or a slice analysis on recent data. This framing forces the technical material in this lesson — formulas, thresholds, curves and diagnostics — to connect to an accountable product choice, and it exposes missing evidence before users or revenue absorb the cost of discovering it.

Roll out in stages that generate evidence: shadow mode (score without acting, compare against current policy), canary (small traffic share, guardrails watched), then gradual ramp with pre-committed rollback triggers. At each stage, compare realised outcomes against the offline estimate and explain the gap before proceeding — the gap is where leakage, shift, workflow friction and user adaptation reveal themselves. Budget for the unglamorous assets that make this possible: decision logging with model version and inputs, label pipelines with maturity tracking, dashboards sliced by segment, and an owner for weekly quality review. Products fail less from weak algorithms than from missing feedback infrastructure, and that infrastructure is a PM deliverable as much as an engineering one.

## 9. Interview questions with model answers

**Q1. IoU threshold effect mAP?**

Stricter IoU demands precise localisation; mAP@[.5:.95] lower/stricter than mAP@.5. Product tolerance decides.

**Q2. CNN vs ViT?**

CNN locality bias sample efficient; ViT global attention scaling/pretraining data hungry. Bake-off data/latency.

**Q3. Small object failure mitigations?**

Higher resolution, feature pyramids, tiling, augmentation, class/size slice evaluation.

**Q4. Segmentation metric background dominance?**

mIoU/Dice per foreground class, not pixel accuracy.

**Q5. NMS purpose/failure?**

Remove duplicate boxes overlap; crowded true neighbours suppressed, threshold tuning/soft-NMS.

**Q6. Annotation budget allocation?**

Spend granularity only where decision needs it, prioritise hard/rare/condition cases through active learning, and measure annotator agreement because inconsistent boundaries cap achievable IoU and mAP regardless model architecture.

## 10. Practice problems with solutions

**Problem 1.** Box IoU inter60 union100?

**Solution.** 0.6.

**Problem 2.** APs .9,.6 mean mAP, concern?

**Solution.** 0.75 aggregate hides weak class.

**Problem 3.** Dice A=B=100 inter80?

**Solution.** 160/200=0.8.

**Problem 4.** 33ms/frame FPS?

**Solution.** ~30 FPS.

**Problem 5.** Pixel accuracy99% foreground1% all background prediction?

**Solution.** Useless segmentation, Dice/IoU foreground zero.

## 11. Cheat sheet

| Concept | Rule / formula |
|---|---|
| IoU | Intersection/union localisation |
| mAP | PR area class/IoU averaged, slices essential |
| Dice | 2|A∩B|/(|A|+|B|) |
| Backbone | CNN bias vs ViT scaling, pretrained transfer |
| Edge | Latency/FPS/power target device |
| Granularity | Coarsest output decision needs |

## 12. Mastery check

You have mastered computer vision classification, detection and segmentation when you can, without notes: state the mental model in two sentences; write and derive the core formulas; recompute the worked example and explain its sensitivity; read the code and name every leakage, evaluation and logging decision in it; choose between the compared approaches for a stated cost structure; diagnose each failure mode from observable symptoms; and defend a ship / no-ship decision with a primary metric, guardrails and a rollback trigger. If any item is shaky, redo the numbers rather than re-reading the prose — this material is learned by computing and deciding, not by highlighting.

Keep a short decision log for this topic in your product work: the framing chosen, alternatives rejected, evidence relied upon, costs and capacities assumed, guardrails set, and the date or trigger for revisiting the decision. Expert practice is not only reaching good answers once, but making reasoning inspectable so teams can update it when data, costs, regulation or user behaviour change. That habit compounds across models and launches, and it is often the visible difference between senior product judgment and enthusiastic model advocacy in reviews with engineering, risk and executive stakeholders.

## Sources

- He et al., ResNet (2016): [https://arxiv.org/abs/1512.03385](https://arxiv.org/abs/1512.03385)
- Dosovitskiy et al., Vision Transformer (2021): [https://arxiv.org/abs/2010.11929](https://arxiv.org/abs/2010.11929)
- Lin et al., COCO Dataset and mAP (2014): [https://arxiv.org/abs/1405.0312](https://arxiv.org/abs/1405.0312)
- Kirillov et al., Segment Anything (2023): [https://arxiv.org/abs/2304.02643](https://arxiv.org/abs/2304.02643)
