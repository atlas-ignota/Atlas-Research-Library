---
type: source
kind: paper
title: "The Telegram ban: How censorship “made in Russia” faces a global Internet"
author: ["Ermoshina, Ksenia", "Musiani, Francesca"]
issued: 2021-04-21
publisher: "First Monday"
link: "https://doi.org/10.5210/fm.v26i5.11704"
doi: "10.5210/fm.v26i5.11704"
accessed: 2026-10-17
license: "CC BY-NC-SA 4.0"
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

# The Telegram ban: How censorship “made in Russia” faces a global Internet

**Provenance.** Read the journal PDF, especially methodology, “Collateral damage or fight against IT giants?”, resistance strategies and conclusion, following the April 2018 cloud-address blocking search. DOI verified with `bib`; the HTML article link returned a viewer shell, so the PDF is the archived edition.

**Who is behind it.** CNRS Centre for Internet and Society researchers studying infrastructure and Internet governance. Their 23 interviews include technical experts, small/medium ISPs, journalists and Internet-freedom activists; respondents were mostly critical of Roskomnadzor. They could not interview large operators such as Rostelecom or Dom.Ru. No population-representative availability study.

## Facts
- The original fieldwork comprises “23 in-depth interviews” (Methodology), plus participant observation, Telegram-channel analysis and controversy mapping, beginning in early 2018. Original qualitative evidence; paper completed in 2021. ^f1
- The authors describe Telegram using “IP hopping” (Collateral damage): temporary Amazon/Google hosting and address changes; they also describe domain fronting, embedded proxies and MTProto Proxy. As of the 2018–2020 dispute; mixes interviews and linked contemporary reports. This is not a captured trace of each provider transition. ^f2
- They report “Eighteen million IP addresses” blocked during the April 2018 escalation (Collateral damage), alongside disruption of Google services and Russian services. This is an address-list scale claim, not 18 million services or a share of Telegram users cut off. Their contemporary technical leads include [Usher2's blocklist graph](https://usher2.club/) and Roskomsvoboda; the graph's underlying historical data was not recovered here. ^f3
- Interviewee Leonid Evdokimov estimated “only 18 IP addresses” actually used by Telegram among three million blocked Amazon addresses (Collateral damage, interview note 28). Original interview testimony about his analysis; raw matching data and its observation interval are not supplied. ^f4
- The paper repeats ROCIT's “3,439” complaints by 25 April 2018, with 70% concerning Google and 17% Amazon (Collateral damage, notes 31–33); these are complaint-category shares, not network outage shares. It also reports interrupted YouTube, DoubleClick, Translate, push notifications and 53 Google subdomains. Original complaint records were not read. ^f5
- Some observed ISPs “simply refused to block” Telegram (Concerned publics), or simulated compliance and used filtering products to preserve other services. Original observations/interviews, 2018 onward; frequency across all Russian ISPs is unknown. ^f6

## Views
- Ermoshina and Musiani argue that Russian dependence on global hosting and resistance by users, engineers and some ISPs frustrated centralized control. They also warn that the episode could train the regulator to improve its tools. Qualitative interpretation, not a measured probability of successful future evasion. ^v1

## Summary
The article follows the Russian Telegram dispute as a conflict involving hosting providers, the regulator, ISPs, businesses and users. The court's April 2018 decision led to attempts to block Telegram's changing endpoints. Large cloud-address blocks reached unrelated services, provoking business complaints and further technical resistance. The authors' interviews and observations explain why implementation varied: smaller ISPs sometimes evaded or simulated compliance, while users adopted proxies and VPNs and Telegram developed its own circumvention mechanisms.

Its strongest contribution is evidence about actors and mechanisms, including interview testimony about overbroad address selection. Its address and complaint counts largely come from contemporary external records, rather than a new longitudinal reachability experiment. Telegram's audience doubling and 30-million-user figure elsewhere in the article come from Durov, not independent measurement. The article therefore does not establish a national fraction disconnected, uninterrupted service throughout the ban, or the precise outage duration of each collateral service.

## Key numbers
- 23 interviews: Methodology; not a sample of 23 independent national networks.
- 18 million addresses and 3,439 complaints: Collateral damage, with the attribution limits in Facts.

## Methods and limits
Qualitative fieldwork and documentary reconstruction; large ISPs absent and respondent selection favors critics. The 2020 lifting announcement is a different endpoint from network recovery. See [[Roskomnadzor lifts Telegram restrictions - Interfax June 2020]], [[Durov on Telegram cloud services and proxies - April 2018]] and the later measured TSPU studies.
