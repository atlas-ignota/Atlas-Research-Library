---
type: "source"
kind: "paper"
title: "Slashing the disaggregation tax in heterogeneous data centers with FractOS"
author: ["Vilanova, Lluís","Maudlej, Lina","Bergman, Shai","Miemietz, Till","Hille, Matthias","Asmussen, Nils","Roitzsch, Michael","Härtig, Hermann","Silberstein, Mark"]
issued: "2022-03-28"
publisher: "Proceedings of the Seventeenth European Conference on Computer Systems"
link: "https://dx.doi.org/10.1145/3492321.3519569"
doi: "10.1145/3492321.3519569"
accessed: "2026-10-16"
license: "ACM personal/classroom-use permission; broader republication requires permission"
tier: 3
areas: ["AI infrastructure security","AI security and control"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://www.barkhauseninstitut.org/fileadmin/user_upload/Publikationen/2022/202204_Vilanova_EuroSys_FractOS.pdf"
---

# Slashing the disaggregation tax in heterogeneous data centers with FractOS

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://www.barkhauseninstitut.org/fileadmin/user_upload/Publikationen/2022/202204_Vilanova_EuroSys_FractOS.pdf). Scope: Selected original PDF passages: title/rights/byline; §§3.1–3.2 trust model; §3.6 cancellation; §4 limitations; §§9–10 conclusions/funding. No full-paper or artifact audit. Title metadata follows the identifier helper. The source restricts posting: "to post on servers" (First-page copyright notice, p.352). No full text made.

## Who is behind it

Imperial, Technion, Barkhausen and TU Dresden authors evaluate their design. Funding includes German/EU/Israeli public programs and an Intel donation (§10).

## Facts

- The TCB includes trusted "Controller instances", bootstrap/discovery and hosting hardware; Controllers run as Linux processes on CPUs or SmartNICs (§§3.1–3.2, pp. 355–356; original 2022 design). ^f1
- In-flight cancellation and explicit resource deallocation must be handled by "Processes themselves" (§3.6, p. 359; original 2022 design). ^f2

## Views

- Vilanova et al. advocate decentralized application/device interaction to reduce redundant networking (§9, p. 365); no calibrated confidence stated. ^v1

## Reading limits

Revocation timing figures, adversarial post-revocation behavior and workload termination were not checked or reproduced.
