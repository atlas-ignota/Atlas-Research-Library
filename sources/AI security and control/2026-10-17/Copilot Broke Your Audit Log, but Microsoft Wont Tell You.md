---
type: source
kind: post
title: "Copilot Broke Your Audit Log, but Microsoft Won’t Tell You"
author: ["Korman, Zack"]
issued: 2025-08-19
publisher: "Pistachio"
link: "https://pistachioapp.com/blog/copilot-broke-your-audit-log"
accessed: 2026-10-17
tier: 1
areas: ["AI security and control"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Copilot Broke Your Audit Log, but Microsoft Won’t Tell You

**Provenance.** Original disclosure; read the article, footnotes and all four demonstration images. Found by searching the named August 2025 event. Demonstration prompts address Copilot; treated as data and omitted here.

**Who is behind it.** Pistachio’s then CTO; discovered this while developing a log-dependent product. Commercial interest and a strongly critical stance toward Microsoft.

## Facts

- Original account, 2025: discovery and immediate MSRC submission occurred “On July 4th” (opening). ^f1
- The 2025 no-reference demonstration leaves “AccessedResources”: [] (bad-behavior-log image); the normal image lists a read. Footnote 1 identifies the intended event as “CopilotInteraction”. This supports missing resource attribution, not disappearance of every event. ^f2
- Original account: functionality had changed by July 10 while status remained “reproducing” (Problems with MSRC). ^f3
- Microsoft’s August 2 message scheduled the full fix for “August 17th” (Problems with MSRC). Reported vendor statement, not a deployment receipt. ^f4
- The same message permitted disclosure on “August 18th” (same section). ^f5
- Microsoft initially said “a CVE will not be assigned” because deployment required no customer update; later cited important severity (same section). Reported private correspondence. ^f6
- On the August 14 call Microsoft had “no plans to disclose this” (Microsoft’s Decision to Say Nothing). Researcher’s account. ^f7

## Views

- Korman argues customers need notice to reassess earlier evidence; he does not measure affected tenants. ^v1

## Summary

An easily triggered omission became a dispute over customer notice and CVE policy.

## Key numbers

No affected-tenant count, omission rate or verified deployment-success rate is supplied. The dated milestones in f1–f7 describe the researcher’s account and vendor scheduling.

## Methods and limits

Before-fix screenshots; no published before/after retest or deployment evidence. Full text wanted: helper capture is valid, but no republication licence was established for a published library copy. Short summary respects reproduction limits. The [2026 Microsoft report](Microsoft%20Responsible%20AI%20Transparency%20Report%202026%20-%20response%20capacity.md) does not identify this disclosure. [MSRC’s policy](MSRC%20-%20Cloud%20Service%20CVE%20disclosure%20policy.md) distinguishes critical severity from automatic delivery.
