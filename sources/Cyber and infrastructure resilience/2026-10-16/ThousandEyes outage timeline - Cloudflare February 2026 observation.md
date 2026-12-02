---
type: source
kind: webpage
title: "Internet Outages Timeline"
author: ["Cisco ThousandEyes"]
publisher: "Cisco ThousandEyes"
link: "https://www.thousandeyes.com/resources/internet-outages-timeline"
accessed: 2026-10-16
tier: 3
areas: ["Cyber and infrastructure resilience"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Internet Outages Timeline

**Provenance.** February 20, 2026 entry read from the original page’s embedded OutageTimeline JSON after helper/browser text omitted it; dynamic chronology, no publication date.

**Who is behind it.** Cisco’s monitoring vendor publishes observations and promotes its visibility platform. Internal Cloudflare causation is attributed to Cloudflare.

## Facts
- The entry’s observation caption states “a service outage affecting a subset of Cloudflare customers” and links a public measurement view (February 20 entry). As read 2026-10-16; original outside observation. ^f1
- Its description says “around 1 hour 40 minutes” (same entry); measurement population and recovery endpoint are unspecified. Same date; timeline duration claim, not fleet recovery. ^f2
- The cause is explicitly introduced with “Cloudflare reported”, linking the [provider review](https://blog.cloudflare.com/cloudflare-outage-february-20-2026/). Same date; repeated attribution, not independent root-cause verification. ^f3

## Views
- ThousandEyes recommends validating maintenance-task parameters before execution (Learning); reasoning from the incident, without an evaluation of repaired Cloudflare safeguards. ^v1
