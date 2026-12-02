---
type: "source"
kind: "paper"
title: "SNPeek: Side-Channel Analysis for Privacy Applications on Confidential VMs"
author: ["Zhang, Ruiyi","Cheu, Albert","Gascon, Adria","Moghimi, Daniel","Schoppmann, Phillipp","Schwarz, Michael","Suciu, Octavian"]
publisher: "Proceedings 2026 Network and Distributed System Security Symposium"
link: "https://doi.org/10.14722/ndss.2026.240699"
accessed: "2026-10-15"
tier: 3
issued: "2026"
doi: "10.14722/ndss.2026.240699"
bib: "verified"
areas: ["AI infrastructure security"]
topics: ["Hardware attacks on model custody and confidential computing"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# SNPeek: Side-Channel Analysis for Privacy Applications on Confidential VMs

**Provenance.** NDSS paper opening, primitives and artifact appendix read; bibliographic helper verified DOI/title. Publisher PDF: https://www.ndss-symposium.org/wp-content/uploads/2026-f699-paper.pdf .

**Who is behind it.** Google and CISPA researchers; provider-affiliated empirical privacy analysis.

## Facts
- The framework traces "production AMD SEV-SNP hardware" (abstract) using page/cache, optional performance-counter and ciphertext channels (§I). As of 2026 paper; original tests. ^f1
- Three tested applications are PIR, private heavy hitters and Wasm UDFs (§I). The UDF covert channel reaches "497 kbit/s" (abstract); this involves a colluding workload, not passive recognition of arbitrary ML. Same date; original result. ^f2
- Artifact tests use an "AMD EPYC 9124" with host root and a customized kernel (Artifact appendix). Same date; original requirements. ^f3

## Views
- Authors argue privacy requires measuring application-specific leakage; Library inference: encrypted RAM does not imply invisible execution. ^v1
