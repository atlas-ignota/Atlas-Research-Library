---
type: source
kind: paper
title: "An Internet-wide view of ICS devices"
author: ["Mirian, Ariana", "Ma, Zane", "Adrian, David", "Tischer, Matthew", "Chuenchujit, Thasphon", "Yardley, Tim", "Berthier, Robin", "Mason, Joshua", "Durumeric, Zakir", "Halderman, J. Alex", "Bailey, Michael"]
issued: 2016-12
publisher: "2016 14th Annual Conference on Privacy, Security and Trust (PST)"
link: "http://dx.doi.org/10.1109/PST.2016.7906943"
doi: "10.1109/PST.2016.7906943"
accessed: 2026-10-12
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Exposed industrial devices and owner notification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# An Internet-Wide View of ICS Devices

**Provenance.** Primary measurement paper; read exposure, attribution and limitations. On 2026-10-12 the full-text lane replaced the bibliographic fields with `bib` output (verified, not retracted).

**Who is behind it.** Michigan/Illinois researchers; NSF and DOE support acknowledged.

## Facts

- December 2015–March 2016 scans found "more than 65 K" systems across five protocols (Introduction/§IV). Original. ^f1
- Some ownership was recoverable via "delegated WHOIS records"; Orange yielded 102 identifiable records (§IV, p. 3). Original; 2016. ^f2
- WHOIS abuse contacts allowed notification of "79%" of vulnerable hosts (§IV, p. 3). This measures network contact availability, not owners reached or fixes. Original. ^f3

## Views

- Authors regard absent fine-grained ownership data as a major barrier to knowing operators and controlled equipment (§IV). ^v1

## Summary

Protocol handshakes distinguish service responses from open ports. Provider-specific customer delegation occasionally identifies facilities despite ISP ASNs. It is an exception with no general owner-attribution success percentage. The notification experiment is separately reported in [[You've Got Vulnerability - Exploring Effective Vulnerability Notifications]].

## Key numbers

102 records and 65K systems are different units; f1–f2.

## Methods and limits

Five protocols/IPv4 only. Port 102 alone cannot distinguish S7, ICCP, IEC 61850; honeypots and scan-time differences remain.

## Versions

[Author PDF](https://zanema.com/papers/pst16_ics.pdf); [Illinois bibliography](https://iti.illinois.edu/credc/publications/internet-wide-view-ics-devices).
