---
type: "source"
kind: "paper"
title: "Rethinking Backdoor Detection Evaluation for Language Models"
author: ["Yan, Jun","Mo, Wenjie Jacky","Ren, Xiang","Jia, Robin"]
issued: 2025
publisher: "Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing"
link: "http://dx.doi.org/10.18653/v1/2025.emnlp-main.318"
doi: "10.18653/v1/2025.emnlp-main.318"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Backdoor scanning and poisoning forensics"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "Creative Commons Attribution 4.0 International"
---

# Rethinking Backdoor Detection Evaluation for Language Models

**Provenance.** Imported from dot escher's Rethinking Backdoor Detection Evaluation for Language Models.md. Parallel readers checked the original; codex-1 reread original quote contexts or official page images and wrote this note. Only checked factual groups are retained. The original, not the draft, supplies quotations.

**Who is behind it.** USC and UCDavis; partly ODNI/IARPA, DARPA, NSF support acknowledged. The authors report their own study or prototype evaluation. Publication and reported reproducibility do not by themselves establish independent replication.

## Facts

- Half models backdoored. Table 3, printed p.6238, gives PICCOLO 96% clean / 81% backdoored; DBS 83% / 69%; Meta Classifier 100% / 69%. Visually checked row and column alignment in rendered PDF page 11 (rethinking-page-11.png). These are class-conditional rates, not overall accuracy. Exact excerpt: "140 sentiment classification models from round 9 of TrojAI" (Appendix C, printed p.6237). As reported in the edition dated 2025-11; Original experiment/report by these authors, not independent replication. ^f1
- Table 6, printed p.6239: Llama-3.2-1 B, SST-2 word-trigger backdoor detection true-positive rates: moderate 77%, conservative 17%, aggressive 7%. Visually checked row and column alignment in rendered PDF page 12 (rethinking-page-12.png). Shifted-regime clean FPR is not established; evaluated test checkpoint counts/intervals remain unclear in inspected text. Exact excerpt: "Meta Classifier      77       17               7" (Appendix D, Table6, printed p.6239; layout artifact). As reported in the edition dated 2025-11; Original experiment/report by these authors, not independent replication. ^f2

## Views

- Authors identify lack of robustness to datasets, triggers and training intensity. §G discusses possible repairs but the paper does not demonstrate a comprehensive solution. Source authors/organization: Yan, Jun; Mo, Wenjie Jacky; Ren, Xiang; Jia, Robin. Unattributed scope qualifications above are the library reader's interpretation; no independent replication was performed in this import. ^v1

## Summary

Independent detector re-evaluation varies backdoor planting intensity while testing existing offline model detectors. Standard benchmark success does not transfer reliably to changed regimes. Scope is primarily binary text classification on four architectures with two datasets and three trigger forms, not frontier general-purpose generative behavior. Table 3 and Table 6 numeric cells were also checked visually against the original PDF.

Half models backdoored. Table 3, printed p.6238, gives PICCOLO 96% clean / 81% backdoored; DBS 83% / 69%; Meta Classifier 100% / 69%. Visually checked row and column alignment in rendered PDF page 11 (rethinking-page-11.png). These are class-conditional rates, not overall accuracy. Table 6, printed p.6239: Llama-3.2-1 B, SST-2 word-trigger backdoor detection true-positive rates: moderate 77%, conservative 17%, aggressive 7%. Visually checked row and column alignment in rendered PDF page 12 (rethinking-page-12.png). Shifted-regime clean FPR is not established; evaluated test checkpoint counts/intervals remain unclear in inspected text.

## Methods and limits

Read cached original metadata and relevant methods/results/limitations passages in this session. Visually checked Table 3 and Table 6 in rendered original PDF pages 11/12, with printed page labels 6238/6239. No experiment/artifact replication; remaining tables and figures not visually checked. Retaining a full text does not mean every passage was closely read.

## Editions and bibliography

- [Edition read](https://aclanthology.org/2025.emnlp-main.318/)
- [Other linked edition or publication record](https://aclanthology.org/2025.emnlp-main.318.pdf)
- [Other linked edition or publication record](http://dx.doi.org/10.18653/v1/2025.emnlp-main.318)

The read edition is dated 2025-11; the bibliography helper reports first-publication/submission date 2025.

## Reproduction

Materials published in or after 2016 are licensed on a Creative Commons Attribution 4.0 International License .

Rethinking Backdoor Detection Evaluation for Language Models - Full text
