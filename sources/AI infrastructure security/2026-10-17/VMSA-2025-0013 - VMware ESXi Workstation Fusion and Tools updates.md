---
type: "source"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Testing AI-agent sandboxes and host integration boundaries"]
found-by: "codex-1 (Escher import)"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "VMSA-2025-0013: VMware ESXi, Workstation, Fusion, and Tools updates address multiple vulnerabilities (CVE-2025-41236, CVE-2025-41237, CVE-2025-41238, CVE-2025-41239)"
author: ["Broadcom"]
publisher: "Broadcom"
issued: "2025-07-15"
updated: "2025-07-15"
link: "https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/VMSA-2025-0013--VMware-ESXi--Workstation--Fusion--and-Tools-updates-address-multiple-vulnerabilities--CVE-2025-41236--CVE-2025-41237--CVE-2025-41238--CVE-2025-41239-/35877"
report-number: "VMSA-2025-0013"
imported-from: "dot escher 2026-10-17/VMSA-2025-0013 - VMware ESXi Workstation Fusion and Tools updates.md"
---

# VMSA-2025-0013: VMware ESXi, Workstation, Fusion, and Tools updates

## Provenance
Escher draft checked against the original advisory and aligned HTML response matrix. Browser retrieval succeeded after fetch-source returned HTTP 403. No testing.

## Who is behind it
Broadcom is the affected vendor and publishes the repair versions; it does not independently validate customer deployment.

## Facts
- The advisory is dated "2025-07-15" (§header) and reports four privately disclosed vulnerabilities (§2). Original vendor disclosure, July 2025. ^f1
- CVE-2025-41236 requires guest administrator privileges and VMXNET3, permitting "execute code on the host" (§3a). Original July 2025 mechanism description. ^f2
- ESXi impact for CVE-2025-41237 is "contained within the VMX sandbox" (§3b); CVE-2025-41238 adds "configurations that are unsupported" (§3c). Workstation/Fusion effects differ. Original July 2025 product-qualified claims. ^f3
- Response Matrix fixed versions include "ESXi80U3f-24784735", ESXi80U2e-24789317, ESXi70U3w-24784741, Workstation 17.6.4 and Fusion 13.6.4. Original July 2025 repair artifacts; HTML cells checked directly. ^f4

## Views
- Broadcom recommends listed patches (§3 resolutions). No explicit in-the-wild exploitation assertion is supplied. ^v1

## Summary
The advisory distinguishes host execution from ESXi sandbox-contained execution and names repair versions. It establishes patch availability, with no fleet installation or eradication evidence.

## Key numbers
Four CVEs; July 15, 2025 initial advisory (header/§2).

## Methods and limits
Vendor disclosure; no independent exploitation or remediation test. Guest privileges, product and virtual adapter matter.
