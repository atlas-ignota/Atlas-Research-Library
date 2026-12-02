---
type: source
kind: article
title: "Building a C compiler with a team of parallel Claudes"
author: ["Carlini, Nicholas"]
issued: 2026-02-05
publisher: "Anthropic Engineering"
link: "https://www.anthropic.com/engineering/building-c-compiler"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Formal verification of AI infrastructure"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Building a C compiler with a team of parallel Claudes

**Provenance.** Primary experiment account and [repository](https://github.com/anthropics/claudes-c-compiler), found through agent-written compiler searches; read project design, results and limitations. No DOI/arXiv.

**Who is behind it.** Anthropic researcher evaluating his company’s coding models. Vendor capability demonstration; no independently audited correctness or production adoption.

## Facts

- Carlini states "This project was designed as a capability benchmark." (Stress testing the limits). Sixteen agents produced roughly 100,000 Rust lines and a compiler able to build bootable Linux 6.9 on x86, Arm and RISC-V. As of February 5, 2026; original experimental report. ^f1
- The implementation "calls out to GCC" for x86 16-bit boot code and requires external assembly/linking; generated-code quality remains limited (Results/limitations). As of publication; original scope disclosure. ^f2

## Views

- Carlini uses parallel agent development to probe autonomous coding capability rather than claiming a production-ready toolchain. Differential testing uses GCC as a reference. ^v1
