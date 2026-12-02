---
type: "source"
kind: "paper"
title: "ShieldFS: A Self-healing, Ransomware-aware Filesystem"
author: ["Continella, Andrea","Guagnelli, Alessandro","Zingaro, Giovanni","De Pasquale, Giulio","Barenghi, Alessandro","Zanero, Stefano","Maggi, Federico"]
issued: "2016-12-05"
publisher: "Proceedings of the 32nd Annual Conference on Computer Security Applications"
link: "http://dx.doi.org/10.1145/2991079.2991110"
doi: "10.1145/2991079.2991110"
accessed: "2026-10-15"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
venue: "Proceedings of the 32nd Annual Computer Security Applications Conference (ACSAC '16)"
pages: "336–347"
reviewed-url: "https://trustial.org/publications/continella_shieldfs_2016/continella_shieldfs_2016.pdf"
---

# ShieldFS: A Self-healing, Ransomware-aware Filesystem

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Read author-hosted original’s §§4.3–6, 8–9; sampled context in §§1–4.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://trustial.org/publications/continella_shieldfs_2016/continella_shieldfs_2016.pdf>). Bibliographic helper date: 2016-12-05; the supplied draft used 2016. Reviewed edition: as identified in the draft.

Full-text restriction: The publication notice restricts server posting and redistribution, including "to redistribute to lists" (p.1), without permission or a fee. No full text made.

## Who is behind it
Politecnico researchers: implementation expertise, publication incentives.

## Facts
- Among 305 unseen samples run for 60 minutes, 298 were detected; authors report 97,256 compromised-file restorations. Seven misses retained originals, "allowing their recovery", not demonstrated automatic restoration (§5.3). As of 2026-10-15 reading; original source account. ^c2i1209-47-f1
- Three samples on three personal machines had affected files "correctly restored automatically". Separate classifier evaluation found "two cases" of false positives (§§5.1–5.2). As of 2026-10-15 reading; original source account. ^c2i1209-47-f2
- The 0.26× "average estimated overhead" used reconstructed five-user workloads. Microbenchmarks repeated 100 times measured 1.8–3.8× fresh-copy overhead on Windows 10 rotational storage (§5.4). As of 2026-10-15 reading; original source account. ^c2i1209-47-f3
- Maximum shadow storage was "14.73 GB" across five reported workloads at the selected retention setting, not a universal bound (§5.4, Table 7). As of 2026-10-15 reading; original source account. ^c2i1209-47-f4

## Methods and limits
Self-evaluation; 383-sample training, MD5 checks on 9,731 files. Per-sample recovery repetitions unspecified. Active kernel/drivers are trusted; retained-copy freshness bounds recovery (§§4.3–6).

## Views
Authors position short-term protection alongside backups (§8). File-integrity results support that bounded role, not demonstrated application/service recovery. ^c2i1209-47-v1

## Summary

ShieldFS combines filesystem monitoring, conservative file shadowing and detection to preserve ransomware targets. Evaluation reports high detection and successful file restoration, while missed detections still left retained originals available. The study usefully distinguishes automatic restoration from the possibility of later recovery and tests both user-derived workloads and microbenchmarks. It provides bounded file-level evidence under a trusted kernel, without demonstrating application consistency, service recovery or protection against a privileged attacker.

## Key numbers

- 298/305 novel samples detected after 60 min; 97,256 files restored (§5.3).
- 0.26× average estimated overhead; fresh-copy microbenchmark 1.8–3.8× (§5.4).
- Maximum measured shadow space 14.73 GB at T=3h (Table 7).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at §5.3 and §5.2. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

