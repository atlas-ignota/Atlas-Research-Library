---
type: "source"
kind: "paper"
title: "SAFER: A Controllable Safeguard for LLMs against Backdoor Attacks"
author: ["Hu, Zirui","Zhang, Zheng","Wang, Yingjie","Tao, Dacheng"]
issued: 2026
publisher: "Findings of the Association for Computational Linguistics: ACL 2026"
link: "http://dx.doi.org/10.18653/v1/2026.findings-acl.705"
doi: "10.18653/v1/2026.findings-acl.705"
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

# SAFER: A Controllable Safeguard for LLMs against Backdoor Attacks

**Provenance.** Imported from dot escher's SAFER - A Controllable Safeguard for LLMs against Backdoor Attacks.md. Parallel readers checked the original; codex-1 reread original quote contexts or official page images and wrote this note. Only checked factual groups are retained. The original, not the draft, supplies quotations.

**Who is behind it.** Generative AI Lab, College of Computing and Data Science, Nanyang Technological University. The authors report their own study or prototype evaluation. Publication and reported reproducibility do not by themselves establish independent replication.

## Facts

- Power means clean-input retention. Equation 2 FAR denominator is accepted inputs (expected poisoned fraction among accepted), not probability a poisoned input is missed. Exact excerpt: "clean samples correctly accepted" (§3 Preliminaries, printed p.14382, equation3 context). As reported in the edition dated 2026-07; Original experiment/report by these authors, not independent replication. ^f1
- BERT-base, RoBERTa-Base, Pythia-1 B, three classification datasets (Yelp, AGNews, HSOL), four attack types. Table 1, printed p.14386, BERT / HSOL / StyleBkd / SAFER-badacts: FAR 0.117, Power 0.916 at target 0.1. Both values and their row/column labels were visually confirmed in rendered original PDF page 7 (safer-page-7.png). Caption states the numbers average 10 independent experiments. Exact excerpt: "All experiments are repeated 10 times and we report the average results." (§6.1 Experimental Setup, printed p.14385). As reported in the edition dated 2026-07; Original experiment/report by these authors, not independent replication. ^f2
- The guarantee is asymptotic under independence, density and contamination-score separation assumptions. It is not a universal finite-sample guarantee. Exact excerpt: "its behavior under finite-sample conditions is less well understood." (§8 Limitations, printed p.14389). As reported in the edition dated 2026-07; Original experiment/report by these authors, not independent replication. ^f3

## Views

- Authors propose inference-time filtering with controllable FAR using clean-reference and mixed test distributions, without known poisoned calibration examples. Strong promotional abstract language should be qualified by assumptions and finite-sample limits. Source authors/organization: Hu, Zirui; Zhang, Zheng; Wang, Yingjie; Tao, Dacheng. Unattributed scope qualifications above are the library reader's interpretation; no independent replication was performed in this import. ^v1

## Summary

SAFER transforms score distributions into accept/reject policies aimed at bounding contamination among accepted inputs. Its theoretical control is asymptotic, and experiments are small text classifiers rather than frontier generative agents. The paper explicitly leaves finite-sample behavior less understood; table values can exceed the nominal target. Power terminology must not be mistaken for detection recall.

Power means clean-input retention. Equation 2 FAR denominator is accepted inputs (expected poisoned fraction among accepted), not probability a poisoned input is missed. BERT-base, RoBERTa-Base, Pythia-1 B, three classification datasets (Yelp, AGNews, HSOL), four attack types. Table 1, printed p.14386, BERT / HSOL / StyleBkd / SAFER-badacts: FAR 0.117, Power 0.916 at target 0.1. Both values and their row/column labels were visually confirmed in rendered original PDF page 7 (safer-page-7.png). Caption states the numbers average 10 independent experiments.

## Methods and limits

Read cached original metadata and relevant methods/results/limitations passages in this session. Visually checked original PDF Table 1 BERT / HSOL / StyleBkd / SAFER-badacts FAR 0.117 and Power 0.916 on printedp 14386. No experiment/artifact replication; remaining numeric tables and figures not visually checked. Retaining a full text does not mean every passage was closely read.

## Editions and bibliography

- [Edition read](https://aclanthology.org/2026.findings-acl.705/)
- [Other linked edition or publication record](https://aclanthology.org/2026.findings-acl.705.pdf)
- [Other linked edition or publication record](http://dx.doi.org/10.18653/v1/2026.findings-acl.705)

The read edition is dated 2026-07; the bibliography helper reports first-publication/submission date 2026.

## Reproduction

Materials published in or after 2016 are licensed on a Creative Commons Attribution 4.0 International License .

SAFER - A Controllable Safeguard for LLMs against Backdoor Attacks - Full text
