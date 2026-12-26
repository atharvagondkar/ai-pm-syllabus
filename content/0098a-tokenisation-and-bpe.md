---
title: Tokenisation & BPE — Complete Deep Dive
group: TRACK B — AI Product Management (core to frontier)
order: 98.1
---

# Tokenisation & BPE — Complete Deep Dive

Tokenisation converts text into discrete units models consume: characters, subwords, words or bytes. Byte-pair encoding (BPE) and variants (WordPiece, SentencePiece/Unigram, byte-level BPE) dominate modern LLMs because they balance vocabulary size, sequence length, open-vocabulary handling and multilingual coverage. Tokenisation is not preprocessing trivia: it determines context-window economics, pricing, latency, arithmetic/spelling weaknesses, language inequities (some languages cost 3-5x more tokens), and prompt-engineering behaviour. This lesson derives BPE merge training, vocabulary/sequence trade-offs, fertility and compression metrics, special tokens, tokeniser-model coupling, and product implications for cost, fairness and evaluation across languages and domains like code, numbers and finance text.

This lesson is written to expert depth for an AI product manager: intuition first, then the formal core with derivations in KaTeX, a fully worked numerical example, runnable-style code, comparisons, failure modes, product decisions, interview questions with model answers, practice problems with solutions, and a cheat sheet. Read it actively — recompute every number, and for each formula ask what decision it changes, what assumption it hides, and what breaks when that assumption fails in production data.

## 1. Intuition and mental model

Models don't read letters or words natively; they read token IDs from fixed vocabulary. Frequent strings become single tokens (' the', 'ing', 'function'), rare strings split into pieces, unseen characters fall back to bytes. Like shorthand dictionary learned from corpus statistics: common phrases abbreviated, rare words spelled out. Consequences feel magical and broken simultaneously: fluent text generation, yet counting letters in a word is hard because letters may be merged inside tokens; arithmetic suffers digit grouping; non-English text fragments into more tokens, costing more and fitting less context.

<svg viewBox="0 0 640 170" width="100%" height="auto" role="img" aria-label="Flow diagram: Raw text bytes to Subword merges to Token IDs to Embeddings &amp; model" style="max-width:640px;display:block;margin:1rem auto;color:inherit">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<rect x="20" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="85" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="85" dy="0">Raw text bytes</tspan></text>
<line x1="152" y1="80" x2="171" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="175" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="240" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="240" dy="0">Subword merges</tspan></text>
<line x1="307" y1="80" x2="326" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="330" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="395" y="78" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="395" dy="0">Token IDs</tspan></text>
<line x1="462" y1="80" x2="481" y2="80" stroke="currentColor" stroke-width="1.8" marker-end="url(#arr)"/>
<rect x="485" y="45" width="130" height="70" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/><text x="550" y="70" text-anchor="middle" fill="currentColor" font-size="13"><tspan x="550" dy="0">Embeddings &amp;</tspan><tspan x="550" dy="16">model</tspan></text>
</svg>

*Figure 1: The working flow for tokenisation and BPE — Raw text bytes → Subword merges → Token IDs → Embeddings & model. Keep this chain in mind: most production failures are a break in one link, not a mysterious property of the model.*

## 2. Formal core and derivations

$$\text{BPE: start characters/bytes; repeatedly merge most frequent adjacent pair }(a,b)\to ab$$

Greedy merge learning: count adjacent symbol pairs in corpus, merge highest frequency, repeat until vocabulary size reached. Merge order defines encoding: apply merges in learned priority.

$$\text{Fertility}=\frac{\#\text{tokens}}{\#\text{words}}, \qquad \text{compression}=\frac{\#\text{bytes}}{\#\text{tokens}}$$

Fertility >1 means words split; compare across languages/domains. English LLM fertility ~1.3 tokens/word; morphologically rich/low-resource languages often 2-5+, cost/context inequity quantified.

$$\text{Cost}\approx (\text{input tokens}\times p_{in}+\text{output tokens}\times p_{out}), \quad \text{context fits } \sum \text{tokens}\le W$$

Token economics: pricing, context window $W$, latency (prefill/decode) all token-denominated. Tokeniser efficiency is COGS and capability per dollar.

$$V=256\ \text{bytes base} + M\ \text{merges} + S\ \text{special tokens}$$

Byte-level BPE vocabulary construction: 256 byte symbols guarantee any text encodable (no UNK), merges add frequent subwords, specials mark BOS/EOS/pad/chat roles.

$$\text{Embedding params}=V\times d, \qquad \text{output head often tied } W_{out}=E^\top$$

Vocabulary size trades sequence length vs embedding/head parameters and softmax cost. V=128k, d=4096 → 524M embedding params alone.

### Derivation / step-by-step reasoning

1. BPE training: initialise symbols characters/bytes with word frequencies; iteratively count pairs, merge argmax, update corpus; record merge ranks. Deterministic given corpus/pre-tokenisation.
2. Encoding: pre-tokenise (regex splits words/numbers/punctuation), apply merges by rank within chunks; decoding concatenates token bytes — lossless round-trip for byte-level.
3. WordPiece variant: merge maximising likelihood gain rather than raw frequency; Unigram: start large vocab, prune by loss increase, probabilistic segmentation. SentencePiece implements BPE/Unigram on raw text incl. spaces.
4. Vocabulary size optimisation: larger V shorter sequences (less attention/compute per text) but larger embeddings, sparser token training, softmax cost. Optimum scales with model/data.
5. Domain effects: code indentation, numbers digit-splitting, URLs, IDs, financial formats tokenise poorly in general tokenisers; domain tokeniser or formatting normalisation may matter.

Notice what the derivation buys you as a PM. It tells you which quantities are estimated from data, which are chosen by you (thresholds, costs, hyperparameters, label definitions), and which are assumptions you are silently making about the world. In model reviews, separate those three buckets explicitly: arguments about data are settled with diagnostics, arguments about choices are settled with costs and strategy, and arguments about assumptions are settled with experiments or monitoring. Conflating them is how teams talk past each other for weeks.

## 3. Mechanism in depth

### Pre-tokenisation and regex splits

GPT-style regex splits contractions, letters, numbers (1-3 digits), punctuation, whitespace before BPE merges; merges never cross chunks. Explains number handling, space attachment to following word, code behaviour.

**Product implication.** Test tokenisation of your domain strings: amounts, account IDs, dates, code, mixed language.

**Watch out.** Assuming tokens = words in cost/context estimates; fertility measured on real traffic required.

### Special tokens and chat formats

BOS/EOS, pad, system/user/assistant markers, tool-call tokens structure sequences. Wrong special-token handling breaks instruction following, leaks roles, enables injection confusion.

**Product implication.** Prompt/chat template versioned with model/tokeniser; injection tests around role markers.

**Watch out.** User text containing special-token strings parsed as control tokens — security bug.

### Multilingual fertility inequity

Tokenisers trained English-heavy fragment other languages: more tokens, higher cost, less effective context, often worse performance. Script, morphology, training mix drive fertility.

**Product implication.** Measure fertility/cost/quality by language; pricing/context promises per language honest.

**Watch out.** Global launch pricing/context claims based English token counts.

### Numbers, arithmetic, spelling

Digit grouping (1234 as one token vs digits) affects arithmetic learning; letter counting/spelling hard inside merged tokens. Character-aware techniques/tools mitigate.

**Product implication.** Route arithmetic to tools/calculators; format numbers consistently; test numeric tasks explicitly.

**Watch out.** Expecting LLM mental arithmetic/spelling reliability without tools/tests.

### Tokeniser-model coupling

Embeddings trained for specific token IDs; swapping tokeniser invalidates model. Fine-tuning with new domain tokens needs embedding training. Tokeniser version pinned with model version.

**Product implication.** Model migration includes tokeniser fertility/cost/quality re-evaluation.

**Watch out.** Comparing models by context window without tokeniser fertility on your text.

### Compression and context engineering

Shorter tokenisation of prompts/documents fits more context, lower cost/latency. Prompt compression, chunking, summarisation trade information loss vs tokens (lesson 0129).

**Product implication.** Token budget per request tracked: system+history+retrieval+output reserve.

**Watch out.** Context window filled by verbose system prompt/history; output truncated.

## 4. Worked numerical example

Toy corpus word frequencies: 'low'×5, 'lower'×2, 'newest'×6, 'widest'×3, characters split with end marker. BPE merges illustrate. Production: English doc 10,000 words fertility 1.3; Hindi doc same meaning fertility 3.2. Context 128k tokens.

1. Initial pairs: e-s in newest/widest frequent (6+3=9), l-o in low/lower (7), etc. First merges capture common substrings 'es', then 'est', 'low', progressively forming frequent subwords. Rare 'widest' shares 'est' suffix token — morphological sharing.
2. English tokens $=10{,}000\\times1.3=13{,}000$. Hindi tokens $=32{,}000$ for equivalent content: 2.46x cost, context fits 2.46x less content. Pricing/fairness implication quantified.
3. Vocabulary: V=100k, d=2048 embedding params $=204.8$M; tied output head saves duplicate matrix. Larger V shortens sequences but parameter/memory cost real.
4. Number '1234567' tokenised [123,456,7] or [1234,567] depending tokeniser; arithmetic alignment inconsistent — digit-wise formatting/tool use for financial calculation.

**Interpretation.** Tokenisation decisions are cost, capability and equity decisions. Measure fertility on real multilingual/domain traffic before pricing or context promises.

Redo this calculation with the numbers changed by roughly twenty percent in each direction. If your decision flips under small perturbations, the honest output is not a point answer but a sensitivity statement: here is the range over which the decision holds, and here is the measurement that would narrow it. That habit — reporting the stability of a conclusion, not just the conclusion — is what separates expert product judgment from dashboard reading.

## 5. Code

```python
# Inspect tokenisation of domain strings (tiktoken-style API sketch)
# import tiktoken; enc = tiktoken.get_encoding("cl100k_base")
# for s in ["Hello world", "INR 1,23,456.78", "account_id=88412093",
#           "नमस्ते दुनिया", "def compute_risk(x):"]:
#     ids = enc.encode(s); print(s, len(ids), [enc.decode([i]) for i in ids])
# Fertility by language/domain on sampled production text:
# fertility = total_tokens / total_words; report cost/context implications.
# Pin tokeniser version with model version; regression-test special tokens.
```

- Token inspection of domain strings belongs in LLM design review: numbers, IDs, languages, code, formats.
- Fertility measured on production samples by language/segment; English defaults mislead global economics.
- Special-token injection tests: user input must not forge system/role markers.

Treat the code as a specification, not a demo. Every line encodes a decision a PM should be able to defend: what data is allowed in, what is held out, what metric is computed, and what would be logged in production so the same calculation can be repeated after launch. If a prototype cannot be re-run on next month's data with the same semantics, it is not evidence yet — it is an anecdote with syntax.

## 6. Comparisons and trade-offs

| Scheme | Vocabulary | Open vocab | Notes |
|---|---|---|---|
| Character/byte | Tiny (256) | Perfect | Very long sequences, hard semantics |
| Word | Huge, UNK problem | Poor | Morphology/rare words fail |
| BPE (byte-level) | 32k–256k | Bytes fallback | GPT/Llama style, merge ranks |
| WordPiece | ~30k | Subword+UNK | BERT style, likelihood merges |
| SentencePiece Unigram | Configurable | Probabilistic pieces | Multilingual, raw-text training |

Subword byte-level tokenisation is pragmatic optimum for general LLMs. Product work: measure fertility/cost/quality on your languages/domains, pin versions, route arithmetic/spelling to tools, secure special tokens.

### Diagnostics checklist

Before trusting any result on tokenisation and BPE, run five diagnostics. First, slice performance by segment, time period and input source; aggregates conceal concentrated failure. Second, compare against the simplest credible baseline and state the improvement in business units, not only in metric points. Third, inspect the worst errors individually — twenty read failures teach more than a fourth decimal of aggregate score. Fourth, test sensitivity: perturb thresholds, costs, prevalence or horizon and report where the decision flips. Fifth, verify the production path end to end — feature freshness, latency, logging, fallback behaviour — because a correct model behind a broken pipeline is a broken product. Record all five in the launch review; absence of a diagnostic is itself a finding.

Record the comparison as a decision, not a preference: options considered, evidence for each, costs assumed, operating region or population where the choice holds, and the trigger that would reopen it. Future teams inherit the context that made the choice rational, and can tell whether changed conditions invalidate it or whether it still stands. This decision record — a short paragraph in the launch review — prevents both cargo-culting the choice into unsuitable settings and relitigating it from scratch every quarter. Where evidence is thin, say so explicitly and size the rollout to the uncertainty: shadow mode, canary, or limited segment first, with the measurement that will resolve the open question named in advance.

## 7. Failure modes and traps

**Tokens=words assumption.** Cost/context estimates wrong by fertility factor. Measure real traffic.

**Multilingual inequity ignored.** Cost/quality gaps by language. Fertility audit, honest pricing.

**Special-token injection.** Role forgery via user text. Escaping/template discipline, tests.

**Arithmetic trust.** Digit grouping/spelling inside tokens. Tools, formatting, explicit tests.

**Tokeniser swap naivety.** Model invalidated. Pin tokeniser+model versions together.

## 8. PM decisions, metrics and launch judgment

- Fertility/cost/context audit by language/domain before pricing/launch.
- Token budget per request: system/history/retrieval/output reserve tracked.
- Domain string tokenisation inspection in design review.
- Special-token/chat-template security tests.
- Model migration re-evaluates tokeniser economics, not only quality benchmarks.

Frame the launch decision before seeing results: primary metric, guardrails, minimum improvement worth shipping, evaluation population, and rollback trigger. Pre-committing prevents the most common self-deception in AI products — searching across metrics, segments and thresholds until something looks good, then narrating that as the plan. If the result misses the bar, the options are improve, narrow the scope, add a human in the loop, or kill; quietly moving the bar is not on the list.

In a launch or interview setting, present tokenisation and BPE as a decision package rather than a model description: the decision being changed, the population and period it applies to, the baseline policy it must beat, the primary metric in business units, guardrails by segment, operating constraints such as latency, capacity and review staffing, and the rollback trigger if realised performance diverges from the offline estimate. State the largest uncertainty explicitly and name the cheapest measurement that would reduce it, whether that is a labelled audit sample, a shadow deployment, a canary experiment or a slice analysis on recent data. This framing forces the technical material in this lesson — formulas, thresholds, curves and diagnostics — to connect to an accountable product choice, and it exposes missing evidence before users or revenue absorb the cost of discovering it.

Roll out in stages that generate evidence: shadow mode (score without acting, compare against current policy), canary (small traffic share, guardrails watched), then gradual ramp with pre-committed rollback triggers. At each stage, compare realised outcomes against the offline estimate and explain the gap before proceeding — the gap is where leakage, shift, workflow friction and user adaptation reveal themselves. Budget for the unglamorous assets that make this possible: decision logging with model version and inputs, label pipelines with maturity tracking, dashboards sliced by segment, and an owner for weekly quality review. Products fail less from weak algorithms than from missing feedback infrastructure, and that infrastructure is a PM deliverable as much as an engineering one.

## 9. Interview questions with model answers

**Q1. BPE training in steps?**

Start bytes/characters, repeatedly merge most frequent adjacent pair, record ranks until vocab size. Encode applying merges by rank within pre-tokenised chunks.

**Q2. Why byte-level BPE no UNK?**

256 byte base symbols encode any text; merges add efficiency. Lossless round-trip.

**Q3. Fertility inequity implication?**

Languages fragmenting more cost more, fit less context, often perform worse. Measure and price/communicate honestly, choose multilingual tokenisers.

**Q4. Larger vocabulary trade-off?**

Shorter sequences/compute per text vs embedding/head params, token sparsity, softmax cost. Optimum scales model/data.

**Q5. LLM bad at letter counting why?**

Letters merged inside tokens not individually represented; model must infer spelling from token identity. Tools/character formatting help.

## 10. Practice problems with solutions

**Problem 1.** 10k words fertility 1.4: tokens?

**Solution.** 14,000.

**Problem 2.** V=128k,d=4096 embedding params?

**Solution.** 524M.

**Problem 3.** Hindi fertility 3.0 vs English 1.25 cost ratio same words?

**Solution.** 2.4x tokens/cost approx.

**Problem 4.** Context 32k, system+history 20k, output reserve 4k: retrieval budget?

**Solution.** 8k tokens.

**Problem 5.** BPE merge most frequent pair purpose?

**Solution.** Compress frequent substrings into single tokens, balancing vocab vs sequence length.

## 11. Cheat sheet

| Concept | Rule / formula |
|---|---|
| BPE | Merge frequent pairs iteratively |
| Fertility | Tokens/word by language/domain |
| Byte-level | 256 base, no UNK, lossless |
| Economics | Pricing/context/latency token-denominated |
| Specials | BOS/EOS/roles, injection-secure |
| Coupling | Tokeniser pinned to model version |

## 12. Mastery check

You have mastered tokenisation and BPE when you can, without notes: state the mental model in two sentences; write and derive the core formulas; recompute the worked example and explain its sensitivity; read the code and name every leakage, evaluation and logging decision in it; choose between the compared approaches for a stated cost structure; diagnose each failure mode from observable symptoms; and defend a ship / no-ship decision with a primary metric, guardrails and a rollback trigger. If any item is shaky, redo the numbers rather than re-reading the prose — this material is learned by computing and deciding, not by highlighting.

Keep a short decision log for this topic in your product work: the framing chosen, alternatives rejected, evidence relied upon, costs and capacities assumed, guardrails set, and the date or trigger for revisiting the decision. Expert practice is not only reaching good answers once, but making reasoning inspectable so teams can update it when data, costs, regulation or user behaviour change. That habit compounds across models and launches, and it is often the visible difference between senior product judgment and enthusiastic model advocacy in reviews with engineering, risk and executive stakeholders.

## Sources

- Sennrich et al., Neural Machine Translation of Rare Words with Subword Units / BPE (2016): [https://arxiv.org/abs/1508.07909](https://arxiv.org/abs/1508.07909)
- Kudo & Richardson, SentencePiece (2018): [https://arxiv.org/abs/1808.06226](https://arxiv.org/abs/1808.06226)
- OpenAI tiktoken documentation: [https://github.com/openai/tiktoken](https://github.com/openai/tiktoken)
- Petrov et al., Language Model Tokenizers Introduce Unfairness (2023): [https://arxiv.org/abs/2305.15425](https://arxiv.org/abs/2305.15425)
