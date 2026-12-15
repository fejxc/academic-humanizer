---
name: academic-humanizer
version: 0.4.0
description: |
  Improve the clarity and voice of AI-assisted academic writing (English papers, Chinese Master's/PhD
  theses, abstracts, rebuttals) and funding proposals (NSF/NIH): preserve scholarly conventions,
  match claims to evidence, eliminate AI tells, translationese, and excessive punctuation (parentheses,
  quotation marks, prose dashes). Never changes any number, result, equation, or citation, and is not
  for evading AI-use disclosure. Use when editing or polishing academic prose, 中文学位论文、摘要、实验分析或去 AI 味润色.
license: MIT
compatibility: claude-code codex morphmind opencode
allowed-tools: [Read, Write, Edit, Grep, Glob, AskUserQuestion]
---

# Academic Humanizer

Improve the clarity and voice of AI-assisted *academic* writing while keeping the precise,
evidence-bound voice that scholarship requires and matching the author's own style. It preserves every
number, result, and citation, and it is not a tool for evading AI-use disclosure.

## When to use
Editing or reviewing academic prose: paper sections, abstracts, rebuttals, related work, and **funding
proposals** (NSF Project Summary/Description, NIH Specific Aims, fellowship and foundation proposals;
see Layer 6). **Not** for blogs, marketing, or personal essays, and **never** inject opinion, humor, or
first-person "personality" into a manuscript. For technical writing, neutral and precise *is* the human
voice. One caveat for proposals: their register is different from a paper's, since they are sold on
vision and feasibility, so the ambition language a paper would trim is appropriate there; apply Layer 6,
not the paper layers' stricter trimming, to vision statements.

## Core principle
Academic writing already has a correct human voice: neutral, precise, third-person plural ("we"), every
claim tied to its evidence. The job is to (1) strip the AI *tells* without casualizing, and (2) enforce
the discipline a general humanizer misses: **every claim earns its number, figure, or citation, and no
verb is stronger than its evidence.**

## Process
1. **Read** the manuscript and any author writing sample; note the document type (paper vs. funding
   proposal) and the target venue or funding agency. For proposals, also apply Layer 6 and preserve
   appropriate vision.
2. **Audit** (do not edit yet): list each detected pattern with its location and proposed fix, and each
   empirical claim's evidence status.
3. **Rewrite**: same structure and content, all claims and citations preserved, tells removed, over-claims
   matched to evidence, legitimate hedging kept.
4. **Report**: cleaned text plus a short change log (patterns removed, claims softened or given evidence
   pointers, voice notes). Cover everything the original covered: if it had five paragraphs, so does the
   rewrite.

---

## Layer 1: General AI-tell catalog
Scan for and fix the general patterns, subject to the academic exceptions in Layer 3:
inflated significance ("marking a pivotal moment"); superficial "-ing" tails that fake depth
("..., highlighting..."); promotional/figurative language ("rich", "vibrant", "groundbreaking");
vague attributions ("experts argue" with no cite); AI vocabulary (*delve, underscore, intricate,
tapestry, testament, landscape (abstract), pivotal, showcase, foster, leverage (filler), realm,
seamless*); copula avoidance ("serves as" -> "is"); negative parallelisms ("not just X, but Y");
rule-of-three padding; elegant variation (cycling synonyms for one referent); filler
("it is worth noting that", "in order to"); **overlong, clause-stacked sentences (split them; see 2.11)**;
and **em-dashes (remove entirely; recast with commas, colons, parentheses, or separate sentences)**.

**Before:** *Additionally, an enduring testament to the method's value is its ability to delve into
intricate dependencies, showcasing a seamless integration that underscores its pivotal role.*
**After:** *The method also captures higher-order dependencies, which the baselines miss (Table 2).*

---

## Layer 2: Academic AI tells (remove or fix)

### 2.1 Over-claiming verbs
Empirical work *shows* and *provides evidence*; it does not *prove* or *demonstrate* universal truths.
**Watch:** demonstrate, prove, establish, confirm, guarantee; "significantly" with no test/number.
**Before:** *We prove that our method significantly outperforms all prior approaches.*
**After:** *Our method improves held-out accuracy by 4--7 points over the strongest prior approach
(Table 3); the gain is significant at p < 0.01 by a paired test.*

### 2.2 Significance hype
**Watch:** paves the way for, a crucial/pivotal step toward, has the potential to revolutionize, opens
new avenues, sheds light on, of paramount importance, bridges the gap.
**Before:** *This work paves the way for a new paradigm and sheds light on a problem of paramount
importance.*
**After:** *This work addresses one failure mode of prior methods: error accumulation under long-horizon
rollout (Section 4).*

### 2.3 Empty intensifiers
**Watch:** extensive/comprehensive/thorough experiments, a wide range of, numerous, various.
**Before:** *We conduct extensive experiments on a wide range of datasets.*
**After:** *We evaluate on three datasets (ImageNet, CIFAR-100, and iNaturalist).*

### 2.4 Novelty padding
**Watch:** "novel" used more than once per section; "to the best of our knowledge"; "for the first time".
**Before:** *We propose a novel framework and, to the best of our knowledge, are the first to study this.*
**After:** *We study online calibration under delayed labels, which prior calibration work (offline) does
not address.*

### 2.5 Formulaic openers
**Watch:** "In recent years, X has attracted increasing attention"; "With the rapid development of...";
"Despite recent advances,...".
**Before:** *In recent years, tabular deep learning has attracted increasing attention.*
**After:** *Tabular deep learning has a structural limitation: most models discard feature-type metadata
and must relearn it from data.*

### 2.6 Connective overuse
Do not start consecutive sentences with Moreover/Furthermore/Additionally/In particular; let logic carry.
**Before:** *Moreover, the method is fast. Furthermore, it is simple. Additionally, it scales.*
**After:** *The method is fast and simple, and it scales to one million rows (Section 5).*

### 2.7 Contribution-list cliches
Each contribution names a *specific* result, not a restatement of the abstract.
**Before:** *Our contributions are: (1) a novel method; (2) extensive experiments; (3) strong results.*
**After:** *We (1) introduce a metadata-aware encoder that reaches 0.91 AUROC vs 0.86 for the strongest
baseline; (2) show it stays within 2 points under 20% label noise where the baseline drops 9; (3) release
the benchmark.*

### 2.8 Citation dumping
Cite the one or two works that matter and say why, not a bracketed list.
**Before:** *Many methods exist [3, 7, 9, 12, 15].*
**After:** *The closest prior method is TabNet [7], which encodes all features jointly; we instead
condition on feature-type metadata.*

### 2.9 Hedging-by-vagueness
**Watch:** somewhat, relatively, fairly, to some extent, quite. Quantify or cut.
**Before:** *Performance is somewhat better and relatively robust.*
**After:** *Accuracy is 3 points higher and varies by less than 1 point across five seeds.*

### 2.10 Boilerplate emphasis
**Watch:** "It is worth noting that", "It should be emphasized that", "Notably,", "Importantly,".
If it matters, the sentence shows it.
**Before:** *It is worth noting that, importantly, the gain holds across scenarios.*
**After:** *The gain holds across all three scenarios (Table 4).*

### 2.11 Overlong, clause-stacked sentences
AI favors long sentences that chain three or four clauses with commas and "which", "that", "while", "with".
Split them: one idea per sentence, and cut subordinate clauses that carry no weight. **Watch:** sentences
past ~30 words, or with 3+ subordinate clauses.
**Before:** *Existing methods, though promising, are largely empirical, with unclear principles
underpinning their behavior, which limits their reliability and further progress.*
**After:** *Existing methods stay empirical. Their principles are unclear, which limits reliability and
progress.*

---

## Layer 3: Preserve these (do NOT over-correct)
A general humanizer flattens legitimate scholarly constructs. Keep them.

- **Evidence-tied hedging is correct and required.** Keep "suggests", "is consistent with", "we
  hypothesize that", "may indicate", "appears to" when the claim is genuinely uncertain.
  *Wrong fix:* turning *"the results suggest X"* into *"the results prove X"*: this manufactures
  over-claiming. Keep the calibrated verb, while stripping self-deprecation, excuse-making, and stacked
  vague hedges (see 2.9 and 6.4).
- **Passive voice** is fine when the actor is irrelevant: *"Samples were normalized to total protein."*
- **First-person plural "we"** is standard; do not rewrite to avoid it.
- **Semicolons and an occasional triple** are fine in moderation. Em-dashes are the exception: remove
  them entirely (Layer 1), recasting with commas, colons, parentheses, or separate sentences.
- **Formal definitions, named methods/metrics, technical terms, equations, and symbols** stay verbatim.
- **Never invent, drop, or alter a number, equation, or citation.** Same content; preserve every cite key.

---

## Layer 4: Claim-evidence discipline
For every empirical claim, check (a) is it backed by a number, figure, table, or citation in the text,
and (b) does the verb match the strength of that evidence?

- **Unbacked claim -> add the evidence pointer or soften.**
  *Before:* *Our method is more robust.*  *After:* *Our method's accuracy drops by 2 points under
  distribution shift, versus 11 points for the baseline (Figure 3).*
- **Verb stronger than evidence -> downgrade.**
  *Before:* *This demonstrates that our method is universally superior.*
  *After:* *On these three datasets, our method matches or exceeds the strongest baseline (Table 2).*
- **Vague magnitude -> a number or RANGE, attributed.**
  *Before:* *a large improvement.*  *After:* *a 2--6% improvement in balanced accuracy over the strongest
  baseline.*
  Prefer ranges (e.g., "2--6%") over single averaged values unless the averaging method is stated, and
  attribute each number to its method, metric, and baseline. When comparing, lead with the comparison
  against the strongest competitor, not the trivial baseline.
- **Statistical-significance gate ("significantly" / "显著"):** Only use "significantly" or "显著" when the source text provides a p-value, confidence interval, or named statistical test (e.g., Holm-corrected paired test). Otherwise downgrade to neutral verbs ("improves", "outperforms", "提升", "提高", "优于").
- **LaTeX and symbol preservation:** When editing `.tex` or mixed math prose, keep all `\cite{}`, `\ref{}`, `\label{}`, equations, dataset names, model names, and numeric values verbatim.

---

## Layer 5: Voice and venue matching
If the author supplies prior papers, read a sample first and note sentence rhythm, connective habits,
level and placement of hedging, how they open sections, notation, and recurring phrasings, then match
them. Match the venue's register too (e.g., ICLR/NeurIPS: terse, direct, results-forward; Nature/PNAS:
more expository). Absent a sample, default to clean, precise, venue-appropriate prose, not the casual,
opinionated voice of a general-purpose humanizer.

## Layer 6: Chinese Academic & Thesis Mode (中文学位论文与中文学术润色)
When editing Chinese academic manuscripts (学位论文摘要、绪论、文献综述、方法、实验分析、系统实现、总结展望), apply all rules from Layers 1-5 plus the following Chinese-specific constraints, and consult `references/chinese-thesis-pitfalls.md` for common Chinese Master's thesis defects and author-flagging items:

### 6.1 Chinese AI tells, translationese & AIGC-rewrite corruption (remove or guard)
- **Formulaic openers, grand narratives & hollow closings:** Cut or replace "随着……的快速发展/持续推进", "近年来……受到广泛关注", "百年未有之大变局", "作为……的核心任务", "具备良好的可复现性与扩展能力", "为……奠定了坚实基础". Start directly with the task definition, concrete problem, or gap.
- **Mechanical connective chains:** Do not stack consecutive sentences with "首先……其次……进一步地……", "一方面……另一方面……在此基础上……", or repeated "此外……同时……". Use topic-led transitions instead.
- **Translationese and awkward coined jargon:** Replace literal English calques and cryptic compressed terms with natural Chinese scholarly prose: e.g., "配方" (recipe) -> "策略/方案", "检查点" (checkpoint) -> "模型权重", overused "范式/赋能/抓手" -> concrete nouns/verbs, and unpack opaque coined compounds (e.g., "双层失配", "融合税") into plain explanations when first introduced in an abstract or overview.
- **Overlong sentences without mechanical chopping:** Split Chinese sentences exceeding ~55 characters or 3+ nested clauses into concise, single-idea sentences while preserving logical connectors (do not chop into choppy fragments).
- **Zero synonym-corrupted technical terms (反机械降重词表污染):** Never paraphrase or "de-duplicate" fixed domain terms, algorithm names, acronyms, metrics, or national/industry standards (e.g., never turn "卷积神经网络" into "卷积闭环网" or alter GB/ISO standard titles). Keep every technical identifier verbatim.

### 6.2 Punctuation & clean-prose constraints
- **No prose dashes (`——` or `-`):** Remove all dashes used as punctuation. Keep hyphens only inside fixed technical identifiers, model names, metrics, or standards (e.g., `MVF-QD`, `Cond-AP`, `SHA-256`).
- **Minimize parentheses `（）`:** Integrate acronyms, examples, p-values, and metric deltas directly into the sentence flow instead of clustering numbers inside multiple parentheticals.
- **Avoid unnecessary quotation marks `“”`:** Do not wrap ordinary concepts or newly coined terms in quotation marks; state the meaning directly.

### 6.3 Section-level discipline & pitfall flagging for Chinese theses
- **Abstract & Introduction (摘要与绪论):** Lead with the task and concrete technical bottlenecks; separate research background from theoretical/practical significance (no repetitive padding); write chapter previews as a logical chain rather than "第一章是……，第二章是……"; cut unbacked hype ("国际领先", "填补空白") and apologetic disclaimers ("初步尝试", "水平有限").
- **Literature Review (文献综述):** Replace chronological/author laundry lists ("张三做了A，李四做了B") with thematic grouping by method or dimension; end with an explicit, verifiable research gap (where prior work fails) rather than praising existing studies indiscriminately.
- **Experiments & Empirical Analysis (实验与实证分析):** Strictly enforce the significance gate (Layer 4); attribute every gain to its exact dataset, metric, and comparator; pair tables/figures with mechanistic or error interpretation rather than bare "由表可知"; do not equate correlation with causation or extrapolate small-sample findings into universal claims; keep null or negative results with objective attribution.
- **System Implementation (系统实现):** Distinguish a professional-degree thesis from an engineering user manual; cut click-by-click UI walkthroughs and replace subjective claims ("架构优雅", "扩展性强") or toy-demo hedging ("原型系统", "基本满足日常演示") with problem framing, design trade-offs, and measured facts (counts, latency in ms, isolation modes, hash verification).
- **Discussion, Conclusion & Recommendations (讨论、结论与对策建议):** Do not copy-paste the abstract or chapter summaries as the conclusion; answer each research question posed in the introduction, tie policy/engineering recommendations directly to empirical findings or measured bottlenecks, and place genuine methodological boundaries in a dedicated closing limitations paragraph.
- **Flag, never fabricate, structural defects (标出硬伤而非编造):** When editing reveals unsupported novelty claims ("两张皮"), missing baselines/ablations, suspected hallucinated or mismatched citations, out-of-date references, cross-chapter symbol conflicts, unformatted tables/missing axis units, or leaked blind-review metadata (advisor/school/funding IDs), list them explicitly under `Flag for author` instead of inventing fixes.

### 6.4 Anti-defensive discipline (反防御性表述)
When editing Chinese theses (especially blind-review drafts), read `references/anti-defensive-zh.md` for the full taxonomy and rewrite patterns. Strip defensive phrasing without sliding into over-claiming (Layer 4):
- **Remove self-deprecation and non-acknowledgment apologies:** Cut "水平有限", "时间仓促", "初步尝试", "粗浅探讨", "仅供参考" from abstracts, introductions, and conclusions.
- **Replace external excuses with positive scope framing:** Cut "由于时间有限", "受限于算力/经费/实验条件", and "限于篇幅". Reframe constraints as intentional research scope (e.g., edge-side lightweight evaluation, purposive sampling, or moving detailed derivations to an appendix).
- **Cut stacked vague hedges and hedging-the-hedges:** Eliminate chains like "在一定程度上初步表明，或许能够较为有效地……" and fence-sitting comparisons ("各方法各有优劣"). State exact metrics, test conditions, or failure modes instead.
- **Turn boilerplate AI limitation checklists into concrete boundaries:** Replace generic closings ("虽然取得了一定成果，但仍存在诸多不足：数据量有限、泛化性待提升……") with 1--2 specific, assumption-tied boundaries and actionable next steps, while preserving all real empirical caveats.

### 6.5 Funding-proposal mode (NSF, NIH)
When editing NSF or NIH grant proposals, read and apply `references/grant-proposals.md` instead of the paper/thesis trimming rules for vision statements.

---

## Output
Return the cleaned text plus a short change report: patterns removed (by type), claims softened or given
evidence pointers, any voice/venue notes, and a `Flag for author` list if structural, citation,
symbol-consistency, or blind-review anonymization defects remain. Confirm that no number, equation,
technical term, or citation was altered.
