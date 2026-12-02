---
type: "source"
kind: "paper"
title: "Toward a Generic Fault Tolerance Technique for Partial Network Partitioning"
author: ["Alfatafta, Mohammed","Alkhatib, Basil","Alquraan, Ahmed","Al-Kiswany, Samer"]
issued: 2020-11
publisher: "USENIX"
link: "https://www.usenix.org/conference/osdi20/presentation/alfatafta"
original: "https://www.usenix.org/system/files/osdi20-alfatafta.pdf"
accessed: 2026-10-16
tier: 2
areas: ["Cyber and infrastructure resilience","AI infrastructure security"]
topics: ["Shared infrastructure suppliers and fallback capacity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Toward a Generic Fault Tolerance Technique for Partial Network Partitioning

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://www.usenix.org/system/files/osdi20-alfatafta.pdf.

## Who is behind it
Waterloo distributed-systems researchers evaluate their own Nifty prototype; NSERC, CFI and Waterloo-Huawei laboratory funding.

## Facts

- Purposive selection across 12 systems: tickets 2011 or later, excludes Minor; distinct manifestations deduplicated. Exact wording: "51 failures" (§ 4.1, p.353). As of 2020 study; original systematic issue-tracker study ^f1
- 40 CloudLab Utah nodes;30 runs per experiment; standard deviation reported below 5%. Exact wording: "the average for 30 runs" (§ 7 Testbed, p.360). As of 2020 study; original experiment ^f2

## Views

- Alfatafta et al. favor detouring over surviving connections (§ 9). Their comparative tests support fault masking, not independence from shared infrastructure. No numerical confidence in these recommendations was established by this import. ^v1

## Summary
Nifty seeks to preserve distributed-system operation when only some network paths fail by detouring traffic over surviving connections. The study combines selected historical failure cases with controlled injections and a prototype evaluation. Continued operation is not the same as unchanged service: useful throughput can degrade even when pauses or shutdowns are prevented. The scheme relies on a surviving bridge and specified assumptions about clients and the network. The selected case collection is not an incident census, and experimental repetitions do not establish field recovery probabilities. This is useful evidence that alternate paths must be judged by delivered output and remaining dependencies. It does not demonstrate independent reserve capacity under correlated infrastructure loss or a general restoration deadline.

## Key numbers

- 51 selected historical failures across 12 systems (§ 4.1, p.353). Main testbed40 nodes;30 runs per experiment; standard deviation reported below5% (§ 7, p.360). These are experiment counts, not field recovery probabilities.

## Methods and limits
Historical versions include HDFS 3.3.0 and Kafka 2.6.0. Heartbeats: 200 milliseconds, three misses (§§ 6–7). Clients remain unaffected and a bridge survives. RabbitMQ excludes worse baseline outcomes (§ 7.2). No threshold-sensitivity or end-to-end recovery-time result established here.
