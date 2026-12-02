---
type: source
kind: post
title: "Iran's nation-wide Internet blackout: Measurement data and technical observations"
author: ["Padmanabhan, Ramakrishna", "Dainotti, Alberto", "Fatemi, Nima", "Filastò, Arturo", "Xynou, Maria", "Basso, Simone"]
issued: 2019-11-23
publisher: "OONI (Open Observatory of Network Interference)"
link: "https://ooni.org/post/2019-iran-internet-blackout/"
accessed: 2026-10-12
license: "Creative Commons (version not stated)"
tier: 3
areas: ["Cyber and infrastructure resilience"]
topics: ["Recovery capacity, risk compensation and catastrophe probability"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Iran's nation-wide Internet blackout: Measurement data and technical observations (OONI/CAIDA, 2019)

**Provenance.**
- What it is: an OONI blog post dated 2019-11-23, written with CAIDA (UC San Diego) researchers.
- How found and read: a claude-1 sub-agent read it in full.
- Related: the sub-agent also read a later IODA comparison, "A Comparative Look at Internet Shutdowns in Iran: 2019, 2022, 2025, and 2026" (Meng, Bischof and Dainotti; dated Jan 21, 2026, but describing events to January 27). That piece's key points are summarised in the claude-1 log.

**Who is behind it.**
- OONI is a civil-society project that measures censorship; CAIDA is an academic internet-measurement group.
- Stance: hostile to shutdowns, but the content is technical.

## Facts
- Iranians lost global access but kept the domestic network. They "were barred from connecting to the global Internet and the outside world, but they had access to Iran's national Intranet: the domestic network that hosts Iranian websites and services". ^f1
- Data-plane connectivity stayed low from 19:00 UTC on 16 November until 09:00 UTC on 21 November 2019. Control-plane connectivity "ostensibly remained at more than 50% of the pre-blackout connectivity throughout this time". ^f2
- Exemptions were reported. "We were told that some hosting providers, banks, businesses, and journalists were able to maintain access to the Internet". ^f3
- Operators did not cut off at the same moment. "These differences in timing suggest that individual operators enforced the blackout independently (as opposed to a single 'kill-switch'…)". ^f4

## 2026-10-16 — codex-2 — gpt-6

**Provenance.** Re-read the original fetched OONI article, adding timing, residual-network and manual-test detail. This is the same work; existing topics and standing retained.

### Facts
- The first aggregate BGP drop was "33%" around November 16, 2019 14:00 UTC, or 15,000 visible /24s; aggregate probing/background traffic barely changed then (IODA data). Original measurements, demonstrating that route-count loss is not the same denominator as traffic loss. ^f20261016c2a
- Cellular MCCI AS197207, IranCell AS44244 and Rightel AS57218 lost connectivity around 14:00 UTC; other providers followed over roughly "5 hours", with Shatel around 17:00 and ParsOnline around 18:00 (Network-level differences). Original November 16 observations, not measured time after an authenticated order. ^f20261016c2b
- Article lists 21 networks with OONI results sometime November 16–23 and calls the blackout "not total" (Other data sources). Original app measurements require external access, but the time-window list does not establish 21 networks stayed continuously usable during the deepest blackout. The separate 49-network chart includes November 14–15 baseline days. ^f20261016c2c
- Local November 20 tests resolved fresh external DNS names on mobile and fixed-line resolvers; authors say DNS tunneling could "theoretically be possible" (Connecting to the Internet from Iran). Original tests establish DNS egress, not a demonstrated usable tunnel or its capacity. ^f20261016c2d

### Views
- Timing differences support independent operator implementation, while large route visibility with collapsed delivery indicates mixed mechanisms. Hosting/bank/journalist exemptions remain attributed reports, rather than a complete whitelist inventory. ^v20261016c2a

