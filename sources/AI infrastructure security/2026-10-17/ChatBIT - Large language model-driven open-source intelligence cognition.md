---
type: "source"
kind: "paper"
title: "Large language model-driven open-source intelligence cognition / 大语言模型驱动的开源情报认知"
author: ["张华平","李春锦","魏顺平","耿国桐","李伟伟","李玉岗"]
issued: "2024"
publisher: "National Defense Technology / 国防科技 45(3), 51–57"
link: "https://oversea.cnki.net/KCMS/detail/detail.aspx?dbcode=CJFD&dbname=CJFDAUTO&filename=GFCK202403005&uniplatform=OVERSEA"
doi: "10.13943/j.issn1671-4547.2024.03.08"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Deployment and adaptation after model-weight leaks"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Large language model-driven open-source intelligence cognition / 大语言模型驱动的开源情报认知

**Provenance.** Read CNKI's English and Chinese abstracts and bibliographic record, found through Reuters and citation tracing. Full article/PDF could not be opened. DOI helper returned HTTP 404; fields come from CNKI. CNKI's September 4 upload explicitly differs from print publication; only the verified year is recorded.

**Who is behind it.** Authors list Beijing Institute of Technology, Minzu University and two Academy of Military Science units: Military Science Information Research Center and National Innovation Institute of Defense Technology. This is military-linked researchers' own evaluation.

## Facts

- The abstract identifies the base as "LLaMA-13B" and the resulting model as ChatBIT (Abstract). As of 2024; original authors' description. It does not identify Llama 2. ^f1
- The training corpus contains approximately 100,000 online dialogue records: "包含约10万条对话记录" (Chinese abstract). As of 2024; original construction claim, not a test-set count. ^f2
- The abstract reports gains over Vicuna-13B of BLEU 2.3909, ROUGE-1 3.2079, ROUGE-2 2.2562 and ROUGE-L 1.5939: "outperform Vicuna-13B" (English abstract). As of 2024; original self-reported score differences; no table was accessible. ^f3

## Views

- The authors infer improved accuracy and reliability for military question answering from those text-similarity metrics. That inference does not establish factual correctness or battlefield value. ^v1

## Summary

ChatBIT fine-tunes a Meta foundation model for military open-source-intelligence dialogue. Its accessible evidence is a comparison with Vicuna, rather than a direct GPT-4 evaluation. The abstract neither verifies operational deployment nor demonstrates strategic planning or command decisions.

## Key numbers

- Approximately 100,000 training dialogues; four metric differences in f2–f3.

## Methods and limits

Abstract-only reading: absolute scores, held-out sample size, split, leakage controls and uncertainty could not be checked. No licence, developer response or deployed checkpoint is supplied here. See [[Introducing LLaMA - Original research release 2023]] and [[Reuters - Chinese researchers ChatBIT and Meta response 2024]] for distinct licensing and press evidence.
