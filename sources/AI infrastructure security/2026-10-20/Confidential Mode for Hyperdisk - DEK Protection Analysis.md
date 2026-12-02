---
type: "source"
kind: "report"
title: "Confidential Mode for Hyperdisk - DEK Protection Analysis"
author: ["Visinescu, Catalin"]
issued: "2024-05-08"
publisher: "NCC Group"
link: "https://www.nccgroup.com/media/wc2ozwv1/_ncc_group_google_e010191_report_2024-05-08_v10.pdf"
edition: "Version 1.0; E010191"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Confidential Mode for Hyperdisk - DEK Protection Analysis

**Provenance.** Imported from dot escher's Confidential Mode for Hyperdisk - DEK Protection Analysis.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Cover, executive summary, scope, key-use analysis and confidentiality footers; figures not visually checked. Import qualifications: Replace vague no-permission full-text reason with explicit PDF marking Client Confidential. No full text. Full text unavailable: Document marked Client Confidential despite public URL. Notice: "Client Confidential".

**Who is behind it.** NCC consultant Catalin Visinescu conducted Google's commissioned architecture review from client-provided documents; client requested omissions and PDF is marked Client Confidential.

## Facts

- Ten person-days of architecture-document assessment did not include source-code review. Exact excerpt: "This assessment was based on architecture documentation; source code review was not performed." (1 Executive Summary, printed p. 2). As of 2024-05-08; Original NCC engagement account. ^f1
- Job authorization, binary provenance/authorization and transport protections are outside scope. Exact excerpt: "While not in scope for this assessment" (3 Cloud Hyperdisk Architecture and Analysis of DEK Protection Mechanism, Key Use Scenarios, printed p. 5). As of 2024-05-08; Original scope exclusion. ^f2

## Views

- NCC Group / Catalin Visinescu: Design meets two key-confinement properties; no DEK-compromising weakness found. Reasoning: Keys are wrapped outside specified HSM and SEV-ES enclaves; component trust is assumed. Confidence/limits: Bounded architecture review, not code or deployment testing. ^v1

## Summary

Google commissioned NCC Group to assess Confidential Mode for Hyperdisk's data-encryption-key protection using architecture documents. The ten-person-day project did not review source code, and Google requested omission of some intellectual-property details. NCC concludes the design satisfies confinement of plaintext DEKs to specified hardware-backed enclaves. Authorization between components, binary provenance and transport protections were outside scope. The result is a bounded design assessment, not evidence of secure current-fleet operation, exhaustive model-weight copy custody or observed erasure. The published PDF remains marked Client Confidential and should not be reproduced as a full text.

## Methods and limits

External client-commissioned design review with client-provided documents and omitted details; diagrams unverified.
