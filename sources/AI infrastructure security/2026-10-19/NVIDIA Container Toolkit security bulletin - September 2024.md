---
type: source
kind: webpage
title: "Security Bulletin: NVIDIA Container Toolkit - September 2024"
author: ["NVIDIA"]
issued: 2024-09-25
publisher: "NVIDIA"
link: "https://nvidia.custhelp.com/app/answers/detail/a_id/5582"
report-number: "CVE-2024-0132; CVE-2024-0133"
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

# Security Bulletin: NVIDIA Container Toolkit - September 2024

**Provenance.** Read the complete affected-vendor bulletin and checked its Security Updates table by product row and updated-version column. Initial date is the Revision History date. Also checked the [official Toolkit v1.16.2 release](https://github.com/NVIDIA/nvidia-container-toolkit/releases/tag/v1.16.2), including its HTML datetime metadata.

**Who is behind it.** NVIDIA is the affected toolkit and GPU Operator vendor. Its bulletin is primary authority for supported remediation and version scope; it is not an independent audit or incident investigation. Severity and potential impacts do not establish malicious exploitation.

## Facts

- NVIDIA describes a "Time-of-check Time-of-Use (TOCTOU) vulnerability" in Toolkit 1.16.1 or earlier, in default configuration (Details, CVE-2024-0132 row). Original vendor assessment as of September 25, 2024; the row states potential host filesystem access and further impacts, not observed customer theft. ^f1
- "This does not impact use cases where CDI is used." (same row). Original configuration-specific exemption for CVE-2024-0132 as of September 25, 2024. Do not carry it forward to the different July 2025 flaw. ^f2
- In Security Updates, Toolkit Linux through v1.16.1 maps to "v1.16.2"; GPU Operator Linux through 24.6.1 maps to "24.6.2" (respective rows, Updated Version). Original vendor fix guidance as of September 25, 2024, addressing both listed CVEs. Table alignment checked. ^f3
- The Revision History gives "25 September 2024" and "Initial release" for revision 1.0. Original bulletin date; [Wiz's initial account](https://www.wiz.io/blog/wiz-research-critical-nvidia-ai-vulnerability) instead dates shipping to September 26. ^f4
- The official Toolkit v1.16.2 release's HTML timestamp is "2024-09-25T11:44:35Z" (release header datetime); its text says "This release provides critical security updates and is recommended for all users." Original NVIDIA release metadata, checked October 19, 2026. Release availability is distinct from fleet deployment. ^f5

## Views

- NVIDIA recommends evaluating each installation because its base risk assessment averages over diverse systems (Details, paragraph after CVE rows). This supports configuration-specific prioritization rather than interpreting 9.0 CVSS as an exploitation frequency. ^v1

## Summary

The vendor confirms that default Toolkit library-mount handling can permit a malicious image to reach the host filesystem. CVE-2024-0132 has CVSS v3.1 9.0 and lists code execution, denial of service, privilege escalation, disclosure and tampering as possible results. Companion CVE-2024-0133 is a lower-severity empty-host-file creation issue; it must not be substituted for the escape.

For Linux, the initial updates are Toolkit 1.16.2 and GPU Operator 24.6.2. CDI users are excluded from this particular flaw. The official bulletin and GitHub release establish September 25 as an availability milestone, while Wiz reports September 26. Neither establishes when an individual AI provider deployed the fix. Later research showed an incomplete patch and a separate bypass CVE, so historical compliance with this bulletin alone is not proof of protection against the later flaw.

## Key numbers

- Toolkit ≤1.16.1 → 1.16.2; GPU Operator ≤24.6.1 → 24.6.2 (Security Updates).
- CVE-2024-0132: CVSS v3.1 9.0 (Details); initial bulletin September 25, 2024 (Revision History).

## Methods and limits

Vendor advisory and official release metadata, with table rows checked. Potential impact language; no malicious exploitation investigation, customer/model inventory or provider deployment timeline.
