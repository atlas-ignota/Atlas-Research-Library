---
type: "source"
kind: "paper"
title: "MIRES: Intrusion Recovery for Applications Based on Backend-As-a-Service"
author: ["Vaz, Diogo","Matos, David R.","Pardal, Miguel L.","Correia, Miguel"]
issued: "2023-04-01"
publisher: "IEEE Transactions on Cloud Computing"
link: "https://doi.org/10.1109/TCC.2022.3178982"
doi: "10.1109/tcc.2022.3178982"
original: "https://web.tecnico.ulisboa.pt/miguel.pardal/www/pubs/2022_Vaz_Pardal_IEEE-TCC_MIRES.pdf"
version: "Read edition shown as 2022; bibliographic issued date from bib"
accessed: "2026-10-20"
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# MIRES: Intrusion Recovery for Applications based on Backend-as-a-Service

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/MIRES - Intrusion Recovery for Applications based on Backend-as-a-Service.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://web.tecnico.ulisboa.pt/miguel.pardal/www/pubs/2022_Vaz_Pardal_IEEE-TCC_MIRES.pdf); this is a source reading, without experimental replication.

## Who is behind it

Vaz, Diogo; Matos, David R.; Pardal, Miguel L.; Correia, Miguel produced the source. The findings and limits below are attributed to this source; no independent replication was checked.

## Facts

- Evaluation covers four Android/Firebase mobile applications; subsequent results average five executions except where otherwise noted. Exact excerpt: "averages of 5 executions" (p.12, Section X, Experimental Evaluation). As of 2022 paper. Original prototype evaluation. ^f1
- Recovery of 1,000 database operations took at most 55 seconds, including a reported 15-second period of application unavailability. TTR begins when recovery starts, excluding detection. Exact excerpt: "recovering 1K operations takes 55 seconds maximum" (p.14, Section X-C1, Scenario1). As of 2022 paper. Original prototype evaluation; values stated explicitly in prose. ^f2

## Views

- Authors argue two-phase selective re-execution can restore integrity with limited unavailability, while confidentiality protection and intrusion detection are outside scope (pp.2,8,14). ^v1

## Summary

MIRES is an intrusion-recovery service for mobile applications built on Backend-as-a-Service. It records operations and causality, identifies malicious or tainted transactions, then reconstructs affected documents through selective re-execution. The prototype uses Android and Firebase, with four mobile applications and results normally averaged over five executions. The database recovery scenario undoes up to 1,000 operations in at most 55 seconds, with 15 seconds reported as unavailable; this clock starts when recovery begins. A separate database-plus-file evaluation using Hify takes 132 seconds for 1,000 transactions. The study concerns integrity repair after malicious actions have already been identified. It does not restore confidentiality, measure attack detection or prove that every downstream external consequence can be reversed.

## Methods and limits

Title/byline, introduction, selected related work, Sections VI-A, X introduction, X-A, X-C/D, conclusion and acknowledgments read.

Author prototype, no independent replication. Administrator/infrastructure trust and identified malicious operations are prerequisites. File read-write dependencies are untracked; corrective notifications cannot recall earlier messages.

## Import checks and corrections

- Use parent bib output for final issue date; author PDF is an accepted-manuscript form with pp.1-17.

**Full-text handling.** Tier2; no rights/reuse notice found in read author manuscript.

## Source and versions

- https://web.tecnico.ulisboa.pt/miguel.pardal/www/pubs/2022_Vaz_Pardal_IEEE-TCC_MIRES.pdf
