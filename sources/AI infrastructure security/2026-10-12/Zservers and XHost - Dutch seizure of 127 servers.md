---
type: "source"
kind: "article"
title: "Politie Amsterdam ontmantelt digitaal crimineel netwerk; 127 servers offline gehaald"
author: ["Politie Nederland"]
issued: "2025-02-13"
publisher: "Politie Nederland"
link: "https://www.politie.nl/nieuws/2025/februari/13/politie-amsterdam-ontmantelt-digitaal-crimineel-netwerk-127-servers-offline-gehaald.html"
accessed: "2026-10-12"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Legal authorities to take down a rogue AI deployment", "Bulletproof hosting and enforcement durability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Politie Amsterdam ontmantelt digitaal crimineel netwerk; 127 servers offline gehaald

**Provenance.** Original Dutch police account of the February 2025 operation, found through host-specific sanctions searches and read by the sanctions reader.

**Who is behind it.** Amsterdam cybercrime investigators and prosecutors reporting their own operation. The account supports immediate actions; its recommendations for stronger identity rules express an institutional policy preference.

## Facts

- "Bij de inval op 12 februari werden 127 servers offline gehaald en in beslag genomen." (opening paragraph). February 12, 2025; original police account of disconnection and physical seizure at Amsterdam premises. Hosted websites became inaccessible. ^f1
- "Naast de inbeslagname zijn er geen aanhoudingen verricht." (Het onderzoek naar ZServers/XHost). As of February 13, 2025; original report, following an investigation exceeding one year. ^f2

## Views

- Dutch police favor stronger identity checks on hosting intermediaries, reasoning that anonymity impedes attribution and intervention (investigation discussion). No measured estimate of the effect of such a rule is supplied. ^v1

## Summary

This action provides a concrete endpoint that sanctions announcements often lack: police physically obtained servers and the websites hosted on those machines became inaccessible. The reported scope is 127 servers in Amsterdam. The account does not establish that the entire international service, every reseller or every customer operation permanently disappeared.

The investigation lasted more than a year. That is an investigation clock, rather than the duration for which a particular abuse report was ignored. It should not be presented as a measured response time for all malicious workloads. Similarly, no arrests at the seizure date means the resource intervention and incapacitation of operators were separate outcomes.

The case shows that Russian-linked hosting businesses can depend on machines within a jurisdiction willing to act. Corporate nationality or a bulletproof brand does not identify where execution actually occurs. Location and ownership records should therefore be checked against the deployment's real equipment and upstream dependencies.

A rogue-model response exercise could use this case to distinguish immediate loss of accessible service from lasting loss of compute. The next observation would be whether clients resumed useful workloads on other hardware, how quickly, and under whose control. This police report does not supply that follow-up.

The source contains no verified GPU configuration. Ransomware tools, botnets and malware found on hosting servers establish the type of abusive use alleged, but they do not establish accelerator capacity or any hosted AI deployment.

## Key numbers

- 127 servers physically seized February 12, 2025 (^f1).
- More than one year of investigation; zero arrests at the action (^f2).
- A separate OFAC entry dates Zservers' establishment to February 25, 2011; incorporation alone does not establish fourteen years of continuous abuse.

## Methods and limits

Police account, not independent availability monitoring. Immediate server/web-service effects are reported; worldwide recovery, customer migration and continued inference were not measured.

## Related original actions

[US Treasury sanctions, February 11, 2025](https://home.treasury.gov/news/press-releases/sb0018); [UK sanctions](https://www.gov.uk/government/news/new-uk-sanctions-target-russian-cybercrime-network); [OFAC entity record](https://ofac.treasury.gov/recent-actions/20250211).
