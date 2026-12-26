---
title: Face Recognition, Liveness & KYC — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 104.3
---

# Face Recognition, Liveness & KYC — Complete Deep Dive

Face systems in KYC verify identity: document portrait vs live selfie match (1:1 verification), duplicate/fraud search (1:N identification), liveness detection against presentation attacks (photos, videos, masks, deepfakes), document authenticity checks. Errors asymmetric: false accept enables fraud/regulatory breach, false reject excludes legitimate customers, demographic performance differentials create fairness/legal risk. Biometric data is sensitive, regulated, irrevocable — breach cannot rotate face like password. This lesson derives embedding match thresholds FAR/FRR/EER, liveness active/passive methods and attack taxonomy, demographic differentials, capture quality, template protection/privacy, evaluation protocols (ISO/IEC 30107 PAD, demographic testing), and PM/risk governance for onboarding funnels. Every design choice balances fraud loss, conversion, inclusion, compliance and privacy — no purely technical optimum exists.

This lesson is written to expert depth for an AI product manager: intuition first, then the formal core with derivations in KaTeX, a fully worked numerical example, runnable-style code, comparisons, failure modes, product decisions, interview questions with model answers, practice problems with solutions, and a cheat sheet. Read it actively — recompute every number, and for each formula ask what decision it changes, what assumption it hides, and what breaks when that assumption fails in production data.

## 1. Intuition and mental model

Face embedding maps face to vector; same person vectors close despite pose/lighting/ageing, different people far. Threshold similarity decides match: lower threshold fewer false rejects, more false accepts. Liveness asks different question: live person present now vs artefact/replay/injection? Document checks ask ID genuine and data consistent. KYC decision combines signals risk-based: match score, liveness, document authenticity, device/behaviour, watchlists, manual review step-up. Capture quality (lighting, pose, camera, accessibility) determines realised performance more than model benchmark; funnel UX guidance is part of system.

<svg viewBox="0 0 640 170" width="100%" height="auto" role="img" aria-label="Flow diagram: Capture face + document to Detect / align / embed to Match + liveness checks to Risk decision &amp; audit" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="85" dy="0">Capture face +</tspan><tspan x="85" dy="16">document</tspan></text>
<line x1="152" y1="80" x2="171" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="175" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="240" dy="0">Detect / align /</tspan><tspan x="240" dy="16">embed</tspan></text>
<line x1="307" y1="80" x2="326" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="330" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="395" dy="0">Match + liveness</tspan><tspan x="395" dy="16">checks</tspan></text>
<line x1="462" y1="80" x2="481" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="485" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="550" dy="0">Risk decision &amp;</tspan><tspan x="550" dy="16">audit</tspan></text>
</svg>

*Figure 1: The working flow for face recognition, liveness and KYC — Capture face + document → Detect / align / embed → Match + liveness checks → Risk decision & audit. Keep this chain in mind: most production failures are a break in one link, not a mysterious property of the model.*

## 2. Formal core and derivations

$$s=\cos(e_{selfie},e_{document}), \qquad \text{accept if } s\ge\tau \text{ and liveness pass}$$

1:1 verification similarity threshold $\\tau$ set FAR/FRR economics/regulation. 1:N identification search gallery nearest neighbours, false positive identification rate scales gallery size.

$$\text{FAR}=\frac{\text{impostor accepts}}{\text{impostor attempts}}, \quad \text{FRR}=\frac{\text{genuine rejects}}{\text{genuine attempts}}, \quad \text{EER: FAR=FRR}$$

Error trade-off DET curve threshold sweep. EER summary only; operating point chosen cost/regulation, demographic slices FAR/FRR separately.

$$\text{APCER}=\frac{\text{attack presentations accepted}}{\text{attack attempts}}, \quad \text{BPCER}=\frac{\text{bona fide rejected}}{\text{bona fide attempts}}$$

ISO presentation attack detection metrics: attack presentation classification error vs bona fide error, per attack species (print, replay, mask, injection).

$$\text{Expected cost}=P_{fraud}\cdot FAR\cdot L_{fraud}+P_{genuine}\cdot FRR\cdot C_{friction/exclusion}+C_{review}$$

Threshold/risk policy economics including exclusion harm, manual review capacity, regulatory penalties. Demographic constraint guardrails overlay optimisation.

$$\text{Template protection: cancelable transforms, secure enclave, encryption, purpose limitation}$$

Biometric template governance: minimise raw image retention, encrypt, access control, deletion, consent/legal basis, breach impact irrevocability.

### Derivation / step-by-step reasoning

1. Pipeline: face detection, quality assessment, alignment landmarks, embedding model (ArcFace-style margin loss), match threshold, liveness PAD, document authenticity, risk decision/review.
2. ArcFace angular margin loss derivation: maximise intra-class compactness/inter-class separation on hypersphere, embeddings cosine geometry calibrated threshold.
3. Evaluation protocol: disjoint identities, demographic/age/device/lighting slices, attack species PAD testing, operational funnel metrics conversion/review/fraud loss.
4. Threshold setting: DET curve, cost/regulatory constraints, demographic differential limits, step-up review band between accept/reject thresholds.
5. Governance: consent/legal basis, retention/minimisation, vendor biometric data terms, audit logs, appeal/manual alternative inclusion path.

Notice what the derivation buys you as a PM. It tells you which quantities are estimated from data, which are chosen by you (thresholds, costs, hyperparameters, label definitions), and which are assumptions you are silently making about the world. In model reviews, separate those three buckets explicitly: arguments about data are settled with diagnostics, arguments about choices are settled with costs and strategy, and arguments about assumptions are settled with experiments or monitoring. Conflating them is how teams talk past each other for weeks.

## 3. Mechanism in depth

### Verification vs identification

1:1 selfie-document match KYC onboarding; 1:N duplicate search/watchlist scales false positives gallery size, privacy/surveillance implications stronger. Legal basis differs.

**Product implication.** Use case precisely scoped; 1:N only justified purpose/governance.

**Watch out.** 1:N search deployed where 1:1 suffices, privacy/fairness risk multiplied.

### Liveness and presentation attacks

Passive texture/depth/rPPG signals, active challenge-response head movement/speech, injection attack virtual camera/deepfake stream bypass. Attack species evolve, PAD testing continuous.

**Product implication.** Red-team attack taxonomy, APCER per species, injection defences device attestation.

**Watch out.** Photo-holding test marketed liveness; replay/injection bypass trivial.

### Demographic differentials

FAR/FRR vary age, skin tone, gender, disability, facial hair/coverings, camera quality. Dataset/model/threshold/capture causes. NIST demographic effects evidence.

**Product implication.** Slice testing representative population, mitigation data/model/capture/review alternative, legal review.

**Watch out.** Aggregate EER claim hiding group exclusion/false accept risk.

### Capture quality and inclusion UX

Lighting, pose, glasses, ageing document photo, low-end camera, accessibility disabilities, connectivity. Guidance, retake, alternative verification path inclusion.

**Product implication.** Funnel metrics by device/demographic/attempt, assisted/manual alternative.

**Watch out.** Strict threshold + poor capture UX excludes legitimate vulnerable customers.

### Document authenticity

Security features, MRZ/barcode checksum, portrait substitution, template/font anomalies, issuer verification where available. Face match to fake document still fraud.

**Product implication.** Document+face+liveness+data consistency layered checks.

**Watch out.** Selfie match celebrated, forged document portrait matched perfectly.

### Privacy and template protection

Biometric identifiers sensitive regulated (GDPR special category, BIPA, DPDP), consent, purpose limitation, retention, vendor subprocessors, breach irrevocability. On-device matching minimises central templates where feasible.

**Product implication.** Privacy/legal design before vendor selection; data minimisation/retention/deletion enforced.

**Watch out.** Central raw face database indefinite retention convenience asset becoming liability.

### Risk-based decisioning and review

Score bands auto-accept/step-up/manual/reject combined device, behaviour, document, watchlist signals. Reviewer tooling, appeal, fraud feedback labels.

**Product implication.** Band policy economics/fairness, reviewer capacity/quality audit.

**Watch out.** Single threshold binary decision no review/appeal path.

## 4. Worked numerical example

Onboarding 1M attempts: genuine 99%, fraud impostor 1%. Threshold A FAR0.1% FRR3%. Threshold B stricter FAR0.01% FRR8%. Fraud loss/accept USD 2,000, genuine reject friction/manual cost USD 20.

1. A: impostor accepts $10{,}000\\times0.001=10$, loss USD20,000. Genuine rejects $990{,}000\\times0.03=29{,}700$, cost USD594,000. Total USD614,000.
2. B: impostor accepts1, loss2,000. Genuine rejects79,200 cost1,584,000. Total1,586,000 — stricter worse economics despite fraud reduction, exclusion/friction dominates. Regulatory/fairness constraints may still bound FAR.
3. Review band: auto-accept high similarity+liveness, manual middle, reject low/attack. Review capacity targeted uncertainty, FRR cost reduced genuine borderline rescued.
4. Demographic slice: FRR group X 9% vs overall3% at threshold A — inclusion/legal risk, capture/model/threshold mitigation and alternative path required before scale.

**Interpretation.** KYC threshold is risk/inclusion/regulatory policy quantified FAR/FRR slices, liveness attack species, review band economics — not vendor EER headline.

Redo this calculation with the numbers changed by roughly twenty percent in each direction. If your decision flips under small perturbations, the honest output is not a point answer but a sensitivity statement: here is the range over which the decision holds, and here is the measurement that would narrow it. That habit — reporting the stability of a conclusion, not just the conclusion — is what separates expert product judgment from dashboard reading.

## 5. Code

```python
# KYC decision sketch: layered signals + review band + audit
def kyc_decision(selfie, document):
    q = quality_check(selfie)                  # lighting/pose/blur guidance
    if not q.ok: return retake_guidance(q)
    sim = cosine(embed(selfie), embed(document.portrait))
    live = liveness_pad(selfie)                # APCER/BPCER evaluated species
    doc_ok = document_authenticity(document)   # MRZ/barcode/security features
    if sim >= 0.72 and live.passed and doc_ok: return accept(audit=True)
    if sim >= 0.55 and doc_ok: return manual_review(sim, live, doc_ok)
    return step_up_or_reject(reason_codes=True)
# Thresholds from DET/cost/demographic slices; log scores/versions/decisions.
# Raw image/template retention minimised, encrypted, access-controlled.
```

- Threshold values illustrative; calibrate population/device/demographic DET curves.
- Reason codes/appeal/manual alternative inclusion and regulatory audit.
- Attack testing print/replay/mask/injection species continuous red-team.

Treat the code as a specification, not a demo. Every line encodes a decision a PM should be able to defend: what data is allowed in, what is held out, what metric is computed, and what would be logged in production so the same calculation can be repeated after launch. If a prototype cannot be re-run on next month's data with the same semantics, it is not evidence yet — it is an anecdote with syntax.

## 6. Comparisons and trade-offs

| Component | Question | Metric | Failure |
|---|---|---|---|
| Face match 1:1 | Same person document? | FAR/FRR slices DET | False accept/reject demographics |
| Identification 1:N | In gallery/duplicate? | FPIR/FNIR gallery scale | False candidate, privacy |
| Liveness PAD | Live present vs artefact? | APCER/BPCER species | Replay/injection bypass |
| Document authenticity | ID genuine/data consistent? | Forgery detection rate | Fake doc portrait match |
| Risk decision | Accept/review/reject? | Fraud loss, conversion, exclusion | Single threshold no appeal |

Layered KYC system capture+match+liveness+document+risk review, governed privacy/fairness/regulation. Optimise total fraud/exclusion/review economics slice constraints.

### Diagnostics checklist

Before trusting any result on face recognition, liveness and KYC, run five diagnostics. First, slice performance by segment, time period and input source; aggregates conceal concentrated failure. Second, compare against the simplest credible baseline and state the improvement in business units, not only in metric points. Third, inspect the worst errors individually — twenty read failures teach more than a fourth decimal of aggregate score. Fourth, test sensitivity: perturb thresholds, costs, prevalence or horizon and report where the decision flips. Fifth, verify the production path end to end — feature freshness, latency, logging, fallback behaviour — because a correct model behind a broken pipeline is a broken product. Record all five in the launch review; absence of a diagnostic is itself a finding.

Record the comparison as a decision, not a preference: options considered, evidence for each, costs assumed, operating region or population where the choice holds, and the trigger that would reopen it. Future teams inherit the context that made the choice rational, and can tell whether changed conditions invalidate it or whether it still stands. This decision record — a short paragraph in the launch review — prevents both cargo-culting the choice into unsuitable settings and relitigating it from scratch every quarter. Where evidence is thin, say so explicitly and size the rollout to the uncertainty: shadow mode, canary, or limited segment first, with the measurement that will resolve the open question named in advance.

## 7. Failure modes and traps

**EER headline.** Operating FAR/FRR slices hidden. DET + chosen threshold economics.

**Liveness theatre.** Print/replay/injection bypass. PAD species red-team.

**Demographic exclusion.** Slice FRR/FAR unmeasured. Representative testing/alternative path.

**Fake document match.** Authenticity layer missing. Document checks layered.

**Biometric database liability.** Retention/minimisation/consent neglected. Privacy by design.

## 8. PM decisions, metrics and launch judgment

- FAR/FRR operating policy cost/regulation/demographic constraints signed risk/legal.
- PAD attack species testing continuous, injection defences.
- Capture UX/inclusion alternative verification funnel metrics slices.
- Biometric privacy/retention/vendor governance before procurement.
- Review band/appeal/reason codes capacity and quality audit.

Frame the launch decision before seeing results: primary metric, guardrails, minimum improvement worth shipping, evaluation population, and rollback trigger. Pre-committing prevents the most common self-deception in AI products — searching across metrics, segments and thresholds until something looks good, then narrating that as the plan. If the result misses the bar, the options are improve, narrow the scope, add a human in the loop, or kill; quietly moving the bar is not on the list.

In a launch or interview setting, present face recognition, liveness and KYC as a decision package rather than a model description: the decision being changed, the population and period it applies to, the baseline policy it must beat, the primary metric in business units, guardrails by segment, operating constraints such as latency, capacity and review staffing, and the rollback trigger if realised performance diverges from the offline estimate. State the largest uncertainty explicitly and name the cheapest measurement that would reduce it, whether that is a labelled audit sample, a shadow deployment, a canary experiment or a slice analysis on recent data. This framing forces the technical material in this lesson — formulas, thresholds, curves and diagnostics — to connect to an accountable product choice, and it exposes missing evidence before users or revenue absorb the cost of discovering it.

Roll out in stages that generate evidence: shadow mode (score without acting, compare against current policy), canary (small traffic share, guardrails watched), then gradual ramp with pre-committed rollback triggers. At each stage, compare realised outcomes against the offline estimate and explain the gap before proceeding — the gap is where leakage, shift, workflow friction and user adaptation reveal themselves. Budget for the unglamorous assets that make this possible: decision logging with model version and inputs, label pipelines with maturity tracking, dashboards sliced by segment, and an owner for weekly quality review. Products fail less from weak algorithms than from missing feedback infrastructure, and that infrastructure is a PM deliverable as much as an engineering one.

## 9. Interview questions with model answers

**Q1. FAR/FRR/EER meaning?**

Impostor accept rate, genuine reject rate, equal point summary. Operating threshold cost/regulation/slices decides, not EER.

**Q2. Liveness vs face match?**

Match identity similarity; liveness live presence anti-spoof. Both plus document authenticity layered.

**Q3. 1:1 vs 1:N risk?**

Verification claimed identity vs gallery search; FPIR scales gallery, privacy/surveillance stronger.

**Q4. Demographic differential mitigation?**

Representative data/model, capture guidance, threshold/band policy, manual alternative, slice monitoring legal review.

**Q5. Threshold stricter always safer?**

FAR down FRR/exclusion/review cost up; total risk/economics optimum band policy.

## 10. Practice problems with solutions

**Problem 1.** Impostor attempts10k FAR0.05%: accepts?

**Solution.** 5.

**Problem 2.** Genuine100k FRR4%: rejects?

**Solution.** 4,000.

**Problem 3.** APCER attack200 accepted6?

**Solution.** 3%.

**Problem 4.** Similarity threshold raise effect FAR/FRR?

**Solution.** FAR down, FRR up.

**Problem 5.** Document fake portrait matches selfie: missing layer?

**Solution.** Document authenticity/issuer verification.

## 11. Cheat sheet

| Concept | Rule / formula |
|---|---|
| Match | Cosine embedding threshold DET |
| Errors | FAR impostor, FRR genuine, slices |
| Liveness | APCER/BPCER attack species |
| Layers | Capture+match+PAD+document+risk review |
| Privacy | Minimise/encrypt/retain/delete, legal basis |
| Policy | Bands accept/review/reject appeal |

## 12. Mastery check

You have mastered face recognition, liveness and KYC when you can, without notes: state the mental model in two sentences; write and derive the core formulas; recompute the worked example and explain its sensitivity; read the code and name every leakage, evaluation and logging decision in it; choose between the compared approaches for a stated cost structure; diagnose each failure mode from observable symptoms; and defend a ship / no-ship decision with a primary metric, guardrails and a rollback trigger. If any item is shaky, redo the numbers rather than re-reading the prose — this material is learned by computing and deciding, not by highlighting.

Keep a short decision log for this topic in your product work: the framing chosen, alternatives rejected, evidence relied upon, costs and capacities assumed, guardrails set, and the date or trigger for revisiting the decision. Expert practice is not only reaching good answers once, but making reasoning inspectable so teams can update it when data, costs, regulation or user behaviour change. That habit compounds across models and launches, and it is often the visible difference between senior product judgment and enthusiastic model advocacy in reviews with engineering, risk and executive stakeholders.

## Sources

- Deng et al., ArcFace (2019): [https://arxiv.org/abs/1801.07698](https://arxiv.org/abs/1801.07698)
- NIST Face Recognition Vendor Test demographic effects: [https://www.nist.gov/programs-projects/face-recognition-vendor-test-frvt](https://www.nist.gov/programs-projects/face-recognition-vendor-test-frvt)
- ISO/IEC 30107 Presentation Attack Detection overview: [https://www.iso.org/standard/79520.html](https://www.iso.org/standard/79520.html)
- Grother et al., NISTIR 8280 Face Recognition Demographic Effects (2019): [https://nvlpubs.nist.gov/nistpubs/ir/2019/NIST.IR.8280.pdf](https://nvlpubs.nist.gov/nistpubs/ir/2019/NIST.IR.8280.pdf)
