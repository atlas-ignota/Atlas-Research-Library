---
type: "source"
kind: "report"
title: "Channel Performance Considerations for Ethernet Circuits Applied to Teleprotection"
author: ["Fodero, Ken","McCannon, Walter","Anderson, Jay","Antonova, Galina","Benou, Marc","Beaumont, Phil","Blumschein, Jorg","Brown, Jeff","Cooke, Rolland","Dahlin, Tom","Flanagan, Thomas","Huntley, Christopher","Keating, Mike","Palmer, Craig","Pickett, Bruce","Reckerd, Dan","Shono, Takaya","Tran, Tuan","Ward, Solveig"]
issued: "2020"
publisher: "IEEE"
link: "https://resourcecenter.ieee-pes.org/publications/technical-reports/pes_tp_tr76_psrc_channel_062320"
doi: "10.17023/N342-0F17"
report-number: "IEEE PES-TR76; PSRC WG H32"
tier: 2
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid protection redundancy and common-cause dependencies"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Channel Performance Considerations for Ethernet Circuits Applied to Teleprotection

## Provenance
IEEE PSRC WG H32 engineering report, read from the [official committee PDF](https://www.pes-psrc.org/kb/report/054.pdf), including §§1–6 and Appendix A. Found through teleprotection/packet-network searches. DOI helper verified the title/year/publisher but omitted chair Ken Fodero; authors above follow the report's complete byline. The DOI's IEEE page and committee PDF are versions of the same work.

## Who is behind it
An IEEE protection/communications working group led by Ken Fodero and Walter McCannon. This is professional engineering guidance for agreement between protection and telecom engineers, not a mandatory NERC standard, an empirical fleet survey or a hostile-network test. Manufacturer affiliations/funding are not listed with the byline in the report read.

## Facts
- Multiplexing creates shared dependencies: a "single failure will impact multiple applications" (§4.1, p.2). Original report's architectural description, 2020, read 2026-10-17; its quoted availability objectives originate in Telcordia/IEC documents, not new measured availability. ^f1
- Current differential schemes synchronizing over their communication link are affected by directional delay asymmetry because remote and local measurements must align (§4.3, pp.4–5). Exact source phrase: "a time error occurs when delay asymmetry is present." Original engineering explanation, 2020; this is a false-comparison risk, not simply loss of the physical link. ^f2
- "The Ethernet network may have multiple paths pre-programmed." (§5.7, p.11). The report describes redundant relay/router connections and primary/backup paths, while §§5.2–5.5 discuss queues, priorities, jitter buffers and provisioning. Original architecture description, 2020; no attack or universally safe setting is demonstrated. ^f3

## Views
- H32 recommends performance monitoring after commissioning: "It is not enough to verify that the communications circuit meets requirements at commissioning, and then trust that all will remain well." (§4.5, p.5). Its reasoning is that network configuration, paths and load can alter performance. ^v1
- H32 recommends specifying worst-case end-to-end latency, asymmetry, failover and channel quality for every relevant path, with protection and communications engineers agreeing responsibility (§§4.2–5.7; Appendix A). The example matrix is explicitly guidance; not every relay/voltage class shares one acceptable delay. ^v2

## Summary
This report treats the communications channel as part of the protection system and covers pilot, transfer-trip and line-current-differential applications. TDM allocates dedicated resources; packet networks share resources, so normal load, queue scheduling, provisioning and topology affect timing. Carrying legacy synchronous interfaces through an Ethernet transport can be more demanding than using native Ethernet protection messages.

Three failure dimensions remain separate. A channel can disappear, remain available with excessive latency, or have unequal delays in its two directions. Latency lengthens fault clearance and can invalidate a stability assumption. Asymmetry can misalign differential measurements. Failover may improve service availability while briefly violating a relay's timing constraints or moving its two directions onto unequal routes. Thus a successful router recovery does not by itself prove successful protection recovery.

The report describes software-configured queues, priorities, jitter buffers and paths as engineering variables. It does not establish that an attacker can change an installed utility's configuration or that any particular malicious change causes a trip. It is useful for defining what to test once access and authority are known.

Appendix A provides a performance-agreement template for protection and telecom staff and suppliers. This is more concrete than a generic uptime promise: both primary and alternate channels need application-specific limits, monitoring and an agreed restoration response. The report's illustrative numerical matrix is not reproduced here because a generic target should not be mistaken for a binding requirement or a measured device tolerance.

## Key numbers
- No table values adopted as universal requirements; the report labels its Table 2 an example matrix (p.6). No observed field failure rate is reported.

## Methods and limits
Working-group synthesis referencing IEC/IEEE/Telcordia guidance. No new laboratory experiment or event dataset. Link loss alone does not establish whether the installed scheme fails to trip, falls back, or falsely trips; use the scheme-specific sources below.
