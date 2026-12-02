---
type: "source"
kind: "paper"
title: "IvLeague: Side Channel-resistant Secure Architectures Using Isolated Domains of Dynamic Integrity Trees"
author: ["Chowdhuryy, Md Hafizul Islam","Yao, Fan"]
issued: 2024
publisher: "IEEE/ACM International Symposium on Microarchitecture"
link: "https://hafizul-islam.com/files/papers/ivleague.pdf"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-2 (Escher import)"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot escher 2026-10-16/IvLeague - Side Channel-resistant Secure Architectures.md"
---

# IvLeague: Side Channel-resistant Secure Architectures Using Isolated Domains of Dynamic Integrity Trees

## Provenance

Escher draft checked against original author PDF §§VIII–X; author publication listing confirms MICRO 2024. No identifier was established from these pages; bibliography uses page metadata.

## Who is behind it

Md Hafizul Islam Chowdhuryy and Fan Yao, University of Central Florida, evaluate their proposed mitigation for integrity-metadata side channels.

## Facts

- The design keeps "the roots of active TreeLings are kept on-chip" (§VIII, PDF p. 9; quoted clause is source-exact). Original 2024 design: a TreeLing belongs to a unique domain and shares no nodes with others. ^f1

- Pro improves weighted IPC "14% on average" and up to 19% (§X.A, PDF p. 11). Original 2024 simulation relative to a secure-memory global-tree/MIRAGE baseline. Basic loses 2.7–5.5% in small/medium workloads and 17.4% in large workloads; these are grouped averages, not one uniform range. ^f2

## Views

- The authors propose isolating integrity metadata per security domain to remove MetaLeak's implicit sharing channel while retaining dynamic memory allocation. The claim concerns that mechanism, not every side channel. ^v1

## Summary

IvLeague dynamically allocates separate integrity trees to security domains. Roots stay on-chip; an inverted mapping shortens paths for small domains, while hot-page tracking brings frequently used pages nearer roots. This addresses implicit metadata sharing identified by MetaLeak. In modeled workloads the Pro variant exceeds throughput of the global-tree comparison despite added isolation, while the Basic variant has overhead that grows with workload size.

The baseline already includes conventional secure-memory protection and cache randomization. It is insecure against the specific metadata channel, not an entirely unprotected system. Measurements come from full-system gem5 with eight cores, 32GB memory and sixteen workloads assembled from SPEC2017, PARSEC3 and GAP. Separate assumptions handle ordinary cache sharing and other channels. The results support a targeted architectural mitigation; they do not prove universal confidentiality or establish model-weight deletion and retirement.

## Key numbers

- Pro +14% average weighted IPC, up to +19%; Basic losses 2.7–5.5% small/medium and 17.4% large (§X.A).

## Methods and limits

Simulation; trusted processor; MIRAGE assumed separately; physical EM/power channels excluded. No deployed-hardware or model-extraction prevention trial.
