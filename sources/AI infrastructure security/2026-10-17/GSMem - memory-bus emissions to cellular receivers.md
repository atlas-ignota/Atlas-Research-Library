---
type: source
kind: paper
title: "GSMem: Data Exfiltration from Air-Gapped Computers over GSM Frequencies"
author: ["Guri, Mordechai","Kachlon, Assaf","Hasson, Ofer","Kedma, Gabi","Mirsky, Yisroel","Elovici, Yuval"]
issued: 2015
publisher: "USENIX Association — 24th USENIX Security Symposium"
link: "https://www.usenix.org/conference/usenixsecurity15/technical-sessions/presentation/guri"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Physical and removable-media channels across isolated computers"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
license: "USENIX Security 2015 proceedings: noncommercial reproduction for educational or research purposes"
---

# GSMem: Data Exfiltration from Air-Gapped Computers over GSM Frequencies

**Provenance.** Parallel reader examined the updated original proceedings PDF, pp.849–864; parent checked the publisher's page, byline and quote anchors. No DOI/arXiv identifier located. [Updated PDF](https://www.usenix.org/system/files/sec15-paper-guri-update_v2.pdf). Open access is stated; general republication permission was not established.

**Who is behind it.** Ben-Gurion University researchers evaluate their own proposed channel. Original laboratory research; no independent replication or field operation was established in this reading. Funding is not specified in the passages read. Mirsky and Elovici additionally list Telekom Innovation Laboratories.

## Facts

- The modified Motorola C123 receiver supports "1 to 2 bit/s" (§7.3, p.860); the abstract reports phone range "1 - 5.5 meters" (p.849). As of 2015; original laboratory results, not a rate guaranteed across that entire distance interval. ^f1
- A USRP B210 achieved "1000 bit/s" at "2.6m", with BER "approximately 0.087%" (§7.4, p.860). As of 2015; original dedicated-receiver result. ^f2
- A directional-antenna experiment reached "30 meters and beyond" (§7.4). As of 2015; original range result, not a demonstrated 1000 bit/s at 30 m. ^f3

## Views

- The authors argue that basic phones can be receivers even where cameras and Wi-Fi are restricted; the demonstrated phone requires altered baseband firmware. ^v1

## Summary

Unprivileged transmitting malware deliberately excites memory-bus radiation at cellular frequencies. Receiver engineering determines the achievable channel: a modified phone supports very low rates, while an SDR gives a substantially faster short-range link. Phone error measurements transmit 256-bit keys; these are test payloads, not observed theft. Office tests include other active computers.

## Key numbers

- Phone 1–2 bits/s; dedicated receiver 1000 bits/s at 2.6 m and about 0.087% BER (§§7.3–7.4).

## Methods and limits

- These experiments assume prior malware execution; they do not demonstrate initial compromise, real-campaign lifetime, operational discovery or stolen-data totals. Phone maximum range and fastest SDR throughput are separate measurements.
