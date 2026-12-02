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
title: "U.2 NVMe Cache Drive Replacement — NVIDIA DGX H100/H200 Service Manual"
author: ["NVIDIA"]
publisher: "NVIDIA Documentation"
link: "https://docs.nvidia.com/dgx/dgxh100-service-manual/u2-nvme-cache-replacement.html"
updated: "2026-09-13"
tier: 3
---

# NVIDIA DGX H100/H200: U.2 NVMe cache drive replacement

**Provenance.** Official service-manual page, read from fetched article. Page's September 13, 2026 date is a last-update date, not an independently supplied issuance date.

**Who is behind it.** NVIDIA's operational replacement instructions; authoritative for the published procedure but not a record of any customer's actual disposal.

## Facts

- Replacement overview ends with "Ship back the failed unit to NVIDIA Enterprise Support using the packaging provided" (overview, step 8). As of September 13, 2026 update; original vendor workflow. ^f1
- The page instructs backing up critical data before replacement and rebuilding the RAID afterward; its published replacement sequence contains no sanitization step (overview and procedure). Relevant exact phrase: "critical data". As of that update; original documentation observation, not a claim about every support agreement. ^f2

## Views

- No recovery probability or security-outcome assessment is offered. This source documents a return path, without demonstrating that a readable, unencrypted failed SSD was actually returned. ^v1
