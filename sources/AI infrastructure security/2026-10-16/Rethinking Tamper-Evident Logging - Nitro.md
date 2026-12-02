---
type: "source"
kind: "paper"
title: "Rethinking Tamper-Evident Logging: A High-Performance, Co-Designed Auditing System"
author: ["Zhao, Rui","Shoaib, Muhammad","Hoang, Viet Tung","Hassan, Wajih Ul"]
issued: 2025-11-19
publisher: "Proceedings of the 2025 ACM SIGSAC Conference on Computer and Communications Security"
link: "http://dx.doi.org/10.1145/3719027.3765024"
doi: "10.1145/3719027.3765024"
arxiv: "2509.03821"
accessed: 2026-10-16
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
---

# Rethinking Tamper-Evident Logging: A High-Performance, Co-Designed Auditing System

## Provenance

Original source reached through the Escher scout draft dated 2026-10-16. This importer checked the selected quoted claims against the source; reading scope: v2 HTML title/byline/license/date, §3.1 selected assumptions, §5 reduction, §6 setup/metrics, §6.2 Table 1 underlying HTML rows, §8 limits, acknowledgments. Read edition is arXiv v2 dated 2025-09-05. Frontmatter issued/publisher follow the later matching ACM DOI record; the publisher final was not separately read.

[Read edition](https://arxiv.org/html/2509.03821v2). Other versions/routes of this work: [arXiv](https://arxiv.org/abs/2509.03821v2); [arXiv](https://arxiv.org/html/2509.03821v2); [DOI / publisher](https://doi.org/10.1145/3719027.3765024); [arXiv](https://arxiv.org/abs/2509.03821); [publisher / author copy](https://dl.acm.org/doi/pdf/10.1145/3719027.3765024).

## Who is behind it

University of Virginia and Florida State researchers evaluate their own construction. NSF and Commonwealth Cyber Initiative funded the work.

## Facts

- Nitro-R reduces logs before XLog signing, so authentication applies to unique reduced entries. Exact wording: "only unique log entries" (§5). As of 2025; original source. ^f1
- The implementation selects 68 critical syscalls as monitoring targets. Exact wording: "68 critical syscalls" (§6Implementation). As of 2025; original source. ^f2
- Table 1’s Nitro row and rdwr column report 2.17 ± 0.12 percent log loss at 16 threads; the metric is a ratio of mean lost/total counts over 30 runs with a 90% interval. HTML row/cell alignment was checked. Exact wording: "2.17" (§6.2, Table 1, Nitro row / rdwr column). As of 2025; original source. ^f3

## Views

- Zhao et al.: Argue cryptographic protection must be co-designed with logging architecture; attribute performance gains to compact encoding, eBPF-aware padding, key management, and per-CPU MACs. Confidence not quantified. (§6.1 final paragraph and §6.2). ^v1

## Summary

Nitro co-designs cryptographic authentication with the audit pipeline, using compact encoding and per-CPU processing. Nitro-R additionally reduces logs before signing. The paper therefore reports authentication over reduced unique entries for that variant. Its implementation monitors a selected syscall set and evaluates event loss and overhead in controlled VMs. Table 1 still reports raw-log loss for Nitro under the rdwr workload. The source assumes pre-compromise signing and secret erasure, and explicitly acknowledges that an attacker can wipe stored logs.

## Key numbers

68 monitored syscalls (^f2); rdwr loss 2.17 ± 0.12 percent at 16 threads (^f3).

## Methods and limits

VMs on AMD EPYC 9654: each has 300 GB RAM, 200 GB SSD, 36 logical cores, Ubuntu 22.04 kernel 6.5; 30 repeats. §3.1 assumes sufficient time before root compromise for synchronous cryptographic processing. §8 explicitly says attackers can wipe logs on disk. Reduced logs are not raw-event completeness. Controlled benchmarks, not production trials. Selected passages read, not all appendices.
