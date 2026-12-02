---
type: "source"
kind: "paper"
title: "A fresh look at the reliability of long-term digital storage"
author: ["Baker, Mary","Shah, Mehul","Rosenthal, David S. H.","Roussopoulos, Mema","Maniatis, Petros","Giuli, TJ","Bungale, Prashanth"]
issued: "2006-04-18"
publisher: "Proceedings of the 1st ACM SIGOPS/EuroSys European Conference on Computer Systems 2006"
link: "https://doi.org/10.1145/1217935.1217957"
doi: "10.1145/1217935.1217957"
arxiv: "cs/0508130"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Long-term digital preservation and integrity checking"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# A fresh look at the reliability of long-term digital storage

**Provenance.** Peer-reviewed reliability-model paper; full LOCKSS-hosted PDF read and DOI helper verified. PDF notice states republication/posting "requires prior speciﬁc permission and/or a fee" (p.1). Related preprint and SIGOPS record listed below; not separate works.

**Who is behind it.** HP, Stanford, Harvard, Intel and Ford researchers model storage reliability, including latent faults. Several authors developed LOCKSS; operational expertise does not make these projections an independent endurance test.

## Facts

- A latent-fault audit requires "reading the data" and checking checksums or comparing replicas (§6.2,PDF p. 9). Original mechanism analysis as of 2006; media remaining physically present does not by itself establish intact information. ^f1
- The IA-scale worked example yields "a little more than 64 days" without audits,3.4 years with four-month audits and 12.3 years with two-week audits (§5.4.2–3,PDF p. 8). These are conditional modeled mean times to data loss, not measured Internet Archive lifetimes. ^f2

## Views

- The authors warn that replication "without increasing independence" adds little reliability (§1,PDF p. 2). Independence includes administrators, geography, hardware/software and organizations (§6.5). They warn that offline media can be difficult and risky to inspect and repair. ^v1

## Summary

The model connects replication to latent-error discovery and repair delays. Additional copies sharing failure causes can offer much less protection than their count suggests. The quantitative example demonstrates sensitivity to auditing under assumptions; missing real-world failure distributions limit forecasting.

## Key numbers

- Modeled MTTDL: ~64 days/3.4 years/12.3 years for no/four-month/two-week audits, respectively(PDF p. 8; f2).

## Methods and limits

- Simplified assumptions and limited latent-fault/correlation data; no reliable full cost-effectiveness estimate.
- Historical disk prices are not current preservation budgets.

## Versions and related records

[PDF read](https://assets.lockss.org/resources/2006-04_A_Fresh_Look_at_the_Reliability_of_Long-term_Digital_Storage.pdf). Related arXiv: cs/0508130; SIGOPS DOI 10.1145/1218063.1217957 is another record for the same work.
