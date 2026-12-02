---
type: source
kind: paper
title: "Ollama in the Wild: A Longitudinal Measurement of Exposed Ollama LLM Endpoints at Internet Scale"
author: ["Xu, Zuyao", "Li, Xiang", "Qiu, Yuqi", "Sun, Lu"]
issued: 2026-09-07
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.07115"
doi: "10.1145/3777912.3839823"
arxiv: "2609.07115"
accessed: 2026-10-13
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Stolen compute and exposed AI inference servers"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Ollama in the Wild: A Longitudinal Measurement of Exposed Ollama LLM Endpoints at Internet Scale

**Provenance.** Original longitudinal study; read methods, temporal results, validity and funding. Read arXiv v1; [ACM version](https://doi.org/10.1145/3777912.3839823) belongs to this work. Full text: Ollama in the Wild - A Longitudinal Measurement of Exposed Ollama LLM Endpoints at Internet Scale - Full text.

**Who is behind it.** Nankai University authors; supported by Chinese national/Tianjin science funding and a domain-name laboratory project. Measurement research rather than a commercial attack report.

## Facts

- Census totals "152,137" cumulative exposed IPs, but latest daily count was 16,059 (Table 2). February 14, 2025–February 13, 2026; original observations. ^f1
- "6,619 IPs" appeared on at least 180 observed days; median active days five, P90 92 (section 4.2). Same window; original IP persistence, not continuous inference. ^f2
- Daily churn averaged "775 new IPs" and 761 retired (section 4.3). Same window; original rate excluding missing/low-coverage transitions. ^f3

- Longest-lived IPs appeared on 358 of 362 observation days, with “continuous streaks reaching 141 days” (§4.2). February 2025–February 2026; original endpoint observations, not verified continuous computation or a single persistent owner. ^f4

## Views

- Xu and colleagues recommend provider-level notification and safer defaults (sections 8–9). Reasoning from concentration and recurrence; no intervention trial. ^v1

## Summary

Daily default-port IPv4 probing produced 362 observation days within a 365-day window. The mean daily population was 13,254, far below cumulative discovery. API inventory and version responses establish exposure, not generation throughput.

**Library interpretation.** This supplies the denominator missing from many headlines: historical exposure and simultaneously visible endpoints can differ by almost an order of magnitude. Active-day counts likewise differ from uninterrupted service duration. A discovered address can disappear, return or be reassigned; continuous unauthorized inference remains unmeasured. The paper is therefore especially useful for designing acquisition and replenishment tests, while unsuitable as a direct GPU-hour estimate.

Model inventories can help identify candidate backends but cannot establish hardware, capability under real workloads, or permission to run a different model. The persistent subset suggests a valuable follow-up sample rather than a guaranteed pool. Provider concentration offers a defensive research lead, but notification efficacy and removal of independent agent descendants need their own measured outcomes. None of these data justify treating every exposed IP as a frontier-capable GPU machine.

## Key numbers

- Mean 13,254 daily endpoints; 16,059 latest; 152,137 cumulative (section 4.1/Table 2; ^f1).
- Persistence and churn in ^f2–^f3.

## Methods and limits

Single vantage, IPv4/default port, inventory/version probes. Three missing and eleven low-coverage days; no inference or GPU benchmark.

## Persistence versus notification — 2026-10-13

Re-read §4.2 and Appendix A in [arXiv v1](https://arxiv.org/html/2609.07115v1). The far tail in ^f4 strengthens exposure-persistence evidence, while leaving unauthorized-workload and owner-notification response clocks unknown. Appendix A describes read-only inventory/version probing and ethical constraints; this is not an operator-notification intervention. IP presence can reflect reassignment or intermittent service. No post-warning removal time should be inferred from its active-day distribution.
