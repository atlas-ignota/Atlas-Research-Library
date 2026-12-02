---
type: "source"
kind: "webpage"
title: "WireTap: Breaking Server SGX via DRAM Bus Interposition"
author: ["Seto, Alex","Duran, Oytun Kuday","Amer, Samy","Chuang, Jalen","van Schaik, Stephan","Genkin, Daniel","Garman, Christina"]
publisher: "WireTap research team"
link: "https://wiretap.fail/"
doi: "10.1145/3719027.3765204"
edition: "Author project page and FAQ for CCS 2025 paper; not a full-paper reading"
accessed: "2026-10-20"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# WireTap: Breaking Server SGX via DRAM Bus Interposition

**Provenance.** Imported from dot escher's WireTap - Project-page Physical Trust Boundary.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Author-maintained project page and FAQ only; ordinary textual source claims, not demonstration commands or secret values. The helper verifies the associated CCS2025 paper DOI, same title/byline, issuedNovember19, 2025. This note records only the undated project page; the paper was not read, and its publication date is not assigned to this page. Import qualifications: Use bib page and leave issued absent for this undated project-page edition. Root verified related paper DOI 10.1145/3719027.3765204, dated 2025-11-19; do not substitute that paper date for page publication. Remove claim that paper retrieval was attempted in this reading; it was not. Full text unavailable: plain "All rights reserved" and no reuse licence on the project-page edition. Notice: "Copyright © 2025 Purdue University and Georgia Institute of Technology. All rights reserved.".

**Who is behind it.** Purdue, Georgia Tech and van Schaik LLC researchers publicize their own hardware-security work. Affiliations and names appear on the project page; no independent replication checked.

## Facts

- The page reports testing third-generation Xeon Scalable processors; this work is limited to SGX on DDR4, excluding TDX and DDR5 from its tested scope. Exact excerpt: "Our work only studies SGX on DDR4 systems." (FAQ, affected CPUs and other systems). As of Undated project page associated with CCS 2025; accessed 2026-10-20; Original source report; not independently replicated. ^f1
- The authors report attestation-key extraction; the physical interposer setup is required, and arbitrary encrypted-memory decryption is not claimed. Exact excerpt: "cannot decrypt arbitrary memory" (FAQ, practical attacks; memory encryption; interposer explanation). As of Undated project page, accessed 2026-10-20; Original source report; not independently replicated. ^f2

## Views

- WireTap authors: SGX attestation should not justify trusting a physically hostile operator. Reasoning: Their reported attestation-key extraction undermines the quoted execution guarantee; they recommend secure physical environments. Confidence/limits: Author assessment within tested physical attack scope. ^v1

## Summary

The project page and FAQ describe a physical memory-bus attack on third-generation Xeon Scalable SGX systems using DDR4. Authors report extracting attestation keys and demonstrating consequences for SGX-backed applications, while explicitly limiting this work’s tested scope and denying arbitrary memory decryption. The relevant boundary is physical custody and attestation trust. This reading does not establish universal TEE failure, compromise of DDR5/TDX systems or frontier-weight theft. The page’s embedded citation identifies a related CCS 2025 paper, but this import reads the project page rather than the full paper.

## Key numbers

- The page reports testing third-generation Xeon Scalable processors; this work is limited to SGX on DDR4, excluding TDX and DDR5 from its tested scope. (FAQ, affected CPUs and other systems).

## Methods and limits

Project overview, byline/affiliations, embedded paper citation, relevant FAQ and footer read. No full-paper, artifacts, figure images, hardware experiments or Intel response independently examined.

## Other versions and related editions

- https://doi.org/10.1145/3719027.3765204
- https://wiretap.fail/files/wiretap.pdf
