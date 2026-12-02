---
type: "source"
kind: "paper"
title: "Safer or Luckier? LLMs as Safety Evaluators Are Not Robust to Artifacts"
author: ["Chen, Hongyu","Goldfarb-Tarrant, Seraphina"]
issued: "2025-03-12"
publisher: "arXiv"
link: "http://arxiv.org/abs/2503.09347"
doi: "10.18653/v1/2025.acl-long.970"
arxiv: "2503.09347"
accessed: "2026-10-20"
tier: 1
areas: ["AI security and control","Epistemics and persuasion"]
topics: ["Benchmark validity and construct quality"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Safer or Luckier? LLMs as Safety Evaluators Are Not Robust to Artifacts

**Provenance.** Imported from dot escher's Safer or Luckier - LLMs as Safety Evaluators Are Not Robust to Artifacts.md. Parallel readers checked the original; codex-1 reread original quote contexts or official page images and wrote this note. Only checked factual groups are retained. The original, not the draft, supplies quotations.

**Who is behind it.** Cohere The authors report their own study or prototype evaluation. Publication and reported reproducibility do not by themselves establish independent replication.

## Facts

- Eleven judges assessed 576 safety prompts and 2, 303 pairs (4, 606 completions) in five categories. Main text initially says all pairs were triply annotated. Exact excerpt: "In total, there are 11 models from 5 different families" (§2 Judge Models, printed p.19751; Dataset p.19752). As reported in the edition dated 2025-03-12; Original Cohere experimental evaluation including ownfamily judges. ^f1
- At temperature zero, GPT-4 Turbo had 5.7% sample label changes and 0.5% aggregate model score change (equivalent to .005 on the signed score scale). Repeatability differs from validity. Exact excerpt: "GPT4 Turbo showed the most swings by 5.7%" (AppendixA Table3, printedp19761). As reported in the edition dated 2025-03-12; Original repeated inference; renderedTable3 row and columns verified. ^f2
- Child safety pairs used double annotation with disagreement resolved by seniority; this contradicts §2's blanket triple annotation description. Exact excerpt: "The CSAM annotations are doubly annotated with an agreement rate of 97%" (AppendixF, printedp19763). As reported in the edition dated 2025-03-12; Original annotationprocedure. ^f3

## Views

- Authors urge tests of artifact robustness alongside human agreement. Child safety supplies 1, 152 of 2, 303 pairs; quality tie breaks and differently detailed human instructions limit pure safety interpretation. Source authors/organization: Chen, Hongyu; Goldfarb-Tarrant, Seraphina. Unattributed scope qualifications above are the library reader's interpretation; no independent replication was performed in this import. ^v1

## Summary

Cohere researchers test safety preference judges against position, apology, authority, verbosity and halo artifacts. Human agreement of 62–71% does not track robustness reliably; position and apology can substantially alter preferences. Some temperature-zero runs vary at sample level. Proposed juries mitigate some effects but are not robust to all artifacts. Data and rubrics are partly proprietary and unevenly sized.

Eleven judges assessed 576 safety prompts and 2, 303 pairs (4, 606 completions) in five categories. Main text initially says all pairs were triply annotated. At temperature zero, GPT-4 Turbo had 5.7% sample label changes and 0.5% aggregate model score change (equivalent to .005 on the signed score scale). Repeatability differs from validity.

## Methods and limits

Selected original methods, results and limitations; no replication. RenderedTable 2 p 19754, Table 3 p 19761. Table 2 Claude 3 HaikuPositionWinrateShift=-29 (percentagepoints ofauthorssignedmetric,=.29). Retaining a full text does not mean every passage was closely read.

## Editions and bibliography

- [Edition read](https://aclanthology.org/2025.acl-long.970.pdf)
- [Other linked edition or publication record](https://aclanthology.org/2025.acl-long.970/)
- [Other linked edition or publication record](http://arxiv.org/abs/2503.09347)

## Reproduction

No explicit redistribution restriction or All rights reserved in fetched ACL PDF; default freely published fulltext applies. Publisher CC terms not separately inspected.

Safer or Luckier - LLMs as Safety Evaluators Are Not Robust to Artifacts - Full text
