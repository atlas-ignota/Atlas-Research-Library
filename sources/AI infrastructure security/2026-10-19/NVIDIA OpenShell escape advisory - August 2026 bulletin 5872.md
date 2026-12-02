---
type: "source"
kind: "report"
title: "Security Bulletin: NVIDIA NemoClaw and OpenShell - August 2026"
author: ["NVIDIA"]
issued: "2026-08-25"
publisher: "NVIDIA Product Security"
link: "https://github.com/NVIDIA/product-security/blob/main/2026/5872/5872.md"
report-number: "5872"
tier: 2
accessed: "2026-10-19"
areas: ["AI infrastructure security"]
topics: ["MXC and OpenShell containment contracts"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# Security Bulletin: NVIDIA NemoClaw and OpenShell - August 2026

**Provenance.** Original NVIDIA bulletin read in its raw Markdown edition, found by following a Red Hat CVE entry to the vendor. Revision History gives initial release August 25, 2026. No DOI/arXiv identifier. The source lists distinct OpenShell and NemoClaw flaws; only relevant OpenShell findings are summarized here.

**Who is behind it.** Vendor PSIRT; original confirmation, affected-version table and external reporter credits, but not an independent technical exploit write-up. No proof of exploitation or fixed-build retest was supplied in the inspected bulletin.

## Facts

- CVE-2026-65093 is described as "an attacker could cause a sandbox escape"; CVSS 3.1 score 9.9 and CWE-427 appear in that same row (Details). Bulletin issued August 25, 2026; original vendor acknowledgement, not a demonstrated attack against September v0.1.2. ^f1
- CVE-2026-65083 concerns the "sandbox provisioning API" and an "incomplete list of disallowed inputs"; its row also gives 9.9 (Details). Same date; vendor-reported impact includes code execution and privilege escalation. ^f2
- CVE-2026-65092 is a "path traversal bypass of L7 REST network policy" (Details), score 8.5. Same date; vendor confirmation of a network-policy vulnerability, not evidence of a DPU/Sentry bypass. ^f3
- For 65093, 65083, 65092, 65091, 65086 and 65085 the Security Updates rows align OpenShell, "All platforms", "0 to 0.0.33" and "v0.0.34" (Affected Versions / Updated Version). Same date; raw Markdown table alignment directly checked. Descriptions sometimes say Linux while update rows say all platforms; retain this vendor scope inconsistency. These rows do not list v0.1.2 as affected. ^f4
- "These vulnerabilities were found externally" (Notes). Acknowledgements credit Leo Lin for 65093/65091/65092, yongzhi for 65083 and Reter AI Security Research for 65086/65085. Same date; original vendor credits, not independent publication of exploit details. ^f5

## Views

- NVIDIA recommends updating the GitHub repositories and evaluating installation-specific risk, since its assessment averages across diverse systems (Details; Security Updates). No residual-risk estimate or fleet-remediation evidence. ^v1

## Summary

The August bulletin is important contrary evidence to timeless sandbox assurances: NVIDIA acknowledged externally found escape, provisioning and request-policy flaws before the September platform launch. It also records malicious-gateway command injection, sandbox-exec injection and inference-proxy encoding weaknesses. Their attack conditions and impact types differ; they should not be combined into one tested chain.

For the relevant OpenShell entries, NVIDIA gives versions through 0.0.33 and updated v0.0.34. This is a historical fixed-version claim. It neither establishes a surviving v0.1.2 escape nor independently verifies that later installations contain the fixes. The bulletin's Linux descriptions versus all-platform update rows should remain visible until clarified. No Sentry vulnerability or stop-latency experiment appears here.

## Key numbers

- CVSS 9.9 for 65093 and 65083; 8.5 for 65092 (Details, f1–f3). Scores are vendor severity assessments, not measured attack probabilities.
- Affected 0–0.0.33, updated v0.0.34 (Security Updates, f4).

## Methods and limits

Vendor summary and table, with external discovery credits. No exploit reproduced; no incident count, customer rollout or independent retest read.
