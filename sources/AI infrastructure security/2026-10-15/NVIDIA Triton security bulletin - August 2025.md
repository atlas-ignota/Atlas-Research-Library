---
type: source
kind: webpage
title: "Security Bulletin: NVIDIA Triton Inference Server - August 2025"
author: ["NVIDIA"]
issued: 2025-08-04
publisher: "NVIDIA"
link: "https://nvidia.custhelp.com/app/answers/detail/a_id/5687"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Security Bulletin: NVIDIA Triton Inference Server - August 2025

**Provenance.** Read the original bulletin, affected-version table and acknowledgments; followed the discovering researchers' link.

**Who is behind it.** Software vendor's authoritative vulnerability/patch record; potential impact language is not an incident investigation.

## Facts

- CVE-2025-23319 describes an "out-of-bounds write" in the Python backend with potential RCE and disclosure (Details). Original vendor assessment, August 4, 2025. ^f1
- The row covering -23319, -23320 and -23334 identifies "All versions prior to 25.07" as affected and 25.07 as updated (Security Updates). Original historical version scope, same date. ^f2
- NVIDIA says logging/shared-memory APIs should be protected for "authorized users" (Notes). Original secure-deployment advice, same date. ^f3

## Views

- NVIDIA recommends assessing configuration-specific risk; it does not assert that the affected versions caused a weight-theft incident. ^v1
