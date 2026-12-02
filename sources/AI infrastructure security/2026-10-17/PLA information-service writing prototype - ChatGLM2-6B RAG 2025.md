---
type: "source"
kind: "paper"
title: "大语言模型在军队信息服务工作中应用探索"
author: ["何瑾月","王义祥","梁莉","花时玲"]
issued: "2025"
publisher: "指挥控制与仿真"
link: "https://d.wanfangdata.com.cn/periodical/qbzhkzxtyfzjs202505012"
doi: "10.3969/j.issn.1673-3819.2025.05.011"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Military and police adaptation of open-weight models"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# 大语言模型在军队信息服务工作中应用探索

**Provenance.** Read publisher [HTML](https://www.zhkzyfz.cn/CN/10.3969/j.issn.1673-3819.2025.05.011) and complete [PDF](https://www.zhkzyfz.cn/EN/PDF/10.3969/j.issn.1673-3819.2025.05.011), pp.79–83. DOI helper verified title/year/journal; authors restored from byline. HTML omits the conclusion, recovered in PDF. PDF issue header October 2025; site online date September 25.

**Who is behind it.** All four authors list PLA Unit32269, Lanzhou. Authors evaluate their own military writing experiment.

## Facts

- The selected base is "ChatGLM2-6b" with RAG and prompting, rather than weight fine-tuning (§2.3,p. 80). As of 2025; original experiment. ^f1
- Corpus exceeds5,000 manuscripts; military-internal and internet material have "比例相当" (§1,p. 80). As of experiment; original corpus description. ^f2
- Table 3 (p. 82) reports ROUGE-1/2/L of 55.4/38.8/45.0 and "准确率" of 65.3. Three reviewers uninvolved in the experiment score five writing dimensions on 100-point scales (§3.1). As of 2025; original results, with HTML table-cell alignment checked. The 65.3 is an averaged quality rating, not factual QA accuracy. ^f3

## Views

- Authors find useful drafting assistance but acknowledge imperfect semantic relevance (§3.2); strategic planning/intelligence expansion is future work (§4). ^v1

## Summary

The prototype drafts specialist military news using retrieved documents and iterative prompts. It supplies a more bounded demonstration than claims of operational command capability.

## Key numbers

- >5,000 corpus documents;65.3/100 quality rating (f2–f3).

## Methods and limits

No evaluation sample size, untreated baseline, ablation, data/code release or deployed-system outcome. [[ChatGLM2-6B model licence - Military restriction]] expressly forbids military purposes; no exception or developer response is documented.
