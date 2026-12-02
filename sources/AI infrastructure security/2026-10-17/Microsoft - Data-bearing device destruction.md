---
type: source
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Auditing model-weight custody and retirement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "webpage"
title: "Data-bearing device destruction"
author: ["Microsoft"]
publisher: "Microsoft Learn, Service Assurance"
link: "https://learn.microsoft.com/en-us/compliance/assurance/assurance-data-bearing-device-destruction"
updated: "2025-09-29"
tier: 2
---

# Microsoft: data-bearing device destruction

**Provenance.** Official assurance article, updated September 29, 2025; read openly delivered article body despite a generic authorization banner. Found through cloud-media searches. Related qualification: [[Microsoft - Datacenter asset management]].

**Who is behind it.** Microsoft describes its own datacenter procedures. Its statement that devices are audited does not name an external firm or provide an audit report.

## Facts

- Listed data-bearing devices include HDDs, SSDs, IO accelerator cards, HSM cards, PCIe SSDs and NVDIMMs (Data destruction overview). Exact category: "IO Accelerator cards". Original provider scope, as of September 2025 update; this is not a claim that every GPU retains weights. ^f1
- Failed devices are "audited and destroyed within the datacenter campus" (overview). Original provider assertion; no independent auditor identity, device population or exception count supplied. ^f2
- Erasure/destruction records are kept; devices remain physically and logically tracked through disposal, with personnel maintaining "chain of custody" (Destroy). Original process claim, as of update. ^f3

## Views

- Microsoft presents clear, purge and destroy as appropriate methods according to device accessibility and classification, invoking NIST SP 800-88. This is a published operational approach, not an outsider recovery challenge. ^v1

## Summary

The article makes an explicit campus-destruction claim for failed data-bearing devices and describes recorded custody through final disposition. Its inclusion of nontraditional storage cards is useful for avoiding a hard-drive-only retirement inventory.

The publication does not show destruction records or attest to every model-weight copy. Its internal use of audited should not become a claim of independent forensic testing. The companion asset-management page explains vendor transport and classification-dependent onsite requirements, which constrain broader interpretations.

## Key numbers

- Updated September 29, 2025.
- No device count, failed-sanitization rate, disposal delay or exposed-record figure.

## Methods and limits

Provider assurance documentation. The current article cites SP 800-88 without demonstrating how each implementation maps to its latest revision. No Microsoft/Azure independent opinion was retrieved for this control in this run.
