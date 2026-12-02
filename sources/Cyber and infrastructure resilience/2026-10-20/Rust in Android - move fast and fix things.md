---
type: "source"
kind: "article"
title: "Rust in Android: move fast and fix things"
author: ["Vander Stoep, Jeff"]
issued: "2025-11-13"
publisher: "Google Android Security"
link: "https://blog.google/security/rust-in-android-move-fast-fix-things/"
accessed: "2026-10-20"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Software supplier security duties and adoption incentives"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Rust in Android: move fast and fix things

**Provenance.** Imported from dot escher's Rust in Android - move fast and fix things.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Complete fetched narrative; no chart images, linked papers or replication. Import qualifications: Do not count CVE-2025-48530 as shipped Rust vulnerability. Review-time median assertion depends on chart not independently inspected in this pass; omit.

**Who is behind it.** Google Android security program operator reports on its own Rust adoption, security and development metrics. It benefits from program success; no independent replication.

## Facts

- Google reports memory-safety vulnerabilities fell below 20% in near-final 2025 figures covering first/third-party Android platform code. Exact excerpt: "memory safety vulnerabilities falling below 20% of total vulnerabilities for the first time" (Opening paragraphs and first-chart caption). As of 2025-11-13 partial-year release; Original Android program self-report. ^f1
- Rust's estimated 0.2 potential memory-safety vulnerabilities/MLOC derives from one near-miss fixed before release among roughly 5 million lines. Exact excerpt: "one potential memory safety vulnerability found (and fixed pre-release)" (Comparing Vulnerability Densities). As of 2025-11-13; Original vendor observation/estimate. ^f2

## Views

- Jeff Vander Stoep / Google Android: Rust improves security and delivery efficiency. Reasoning: The author reports favorable review-time and rollback comparisons; these are observational rather than randomized adoption comparisons. Confidence/limits: Vendor observational evidence; causal attribution not independently established. ^v1

## Summary

Google reports continued Android memory-safety progress and favorable Rust development metrics. It distinguishes total platform vulnerability data, including third-party code, from first-party developer comparisons. One unsafe-Rust overflow was caught before shipping and used as a conservative near-miss estimate of potential vulnerability density. The post also describes kernel and application adoption. The figures are company-reported and do not age-normalize Rust against historical C/C++ exposure. The practical evidence supports coexistence of migration and delivery gains, with selection effects and program incentives limiting causal claims.

## Key numbers

- Google reports memory-safety vulnerabilities fell below 20% in near-final 2025 figures covering first/third-party Android platform code. (Opening paragraphs and first-chart caption).
- Rust's estimated 0.2 potential memory-safety vulnerabilities/MLOC derives from one near-miss fixed before release among roughly 5 million lines. (Comparing Vulnerability Densities).

## Methods and limits

Complete article narrative/captions read; graphical numeric axes and underlying data not inspected. Google evaluates its own program.
