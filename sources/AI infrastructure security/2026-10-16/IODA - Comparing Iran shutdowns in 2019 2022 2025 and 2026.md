---
type: source
kind: post
title: "A Comparative Look at Internet Shutdowns in Iran: 2019, 2022, 2025, and 2026"
author: ["Meng, Amanda","Bischof, Zachary","Dainotti, Alberto"]
issued: 2026-01-21
publisher: "IODA, Georgia Tech"
link: "https://ioda.inetintel.cc.gatech.edu/reports/a-comparative-look-at-internet-shutdowns-in-iran-2019-2022-2026-and-2026/"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Internet shutdown execution and residual connectivity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# A Comparative Look at Internet Shutdowns in Iran: 2019, 2022, 2025, and 2026

**Provenance.** Original IODA technical comparison, found from the earlier lane log. Read the fetched article; HTML records modification on 2026-02-12, explaining discussion beyond its displayed January 21 date.

**Who is behind it.** Academic outage-measurement researchers operating IODA; technical evidence is original, while domestic access and privileged-SIM claims repeat civil-society reports.

## Facts
- IODA measures international connectivity, not domestic NIN access: "connectivity to the global Internet" (introduction). As of this 2026 revision; original monitoring scope. ^f1
- January 8 left "~3%" active-probing responsiveness; the authors explicitly allow artifacts or privileged connectivity (January 2026 section). This is responding infrastructure, not 3% of citizens or traffic. ^f2
- June 2025 left BGP "largely un-impacted" while international access fell (2025 section). Original routing observations; whitelisting explanation includes external reports. ^f3
- Recovery appeared briefly January 18, in telescope traffic January 24, and sharply in probing January 27; Google services recovered unevenly (January 2026). Original observations plus Google data. Source wording: "sharp recovery". ^f4

## Views
- IODA interprets the sequence as increasingly selective enforcement; infrastructure recovery alone does not establish restored user access. ^v1

## Summary
Contrasts 2019 mixed disconnections, 2022 mobile curfews, and later filtering with stable routes.

## Key numbers
- About 3% probing residual; not a traffic share (f2).

## Methods and limits
BGP, ICMP probing and unsolicited telescope traffic have different denominators. No private order timestamp or measured domestic-network coverage.
