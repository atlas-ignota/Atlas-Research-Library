---
type: "source"
kind: "post"
title: "Emotet Disruption and Outreach to Affected Users"
author: ["Sajo, Ken"]
issued: "2021-02-25"
publisher: "JPCERT/CC"
link: "https://blogs.jpcert.or.jp/en/2021/02/emotet-notice.html"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Court-authorized remote malware removal"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Emotet Disruption and Outreach to Affected Users

**Provenance.** Primary Japanese incident-response account, found searching April outcomes and notification. Read article including May 25, 2021 update; translation credited to Yukako Uchida. Original page date February 25, 2021.

**Who is behind it.** Japanese coordination center reporting its own outreach and analysis. Sajo works in threat analysis/response. Institution is outside the police operation, but infection observations were supplied by foreign partners from authorities' controlled servers; they are not independent endpoint scans.

## Facts

- **Different units across dates.** About 900 Japanese IP addresses contacted infrastructure January 27; after February 5 computer names became available, suggesting about 500 infected devices in February (section 3). Exact method anchor: "unique computer names". Original Japanese analysis, February 25, 2021. Do not infer 44% cleaned by comparing these different dates/units. ^f1
- **Observable post-deadline decline.** May 25 update says "only few infections have been observed since then" following the April 25 local-noon stop date (section 6). Original partner-data observation, May 25, 2021; no precise surviving/cleaned count or positive disk-removal verification. ^f2
- **Notice channel and latency.** IP records reached ICT-ISAC in mid-February and ISPs in late March; this route accounts for "about 90 percent" of affected Japanese IPs. JPCERT says it notified the remainder directly from late January (section 6). Original outreach account as of May 25, 2021; this is routing coverage, not owner receipt or cleanup completion. ^f3

## Views

- JPCERT recommends local EmoCheck/removal, password changes and investigation for other malware even after Emotet is removed (sections 4–5). Its reasoning is prior credential theft and secondary payloads; no quantified confidence. ^v1

## Summary

This account provides an unusually concrete picture of the work after an international takedown: overseas data arrives at a national response team, then goes through local institutions and providers to administrators. A large portion of Japanese addresses was handled through the joint government/ICT-ISAC/ISP route, with the remainder handled directly. The update records a material lag between distribution to ICT-ISAC and receipt by providers.

It also gives outcome evidence with an explicit observation boundary. The May update reports few remaining observed infections after the scheduled April stop, while the earlier section explains that records concern systems connecting to authorities' servers. That supports a decline in visible activity, not independent proof of deleted files or preserved unrelated services. Offline systems, lost observation or blocked contacts are alternative explanations for any particular missing beacon.

The article's January IP count and February computer-name estimate cannot be turned into a cleaned-machine fraction. Names are considered more reliable than changing public IPs, but the article does not supply a stable known-infected cohort matched to positive uninstall results. Likewise, the 90% figure measures the address population assigned to an outreach route. It should not be used as a removal reach figure or as proof that 90% of owners read a notice. Recovery recommendations still require local administrators to act and account for other malware and stolen credentials.

## Key numbers

- About 900 IPs January 27; about 500 name-based estimated devices in February (^f1).
- April 25, 2021, local noon stop date; qualitative low observed infection afterward (^f2).
- About 90% of affected Japanese IPs through ISP route, remainder direct; mid-February→late-March handoff lag (^f3).

## Methods and limits

Partner-supplied connection/computer-name data and JPCERT's own notification activity. No graph values inferred from images and no matched endpoint-clean cohort. No acknowledged-owner fraction or local scan-results dataset reported.
