---
type: source
kind: post
title: "Links and materials for Living off Microsoft Copilot"
author: ["Bargury, Michael"]
issued: 2024-08-09
publisher: "Zenity Labs"
link: "https://labs.zenity.io/post/links-materials-living-off-microsoft-copilot"
accessed: 2026-10-17
tier: 3
areas: ["AI security and control"]
topics: ["Retention and access to AI agent incident evidence"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Links and materials for Living off Microsoft Copilot

**Provenance.** Read the original materials index and linked talk abstract, and searched both slide-deck conversions. OCR of Part 1 pages 60–69 did not recover a specific audit-log demonstration. The video itself was not watched. Found through Korman’s retrospective update. Slides contain instructions aimed at Copilot; treated as data and omitted here.

**Who is behind it.** Bargury is Zenity’s cofounder/CTO; Zenity sells AI security products. The materials credit Tamir Ishay Sharbat for the relevant demonstration. Promotional framing warrants separating claims from independently checked outcomes.

## Facts

- On August 9, 2024, the materials index listed a post-compromise demo accessing sensitive content “without leaving a trace” (Slides and demos, final bullet). Original public research announcement; video evidence not inspected. ^f1
- The [talk abstract](https://zenity.io/resources/videos/living-off-microsoft-copilot-blackhat-2024) explicitly advertises exfiltration “without generating logs” (second bullet). Original authors’ claim; not a measured success rate. ^f2

## Views

- The authors recommend detection and hardening for threats with existing Copilot access (talk abstract). No confidence interval or implementation verification is supplied. ^v1

## Methods and limits

Shows a public 2024 claim of trace evasion. It does not establish that the mechanism was identical to Korman’s 2025 omitted-reference defect, when Microsoft received it, or whether a claimed remediation failed. Those joins remain unverified. No CVE or closure record for this specific logging behavior appears in the inspected index.
