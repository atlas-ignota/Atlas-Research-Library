---
type: source
kind: paper
title: "Measuring what matters: Revisiting internet exposure of OT networks"
author: ["Yaben, Ricardo", "Anguita, Mathias", "Vasilomanolakis, Emmanouil"]
issued: 2026-08
publisher: "Computers & Security"
link: "http://dx.doi.org/10.1016/j.cose.2026.104911"
doi: "10.1016/j.cose.2026.104911"
accessed: 2026-10-12
license: "CC BY (published version, DTU record); bib/Crossref lists https://www.elsevier.com/tdm/userlicense/1.0/"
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

# Measuring What Matters: Revisiting Internet Exposure of OT Networks

**Provenance.** Author manuscript and primary indexed journal text; read scan/noise methods and results. On 2026-10-12 the full-text lane replaced the bibliographic fields with `bib` output (verified, not retracted; published version open access per `oa-url` https://doi.org/10.1016/j.cose.2026.104911). Crossref's licence entry is Elsevier's TDM user licence; the CC BY statement comes from the DTU record and was not re-checked.

**Who is behind it.** DTU researchers; Independent Research Fund Denmark grant 2035-00030B.

## Facts

- Campaign ran in "October 2025" for 24 hours (author manuscript §2, p. 2). Original measurement. ^f1
- Four-protocol scan found 19,183 parseable exposed IPv4 hosts,18,558 potentially vulnerable (§4.1, p. 10): "19,183 Exposed hosts". Original; before noise filtering. ^f2
- High-confidence classifiers flag 7% overall, up to 20% by protocol as "likely noise" (Abstract/Conclusion). Original; same campaign. ^f3

## Views

- Authors recommend noise-aware inventories; estimates depend on vantage/time, not universal correction factors (Conclusion). ^v1

## Summary

Open ports, parseable OT services, vulnerable endpoints and real industrial devices are separate populations. Honeypots, telescopes, tarpits and anomalous hosts distort counts. The method uses protocol responses and network context; it does not identify owners or measure notification outcomes.

## Key numbers

f2–f3; approximately 20% of IPv4 excluded by blocklist (§2.1).

## Methods and limits

One vantage and snapshot; conservative labels lack universal ground truth. Scope: Modbus, Fox, IEC-104, EtherNet/IP.

## Versions

[Author manuscript,April7,2026](https://www.ricardoyaben.com/assets/papers/cs-2025.pdf); [published metadata/OA route](https://orbit.dtu.dk/en/publications/measuring-what-matters-revisiting-internet-exposure-of-ot-network/). Same work; page references above follow manuscript.
