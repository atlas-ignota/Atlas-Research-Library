---
type: source
kind: report
title: "Security Assessment of Intel TDX with support for Live Migration"
author: ["Swidowski, Kirk", "Moghimi, Daniel", "Eads, Josh", "Aktas, Erdem", "Ma, Jia"]
issued: 2026-02-11
publisher: "arXiv"
edition: "February 2026 technical report; arXiv:2602.11434v1 posted February 11, 2026"
arxiv: "2602.11434"
doi: "10.48550/arXiv.2602.11434"
license: "arXiv non-exclusive distribution license"
link: "http://arxiv.org/abs/2602.11434"
accessed: 2026-10-15
tier: 1
areas: ["AI infrastructure security", "AI security and control"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/Intel TDX Live Migration - Security Assessment and Remediation Boundaries.md"
---

# Security Assessment of Intel TDX with support for Live Migration

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: Registry and selected sections read; not all 85 pages.

The importer checked facts f1 and f3 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://arxiv.org/pdf/2602.11434). Bibliography verified with the library bib helper using `2602.11434`; identifier lookup and retraction flag succeeded.

## Who is behind it
Google security researchers assessed Intel TDX and report implications for Google's cloud customers. They have relevant low-level security expertise and cloud-provider/product interests. Patch information attributed to Intel is not a fresh independent retest.

## Facts
Original security assessment; patch completion attributed to Intel and customer exposure statements to Google.

- Q2–Q3 2025 TDX 1.5 review found "one high severity vulnerability" enabling full migratable-domain compromise (CVE-2025-30513, score 7.9), plus four module-memory-leak vulnerabilities (pp.1, 12–13). Source as of 2026-02. ^f1
- "Intel has informed us" that vulnerabilities were remediated in platform-dependent 1.5.24/1.5.25 and 2.0.14 onward; other weaknesses remained pending (pp.2, 76). Source as of 2026-02. ^f2
- Google reports no CVM customer exposure to vulnerability 1: production live migration had "never been enabled". For vulnerabilities 2–5, it reports no evidence of active exploitation, not universal absence (pp.76–77). Source as of 2026-02. ^f3
- TCB recovery "will initiate" after February 10 disclosure, enabling update verification; this is planned recovery, not fleet completion (p.13). Source as of 2026-02. ^f4
- Runtime-microcode changes enter attestation only after the quoting "enclave is restarted"; guests lack change notifications (p.75). Source as of 2026-02. ^f5

## Views
Google researchers advocate attestable global feature disablement and smaller trusted computing bases (pp.74–75). Findings support that direction; cloud-provider and Gemini interests remain relevant. ^v1

## Summary
Google's review reports vulnerabilities, mitigation information and customer-exposure qualifications as separate findings. A fixed software version and an announced TCB recovery do not prove completed fleet updates. Google's production feature restriction explains its own exposure statement, while other vulnerabilities carry a no-evidence-of-exploitation qualification. The report's attestation and microcode observations motivate checking current state rather than update availability alone.

## Key numbers and locations
- Review Q 2–Q 3 2025; one high-severity issue, CVSS 7.9, plus four module-memory leaks (pp.12–13; f 1). Report length 85 pages; selected sections read.

## Methods and limits
API review, static analysis, Gemini triage and hardware testing. MigTD, unavailable MCHECK, host/guest code and memory-access side channels excluded. No independent patch retest established; no artifacts executed.

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f1 and f3 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015
