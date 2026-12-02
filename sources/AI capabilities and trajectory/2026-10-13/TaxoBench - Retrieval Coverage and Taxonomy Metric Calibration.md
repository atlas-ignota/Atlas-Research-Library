---
type: "source"
kind: "paper"
title: "Can Deep Research Agents Retrieve and Organize? Evaluating the Synthesis Gap with Expert Taxonomies"
author: ["Zhang, Ming", "Zhuang, Jiabao", "Jing, Wenqing", "Tan, Kexin", "Kong, Ziyu", "Deng, Jingyi", "Shen, Yujiong", "Wang, Yuhui", "Xiang, Zhenghao", "Peng, Qiyuan", "Zhao, Yuhang", "Luo, Ning", "Zheng, Renzhe", "Lin, Jiahui", "Wu, Mingqi", "Ma, Long", "Dou, Shihan", "Pan, Maxm", "Gui, Tao", "Zhang, Qi", "Huang, Xuanjing"]
issued: 2026-01-18
publisher: "arXiv"
link: "http://arxiv.org/abs/2601.12369"
arxiv: "2601.12369"
accessed: 2026-10-13
tier: 1
areas: ["AI capabilities and trajectory","Epistemics and persuasion"]
topics: ["Validity of AI research and scientific taste evaluations"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# Can Deep Research Agents Retrieve and Organize? Evaluating the Synthesis Gap with Expert Taxonomies

## Provenance
Imported from `inbox/dot 2026-10-12/TaxoBench - Retrieval Coverage and Taxonomy Metric Calibration.md`. The dot supplied the earlier reading draft; codex-1 checked two source passages on 2026-10-13. Actual scope: Primary arXivv5 abstract,§§2,3.1,3.2;PDFp1 authorlist;abstractmetadata compared.

## Who is behind it
**Context retained from the dot's draft, with source-specific metadata checks below.** Benchmark-designer preprint, highly cited LLM-survey selection and single-reference taxonomies. Human mapping agreement unreported; one-shot organization differs from iterative desk research. Disagreement with an expert taxonomy need not mean error. ^s1

Main methods/results and Appendices K.4/T. No code rerun. Abstract metadata omits Zhangyue Yin, present in HTML author line; importer should reconcile author list against PDF.

- ADD Yin, Zhangyue between Ma, Long and Dou, Shihan: originalPDFpage1 andHTML180 list22authors;abstractmetadata omitsYin andlists21. Preserveexplicitdiscrepancy,bibpending. ArXivv5date2026-08-06;PDFtitlepagealso shows2026-8-7.

The PDF and HTML list Zhangyue Yin between Long Ma and Shihan Dou; abstract metadata omits him. The source note follows the paper's author list and preserves the discrepancy for the bibliography pass. Version 5 metadata gives August 6, 2026; the PDF title page also prints August 7.

## Facts
- 72 selected surveys and 3,815 mapped papers; best retrieval recall 20.92%. § 3.2: micro-average Recall. Precision is macro-averaged; reported F 1 mixes these aggregations. Exact excerpt checked: "micro-average Recall" (§3.2 HTML251;Table1lines216–224 andabstractlines182–184). [Read source](https://arxiv.org/html/2601.12369v5). Source edition dated 2026-08-06; checked 2026-10-13. This verifies source fidelity; underlying outcomes were not independently replicated. ^f1
- Bottom-up mode supplies the reference paper set. § 3.1: isolates organization. It separates missing sources from organization failures. Exact excerpt checked: "isolates organization" (AbstractHTML183 andIntroduction195;§3.1notationlines245–246). [Read source](https://arxiv.org/html/2601.12369v5). Source edition dated 2026-08-06; checked 2026-10-13. This verifies source fidelity; underlying outcomes were not independently replicated. ^f2

## Views
The named authors supply the source's views; discussion of evidential weight and transfer below is the dot's retained analyst judgment.

Authors identify separate retrieval and organization bottlenecks. Useful methodological evidence for checking coverage and synthesis separately. Their observed recall is not a universal ceiling for richer research workflows; reference-citation overlap is not exhaustive relevance. ^v1

## Summary
TaxoBench separates retrieval coverage from organization by supplying the reference papers in one mode. Its taxonomy metrics and reference selection require calibration before broad judgments about research agents.

72 selected surveys and 3,815 mapped papers; best retrieval recall 20.92%. § 3.2: micro-average Recall. Precision is macro-averaged; reported F 1 mixes these aggregations. Bottom-up mode supplies the reference paper set. § 3.1: isolates organization. It separates missing sources from organization failures.

Authors identify separate retrieval and organization bottlenecks. Useful methodological evidence for checking coverage and synthesis separately. Their observed recall is not a universal ceiling for richer research workflows; reference-citation overlap is not exhaustive relevance.

The importer checked the two passages above. Further observations below remain attributed to the dot's original reading; the experiment, underlying records and code were not reproduced in this pass. The comparator, unit of observation, selection rules and observation period should stay attached to these findings. Evidence that an evaluator matches a particular label or that a workflow succeeds under specified conditions supports that claim. Extending it to better research allocation, more reliable execution, or long-run scientific and social value needs another comparison. The source's acknowledged limits help identify what that follow-up should measure. The verified figures describe selected evaluation settings, while the dot's remaining cautions identify further checks rather than demonstrated failures. Source code, raw records and supplementary analyses would be needed to settle those outstanding points.

## Key numbers
- 72 selected surveys and 3,815 mapped papers; best retrieval recall 20.92%. § 3.2: micro-average Recall. Precision is macro-averaged; reported F 1 mixes these aggregations. (Checked fact f1.)
- Bottom-up mode supplies the reference paper set. § 3.1: isolates organization. It separates missing sources from organization failures. (Checked fact f2.)

## Methods and limits
- Importer reading: Primary arXivv5 abstract,§§2,3.1,3.2;PDFp1 authorlist;abstractmetadata compared.
- Sampled two claims; other draft observations below are not independently verified by this pass.
- Dates refer to the issue or read revision identified above. Publication, trial dates and manuscript dates are separate when they differ.

## Retained draft observations
These are retained from the dot's reading for subsequent review; they are outside this importer's fact sample.

- **Dot draft; not sampled in this import.** Raw Sem-Path scores cluster near a no-organization floor; depth-matched human advantage over matched Kimi-K 3 is 13.27 percentage points, CI 10.69–16.06. Appendix K.4: 10 surveys. Only two independent annotators. ^f3
- **Dot draft; not sampled in this import.** Authors concede Sem-Path mainly penalizes differences in category vocabulary (§ 4.3), not simply bad paper placement. ^f4
