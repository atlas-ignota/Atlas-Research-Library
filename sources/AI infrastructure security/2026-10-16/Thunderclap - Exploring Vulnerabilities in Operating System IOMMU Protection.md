---
type: "source"
kind: "paper"
title: "Thunderclap: Exploring Vulnerabilities in Operating System IOMMU Protection via DMA from Untrustworthy Peripherals"
author: ["Markettos, A. Theodore","Rothwell, Colin","Gutstein, Brett F.","Pearce, Allison","Neumann, Peter G.","Moore, Simon W.","Watson, Robert N. M."]
issued: 2019
publisher: "Proceedings 2019 Network and Distributed System Security Symposium"
link: "https://dx.doi.org/10.14722/ndss.2019.23194"
doi: "10.14722/ndss.2019.23194"
accessed: "2026-10-16"
tier: 3
areas: ["AI infrastructure security","AI security and control"]
topics: ["Hardware attacks on model custody and confidential computing"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://www.ndss-symposium.org/wp-content/uploads/2019/02/ndss2019_05A-1_Markettos_paper.pdf"
---

# Thunderclap: Exploring Vulnerabilities in Operating System IOMMU Protection via DMA from Untrustworthy Peripherals

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://www.ndss-symposium.org/wp-content/uploads/2019/02/ndss2019_05A-1_Markettos_paper.pdf). Scope: Selected original PDF passages: title/byline, §IV definitions, §VII-A Linux spatial/temporal attacks, §IX-B address measurements, §IX-C recommendations, §XIII conclusion/funding; official NDSS record. No complete-paper audit.

## Who is behind it

Cambridge, Rice and SRI authors evaluate their platform; acknowledged support includes DARPA/AFRL, EPSRC, Arm and Google.

## Facts

- The paper defines "Per-device mappings" as separate device page tables, then demonstrates residual Linux page-sharing and mapping-lifetime attacks (§IV p. 5; §VII-A p. 9; original 2019 report). ^f1
- Address-utilization measurements used the "IOMMU disabled" on Windows 10 Enterprise 1703 and Ubuntu 16.04/kernel 4.14 (§IX-B p. 11; original 2019 measurements). ^f2

## Views

- Markettos et al. recommend minimal exposure, restrictive permissions and completed mapping revocation before reuse (§IX-C, p. 11); no calibrated confidence stated. ^v1

## Reading limits

OS survey tables and mitigation status not rechecked; historical results do not establish current vulnerability. No experiments reproduced.
