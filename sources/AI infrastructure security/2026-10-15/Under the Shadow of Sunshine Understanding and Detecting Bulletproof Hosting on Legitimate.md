---
type: "source"
kind: "paper"
title: "Under the Shadow of Sunshine: Understanding and Detecting Bulletproof Hosting on Legitimate Service Provider Networks"
author: ["Alrwais, Sumayah","Liao, Xiaojing","Mi, Xianghang","Wang, Peng","Wang, Xiaofeng","Qian, Feng","Beyah, Raheem","McCoy, Damon"]
issued: "2017-05"
publisher: "2017 IEEE Symposium on Security and Privacy (SP)"
link: "http://dx.doi.org/10.1109/SP.2017.32"
doi: "10.1109/sp.2017.32"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Bulletproof hosting and enforcement durability"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Under the Shadow of Sunshine: Understanding and Detecting Bulletproof Hosting on Legitimate Service Provider Networks

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. Read original publisher PDF text, particularly §§III–VI and acknowledgments; screenshots failed. No datasets independently audited. Printed page references below.

**Who is behind it.** Indiana; King Saud; Georgia Tech; NYU. Indiana, King Saud, Georgia Tech and NYU researchers; NSF funding and Google gifts. Detector authors evaluate their own system.

## Facts

- In three purchases, researchers were moved between sub-allocations when their IP addresses were blacklisted . Source text: "when their IP addresses were blacklisted" (§V.B, printed p.819). source edition 2017-05; original documented statement; checked 2026-10-15. ^c2i-20261015-148-f1
- A partially processed set yielded 1.6M migrating TLD+3 labels; moving labels averaged three detected sub-allocations and 6.7 months' life . Source text: "partially processed set" (§V.C, printed p.819). source edition 2017-05; original documented statement; checked 2026-10-15. ^c2i-20261015-148-f2

## Views

- Alrwais et al. favor sub-allocation-level detection between individual-IP and whole-provider blocking (§I). Weight: empirically motivated enforcement-unit proposal, not demonstrated takedown effectiveness. ^c2i-20261015-148-v1

## Summary

Whois, passive DNS and reputation labels locate suspicious infrastructure. Labels can conflate deliberately malicious and poorly managed hosting; ground truth is incomplete and selected. Accurate Whois delegation is assumed. Detection takes months and fails against actively colluding providers (§§III, VI).

## Key numbers

- A partially processed set yielded 1.6M migrating TLD+3 labels; moving labels averaged three detected sub-allocations and 6.7 months' life . (§V.C, printed p.819).

## Methods and limits

Importer sampled two primary-source quoted fact blocks; full independent replication was not performed.

Sampled verification of two quoted facts; remaining assessment is imported dot analysis.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. f3's 25 processed Whois snapshots paragraph is under §V, Exploring the BPH Ecosystem (Landscape), printed p.816, not §IV.C.

## Versions and access

- https://conferences.computer.org/sp/pdfs/sp/2017/5533a805.pdf
