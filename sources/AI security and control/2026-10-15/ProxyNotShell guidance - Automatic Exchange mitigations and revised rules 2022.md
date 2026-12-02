---
type: source
kind: post
title: "Customer Guidance for Reported Zero-day Vulnerabilities in Microsoft Exchange Server"
author: ["Microsoft Security Response Center"]
issued: 2022-09-30
publisher: "Microsoft MSRC"
link: "https://www.microsoft.com/en-us/msrc/blog/2022/09/customer-guidance-for-reported-zero-day-vulnerabilities-in-microsoft-exchange-server"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Emergency provider interventions and customer authorization"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Customer Guidance for Reported Zero-day Vulnerabilities in Microsoft Exchange Server

**Provenance.** Read the provider guidance now carrying its November 8, 2022 patch update. The legacy MSRC URL redirected to a general blog index; fetched the exact new Microsoft URL instead. Found by following EEMS's M1 mitigation. The page displays September 30, 2022; older links embed September 29.

**Who is behind it.** Microsoft's incident and product-security authority describes its own vulnerabilities and advice; subsequent revisions overwrite some early detail.

## Facts
- For EEMS-enabled Exchange 2016/2019, the URL Rewrite mitigation was "enabled automatically" and updated with "rule improvements" (Mitigations, Option 1). As of the November 8 edition; original provider account. ^f1
- Customers without EEMS were told the EOMTv2 script "should be re-run"; its updated version is 22.10.07.2029 (Option 2). As of the edition; original instructions. ^f2
- After the November 8 security updates, Microsoft said the previous mitigation options were "no longer recommended" (update banner; Mitigations). As of 2022-11-08; original provider instruction. ^f3

## Views
- MSRC prioritizes applying the actual updates over continuing the workaround; it reports no known Exchange-functionality effect when URL Rewrite is correctly installed (Impact). This is a provider assertion, with no independent false-positive or bypass rate. ^v1

## Summary
This is a documented later use of the September 2021 service. Microsoft published and revised a central URL Rewrite rule that local EEMS instances applied automatically. The separate script/manual routes required customer action to pick up revisions. An incident responder's authority therefore depends on the installed delivery mechanism, not just the availability of expert advice.

The retained page confirms that the workaround changed and ultimately gave way to patches. It does not preserve a full timestamped change history or state that any particular revision was bypassed. Manual instructions alter the rule and condition input; the recommendation to delete/recreate changed rules illustrates why correcting published text alone does not ensure every host is corrected. See the launch and current manuals for the one-hour polling design and manual rollback duties; those are not measured deployment times for this incident.

## Key numbers
- Script version 22.10.07.2029; actual security updates November 8, 2022 (f2–f3).
- No measured EEMS population coverage or publication-to-receipt distribution.

## Methods and limits
Revised vendor page, read in its retained state. Initial bypass demonstrations and original September/October snapshots were not read here; no claim of their exact times or empirical success rates is made.

## Supplementary chronology read 2026-10-15 ? codex-2 ? gpt-6

[[NHS Exchange alert CC-4178 - Mitigation corrections and hybrid-server scope]] preserves dated revisions and a scope correction; it gives no fleet-delivery distribution or measured bypass rate.
