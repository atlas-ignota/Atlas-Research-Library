---
type: source
kind: webpage
title: "Security Bulletin: NVIDIA Container Toolkit - 11 February 2025"
author: ["NVIDIA"]
issued: 2025-02-11
publisher: "NVIDIA"
link: "https://nvidia.custhelp.com/app/answers/detail/a_id/5616"
report-number: "CVE-2025-23359"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["GPU container and managed-AI isolation failures"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Security Bulletin: NVIDIA Container Toolkit - 11 February 2025

**Provenance.** Read the complete vendor bulletin, including Notes and product/version table. Checked the [Toolkit v1.17.4 release](https://github.com/NVIDIA/nvidia-container-toolkit/releases/tag/v1.17.4), including datetime metadata. The page's last-updated label is February 19, 2025; its initial revision is February 11.

**Who is behind it.** NVIDIA is the affected toolkit and GPU Operator vendor. Its bulletin is primary authority for supported remediation and version scope; it is not an independent audit or incident investigation. Severity and potential impacts do not establish malicious exploitation. NVIDIA credits Wiz researchers, Trend Micro's Dre Cura and Lei Wang as separately reporting the vulnerability.

## Facts

- The vulnerability is a "Time-of-Check Time-of-Use (TOCTOU) vulnerability" involving a crafted image reaching the host filesystem (Details, CVE-2025-23359 row). Original vendor assessment as of February 11, 2025; Wiz identifies it as a bypass of the initial CVE-2024-0132 patch. ^f1
- The Security Updates table maps Toolkit Linux through 1.17.3 to "1.17.4" and GPU Operator Linux through 24.9.1 to "24.9.2" (respective rows, Updated Version). Original vendor guidance as of February 11, 2025; row/column alignment checked. ^f2
- "This vulnerability does not impact use cases where CDI is used." (Notes). Original vendor exemption as of February 11, 2025. ^f3
- The default changes so CUDA compatibility libraries in a container are no longer mounted into its default library path; NVIDIA warns: "Opting-in to the previous behavior will remove protection against this vulnerability and is not recommended." (Notes). Original configuration caveat as of February 11, 2025; the named flag is allow-cuda-compat-libs-from-container. ^f4
- Official v1.17.4 release metadata has datetime "2025-01-23T13:27:17Z" (GitHub release header). Its changes include "Disable mounting of compat libs from container by default" (What's Changed). Original release evidence checked October 19, 2026; this predates the February 11 bulletin and is not a provider-deployment date. ^f5

## Views

- NVIDIA acknowledges that changing the library-mount default can affect applications and supplies a different library-path workaround for users requiring CUDA forward compatibility (Notes). This is an explicit functionality/security tradeoff, without a measured rate of unsafe opt-in. ^v1

## Summary

The follow-on advisory documents another toolkit TOCTOU path and recommends Toolkit 1.17.4 or GPU Operator 24.9.2. Its most consequential operational detail is that the fix changes default behavior: container-provided CUDA compatibility libraries no longer enter the default library path. An administrator can restore the old behavior, but NVIDIA expressly says doing so removes the protection.

The January 23 official release metadata establishes package availability before the February 11 public security bulletin. This gap should not be treated as an exploit or compromise interval without additional evidence. The bulletin's High CVSS v3.1 8.3 score describes potential consequences; it does not establish attacks in the wild. It excludes CDI for this vulnerability, while the later NVIDIAScape advisory has different CDI conditions.

## Key numbers

- Toolkit ≤1.17.3 → 1.17.4; GPU Operator ≤24.9.1 → 24.9.2 (Security Updates).
- January 23, 2025 release metadata; February 11 initial bulletin; February 19 page-update label.

## Methods and limits

Vendor version/configuration guidance and release metadata. No patch-deployment telemetry, real-customer artifact access, or evidence of malicious exploitation. The administrator's feature configuration remains material after upgrading.
