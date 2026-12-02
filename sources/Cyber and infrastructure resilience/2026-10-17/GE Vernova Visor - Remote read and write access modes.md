---
type: source
kind: webpage
title: "Visor"
author: ["GE Vernova"]
publisher: "GE Vernova"
link: "https://www.gevernova.com/electrification/equipment/automation-control/product-solutions/digital/visor"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial remote access and isolation boundaries"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Visor

**Provenance.** Official Electrification product page, retrieved with fetch-source; read the product description and configuration sections. Found by searching for explicit read-only remote-service architectures. Undated; access date is not an issue date.

**Who is behind it.** The equipment maker markets its own remote-service product. Capabilities and safeguards are vendor descriptions, without independent deployment or penetration-test evidence.

## Facts

- The read-only variant uses hardware and software restrictions for "monitoring only" (Available Configurations → Read Only). Original vendor specification, accessed 2026-10-17. ^f1
- Write-enabled installations permit "software modifications" and remote equipment operation as though the engineer were onsite (Write Enabled). Access requires "multiple levels of approval"; the approving roles are not named. Original specification, accessed 2026-10-17. ^f2
- The switchable variant defaults to read-only; a button action "by the Customer on site" enables writing, followed by the approval workflow (Switchable Read/Write). Original specification, accessed 2026-10-17. ^f3

## Views

- GE presents the configurations as ways to provide remote engineering and maintenance while controlling access. This is its security/product claim, with no measured residual risk. ^v1

## Summary

This page distinguishes telemetry access, full remote engineering and locally enabled writing. It is unusually explicit about a physical customer action. It does not show how many boxes are installed, identify the approval chain, specify timeouts or explain whether the local barrier can itself be reconfigured remotely.

## Key numbers

- Three offered configurations (Available Configurations); no connected-fleet count.

## Methods and limits

Product specification across Electrification applications, including marine versions; not proof that every GE gas plant, generator or substation uses Visor. Firmware and protection-setting permissions are not separately enumerated.
