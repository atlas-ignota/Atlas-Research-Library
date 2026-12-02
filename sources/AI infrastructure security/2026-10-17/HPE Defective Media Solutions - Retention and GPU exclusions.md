---
type: source
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Model-weight copies, hosting custody and inventory completeness"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Keep sensitive data safe: HPE Defective Media Solutions"
author: ["Hewlett Packard Enterprise"]
publisher: "Hewlett Packard Enterprise"
link: "https://www.hpe.com/psnow/doc/4aa1-8067enw"
report-number: "4AA1-8067ENW, Rev. 14"
copyright-year: 2026
tier: 2
---

# HPE Defective Media Solutions: retention and GPU exclusions

**Provenance.** Read the current four-page HPE brochure, Rev.14, copyright 2026, obtained from the document portal's PDF download. No separate issuance date printed. The revision and May 2025 eligibility boundary matter; no claim is made that earlier terms were identical.

**Who is behind it.** Hardware vendor marketing paid retention services. It is a primary source for offered terms and component scope, not independent evidence of a recovery incident.

## Facts

- Standard replacement terms require paying for the replacement if the failed part is not returned: "purchase the replenishment component" (p.2). As of this revision accessed October 17, 2026; original HPE account of its service model. ^f1
- DMR covers retention of defective drives, while CDMR lists memory, I/O/network cards, controllers, network devices, CPUs and system boards (p.3). The customer is responsible for "destroying and/or permanently removing the device from production". Original vendor terms; no destruction success rate supplied. ^f2
- Current CDMR excludes defective GPUs, superchips, GPU trays and baseboards with integrated GPUs: they "must be returned to HPE" (p.3). Customers purchasing CDMR "prior to May 1, 2025" are separately eligible to retain defective GPU cards (p.3). Original terms, with an explicit grandfather boundary. ^f3

## Views

- HPE argues failed parts may retain accessible sensitive information and retention helps maintain control (p.2). This supports a custody concern, without proving model weights survived power-off or shipment on a particular accelerator. ^v1

## Summary

The brochure offers a contractual way to keep failed data-bearing components instead of returning them with a standard replacement. Drive retention and broader component retention have distinct scope. Its current GPU exception is material: a service called comprehensive retention does not necessarily permit retaining accelerators. Earlier CDMR purchases have an express GPU-card exception.

The document supplies no experiment, incident, device population, exposure count or disposal-to-discovery interval. It does not establish whether a failed GPU's volatile memory persists, which components hold nonvolatile user material, or whether HPE's other support procedures sanitize them. Treat it as evidence about the return boundary and service eligibility.

## Key numbers

- CDMR GPU-card grandfather eligibility: purchase before May 1, 2025.
- No measured exposed-device or recovered-weight count.

## Methods and limits

Vendor solution brief, subject to change and detailed contract terms. Its component list may be amended; an actual system's purchased entitlement remains to be checked.
