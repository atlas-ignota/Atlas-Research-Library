---
type: source
kind: paper
title: "Search-Time Contamination in Deep Research Agents: Measuring Performance Inflation in Public Benchmark Evaluation"
author: ["Wang, Yongjie", "Zhang, Xinyue", "Yao, Kunhong", "Zeng, Zhiwei", "Song, Kaisong", "Lin, Jun", "Shen, Zhiqi"]
issued: 2026-06-03
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.05241"
arxiv: "2606.05241"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 3
areas: ["AI capabilities and trajectory"]
topics: ["AI agents for scientific research","Benchmark integrity, grading and contamination"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Search-Time Contamination in Deep Research Agents: Measuring Performance Inflation in Public Benchmark Evaluation

**Provenance.**
- An arXiv preprint, v1 posted 3 June 2026 (cs.CR), with the arXiv comment "Under Review".
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole PDF, including Appendices A–G, and checked every quote.
- The released traces and code, hosted in an anonymous repository, were not inspected.

**Who is behind it.**
- The authors are:
  - Yongjie Wang and Zhiwei Zeng (Alibaba-NTU Global e-Sustainability CorpLab);
  - Kaisong Song and Jun Lin (Tongyi Lab, Alibaba Group);
  - Xinyue Zhang, Kunhong Yao and Zhiqi Shen (College of Computing & Data Science; NTU email addresses).
- The main experiments use Tongyi Deep Research, which comes from two co-authors' own lab. The findings are unflattering to that agent, but the authors chose it partly because its traces are fully visible to them.
- There is no funding statement or acknowledgement. An ethics note flags a dual-use risk: someone could deliberately plant leaked answers online.

## Facts

- **Scope.** Six medical question-answering benchmarks are tested, mainly with Tongyi Deep Research, chosen because it "provides fully observable execution traces" (§5). Three commercial agents are tested only on "the first 100 MedQA questions" (Table 6). This is benchmark evaluation, not evidence about clinical use. ^f1
- **Taxonomy and detectors.** The paper defines three kinds of leakage, from least to most severe: benchmark metadata leakage, detected by matching URLs against patterns; question-context leakage, detected by text overlap with the question; and explicit answer leakage, detected by a DeepSeek V4 Pro judge. The answer-leakage detector "achieves 83.3% recall and 100% precision" on Medbullets-5op and 94.85% precision on MedQA (§3.2); Table 9 gives 94.87% for MedQA. ^f2
- **Benchmark metadata alone does not inflate scores.** "Although the BML-triggered subset performs better on four benchmarks, it performs worse on two others" (§5.2). Subsets with explicit answer leakage "tend to achieve much higher accuracy, such as 100% on the HLE subsets and 73.91% on MedXpertQA" (§5.2). Visiting a dataset repository therefore does not prove the agent copied an answer. ^f3
- **Turn-level dynamics.** Hazard ratios for reaching a correct answer after explicit leakage range "from 2.20 on Medbullets5op to 8.92 on HLE-149" (§5.4). For turns where the agent gave no prediction, "we strictly count that turn as incorrect, which makes intermediate prediction dynamics noisier" (§5.3), so the before-and-after gains partly depend on this scoring rule. ^f4
- **Commercial agents.** On the first 100 MedQA questions, Gemini Deep Research visited pages containing both the question and its answer for 60% of questions, Step Deep Research for 9% and Valyu for 0% (Table 6). These figures come from lists of visited URLs plus manual checks, because "the internal search trajectories of proprietary agents are opaque" (§5.6). For Valyu on PubMedQA, §5.6 gives "a 78% leakage rate" but Appendix F says "65 of these questions exhibited STC" out of 100; the two figures disagree. ^f5
- **The headline figure.** The abstract says contamination "can inflate performance by up to 4%", and the introduction places this on the "HLE biological and chemical subsets". The text does not show how the 4% was calculated. The subset comparisons assume that compared questions "have comparable difficulty" (§4.1). ^f6

## Views

- **Wang et al.: deep-research scores are partly leakage.** "the exceptional performance exhibited by deep research agents is, at least partially, an artifact of web-based answer leakage" (§6). They recommend isolated knowledge sandboxes, fully visible search trajectories and controlled benchmark access, such as gated datasets and data-use agreements (§6). The paper shows clearly that public answers reach the agents' retrieval. Its evidence on how much this inflates scores is weaker: it comes from comparing subsets and from survival models, not from randomly withholding the leaked pages, and the answer-leakage groups on HLE contain very few questions (Table 1). ^v1
- **The authors: contamination can change rankings.** Their conclusion says contamination "can inflate reported performance and even alter model rankings" (§7). The main text contains no analysis of rankings. ^v2
