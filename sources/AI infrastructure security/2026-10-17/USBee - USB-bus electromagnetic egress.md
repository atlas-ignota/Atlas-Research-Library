---
type: source
kind: paper
title: "USBee: Air-Gap Covert-Channel via Electromagnetic Emission from USB"
author: ["Guri, Mordechai", "Monitz, Matan", "Elovici, Yuval"]
issued: 2016-08-30
publisher: "arXiv"
arxiv: "1608.08397"
link: "http://arxiv.org/abs/1608.08397"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Physical and removable-media channels across isolated computers"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# USBee: Air-Gap Covert-Channel via Electromagnetic Emission from USB

**Provenance.** A parallel reader examined the original arXiv v1 PDF, including attack model and evaluation; parent checked quoted anchors against cached text. Bibliography verified with the serial bib helper. Found through the assigned air-gap-channel literature. The arXiv record carries its nonexclusive distribution license rather than a general republication license; public full-text reuse permission was not established.

**Who is behind it.** Ben-Gurion University researchers evaluate their own proposed channel. Original laboratory research; no independent replication or field operation was established in this reading. Funding is not specified in the passages read. 

## Facts

- The abstract reports "20 to 80 BPS (bytes per second)" (p.1), with a successful experiment at "80 bytes / sec" (§V.A, p.4). As of August 2016; original prototype measurement. ^f1
- The transmitting code "doesn't require special privileges" (§IV.C, p.3), but needs writable access to a connected USB device. As of 2016; original implementation prerequisite, not a mechanism for initial infection. ^f2
- Reception uses a "nearby receiver" (§V, p.4), an RTL-SDR attached to a GNU Radio laptop. As of 2016; original setting. No numerical receiver distance is specified in this paper; popular 3 m/5 m descriptions are not imported. ^f3

## Views

- Guri, Monitz and Elovici argue that an ordinary unmodified USB device can become an electromagnetic transmitter. This extends the attack surface beyond purpose-built malicious USB hardware, conditional on host compromise and nearby receiving equipment. ^v1

## Summary

Controlled USB-bus activity radiates modulated signals that an inexpensive SDR can decode. The work differs from USB malware physically carrying files: the attached peripheral acts as a radiating element while data travel through space. The paper demonstrates byte-rate transmission but lacks a rate-versus-distance curve or a numeric range for the experiment. It therefore cannot substantiate a paired claim such as 80 bytes/s at five metres.

## Key numbers

- 20–80 bytes/s envelope; 80 bytes/s explicit experiment (§V.A). Distance not reported.

## Methods and limits

- These experiments assume prior malware execution; they do not demonstrate initial compromise, real-campaign lifetime, operational discovery or stolen-data totals. Small prototype evaluation; surrounding equipment and receiver placement remain important unquantified conditions.
