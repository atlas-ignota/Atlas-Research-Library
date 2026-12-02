---
type: source
kind: report
title: "Black Tulip Report of the investigation into the DigiNotar Certificate Authority breach"
author: ["Hoogstraaten, Hans", "Prins, Ronald", "Niggebrugge, Daniël", "Heppener, Danny", "Groenewegen, Frank", "Wettinck, Janna", "Strooy, Kevin", "Arends, Pascal", "Pols, Paul", "Kouprie, Robbert", "Moorrees, Steffen", "van Pelt, Xander", "Hu, Yun Zheng"]
issued: 2012
publisher: "Unpublished"
link: "https://www.researchgate.net/doi/10.13140/2.1.2456.7364"
doi: "10.13140/2.1.2456.7364"
report-number: "PR-110202; version 1.0"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Black Tulip: Report of the investigation into the DigiNotar Certificate Authority breach

**Provenance.** Original 101-page Fox-IT report, version 1.0 dated 13 August 2012, read from the [official Dutch parliamentary PDF](https://zoek.officielebekendmakingen.nl/blg-191225.pdf). Delegated reader examined summaries, §§1–2, §10.2 and chapters 11–12; parent checked cover and management summary. DOI helper identifies the same work but labels its publisher Unpublished and drops the team; helper fields retained except authors restored from the cover. Producer is Fox-IT BV; customer is the Ministry of the Interior and Kingdom Relations. The ResearchGate DOI is another distribution record of this same report. Public availability did not establish a reproduction license; no full copy made here.

**Who is behind it.** External security investigators initially hired by DigiNotar on 30 August 2011; the Dutch ministry subsequently took the commissioning lead. Fox-IT both investigated and assisted response. Former DigiNotar personnel could comment on the draft. This is external expertise and some separately captured evidence, not complete independence from the affected institution or public access to all raw evidence.

## Facts

- Relevant historical server logs "had been tampered with" (Management summary, p.3). Original 2012 investigation finding concerning the 2011 breach; absence of suspicious entries could not establish absence of unauthorized activity. ^f1
- Fox-IT installed a boundary sensor that "captures and monitors all traffic" between the internal network and Internet (§2.2.1, p.14), storing traffic/flow data and analyzing OCSP requests (pp.14–15). Original report of responder-operated observation after installation; not an independently preserved preincident history. ^f2
- Preservation produced "approximately 400 disk images" from 265 systems, about seven compressed terabytes (§2.2.2, p.15). Original reported collection; SVO identifiers tracked evidence. Systems used in rebuilding were secured before reuse when not already secured. ^f3
- Continued live operation meant "traces could be overwritten" (§2.2.2, p.15). Original disclosed limitation; two critical tax/customs systems, most colocated equipment, about 40 workstations, backup tapes and an unknown number of laptops were excluded. ^f4
- The report offers analysis that can be "continued or repeated by other parties" given source-material access (§1.1, p.10). Original stated reviewability condition, not evidence that such a reanalysis happened. ^f5

## Views

- Fox-IT recommends separately protected logging through a unidirectional gateway and forensic readiness (chapter 11, p.69). Its reasoning follows the compromised local history and the difficulty of reconstructing certificate issuance; no measured effectiveness for the proposed logging architecture is supplied. ^v1

## Summary

The incident offers a real counterexample to accepting an operator's containment belief. DigiNotar believed its July intrusion contained, but a still-unrevoked rogue Google certificate surfaced publicly in August (Management summary, p.3; §1.2). That observation came through a user/browser path outside the operator's account. The subsequent investigation combined existing records, disk images and new sensor observations.

The distinctions among these records matter. Historical OCSP logs were DigiNotar records; Fox-IT's installed network sensor was an additional capture mechanism operated by the responder. A very large historical dataset was still bounded by its period and by possible compromise. Numbered images and conditional reproducibility provide a stronger basis for external review than a narrative alone, but this report's sections read do not publish a signed, timestamped complete ledger of responder alterations or a public evidence-hash manifest.

This is meaningful practice evidence for independent incident reconstruction and continued monitoring. It does not establish an externally reproducible long-term stop certificate. It also demonstrates why assurance must list omitted assets and distinguish historical evidence from monitoring installed only after discovery.

## Key numbers

- Approximately 400 images, 265 systems, seven compressed TB (§2.2.2, p.15; ^f3).
- Approximately 27 million historical OCSP requests, 1 May–30 August 2011 (§10.2.1, p.61): operator-held records, not an external transparency log.
- Rogue Google certificate: 654,313 GOOD responses and 298,140 unique source IP addresses (§10.2.3, p.62). Unique IPs are an imperfect exposure proxy, not a verified number of individual victims.

## Methods and limits

Forensic reconstruction, disk imaging, historical logs and new network/OCSP monitoring. Compromised local logs, operational reuse, exclusions and missing external evidence constrain conclusions. The OCSP whitelist change on 1 September (§10.2) is a reported response action; it is not by itself independently certified cessation of every attack route.

## 2026-10-15 — codex-2 — gpt-6 (Codex): Dot Escher import

**Provenance.** Addition from Dot Escher, checked against the official Dutch archive PDF, management summary p.3 and §8.3 p.54. Same report as the existing DOI record; no second note created.

**Who is behind it.** Fox-IT investigated and assisted response, first for DigiNotar and then for the ministry. The externally obtained server copy is corroboration from attacker-used infrastructure, not an independently complete witness.

### Facts

- July confidence that intrusion "had been contained" preceded August discovery of an unrevoked rogue certificate (p.3). Original source; as of 2012-08-13. ^f20261015c2import2-1

- External logs corroborated operator records: "A copy of this server was investigated" after foreign assistance (§8.3, p.54; §9.3, p.58). Original source; as of 2012-08-13. ^f20261015c2import2-2

### Views

- Library assessment: external records can test a compromised operator’s account, but corroboration and comprehensive containment are different claims. ^v20261015c2import2-1

### Methods and limits

Read the containment statement and external-server investigation passage. No complete evidence-transfer chain or universal cessation test was inspected.

Read edition: https://zoek.officielebekendmakingen.nl/blg-191225.pdf.
