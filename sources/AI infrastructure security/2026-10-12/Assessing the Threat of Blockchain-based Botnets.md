---
type: source
kind: paper
title: "Assessing the Threat of Blockchain-based Botnets"
author: ["Böck, Leon", "Alexopoulos, Nikolaos", "Saracoglu, Emine", "Mühlhäuser, Max", "Vasilomanolakis, Emmanouil"]
issued: 2019-11
publisher: "2019 APWG Symposium on Electronic Crime Research (eCrime)"
link: "http://dx.doi.org/10.1109/eCrime47957.2019.9037600"
doi: "10.1109/ecrime47957.2019.9037600"
license: "https://doi.org/10.15223/policy-029"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Durability and rebound after botnet takedowns"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Assessing the Threat of Blockchain-based Botnets

**Provenance.** Parallel reader read the [author PDF](https://www.alexopoulos.ch/files/eCrime2019.pdf); I checked [APWG's proceedings copy](https://docs.apwg.org/ecrimeresearch/2019/Nov14_NikolaosAlexopoulos.pdf). Conference year 2019; IEEE online date reported as March 19, 2020. `bib` (run 2026-10-12) gives the Crossref issue date, November 2019.

**Who is behind it.** TU Darmstadt/Aalborg researchers; Royal Bank of Canada, German BMBF and Hessen supported the work. Systematization and small experiments, not a takedown trial.

## Facts

- The Bitcoin analysis examined "3 815 944" OP_RETURN transactions; 319,784 could match a covert channel (§V-A, p. 7). Original historical analysis through 2018; compatible encrypted content is not evidence of malicious use. ^f1
- The review distinguishes a "rendezvous problem" from the command channel itself (§II, p. 2). Original taxonomy: a pointer can locate a removable external server. ^f2

## Views

- Böck and colleagues judge that blockchain "excels as a backup mechanism" and recommend endpoint detection/disinfection (Conclusion). Their upstream-cost concern does not imply cheap shared downstream pointers are infeasible. No empirically measured survival duration. ^v1
