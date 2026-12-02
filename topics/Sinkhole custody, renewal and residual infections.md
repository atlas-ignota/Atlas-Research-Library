---
type: topic
title: "Sinkhole custody, renewal and residual infections"
areas: ["AI infrastructure security","AI security and control"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Sinkhole custody, renewal and residual infections

**Scope.** Long-term custody of seized or pre-registered malicious domains and sinkhole infrastructure: holding/release rules, annual legal renewal, stale nameserver or cloud records, missed fallback channels, notification visibility and residual infected populations. Distinguish interrupting command traffic, delivering notices and verified cleanup. The parent retains institutional owners, staffing/funding and execution authority/speed. Neighbours: Malware cleanup tests and recurrence evidence; Durability and rebound after botnet takedowns; Verifying a threat is gone after eviction or eradication.

**Read this first.** This topic organizes existing library source notes. Their dates, editions, reading limits and attributed uncertainty apply; this organizer did not reopen the original publications or perform a new primary-source audit.

## Overview

- **Release and malicious reuse.** Alowaisheq and colleagues report 56.46% of historical seized domains released over six years, with malicious reuse confirmed in only two cases. Release is therefore a different endpoint from demonstrated malicious reuse. [Cracking f6–f8](../sources/AI%20infrastructure%20security/2026-10-12/Cracking%20the%20Wall%20of%20Confinement%20-%20Understanding%20and%20Analyzing%20Malicious%20Domain%20Take-downs.md)

- **Maintained legal custody.** Shadowserver's Avalanche follow-up reports annual domain blocks of 832,000, 840,000 and 854,000 and repeated renewal of legal authority. Its figures concern maintained custody across years, rather than one completed takedown. [Avalanche 1,2,3 f1/f3/f5](../sources/AI%20infrastructure%20security/2026-10-12/Avalanche%201%2C2%2C3%20(Shadowserver).md)

- **Residual infections.** Asghari, Ciere and van Eeten report nearly one million Conficker infections six years later, with a median annual decline of 37%. Sinkhole-observed residual infections and attacker loss of control remain distinct outcomes. [Post-Mortem f1/f4](../sources/AI%20infrastructure%20security/2026-10-12/Post-Mortem%20of%20a%20Zombie%20-%20Conficker%20Cleanup%20After%20Six%20Years.md)

## Facts

| Proposition | Evidence | Design, scope and status |
|---|---|---|
| Holding periods vary by operator. The average hold was about two years overall, three at Microsoft and about one at registrars. The .org registry "holds the domain until a further court order". Spamhaus took down 75% of its domains within 100 days. | [Cracking f4/f5](../sources/AI%20infrastructure%20security/2026-10-12/Cracking%20the%20Wall%20of%20Confinement%20-%20Understanding%20and%20Analyzing%20Malicious%20Domain%20Take-downs.md) | Passive-DNS and WHOIS observation of identifiable operators. WHOIS covers about 55% of delistings. |

| Proposition | Evidence | Design, scope and status |
|---|---|---|
| Custody lapses: <br>• 56.46% of domains seized over six years were released; 340 appear to have been re-registered, but malicious reuse was confirmed in only two cases. <br>• The Conficker Working Group's own nameserver domains expired on 26 February 2011 while sinkholing 212,000 domains; in July 2018, 29,677 seized .info domains still pointed at them. <br>• Stale cloud DNS let the authors take over a domain the FBI had seized; the FBI did not reply, and the registry fixed it months later. | [Cracking f6–f8](../sources/AI%20infrastructure%20security/2026-10-12/Cracking%20the%20Wall%20of%20Confinement%20-%20Understanding%20and%20Analyzing%20Malicious%20Domain%20Take-downs.md) | A 2019 NDSS measurement of historical domains. Being released is not the same as being reused maliciously. |

| Proposition | Evidence | Design, scope and status |
|---|---|---|
| Avalanche needed annual renewal. Domains blocked each year: 832,000 across 60 top-level domains (TLDs) in the first year; 840,000 in the second, after Andromeda was added; 854,000 in the third. That makes over 2.4 million over three years, across 78 TLDs. Law enforcement had to "go before the courts on an annual basis to refresh authority". | [Avalanche 1,2,3 f1/f3/f5](../sources/AI%20infrastructure%20security/2026-10-12/Avalanche%201%2C2%2C3%20(Shadowserver).md); DGA framework f4 and p. 3 | The operator's account and a joint registry/law-enforcement framework. The framework's own Avalanche source is a Europol news release. |

| Proposition | Evidence | Design, scope and status |
|---|---|---|
| A single miss re-exposes the network. A .ru domain that escaped the sinkhole came back on sale. Shadowserver bought it in August 2018 and logged over two million victim IP addresses trying to reach it. It was "temporarily lost Oct-Nov 2018 due to erroneous Russian abuse report". With Conficker, two domains missed in March 2009 let nearly a million machines upgrade to the variant with peer-to-peer updating. | [Avalanche 1,2,3 f3/f6](../sources/AI%20infrastructure%20security/2026-10-12/Avalanche%201%2C2%2C3%20(Shadowserver).md); [CWG f8](../sources/AI%20infrastructure%20security/2026-10-12/Conficker%20Working%20Group%20-%20Lessons%20Learned.md) | Operator and core-member accounts. IP contacts are not unique devices. The Conficker report variously says two or three domains were missed. |

| Proposition | Evidence | Design, scope and status |
|---|---|---|
| Sinkholers can collide and miss fallback channels. Microsoft's Zeus sinkholing began early and "interfered with an existing takedown". The 3322.org takedown almost certainly missed malicious domains. Partial takedowns fail when a backup channel generated by algorithm (a DGA) or a peer-to-peer channel remains. | [Hydras f2/f5/f6](../sources/AI%20infrastructure%20security/2026-10-12/Beheading%20Hydras%20-%20Performing%20Effective%20Botnet%20Takedowns.md) | A CCS 2013 study of three cases, using one ISP's commercial passive-DNS data over a 14-day window. It does not measure the peer-to-peer layer. |

| Proposition | Evidence | Design, scope and status |
|---|---|---|
| Containment succeeded but remediation failed. The CWG's "biggest success" was keeping the author from controlling the botnet. Its biggest failure was the inability to remediate: "at least five million" machines stayed infected. Six years later "nearly a million" were still infected, falling by a median of 37% a year. | [CWG v1/v2/f12](../sources/AI%20infrastructure%20security/2026-10-12/Conficker%20Working%20Group%20-%20Lessons%20Learned.md); [Post-Mortem f1/f4](../sources/AI%20infrastructure%20security/2026-10-12/Post-Mortem%20of%20a%20Zombie%20-%20Conficker%20Cleanup%20After%20Six%20Years.md) | A core-member retrospective (2010) and an observational study of sinkhole IP addresses with churn correction (2015). Different dates and methods. |

| Proposition | Evidence | Design, scope and status |
|---|---|---|
| Neutralized botnets are neglected. National anti-botnet centres showed no measurable effect on cleanup (p = 0.54). ISPs may have judged Conficker low-risk once it was neutralized, yet 15% of GameOver Zeus bots also carried Conficker. | [Post-Mortem f6/f7](../sources/AI%20infrastructure%20security/2026-10-12/Post-Mortem%20of%20a%20Zombie%20-%20Conficker%20Cleanup%20After%20Six%20Years.md) | Observational. Policies were not randomly assigned. |

| Proposition | Evidence | Design, scope and status |
|---|---|---|
| Takedown releases say outright that no cleaning happens. The Avalanche agencies wrote that the action "will NOT clean malware off any infected computers". In December 2018 about 1.6 million victim IP addresses a day were still hitting the sinkholes, and Shadowserver called Andromeda's decay curve "disappointingly slow". | [Europol/INTERPOL f6](../sources/AI%20infrastructure%20security/2026-10-12/Avalanche%20network%20dismantled%20in%20international%20cyber%20operation.md); [Avalanche 1,2,3 f7](../sources/AI%20infrastructure%20security/2026-10-12/Avalanche%201%2C2%2C3%20(Shadowserver).md) | Agency and operator accounts. |

| Proposition | Evidence | Design, scope and status |
|---|---|---|
| Custodians feed notification pipelines: <br>• Shadowserver's sinkhole data goes into daily free feeds to national CERTs and network owners. <br>• FKIE's system sent about five million provider warnings. <br>• In 2013 Microsoft updated infection data "approximately every 30 seconds" for 44 organizations in 38 countries. <br>• In 2025 Shadowserver reported Rhadamanthys infections to 201 national CSIRTs. | [Avalanche 2016 f6](../sources/AI%20infrastructure%20security/2026-10-12/Avalanche%20-%20Law%20Enforcement%20Take%20Down%20(Shadowserver).md); [Fraunhofer f3](../sources/AI%20infrastructure%20security/2026-10-12/Fraunhofer%20Annual%20Report%202019.md); [Boscovich f6](../sources/AI%20infrastructure%20security/2026-10-12/Written%20Testimony%20of%20Richard%20Domingues%20Boscovich%20-%20Taking%20Down%20Botnets%20(2014).md); Shadowserver 2025 full text | Notices delivered, not machines cleaned. No source measures what recipients did with them. |

### Cutting the channel versus cleaning the machines

- BSI's 2024 botnet report says its selected sample of approximately 300 threatening botnets cannot establish total infected-system counts. It observes only technically visible infections; sinkhole telemetry and provider notifications therefore do not constitute a national infection census or completed cleanup measure [BSI 2024 f3](../sources/AI%20security%20and%20control/2026-10-17/State%20of%20IT%20Security%20Germany%202024%20-%20sinkhole%20monitoring%20units.md).

## Views

| Who | Assessment and reasoning | Weight and limits |
|---|---|---|
| Fraunhofer; joint registry/public-safety framework | Fraunhofer favours continued sinkhole collaboration to stop Avalanche being reactivated. The framework's authors say annual legal renewal is "a perpetual obligation and burden", and that mitigation "may not be sustainable" without better methods. Sources: [Fraunhofer v1](../sources/AI%20infrastructure%20security/2026-10-12/Fraunhofer%20Annual%20Report%202019.md); [DGA framework v1](../sources/AI%20infrastructure%20security/2026-10-12/Framework%20on%20Domain%20Generating%20Algorithms%20(DGAs)%20Associated%20with%20Malware%20and%20Botnets.md). | Participants describing a concrete maintenance mechanism. No probability is given for reactivation. |
| Alowaisheq and colleagues; Nadji and colleagues | The first group recommends holding high-risk domains "indefinitely", releasing other domains only after their malicious traffic stops, and writing industry-wide rules. The second wants central coordination of "who is sinkholing what" and a formal dispute process. Sources: [Cracking v1–v3](../sources/AI%20infrastructure%20security/2026-10-12/Cracking%20the%20Wall%20of%20Confinement%20-%20Understanding%20and%20Analyzing%20Malicious%20Domain%20Take-downs.md); [Hydras v1](../sources/AI%20infrastructure%20security/2026-10-12/Beheading%20Hydras%20-%20Performing%20Effective%20Botnet%20Takedowns.md). | Empirical academic studies with limited coverage. Their 2013 and 2019 diagnoses predate the 2024 contract changes. |

## Contradictions

- **The Avalanche registry count is unresolved.** The DGA framework cites "over 40 top-level domain registries" and gives only a Europol release as its source. Shadowserver's 2016 post says the operation "impacted over 60 registries" and spanned over 60 TLDs. Its 2018 follow-up counts 60 TLDs in year one and 78 over three years. TLDs and registry organizations are different things, but that alone does not reconcile the two counts. Sources: [DGA framework f4](../sources/AI%20infrastructure%20security/2026-10-12/Framework%20on%20Domain%20Generating%20Algorithms%20(DGAs)%20Associated%20with%20Malware%20and%20Botnets.md); [Avalanche 2016 f2/f5](../sources/AI%20infrastructure%20security/2026-10-12/Avalanche%20-%20Law%20Enforcement%20Take%20Down%20(Shadowserver).md); [Avalanche 1,2,3 f1/f5](../sources/AI%20infrastructure%20security/2026-10-12/Avalanche%201%2C2%2C3%20(Shadowserver).md).
- **Funding figures differ in year and scope.** Kijewski's combined US/EU floor of about $5 million (2024) and the review's "approximately $6 million per year at a minimum" (2025) are not one audited time series. Within the review, the first section says costs are "around USD 6 million" while the closing appeal says "at a minimum". Sources: [Kijewski f2](../sources/AI%20infrastructure%20security/2026-10-12/Replicating%20Shadowserver%20on%20a%20similar%20scale%20would%20probably%20cost%20tens%20of%20millions%20of%20dollars.md); [Shadowserver f2](../sources/AI%20infrastructure%20security/2026-10-12/Shadowserver%202025%20-%20Highlights%20of%20the%20Year%20in%20Review.md).
- **Historical criticism has a date.** The 2019 paper found "no industry-wide regulation" of takedown procedures. That predates the 2024 gTLD DNS-abuse amendments, which still set no holding period, release procedure or fixed clock. Sources: [Cracking v1](../sources/AI%20infrastructure%20security/2026-10-12/Cracking%20the%20Wall%20of%20Confinement%20-%20Understanding%20and%20Analyzing%20Malicious%20Domain%20Take-downs.md); [ICANN advisory f1–f3](../sources/AI%20infrastructure%20security/2026-10-13/Advisory%20-%20Compliance%20With%20DNS%20Abuse%20Obligations%20in%20the%20Registrar%20Accreditation%20Agreement%20and%20the%20Registry%20Agreement.md).
- **Containment and cleanup can diverge without contradiction.** The CWG credited the loss of attacker control while calling remediation a failure. The later study's long-lived infections concern the second endpoint. Sources: [CWG v1/v2](../sources/AI%20infrastructure%20security/2026-10-12/Conficker%20Working%20Group%20-%20Lessons%20Learned.md); [Post-Mortem f1](../sources/AI%20infrastructure%20security/2026-10-12/Post-Mortem%20of%20a%20Zombie%20-%20Conficker%20Cleanup%20After%20Six%20Years.md).
- **Resolved: the domain study's totals.** The earlier gap (608,557 sinkholed plus 21,757 delisted = 630,314, against 625,692 total) is explained by 4,622 domains that were both sinkholed and delisted: 4,429 in Figure 5 region B and 193 in region D. So 625,692 is the count of unique domains, and the printed 96.55%/3.45% shares are taken of the summed 630,314. Source: [Cracking f2 and the 2026-10-15 check](../sources/AI%20infrastructure%20security/2026-10-12/Cracking%20the%20Wall%20of%20Confinement%20-%20Understanding%20and%20Analyzing%20Malicious%20Domain%20Take-downs.md).

## Key numbers

| Measure and period | Value | Source and qualification |
|---|---|---|
| Domain-custody study, 2019 | 625,692 unique seized domains; 63.81% of sinkholed domains taken pre-emptively; mean hold about two years; 56.46% released over six years; about 30k domains passed on through expired sinkholes | [Cracking f2–f7](../sources/AI%20infrastructure%20security/2026-10-12/Cracking%20the%20Wall%20of%20Confinement%20-%20Understanding%20and%20Analyzing%20Malicious%20Domain%20Take-downs.md). Historical sample of identifiable domains. |
| Avalanche domains blocked, 2016–2018 | 832k, 840k, 854k a year; over 2.4m in total across 78 TLDs; about 1.6m victim IP addresses a day in December 2018 | [Avalanche 1,2,3 f1/f3/f5/f7](../sources/AI%20infrastructure%20security/2026-10-12/Avalanche%201%2C2%2C3%20(Shadowserver).md). Operator account. |
| Conficker | 250 domains a day for variants A and B, then 50,000 a day; "at least five million" infected (2010); nearly 1m infected six years on; median decline 37% a year | [CWG f1/f6/f12](../sources/AI%20infrastructure%20security/2026-10-12/Conficker%20Working%20Group%20-%20Lessons%20Learned.md); [Post-Mortem f1/f4](../sources/AI%20infrastructure%20security/2026-10-12/Post-Mortem%20of%20a%20Zombie%20-%20Conficker%20Cleanup%20After%20Six%20Years.md). Different dates and methods. |

## Open questions

No directly matching existing Q-note was identified for this intake; the neighboring topics in Scope provide current routes.

## Gaps

The sources preserve their different designs, dated scopes and observation endpoints. They do not establish a pooled effectiveness rate or a demonstrated equivalent for frontier AI.

## Sources

- [Advisory: Compliance With DNS Abuse Obligations in the Registrar Accreditation Agreement and the Registry Agreement](../sources/AI%20infrastructure%20security/2026-10-13/Advisory%20-%20Compliance%20With%20DNS%20Abuse%20Obligations%20in%20the%20Registrar%20Accreditation%20Agreement%20and%20the%20Registry%20Agreement.md) · tier 1 · standard · undated
- [Conficker Working Group: Lessons Learned](../sources/AI%20infrastructure%20security/2026-10-12/Conficker%20Working%20Group%20-%20Lessons%20Learned.md) · tier 1 · report · 2011
- [Framework on Domain Generating Algorithms (DGAs) Associated with Malware and Botnets](../sources/AI%20infrastructure%20security/2026-10-12/Framework%20on%20Domain%20Generating%20Algorithms%20(DGAs)%20Associated%20with%20Malware%20and%20Botnets.md) · tier 1 · report · undated
- [Shadowserver 2025: Highlights of the Year in Review](../sources/AI%20infrastructure%20security/2026-10-12/Shadowserver%202025%20-%20Highlights%20of%20the%20Year%20in%20Review.md) · tier 1 · report · 2026
- [Beheading Hydras: Performing Effective Botnet Takedowns](../sources/AI%20infrastructure%20security/2026-10-12/Beheading%20Hydras%20-%20Performing%20Effective%20Botnet%20Takedowns.md) · tier 2 · paper · 2013
- [Cracking the Wall of Confinement: Understanding and Analyzing Malicious Domain Take-downs](../sources/AI%20infrastructure%20security/2026-10-12/Cracking%20the%20Wall%20of%20Confinement%20-%20Understanding%20and%20Analyzing%20Malicious%20Domain%20Take-downs.md) · tier 2 · paper · 2019
- [Die Lage der IT-Sicherheit in Deutschland 2024](../sources/AI%20security%20and%20control/2026-10-17/State%20of%20IT%20Security%20Germany%202024%20-%20sinkhole%20monitoring%20units.md) · tier 2 · report · 2024
- [Fraunhofer Annual Report 2019: Our future mission — research for sustainable value creation](../sources/AI%20infrastructure%20security/2026-10-12/Fraunhofer%20Annual%20Report%202019.md) · tier 2 · report · 2020
- [Piotr Kijewski: Replicating Shadowserver on a similar scale would probably cost tens of millions of dollars.](../sources/AI%20infrastructure%20security/2026-10-12/Replicating%20Shadowserver%20on%20a%20similar%20scale%20would%20probably%20cost%20tens%20of%20millions%20of%20dollars.md) · tier 2 · article · 2024
- [Post-Mortem of a Zombie: Conficker Cleanup After Six Years](../sources/AI%20infrastructure%20security/2026-10-12/Post-Mortem%20of%20a%20Zombie%20-%20Conficker%20Cleanup%20After%20Six%20Years.md) · tier 2 · paper · 2015
- ['Avalanche' network dismantled in international cyber operation](../sources/AI%20infrastructure%20security/2026-10-12/Avalanche%20network%20dismantled%20in%20international%20cyber%20operation.md) · tier 3 · webpage · 2016
- [Avalanche – Law Enforcement Take Down](../sources/AI%20infrastructure%20security/2026-10-12/Avalanche%20-%20Law%20Enforcement%20Take%20Down%20(Shadowserver).md) · tier 3 · post · 2016
- [Avalanche 1,2,3…](../sources/AI%20infrastructure%20security/2026-10-12/Avalanche%201%2C2%2C3%20(Shadowserver).md) · tier 3 · post · 2018
- [Written Testimony of Richard Domingues Boscovich, Assistant General Counsel, Digital Crimes Unit, Microsoft Corporation, Before the Senate Committee on the Judiciary Subcommittee on Crime and Terrorism: Taking Down Botnets: Public and Private Efforts to Disrupt and Dismantle Cybercriminal Networks](../sources/AI%20infrastructure%20security/2026-10-12/Written%20Testimony%20of%20Richard%20Domingues%20Boscovich%20-%20Taking%20Down%20Botnets%20(2014).md) · tier 3 · testimony · 2014
