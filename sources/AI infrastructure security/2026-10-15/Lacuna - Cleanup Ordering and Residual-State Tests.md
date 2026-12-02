---
type: source
kind: paper
title: "Eternal Sunshine of the Spotless Machine: Protecting Privacy with Ephemeral Channels"
author: ["Dunn, Alan M.", "Lee, Michael Z.", "Jana, Suman", "Kim, Sangman", "Silberstein, Mark", "Xu, Yuanzhong", "Shmatikov, Vitaly", "Witchel, Emmett"]
issued: "2012-10"
publisher: "USENIX Association"
link: "https://www.usenix.org/system/files/conference/osdi12/osdi12-final-100.pdf"
accessed: 2026-10-15
tier: 1
areas: ["AI infrastructure security", "AI security and control"]
topics: ["Verifying a threat is gone after eviction or eradication"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/Lacuna - Cleanup Ordering and Residual-State Tests.md"
---

# Eternal Sunshine of the Spotless Machine: Protecting Privacy with Ephemeral Channels

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: OSDI 2012, pp.61–75; manuscript read, claim-bearing publisher sections cross-checked.

The importer checked facts f1 and f2 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://www.usenix.org/system/files/conference/osdi12/osdi12-final-100.pdf).

## Who is behind it
UT Austin systems-security researchers evaluate their prototype; academic/publication incentives, not independent certification.

## Facts
Original work's own research, demonstration or operational account; not independently replicated here.

- Contract puts cleanup before "OS reports the process exited"; implementation waits for per-CPU stack clearing (§§3.2,6.4; pp.64,71). Source as of 2012-10. ^f1
- RAM scans found "no tokens" after sessions across display/audio/USB/network/swap; QEMU+PaX retained 8-byte markers (§6.1,p.70). Source as of 2012-10. ^f2
- With 2GB allocated, "worst case" Lacuna keyboard/mouse USB-passthrough signal-to-exit: 2.5±0.2s versus Linux 2.1±0.1s; ten trials explicit for Linux (§6.4,p.71). Source as of 2012-10. ^f3

## Views
Authors propose forensic deniability. Library inference: exit ordering is not externally authenticated erasure proof. ^v1

## Summary
Lacuna makes cleanup ordering part of the reported process-exit contract and evaluates known residual-memory channels. Negative marker scans support closing the examined leaks, while explicitly falling short of a proof of forensic deniability. The trusted running-system model and old hardware/software configurations are essential limits. Exit ordering also differs from externally authenticated evidence that all copies disappeared.

## Key numbers and locations
- 2 GB allocation: worst-case signal-to-exit 2.5±0.2 s versus Linux 2.1±0.1 s (§6.4, p.71; f 3). Residual-state experiments use 8-byte markers (§6.1; f 2).

## Methods and limits
Linux 3.0.0/QEMU 0.15.1, GTX 470-era hardware (§6). Scan counts unspecified; graphics comparator changes Nouveau/NVIDIA drivers. Negative scans do not prove universal absence. Threat model trusts the running system; post-session attack is not malicious-agent containment. Hidden peripheral state and off-host records excluded (§§3.3,6.1). Cleanup tasks run concurrently, not additively (§6.4).

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f1 and f2 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015
