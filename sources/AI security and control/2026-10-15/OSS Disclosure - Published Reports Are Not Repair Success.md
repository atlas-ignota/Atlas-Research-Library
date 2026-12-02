---
type: source
kind: paper
title: "Investigating Vulnerability Disclosures in Open-Source Software Using Bug Bounty Reports and Security Advisories"
author: ["Ayala, Jessy", "Tung, Yu-Jye", "Garcia, Joshua"]
issued: 2025-01-29
publisher: "arXiv"
link: "http://arxiv.org/abs/2501.17748"
original: "https://arxiv.org/html/2501.17748v1"
doi: "10.48550/arXiv.2501.17748"
arxiv: "2501.17748"
edition: "arXiv v1, 29 January 2025; latest listed version checked 15 October 2026"
accessed: 2026-10-15
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control"]
topics: ["AI vulnerability discovery, maintainer triage and deployed fixes"]
found-by: "dot escher"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2501.17748v1"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/OSS Disclosure - Published Reports Are Not Repair Success.md"
---

# Published reports are not repair success

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-b.json.

Original v1 HTML read; PDF text cross-checked. Figures/data unverified; bibliography helper unavailable.

## Who is behind it

UC Irvine OSS-security researchers (§6). Funding unstated; observational study, not vendor validation.

## Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.
Original measurements reported 2025-01-29:

- Sample: 3,798 reviewed advisories and 4,033 disclosed bounty reports; "only reviewed reports" enter the bounty dataset (§4.1; Table 1). ^f1

- Among CVE-bearing records, 1,995/3,420 advisories and 267/1,647 bounty reports fall "within a day" for turnaround (Table 3a). ^f2

- Researchers found 47 CVEs missing from NVD; 12 were added "as a result of our email" (§4.2). ^f3

## Views

Ayala et al. recommend publishing advisories regardless of CVE status and flagging stalled records (§5.1). ^v1

## Summary and methods limits

Analyst assessment: disclosure/review bottlenecks are measured, not report-acceptance probabilities. Endpoint-conditioned sampling excludes unresolved undisclosed reports. Advisory publish/review and bounty report/disclosure timestamps are different clocks (§§3.1–3.3). Metadata corrections and table/prose inconsistencies warrant caution. A published fix, database entry or alert does not establish downstream installation, effective repair or avoided exploitation.
