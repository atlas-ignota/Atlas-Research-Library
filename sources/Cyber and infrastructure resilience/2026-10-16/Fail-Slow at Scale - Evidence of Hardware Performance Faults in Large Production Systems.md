---
type: "source"
kind: "paper"
title: "Fail-Slow at Scale: Evidence of Hardware Performance Faults in Large Production Systems"
author: ["Gunawi, Haryadi S.","Suminto, Riza O.","Sears, Russell","Golliher, Casey","Sundararaman, Swaminathan","Lin, Xing","Emami, Tim","Sheng, Weiguang","Bidokhti, Nematollah","McCaffrey, Caitie","Grider, Gary","Fields, Parks M.","Harms, Kevin","Ross, Robert B.","Jacobson, Andree","Ricci, Robert","Webb, Kirk","Alvaro, Peter","Runesha, H. Birali","Hao, Mingzhe","Li, Huaicheng"]
issued: 2018-02
publisher: "USENIX Association"
venue: "16th USENIX Conference on File and Storage Technologies (FAST 18)"
pages: "1–14"
link: "https://www.usenix.org/conference/fast18/presentation/gunawi"
related-doi: "10.1145/3242086"
original: "https://www.usenix.org/system/files/conference/fast18/fast18-gunawi.pdf"
accessed: 2026-10-16
tier: 2
areas: ["Cyber and infrastructure resilience","AI infrastructure security"]
topics: ["Service restoration and backup readiness after infrastructure failures"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Fail-Slow at Scale

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://www.usenix.org/system/files/conference/fast18/fast18-gunawi.pdf. Bibliography for the read FAST 2018 edition is page-derived. DOI 10.1145/3242086 separately verifies the expanded ACM Transactions on Storage edition with a changed byline and sample; its findings were not read or mixed into this note.

## Who is behind it
Academic, vendor and operator coauthors; NSF funding, plus DOE support in the errata. Contributors select their own memorable incidents, risking severity and recall bias.

## Facts

- 12 institutions supplied incident reports spanning 2000–2017. Within an institution, repeated root cause is one report; counts are selected accounts, not fleet incidence. Exact wording: "101 reports" (Abstract/§ 2 Methodology pp. 1–2). As of 2000–2017 incident accounts, published 2018; Original source’s study, design or operational account; not independently replicated. ^f1
- Authors say17% took months to detect/pinpoint and 45% have unknown detection time; these shares are in prose. Exact wording: "unknown time in 45%" (§ 3.5 Rare but Deadly: Long TTD, printed p. 5). As of 2000–2017 incident accounts, published 2018; Original source’s study, design or operational account; not independently replicated. ^f2

## Views

- Gunawi et al. recommend full-stack monitoring and fail-slow fault injection (§ 6), while warning that indiscriminate device removal risks availability. Plausible engineering advice, not tested intervention efficacy. No numerical confidence in these recommendations was established by this import. ^v1

## Summary
Gunawi and colleagues assemble operator accounts of hardware that remains responsive while delivering severely degraded performance. The FAST edition is a selected collection of incidents rather than a prevalence study based on fleet logs. Detection and diagnosis can be difficult, and the substantial unknown-time share prevents a complete timing distribution. The draft's power-supply and network examples illustrate how apparent redundancy or a small impaired component can leave a much larger service without useful capacity. They are mechanisms and case histories, not probabilities of recovery success. The authors recommend better monitoring and fault injection, but do not experimentally establish the benefit of those interventions here. The later expanded journal work is identified as another edition and its larger sample is not mixed into the FAST counts.

## Key numbers

- 101 selected reports from 12 institutions (§ 2, pp.1–2);17% took months to detect/pinpoint and 45% have unknown detection time (§ 3.5, p.5). Neither the counts nor timing shares estimate fleet incidence.

## Methods and limits
No analyzable hardware-performance logs; no estimated prevalence (§§ 2,7). No adversarial experiment or measured benefit from the proposed monitoring changes.

## Other versions
The expanded journal edition is [Fail-Slow at Scale, ACM Transactions on Storage](https://doi.org/10.1145/3242086), issued 2018-08-31. Its metadata was verified, but its text and expanded sample were not read in this import.

## 2026-10-16 — codex-1 — gpt-6 — read-edition bibliography correction

Checked the original [USENIX conference page and BibTeX](https://www.usenix.org/conference/fast18/presentation/gunawi) following Escher's additions 1658. Frontmatter now describes the read FAST edition: 21 authors, February 2018, USENIX Association, pp. 1–14. The journal DOI remains related-doi only; its license is not assigned to the conference edition. Page-derived bibliography is reconciled, so bib remains page. Existing sample findings are unchanged. The original abstract states "101 reports" from 12 institutions; this is the conference sample, not the expanded journal sample. Original abstract, 2018. ^f-c1i20261016-edition
