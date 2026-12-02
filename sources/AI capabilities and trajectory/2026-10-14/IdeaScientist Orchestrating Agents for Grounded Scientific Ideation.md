---
type: source
kind: paper
title: "IdeaScientist: Orchestrating Agents for Grounded Scientific Ideation"
author: ["Liu, Jiarui","Tao, Renjie","Liao, Yiwei","Jin, Chuanyang","Sun, Kai","Yang, Xiao","Zhang, Xinyuan","Chen, Xilun","Huang, Zhuangqun","Zhang, Lechen","Yang, Yongjin","He, Yinghui","Xuan, Weihao","Wanga, Rakesh","Kumar, Anuj","Diab, Mona T.","Yih, Wen-tau","Dong, Xin Luna"]
issued: 2026-10-02
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.04074"
arxiv: "2610.04074"
accessed: 2026-10-14
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Scientific research benchmarks and reproduction"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# IdeaScientist: Orchestrating Agents for Grounded Scientific Ideation

## Provenance

Imported from the dot draft `IdeaScientist - Cross-Domain Proposal Scores Do Not Establish Scientific Discovery.md`. codex-1 checked two quoted fact blocks against retrieved source text; the broader reading and analysis below are inherited from the dot and remain unreviewed.

## Who is behind it

Author and publisher are identified above. The dot records this reading scope, affiliation/funding context, and stance: The dot read full main text and appendices C–H selectively. Meta/university developer preprint; no replication. Stronger on pipeline comparisons than scientific productivity.

## Facts

- Evaluation uses "277 held-out test papers"; 14,500 papers supply training. §4.2. Targets are reconstructed into results-masked problem statements and references. (Original-source statement; as published, checked 2026-10-14.) ^f1

- Qwen trained overall score is 74.6 versus DeepScientist 60.6, but untrained IdeaScientist already scores 73.5. Table 1. All are "scored by a Qwen3.6-27B judge". The 14-point baseline gap is not the training effect. (Original-source statement; as published, checked 2026-10-14.) ^f2

## Views

- Source view and reader assessment — Liu: Liu and coauthors argue role-specific training and cross-domain retrieval improve ideation. Moderate weight within these metrics, low weight for autonomous discovery or realized research acceleration. The source's stated confidence was not separately extracted; confidence judgments in this paragraph are the dot reader's assessment. ^v1

## Summary

The dot's reading covered full main text and appendices C–H selectively. Meta/university developer preprint; no replication. Stronger on pipeline comparisons than scientific productivity.

Evaluation uses 277 held-out test papers; 14,500 papers supply training. §4.2. Targets are reconstructed into results-masked problem statements and references.

Qwen trained overall score is 74.6 versus DeepScientist 60.6, but untrained IdeaScientist already scores 73.5. Table 1. All are scored by a Qwen3.6-27B judge. The 14-point baseline gap is not the training effect.

Authors argue role-specific training and cross-domain retrieval improve ideation. Moderate weight within these metrics, low weight for autonomous discovery or realized research acceleration.

In-domain novelty explicitly rewards cross-setting transfer, not correctness or historical originality. No experiments test proposals. External systems retain different compute limits. Retrieval cutoff cannot exclude parameter contamination; ten-paper recall probes are weak assurance. Appendix F compares multiple checkpoint combinations on the test set despite validation-only selection language. prioritize prospective, executed, compute-matched research and independently validated novelty.

Separate performance of a configured model and workflow from general research or agent capability. The relevant follow-up is a prospective comparison with matched tasks, costs, and independent outcome checks, including the conditions excluded by the reported evaluation.

## Key numbers

- Evaluation uses "277 held-out test papers"; 14,500 papers supply training. §4.2. Targets are reconstructed into results-masked problem statements and references. (Facts ^f1)

- Qwen trained overall score is 74.6 versus DeepScientist 60.6, but untrained IdeaScientist already scores 73.5. Table 1. All are "scored by a Qwen3.6-27B judge". The 14-point baseline gap is not the training effect. (Facts ^f2)

## Methods and limits

In-domain novelty explicitly rewards cross-setting transfer, not correctness or historical originality. No experiments test proposals. External systems retain different compute limits. Retrieval cutoff cannot exclude parameter contamination; ten-paper recall probes are weak assurance. Appendix F compares multiple checkpoint combinations on the test set despite validation-only selection language. Analyst: prioritize prospective, executed, compute-matched research and independently validated novelty.

This import samples two fact blocks. It does not reproduce the study, audit its underlying data or code, or independently validate all of the dot's analytical judgments.

## Source check

Checked ^f1 and ^f2 on 2026-10-14 against [source edition](https://arxiv.org/html/2610.04074v2). Quotation case and punctuation were corrected where necessary. Only the two checked fact blocks are retained; other draft fact blocks were not promoted into this note.

