---
type: "source"
kind: "post"
title: "The Netflix Simian Army"
author: ["Izrailevsky, Yury","Netflix"]
issued: "2011-07-19"
publisher: "Netflix TechBlog"
link: "https://netflixtechblog.com/the-netflix-simian-army-16e57fbab116"
accessed: "2026-10-17"
tier: 3
areas: ["AI security and control"]
topics: ["Incident-response exercises and verified corrective action"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# The Netflix Simian Army

**Provenance.** Read Netflix's original 2011 programme post through its Medium-hosted edition. The displayed signed byline names Yury Izrailevsky; some later bibliographies add Ariel Tseitlin, which this read edition does not verify.

**Who is behind it.** Netflix's Director of Cloud & Systems Infrastructure, describing his employer's work; includes recruiting language and aspirations.

## Facts

- Chaos Monkey "randomly disables our production instances" (paragraph introducing Monkey). Tests run during business hours with engineers monitoring. Original company account, as of July 2011. ^f1
- The tool family was partly prospective: "much remains an aspiration" (closing discussion). Latency injection and availability-zone loss are described alongside anomaly-detection tools, not all equivalent to shutting systems down. Original, July 2011. ^f2

## Views

- Izrailevsky argues frequent deliberate failures encourage automatic recovery and confidence in fault tolerance. The stated goal is continued customer service; no measured defect yield or subsequent outage comparison is supplied. ^v1
