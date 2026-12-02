---
type: source
kind: report
title: "Active Cyber Defence: The Sixth Year"
author: ["National Cyber Security Centre"]
issued: 2023-07-06
publisher: "National Cyber Security Centre"
link: "https://www.ncsc.gov.uk/files/ACD6-full-report.pdf"
accessed: 2026-10-17
tier: 1
areas: ["AI security and control"]
topics: ["Malicious-site takedown latency and service coverage"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
license: "Open Government Licence v3.0 (NCSC text; excludes third-party material and logos)"
---

# Active Cyber Defence: The Sixth Year

**Provenance.** Read foreword, Takedown pp.4–10, SERS pp.11–12 and PDNS pp.21–26. Table 1 p.4 and Table 5 p.10 visually checked against rendered PDF pages; NCSC listing supplies publication date.

**Who is behind it.** NCSC evaluates its own services. Netcraft handles takedown discovery/removal; Nominet was the PDNS delivery partner in this report. Current PDNS supplier information is a different edition.

## Facts

- Calendar 2022 Table 1 records 1,800,000 campaigns and 2,400,000 URLs under "Total takedowns by campaign group and URLs" (p.4; rendered row/columns checked). Attacks are single URLs and attack groups collect a campaign’s URLs. Original service unit; lower than 2021’s 2.7 m/3.1 m, partly due to category reductions. ^f1
- UK-delegated-IP phishing: 77,471 attack URLs in 2022, median availability 7 h; in 2021: 113,457 and 10 h (Table 5, p.10; rendered rows/columns checked). Exact row label "Phishing URL". Original geographic/type cohort; not all campaigns. ^f2
- SERS reports were responsible for "over 72,000 malicious URLs across 40,000 scam campaigns" removed in 2022; the stated average removal time was "within 6 hours" (p.11). Most submitted malicious content was already discovered by Netcraft, limiting attribution to SERS. Original reported removals/average, not a median or all-service clock. ^f3
- PDNS protected "over 1,200 UK organisations" and added 228 accounts in 2022 (p.21). It prevents successful resolution of malicious domains; query blocks are repeated DNS events, not orders or one victim per event. Original service-coverage account. ^f4
- Flubot-infected devices can generate "in excess of 20,000 queries per day"; affected PDNS organisations fell from 25 in 2021 to 7 in 2022 (p.25). Original agency example explaining why DNS-query totals do not count distinct attacks. ^f5

## Views

- NCSC explicitly says it "cannot directly attribute this trend" in the UK share of global phishing to takedown action (p.10), despite considering the UK less attractive to scammers. This qualifies causal success language. ^v1

## Summary

The sixth annual report retains useful distinctions between campaigns, URLs, intake sources and filtering events. It counts 1.8 million campaign groups and 2.4 million URLs removed in 2022, down from 2021. The agency attributes much of the reduction to fewer extortion-mail-server and cryptocurrency-investment-scam takedowns; that explanation is not evidence of a uniform fall across attack types or proof that deterrence caused the change.

Its UK-hosted phishing cohort shows a narrower improvement: 77,471 URLs with seven-hour median availability, compared with 113,457 and ten hours in 2021. SERS-attributed removals are separately reported as over 72,000 URLs across 40,000 campaigns, with an average six-hour removal time. The report notes that many SERS submissions repeat attacks already found by the provider, so increased public reports need not generate proportional new removals.

PDNS data describe a complementary resolver service, covering over 1,200 organizations. The Flubot example illustrates the counting trap: one infected device can generate more than 20,000 queries a day. Query blocks therefore cannot be used as distinct threats, orders or victims protected. The report’s explicit warning that the UK phishing-share trend cannot be directly attributed to its intervention is especially useful for later strategy work.

## Key numbers

2022: 1.8 m groups/2.4 m URLs; UK-IP phishing 77,471 URLs/7 h median; SERS>72,000 URLs/40,000 campaigns/6 h average; PDNS>1,200 organisations (^f1–f 4).

## Methods and limits

Selected service telemetry; discovery-to-disappearance availability is not a statutory compliance deadline. Query events can repeat. Some previous-year category counts differ from the fifth report; preserve edition.
