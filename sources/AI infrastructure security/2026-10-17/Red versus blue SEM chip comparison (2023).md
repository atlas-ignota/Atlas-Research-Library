---
type: source
kind: paper
title: "Red Team vs. Blue Team: A Real-World Hardware Trojan Detection Case Study Across Four Modern CMOS Technology Generations"
author: ["Puschner, Endres", "Moos, Thorben", "Becker, Steffen", "Kison, Christian", "Moradi, Amir", "Paar, Christof"]
issued: 2023-05
publisher: "2023 IEEE Symposium on Security and Privacy (SP)"
link: "https://doi.org/10.1109/SP46215.2023.10179341"
doi: "10.1109/sp46215.2023.10179341"
accessed: 2026-10-17
license: "https://doi.org/10.15223/policy-009"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware supply-chain implants and component authentication"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Red Team vs. Blue Team: A Real-World Hardware Trojan Detection Case Study Across Four Modern CMOS Technology Generations

**Provenance.** Read complete [IEEE article HTML](https://www.computer.org/csdl/pds/api/csdl/proceedings/sp/2023/933600a763/1OXH6GmkyJi/full-content); reader visually checked Tables 1–2. [ePrint 2022/1720](https://eprint.iacr.org/2022/1720) is the same work. Bib's obsolete DOI suffix 00044 failed; canonical 10179341 verified.

**Who is behind it.** Academic hardware-security researchers at MPI/Bochum; controlled red/blue exercise.

## Facts
- Four planar-CMOS research chips: 90/65/40/28 nm. Reference layouts contained surrogate substitutions; no malicious chips were fabricated (§§3.1–3.2). Authors call them "Trojan surrogates" (§3.1). Original 2023 experiment. ^f1
- Filler search found 16/16 seeded changes among 37 candidates; functional search 21/24 among 517 candidates (§6): "All 16 true positives were included"; "21 of 24 true positives". As of 2023; original results. ^f2
- Three misses were 28-nm substitutions; relaxing thresholds would require approximately 78,800 candidates (§4.5). Quote: "78 800". Original analysis, not a second validated operating point. ^f3

## Views
- Authors argue SEM/reference comparison is feasible, with unresolved similar-cell discrimination. ^v1

## Summary
Destructive preparation and SEM comparison yielded 37/40 seeded deviations and 517 combined false positives: 21 filler plus 496 functional-cell false alarms.

## Key numbers
- Table 1: average cell areas 4.602/3.237/1.146/0.656 µm² (not minimum detectable implant sizes), and acquisition times in the same node order: 33h44m/22h38m/53h05m/35h52m.

## Methods and limits
- Individual standard-cell surrogates; node size is not implant size. No AI-server/GPU validation or nondestructive incoming inspection. Three missed changes defeat a universal detection claim.
