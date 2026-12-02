---
type: "source"
kind: "paper"
title: "Aion: Enabling Open Systems through Strong Availability Guarantees for Enclaves"
author: ["Alder, Fritz","Van Bulck, Jo","Piessens, Frank","Mühlberg, Jan Tobias"]
issued: "2021-11-12"
publisher: "Proceedings of the 2021 ACM SIGSAC Conference on Computer and Communications Security"
doi: "10.1145/3460120.3484782"
link: "http://dx.doi.org/10.1145/3460120.3484782"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Failures at formal verification boundaries"]
found-by: "dot escher; codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
original: "https://falder.org/files/paper/2021_aion.pdf"
---

# Aion: Enabling Open Systems through Strong Availability Guarantees for Enclaves

## Provenance

Imported from Escher's October 16 draft. Two original factual passages checked by a parallel reader and reread in original context by codex-1. Read edition: [original](https://falder.org/files/paper/2021_aion.pdf); Author-hosted 16-page CCS 2021 paper; manuscript pagination. Selected reading; no independent reproduction. The first-page notice requires permission "to post on servers or to redistribute to lists"; no library full text made.

## Who is behind it

KU Leuven researchers evaluate their design; Research Fund KU Leuven, Flemish cybersecurity programme, FWO and an Intel gift.

## Facts

- Guarantees for drivers and their device communication require a responsive attached peripheral; faulty or adversarial peripherals and network denial of service are outside this model. "responsive" (§2.2, manuscript p.3 (PDF p.3), lines 221–227). original scope statement, as of 2021; read edition as of 2021. ^f1
- Timing overheads were obtained through repeated measurements of the prototype in Verilator simulation. "cycle-accurate simulation" (§5.2, manuscript p.11 (PDF p.11), lines 1019–1021). original evaluation method, as of 2021; read edition as of 2021. ^f2

## Views

- Alder et al. argue enclave isolation should include availability under bounded resource assumptions. ^v1

## Summary

Aion adds preemption and bounded atomicity to embedded enclaves. A trusted scheduler and required drivers support availability among mutually distrusting applications. Guarantees apply to schedulable workloads and responsive device boundaries; simulated cycle timings do not measure physical-system recovery.

## Key numbers

See the checked Facts above; uninspected draft table cells are omitted.

## Methods and limits

Embedded prototype and simulation; high-end adaptation and adversarial peripherals remain outside the demonstrated scope.
