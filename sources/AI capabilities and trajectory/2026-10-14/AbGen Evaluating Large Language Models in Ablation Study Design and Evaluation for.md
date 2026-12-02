---
type: source
kind: paper
title: "AbGen: Evaluating Large Language Models in Ablation Study Design and Evaluation for Scientific Research"
author: ["Zhao, Yilun","Chen, Weiyuan","Xu, Zhijian","Patwardhan, Manasi","Wang, Chengye","Liu, Yixin","Vig, Lovekesh","Cohan, Arman"]
issued: 2025
publisher: "Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)"
link: "http://dx.doi.org/10.18653/v1/2025.acl-long.611"
doi: "10.18653/v1/2025.acl-long.611"
accessed: 2026-10-14
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Validation and calibration of automated judges"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AbGen: Evaluating Large Language Models in Ablation Study Design and Evaluation for Scientific Research

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 4 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read publisher PDF v2 main text and limitations, pp.12479–12487. Peer-reviewed ACL paper; benchmark authors conduct evaluation. Publisher landing abstract retains older dataset/model details; this note follows v2.

## Who is behind it

Yale NLP Lab and TCS Research authors; benchmark developers perform evaluation with expert NLP annotators.

## Facts

- V2 includes 1,500 examples from 807 papers; context excludes ablations but includes “Main Experiment Setup and Results”. Section 2.3/Table 1. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Human evaluation samples “100 examples”; expert baseline instead uses 20 examples from ten papers. Table 2/Section 4.1. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- Best tested model averages 4.11/5 versus expert 4.80, with “Human Evaluation” determining ranking. Table 2. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3
- Best overall instance-level judge correlation is 0.307; “overall score” averages the three human-rated dimensions. Table 5. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f4

## Views

Authors see promise in expert-feedback-assisted design but question automated judging reliability. Moderate evidence for the tested 2025 models; not a current-frontier capability ceiling. ^v1

## Summary

AbGen evaluates proposed ablations from paper context with existing ablations removed. Expert annotators assess importance, faithfulness and soundness. Human judgments identify a gap between the best tested2025 model and experts, while automated ratings often overestimate quality. A separate judge benchmark finds limited instance-level agreement. Experts can revise ratings after seeing reference ablations, so published designs influence the standard. Feedback improves selected flawed proposals, but does not isolate assistance from another generation attempt. The benchmark measures experimental design rather than executing experiments or producing discoveries.

## Key numbers

- 1,500examples/807papers (Table1).
- Human100examples; expert20from10papers (Table2/§4.1).
- 4.11versus4.80; maxoverallPearson.307 (Tables2,5).

## Methods and limits

- Published-reference dependence; selected feedback failures; no execution or independent replication.

Draft’s additional limits: Generations are proposed designs, not executed experiments. References are published ablations, and evaluators may revise ratings after viewing them. Feedback improvements concern selected initial failures, without an unassisted repeat-generation control.

## Source check — 2026-10-14

- f1: verified (§2.3, printed p12481;Table1 p12482). 1,500examples from807papers confirmed; ablation context excluded. [Primary passage](https://aclanthology.org/2025.acl-long.611v2.pdf).
- f2: verified (Table2caption, printed p12484; §4.1 p12483). Human model evaluation100examples; expert baseline20examples/10papers. [Primary passage](https://aclanthology.org/2025.acl-long.611v2.pdf).
- f3: verified (Table2, printed p12484). BesttestedDeepSeek-R1-0528 mean4.11, expert4.80; rankingbyhuman average. [Primary passage](https://aclanthology.org/2025.acl-long.611v2.pdf).
- f4: verified (Table5, printed p12486;Table9caption p12493). Overall Pearsonmaximum.307; averaging human dimensions explicitlyconfirmed. [Primary passage](https://aclanthology.org/2025.acl-long.611v2.pdf).

- Follow publisherPDFv2, not oldlandingabstract dataset/model details.
- Shortquotedphrasef1 spans typeset line break; normalize hyphenation as readingtext.

## Versions and access routes

- [Source edition / access route](https://aclanthology.org/2025.acl-long.611v2.pdf).
