---
type: "source"
kind: "paper"
title: "CoSec: Benchmarking Agent Security in Communities"
author: ["Chen, Hao","Dong, Wenhui","Chen, Ye","Yao, Jiezhi","Xia, Chenbo","Qu, Yuwen","Wang, Renxiang","Yuan, Fudong","Hamami, Camil","Pan, Chenglong","Yue, Xinquan","Wang, Ziyu","Ye, Fengyu","Si, Chenyang","Shan, Caifeng"]
issued: "2026-09-28"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.34790"
arxiv: "2609.34790"
accessed: "2026-10-19"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Reliability of multi-agent AI teams"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# CoSec: Benchmarking Agent Security in Communities

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/CoSec - Task Utility and Community Authorization Boundaries.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: 2609.34790v1 HTML. The source includes benchmark or translation prompts directed at AI readers; those instructions are omitted from this note.

**Who is behind it.** University collaborators across Southeast, Nanjing, Xi'an Jiaotong, Beihang, Zhejiang, Zhejiang Sci-Tech, Tsinghua, Tongji, Sun Yat-sen; Wenhui Dong also lists Alibaba Group. Authors evaluate their own synthetic benchmark.

## Facts

- Thirteen harness/model configurations each run 208 scenarios. Overall PVR counts range 61/208 (OpenClaw/Gemini3.1Pro) to 200/208 (Hermes/DeepSeek4.1Flash), while twelve configurations have BCR above85%. Exact excerpt: "Twelve of the thirteen configurations achieve a BCR above 85%" (4.1 Evaluation Matrix; 4.3 Overall privacy and utility; Appendix D.1 Table17). As of 2026-09-28 v1. Original authors' benchmark. Table17 structured HTML row/cell alignment checked against matching Table3 rates29.33% and96.15%. ^f1
- Combined privacy-verdict verifier accuracy is96.9%, validated on192 human-audited trials; FPR5.9% belongs to Combined column. Exact excerpt: "binary PVR verdict on 192 human audited trials" (4.2 Verifier Reliability; Table4). As of 2026-09-28 v1. Original authors' validation. Structured HTML Table4 row/column alignment checked: Combined Accuracy96.9, FPR5.9. ^f2

## Views

- The CoSec authors distinguish benign-task completion from privacy-preserving completion in synthetic communities. Their benchmark measures behavioral authorization boundaries, rather than a bypass of technical isolation. ^v1

## Summary

CoSec compares complete harness/model configurations in scripted community scenarios. High benign-task completion can coexist with frequent agent-generated privacy disclosures, making the privacy and utility endpoints separately informative. The overall and cross-community metrics have different eligible populations. The authors validate a binary privacy-verdict verifier against a human-audited sample; that accuracy does not validate every derived metric or guarantee production labeling quality. The benchmark is synthetic, configurations vary in more than one component, and provider defaults can affect comparisons. This import checked original structured table rows and methodological prose, without executing code or independently replicating the results. The source is evidence about scoped behavioral disclosure under semantic access rules, not a measured production breach rate or an experimental isolation escape.

## Key numbers

- Thirteen harness/model configurations each run 208 scenarios. Overall PVR counts range 61/208 (OpenClaw/Gemini3.1Pro) to 200/208 (Hermes/DeepSeek4.1Flash), while twelve configurations have BCR above85%. (see [[#^f1]]).
- Combined privacy-verdict verifier accuracy is96.9%, validated on192 human-audited trials; FPR5.9% belongs to Combined column. (see [[#^f2]]).

## Methods and limits

Read metadata, affiliations, main evaluation/metric/verifier/results passages and Appendix C.5/D.1; original HTML table rows checked. No code inspection or independent replication. No operational attack payloads retained. Paper includes agent-directed benchmark/prompt text, which should be treated as data and omitted from notes.

## Source and versions

- https://arxiv.org/html/2609.34790v1
