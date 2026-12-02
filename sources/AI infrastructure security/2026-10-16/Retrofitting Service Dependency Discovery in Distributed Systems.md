---
type: "source"
kind: "paper"
title: "Retrofitting Service Dependency Discovery in Distributed Systems"
author: ["Landau, Diogo", "Blanken, Gijs", "Barbosa, Jorge", "Saurabh, Nishant"]
issued: 2025-10-17
publisher: "arXiv"
link: "http://arxiv.org/abs/2510.15490"
arxiv: "2510.15490"
bib: verified
license: "http://arxiv.org/licenses/nonexclusive-distrib/1.0/"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Rapid software dependency assessment and incident scoping"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Retrofitting Service Dependency Discovery in Distributed Systems

**Provenance.** Version 1 preprint, found through later eBPF discovery searches. Read the [actual arXiv HTML](https://arxiv.org/html/2510.15490v1) and corresponding PDF, focusing on §§III–VI; checked Table I's HTML row/column structure and the rendered timing figure. The bibliography helper for 2510.15490 failed with HTTP 503; date and byline come from the document. The system is still named XXXX in this edition. No peer-reviewed venue is established here.

**Who is behind it.** Utrecht University information/computing researchers and University of Porto/LIACC. Authors evaluate their own prototype against Caretta, Coroot and DeepFlow on three benchmark applications, not on a production enterprise. The arXiv perpetual non-exclusive license does not provide a general redistribution grant; no full text is reproduced.

## Facts

- Table I tests nine combinations: three applications × NAT-free, internal-NAT and external-NAT networking. The reference graph includes "all potential service relationships defined in the application architecture" (§VI-A). It is therefore stricter about unexercised architectural edges than a traffic-only reference. Original v1 experiment, October 2025. ^f1
- Table I's XXXX "precision" rows give 1.00 in all nine tests; recall is 1.00 for Social (21 services, 25 dependencies) and Online Boutique (12/16), and 0.71 for Media (29/34), each across all three network modes. Counts are the benchmark definitions in §VI-A; metrics checked in aligned HTML. Original experiment. ^f2
- For a potential edge without runtime traffic, "their relationship remains undiscovered" (§VI-A). Media discovery starts from text-service and misses disconnected cast/movie/plot components: "no packets are emitted" to them from a target process. Original explanation of the missing-edge result, not a dormant-path completeness guarantee. ^f3
- Figure 7's separate "time-to-completion" benchmark (§VI-C) spans approximately 2.4–9.6 seconds from bootstrap for individual/combined applications, up to 62 services and 75 architectural dependencies. Values are approximate visual readings of bars; the Table I observation duration is not specified and cannot be inferred from this figure. Original timing experiment. ^f4

## Views

- Landau and coauthors argue that inserting a process identifier in TCP options lets endpoint eBPF agents match dependencies across NAT without application-source instrumentation. Their reasoning is that the identifier survives address translation; their benchmark evidence concerns the tested Linux/TCP deployments (§§IV–VI). No confidence interval for general production coverage is given. ^v1

## Summary

The prototype propagates discovery from target processes across actual TCP communication. Endpoint probes associate sockets and processes, and custom packet metadata joins the two ends even when addresses are rewritten. This changes the observation mechanism substantially from early passive timing correlation and makes the comparison useful for modern containerized systems.

Its best results are conditional on agent placement, reachable target processes and workload. Architectural reference graphs expose a critical limitation: unexercised edges stay missing, and seed-based expansion can omit disconnected subgraphs even when other tools see them. The Media result is therefore relevant counterevidence to treating a fast stable graph as exhaustive.

## Key numbers

- XXXX: precision 100% in all nine cases, recall 100% for two benchmarks and 71% for Media (Table I; ^f2).
- Approximately 2.4–9.6 seconds in a separate timing test; not the stated observation window for Table I (^f4).
- NAT-free baseline recalls, Social/Media/Boutique: Caretta 1.00/0.79/1.00, Coroot 1.00/0.79/0.81, DeepFlow 0.52/0.53/1.00, all with precision 1.00. Caretta and DeepFlow recall falls to zero in both NAT modes (Table I).

## Methods and limits

Three AWS VMs, Ubuntu 24.04.2/Linux 6.11, Kubernetes 1.33 and Docker 28.1.1 (§VI). Linux/TCP agent access is assumed; this is not passive external-only discovery. No hostile host/telemetry, scheduled failover or production long-tail trial is reported. Figure 7 has no uncertainty bars or stated repetition count.

**Internal inconsistencies.** §VI-A prose says no tool fully recovers Social, while Table I reports 1.00 recall for several. It also calls Coroot's external-NAT Media/Boutique precision 0.13/0.27; those are its table F1 values, whereas table precision is 0.24/0.46. This note uses the table and flags the conflicts. A reported completion time must be read against the documented missing edges.
