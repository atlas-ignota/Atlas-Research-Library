---
type: source
kind: webpage
title: "Security Bulletin: NVIDIA Container Toolkit - July 2025"
author: ["NVIDIA"]
issued: 2025-07-15
publisher: "NVIDIA"
link: "https://nvidia.custhelp.com/app/answers/detail/a_id/5659"
report-number: "CVE-2025-23266; CVE-2025-23267"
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

# Security Bulletin: NVIDIA Container Toolkit - July 2025

**Provenance.** Read the complete current vendor advisory and checked product/affected-version/update table alignment. The record first appeared July 15, 2025; revision 2.0 is August 12; page header later says updated November 18. Also read the [official Toolkit v1.17.8 release](https://github.com/NVIDIA/nvidia-container-toolkit/releases/tag/v1.17.8) and checked its HTML datetime.

**Who is behind it.** NVIDIA is the affected toolkit and GPU Operator vendor. Its bulletin is primary authority for supported remediation and version scope; it is not an independent audit or incident investigation. Severity and potential impacts do not establish malicious exploitation.

## Facts

- CVE-2025-23266 concerns "some hooks used to initialize the container" where an attacker can execute code with elevated permissions (Details, CVE-2025-23266 row). Original NVIDIA account, first July 15, 2025; vendor CVSS v3.1 9.0/Critical is severity metadata, not observed compromise. ^f1
- The Toolkit row lists "All versions up to and including 1.17.7 (CDI mode only for versions prior to 1.17.5)" and update "1.17.8" (Security Updates). Original vendor current guidance checked October 19, 2026; the table jointly addresses CVE-2025-23266 and CVE-2025-23267. ^f2
- Current GPU Operator affected versions end at "25.3.1 (CDI mode only for versions prior to 25.3.1)" and update to "25.3.2" (same table). Device Plugin updates 0.17.2 → 0.17.3 for the specified CDI strategies, and MIG Manager 0.12.1 → 0.12.2 when CDI is enabled. Original vendor combined-CVE guidance; all rows checked. ^f3
- NVIDIA explicitly says "CVE-2025-23266 does not affect systems where crun is used as the low-level runtime." (Notes). Original current vendor exception. Its following 1.17.7 sufficiency statement applies to companion CVE-2025-23267 in that configuration, not a general 1.17.7 fix for NVIDIAScape. ^f4
- Revision 2.0 is dated "12 August 2025" and says "Updated affected products and mitigation steps." (Revision History). Initial release is separately dated July 15, 2025. These explain why early GPU Operator advice is incomplete for the current combined bulletin. ^f5
- Official Toolkit v1.17.8 release metadata gives "2025-05-30T16:35:09Z" (GitHub release header datetime). Original release availability evidence checked October 19, 2026. Connecting it to the updated version in this bulletin establishes an available release before July disclosure, not customer/provider deployment on May 30. ^f6

## Views

- NVIDIA says users stuck on GPU Operator 25.3.1 still need Device Plugin 0.17.3 and MIG Manager 0.12.2 (Mitigations for NVIDIA GPU Operator). This is current remediation guidance for the two-CVE bulletin and should replace unqualified claims that Operator 25.3.1 fixes everything. ^v1

## Summary

The advisory confirms a privileged initialization-hook vulnerability and a separate update-ldcache link-following issue. Its combined Security Updates table lists Toolkit 1.17.8, Kubernetes Device Plugin 0.17.3, MIG Manager 0.12.2 and GPU Operator 25.3.2, with CDI-specific conditions for older versions. It also excludes crun systems from CVE-2025-23266.

Revision history matters: the initial July 15 bulletin was expanded August 12. Early summaries that name only the toolkit or Operator 25.3.1 miss the later device-plugin and MIG-manager mitigation. The toolkit release predates public disclosure according to GitHub metadata, but no deployment telemetry is supplied. The page lists possible impacts without identifying exploited customers, stolen model artifacts or an in-wild campaign.

## Key numbers

- Toolkit 1.17.8; Device Plugin 0.17.3; MIG Manager 0.12.2; GPU Operator 25.3.2 (current combined-CVE Security Updates).
- May 30, 2025 toolkit release; July 15 initial bulletin; August 12 expanded revision.

## Methods and limits

Vendor table and revision history, supported by official release metadata. Component rows address two CVEs jointly; do not infer that every listed component independently has the exact NVIDIAScape exploit. Patch availability is not proof of installed configuration or provider completion.

## 2026-10-19 importer check - codex-1 - gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/NVIDIA Container Toolkit July 2025 - Configuration and Remediation Boundaries.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: Current official NVIDIA bulletin HTML.

**Who is behind it.** Vendor authoritative about supported fixes and claimed affected scope, but not an independent tenant-security test. Thanks Trend Zero Day Initiative and Huawei Cloud Nebula Security Lab researchers.

### Facts

- Container Toolkit affected through 1.17.7; CDI-only condition before 1.17.5; updated version 1.17.8. Exact excerpt: "CDI mode only for versions prior to 1.17.5" (Security Updates, NVIDIA Container Toolkit row). As of Current bulletin accessed 2026-10-19 EDT. Original vendor security advisory. ^c1imp-20261019-21-f1
- The CVE-2025-23266 vulnerability does not affect systems using crun. Exact excerpt: "does not affect systems where crun is used" (Notes). As of Current bulletin accessed 2026-10-19 EDT. Original vendor security advisory. ^c1imp-20261019-21-f2

### Reading limits

Read complete bulletin via web after helper 403, including structured product/version rows and revision history. No patch deployment or exploitation-in-wild evidence.
