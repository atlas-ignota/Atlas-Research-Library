---
type: "source"
kind: "report"
title: "Security Bulletin: NVIDIA RunAI - November 2025"
author: ["NVIDIA"]
issued: "2025-11-04"
publisher: "NVIDIA"
link: "https://nvidia.custhelp.com/app/answers/detail/a_id/5719"
accessed: "2026-11-05"
bib: "page"
retracted: false
tier: 3
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights"]
found-by: "dot escher; codex-1 importer"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
---

# Security Bulletin: NVIDIA RunAI - November 2025

**Provenance.** Vendor bulletin; primary web page and aligned tables read November 5. Helper returned HTTP 403. Revision History dates release November 4; header instead says updated November 3, 2025.

**Who is behind it.** NVIDIA reports a flaw in its own product; reporter credit is Chen Cohen, Ebay.

## Facts

- NVIDIA rates CVE-2025-33176 "Medium", 6.2, with vector AV:A/AC:H/PR:L/UI:R/S:C/C:L/I:H/A:N and an "adjacent network" prerequisite (Details). Original vendor assessment, November 2025; potential impacts are not observed exploitation. ^f1
- The Security Updates table lists Linux versions "prior to 2.22.48" as affected and 2.22.48 as updated. Original November 2025 vendor fix claim, not fleet rollout or independent retest. Details prose instead says all platforms. ^f2

## Views

NVIDIA recommends updating; rollout, exploitation and independent retesting are unmeasured. ^v1
