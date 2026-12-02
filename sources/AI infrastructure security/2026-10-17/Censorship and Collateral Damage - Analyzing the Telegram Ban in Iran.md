---
type: source
kind: paper
title: "Censorship and Collateral Damage: Analyzing the Telegram Ban in Iran"
author: ["Kargar, Simin", "McManamen, Keith"]
issued: 2018
publisher: "Elsevier BV"
link: "https://doi.org/10.2139/ssrn.3244046"
doi: "10.2139/ssrn.3244046"
report-number: "Berkman Klein Research Publication 2018-4"
accessed: 2026-10-17
license: "CC BY 3.0 (Internet Monitor web edition)"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Internet shutdown execution and residual connectivity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Censorship and Collateral Damage: Analyzing the Telegram Ban in Iran

**Provenance.** Read the complete [Internet Monitor web edition](https://thenetmonitor.org/pages/censorship-and-collateral-damage-analyzing-the-telegram-ban-in-iran), dated 5 September 2018; found through searches for measured Iranian Telegram blocking. DOI verified: `bib` describes SSRN's Elsevier deposit; the work itself is a Berkman Klein Center/Internet Monitor research bulletin, not an Elsevier peer-reviewed finding. The same work's [Harvard publication page](https://cyber.harvard.edu/publication/2018/censorship-and-collateral-damage) links this edition.

**Who is behind it.** Kargar and McManamen combine policy analysis with Psiphon operational data. McManamen's role in the Psiphon account gives privileged measurement access and a stake in the tool's effectiveness. OONI supplied blocking data; channel views, public reactions and business damage have separate external sources. Anti-censorship stance; no representative survey of all Iranian Telegram users.

## Facts
- The report's OONI data show Telegram blocking beginning 30 April 2018 and a consistent cross-ISP pattern “by May 6” (The Telegram Ban Goes into Effect; Figure 2 covers 1 April–30 June). Occasional successful June tests suggest intermittent reachability. Repeats OONI measurements; this is not a 100%-of-users estimate. The judiciary order is described and linked, but its full original Persian text was not read here. ^f1
- “Eight million” Iranians used Psiphon on 1 May after the block began; another one million downloaded TelegramDR, a Telegram client using Psiphon's tunnel (Psiphon's Performance). Original provider statistics, not one million successful Telegram sessions or eight million otherwise disconnected users. ^f2
- By June, the report gives “3.5 million” daily Iranian Psiphon users versus 2.2 million before the ban, labeling the increase 60% (Psiphon's Performance). It does not disclose a full unique-user deduplication method. This measures one circumvention provider, not total Telegram retention. ^f3
- The network transferred an average “350 TB per day” over the preceding two months (Psiphon's Performance). Connection setup worsened: most still connected in under ten seconds, more took 1–3 minutes and some ISPs often took up to five minutes. Original Psiphon operating account; no share is supplied for each delay band, and the traffic includes uses beyond Telegram. ^f4
- “Starting May 14”, censors filtered TLS handshake profiles including Chrome's, initially disrupting Psiphon; Psiphon could fail over to other profiles (Psiphon's Performance). Browser and other-service disruption is reported from users and a [Center for Human Rights in Iran account](https://perma.cc/5Y56-UPLM), not a quantified error-rate experiment here. ^f5
- The report calls Telegram usage “down only by 30%” two months after the ban (Aftermath; Figure 17). **Its underlying measure is aggregate daily post views**, from University of Tehran Social Media Lab data, shared by Taha Yasseri on 4 July 2018; not users, messages or independently probed connections. Original lab series was not recovered; [existing archived post](https://perma.cc/FMS4-SZ3F). ^f6
- The earlier December 2017–January 2018 Telegram/Instagram episode drove a Psiphon peak of “14 million daily users” (Surge; Figure 11, 24 December–24 January). Original provider statistics for that separate temporary ban; do not assign this peak to April–May. ^f7

## Views
- Kargar and McManamen argue that resilient circumvention can force a choice between allowing traffic and broader interference with ordinary infrastructure. They judge the ban incomplete and costly, while warning that lower-bandwidth and less technically capable users may fare worse (Conclusion). Directional assessment, without a national fraction permanently excluded. ^v1

## Summary
The bulletin separates two Telegram bans: the abrupt temporary block during the winter protests and the anticipated April 2018 ban. In April, users were ready to seek circumvention, including VPNs and Telegram clients with embedded tunnels. The May response expanded from Telegram endpoints to protocols and infrastructure supporting circumvention. Psiphon's multiple transports and TLS profiles kept substantial traffic flowing, although connections could take longer and throughput fell. Reported collateral damage reached ordinary Chrome traffic, hosting-dependent businesses and other services.

The clearest original numbers are Psiphon's counts and traffic. They show substantial continuing circumvention but do not establish Telegram's national availability. The much repeated 30% decline is a different measurement: public-post views in an external research series. The bulletin supplies no representative user-loss denominator or final national outage endpoint. Its OONI evidence concerns network-specific connection tests; the judiciary's ambition to defeat VPN access is an order, not an achieved technical result.

## Key numbers
- 8 million Psiphon users on 1 May; 3.5 million daily in June versus 2.2 million baseline: Psiphon's Performance.
- 350 TB/day retained traffic and longer setup delays: same section.
- 30% decline in post views: Aftermath/Figure 17, separately attributed in f6.

## Methods and limits
Provider telemetry, OONI tests, Google Trends, app rankings and secondary reporting are different datasets. User-count deduplication and representative national coverage are not specified. Figure 17's caption identifies its unit, but the graph was not digitized. A reference dates the Mizan order 18 April although the narrative concerns 30 April; do not use that bibliographic date as a verified order date.
