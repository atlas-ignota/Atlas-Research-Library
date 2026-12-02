---
type: source
kind: paper
title: "Honeycomb: Secure and Efficient GPU Executions via Static Validation"
author: ["Mai, Haohui", "Zhao, Jiacheng", "Zheng, Hongren", "Zhao, Yiyang", "Liu, Zibin", "Gao, Mingyu", "Wang, Cong", "Cui, Huimin", "Feng, Xiaobing", "Kozyrakis, Christos"]
issued: "2023-07"
publisher: "USENIX Association"
venue: "17th USENIX Symposium on Operating Systems Design and Implementation (OSDI 23)"
pages: "155–172"
link: "https://www.usenix.org/system/files/osdi23-mai.pdf"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control", "AI infrastructure security"]
topics: ["Formal verification of cloud isolation and control components"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/Honeycomb - Static Validation and GPU Trust Boundaries.md"
---

# Honeycomb: Secure and Efficient GPU Executions via Static Validation

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: Read publisher-final main text and table text; code uninspected.

The importer checked facts f3 and f4 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://www.usenix.org/system/files/osdi23-mai.pdf).

## Who is behind it
PrivacyCore/academic systems researchers evaluate their own prototype: implementation expertise, publication/product incentives.

## Facts
Original work's own research, demonstration or operational account; not independently replicated here.

- Binary validation checks register initialization, memory confinement and control flow; "preconditions" rechecked at launch (§§5–6, pp.159–161). Source as of 2023-07. ^f1
- Across 23 applications/five suites on RX6900XT, BERT/NanoGPT slowdowns were "2% and 0%"; overall runtime was 0.89–1.27× Linux/ROCm; validation reached ~30 ms/kernel (§§11.1,11.3–11.4, pp.163–165). Source as of 2023-07. ^f2
- TCB "82,738" LOC includes monitors, validator and Rust runtime; five driver bugs were "confirmed by upstream developers" (§6, p.161; §11.2, Figure 4, p.163). Source as of 2023-07. ^f3
- Sandbox SEV-SNP was "not yet enabled" (§11.1, p.163). Source as of 2023-07. ^f4

## Views
Authors promote static validation (§13, p.168). Library inference: measured efficiency is not demonstrated end-to-end confidentiality or cessation. ^v1

## Summary
Static validation restricts GPU code under a defined hardware and software trust model. Performance measurements and a smaller TCB support feasibility. The evaluated sandbox's SEV-SNP was not enabled, so benchmark efficiency is not a demonstrated complete confidentiality result. Driver-bug confirmation is a separate outcome from proving all validator or execution-boundary properties.

## Key numbers and locations
- 23 applications, five suites, 149 kernels; TCB 82, 738 LOC; five confirmed driver bugs (§§6, 11.1–11.2; f 2–f 4, Methods).

## Methods and limits
149 kernels; no correctness/adversarial-test denominator reported (§§9–11). Trust requires CPU TEEs, a "trusted MMIO path" and protected GPU memory; side channels/DoS excluded (§3, p.158).

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f3 and f4 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015
