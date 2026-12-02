---
type: "source"
kind: "report"
title: "Confidential Space Security Review"
author: ["Gazdag, Viktor","Brooks, Oliver","Chlopecki, Sebastian"]
issued: "2022-12-01"
publisher: "NCC Group Security Services, Inc."
link: "https://www.nccgroup.com/media/edukzwst/_ncc_group_googleinc_e004374_confidentialspacereport_public_v10.pdf"
edition: "Version 1.0; E004374"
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

# Confidential Space Security Review

**Provenance.** Imported from dot escher's Confidential Space Security Review.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Cover restriction, executive summary, scope/limitations, strategic recommendations and selected attestation passage. Import qualifications: Full-text unavailable should cite exact cover restriction; replace draft's generic permission-not-established rationale. Do not compare zero findings directly to differently scoped2025 review. Full text unavailable: Explicit permission-to-copy restriction. Notice: "cannot be copied (in full or in part) without NCC Group’s permission.".

**Who is behind it.** NCC consultants assessed Google's commissioned Private Preview system using client source/images/documents; limited scope and client relationship constrain independence.

## Facts

- No vulnerability identified is expressly limited to in-scope components and allotted time; testing was Private Preview. Exact excerpt: "Overall, no security vulnerabilities were identified in the in-scope components of the Confidential Space product during the allotted testing time." (1 Executive Summary, Synopsis, printed p. 2). As of 2022-12-01; Original NCC engagement result. ^f1
- Software-based remote attestation attests binaries rather than runtime execution. Exact excerpt: "will only ensure the integrity of the binaries, but not the execution and run-time" (Remote Attestation Flow, printed p. 11). As of 2022-12-01; Original NCC description of reviewed design. ^f2

## Views

- NCC Group: Provide customer configuration guidance and vulnerability patch timelines. Reasoning: Secure use depends on workload identity, permissions, launch policies and underlying-image maintenance. Confidence/limits: Bounded review; not a guarantee that intrusions will not occur. ^v1

## Summary

NCC Group reviewed Google's Confidential Space design, hardening and attestation components in a Private Preview environment and reports no vulnerabilities within the allotted scope and time. The review excludes physical and side-channel attacks and cases involving workload-author collaboration or specified customer security posture. It distinguishes binary-integrity attestation from runtime behavior and recommends customer configuration guidance and patching timelines. Google commissioned the assessment and provided source/images and internal documentation. It is bounded negative evidence about a historical product version, not proof of harmless workloads or current deployment security.

## Methods and limits

Client-commissioned external review; no independent replication, implementation-history or remediation verification. Dashboard effort figures omitted because table layout not visually checked.
