---
type: source
kind: paper
title: "A Multi-Perspective Study of the Internet Shutdown in Iran"
author: ["Jahromi, Ali Sadeghi","Jaskolka, Jason"]
issued: 2026-04-30
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.00187"
arxiv: "2605.00187"
license: "arXiv non-exclusive distribution licence; not a general redistribution grant"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Internet shutdown execution and residual connectivity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# A Multi-Perspective Study of the Internet Shutdown in Iran

**Provenance.** Read arXiv v2 (2026-07-30), not the superseded April version; bibliographic helper verified identity. Found through searches for January 2026 measurements. Later March–May findings are separately dated below.

**Who is behind it.** Carleton University researchers. Public preprint, not established here as peer reviewed; original Censys analysis, RIPE RIS routing and five external probing sites. No funding statement found in the read paper.

## Facts
- For January 2026, visible hosts fell from approximately 935,000 to approximately 19,000 by January 24 (§4); the authors call it "0.02× baseline". Original scan analysis; not a user or traffic fraction. January 9–11 scans are absent, limiting onset resolution. ^f1
- 80–88% of allocated-prefix coverage remained announced during later shutdowns (§§1,6), while 2019 coverage fell from 85.1% to 54.7% (§6). Original RIPE RIS analysis; 2022 snapshots are outside curfew hours. Source wording: "80–88%". ^f2
- Across five sites in April 2026, 96.5–97.4% of tested prefixes yielded silence (§7.1); explicitly "not a measure of connectivity". One fixed address per prefix means absent hosts/firewalls can look like enforcement; these later results do not measure January completeness. ^f3
- March–April survivor analysis distinguishes TIC-routed infrastructure from foreign-hosted/anycast addresses geolocated to Iran (§5). ArvanCloud paths were approximately 98% foreign-routed; its apparent survival does not establish Iranian users remained connected. Original routing classification, not direct in-country access. Source wording: "foreign-routed". ^f4
- Post-recovery Censys counts rose approximately 3.6-fold; targeted tests found synthesized UDP/5353 replies, including network/broadcast addresses (§§4,7.2). Original experiment; apparent hosts can be artifacts. Source wording: "3.6×". ^f5

## Views
- Authors infer centralized enforcement from stable routing, cross-site silence and coordinated transitions. Their TCP probes cannot distinguish null routing from ACL/firewall drops (§7.1), narrowing stronger causal language elsewhere. ^v1

## Summary
The paper compares measurements that can each mislead alone: BGP presence can persist without packet delivery, scan counts retain stale hosts and later inflate through reply injection, and an Iranian geolocation can mask foreign hosting. The January scan series supplies broad collapse/recovery evidence, not a precise national restoration clock. Its January 25 scan recovery differs from IODA's January 27 probing rise; neither alone establishes full service restoration.

## Key numbers
- January scan baseline approximately 935,000; floor approximately 19,000 (f1).
- April silence rates use a different period and sampled target denominator (f3).

## Methods and limits
Daily Censys scans, up to 72-hour removal lag; public routing snapshots; five VPS sites. Paper's aggregate/time-change interpretation is stronger than any individual silent-prefix verdict. Table values were not used without checking alignment; numbers above come from prose. No satellite or domestic-NIN measurement. arXiv licence grants distribution to arXiv, not general republication; retain the linked preprint rather than reproducing it.
