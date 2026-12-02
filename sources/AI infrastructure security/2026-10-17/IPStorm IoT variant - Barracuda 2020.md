---
type: source
kind: post
title: "Threat Spotlight: New InterPlanetary Storm variant targeting IoT devices"
author: ["Turjeman, Erez"]
issued: 2020-10-01
publisher: "Barracuda Networks Blog"
link: "https://blog.barracuda.com/2020/10/01/threat-spotlight-new-interplanetary-storm-variant-iot"
accessed: 2026-10-17
tier: 3
areas: ["AI infrastructure security"]
topics: ["Residential proxy networks and measurement limits"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Threat Spotlight: New InterPlanetary Storm variant targeting IoT devices

**Provenance.** Original vendor analysis, found through contemporary IPStorm reports and Malpedia's bibliography. Read helper text including size estimate, persistence and protocol discussion. Current page shows updated September 3, 2026; HTML datePublished is September 30, 2020 at 18:30:20−07:00, i.e. October 1 UTC, consistent with the dated URL. This is a historical 2020 estimate, not a 2026 census.

**Who is behind it.** Erez Turjeman is described as a Barracuda Labs senior software engineer and security researcher. Original malware research from a security vendor, with product recommendations and no disclosed counting protocol or uncertainty interval.

## Facts

- Barracuda estimates "roughly 13,500 infected machines" in "84 different countries" (opening). As of the original 2020 analysis; **researcher estimate in machines**, distinct from the 23,000 proxies advertised in DOJ's 2023 announcement. Snapshot/unique-device measurement window is unspecified. ^f1
- Researchers first detected this variant in "late August" (Highlighted Threat; 2020 context); Windows malware discovery in May 2019 is credited to [Anomali’s researchers](https://www.anomali.com/blog/the-interplanetary-storm-new-malware-in-wild-using-interplanetary-file-systems-ipfs-p2p-network), whose original report was not read. ^f2
- The node ID is "generated once during initial infection" and reused after restart/update (Interplanetary Storm announced keys). Original reverse engineering; potential device-level identifier, without evidence of the exact deduplication used for f1. ^f3

## Views

- Barracuda said the botnet's end use was not yet clear, despite observed backdoors and proxy-related protocol handlers. Its proposed cryptomining/DDoS uses were possibilities; the later DOJ record establishes the paid proxy operation. ^v1
