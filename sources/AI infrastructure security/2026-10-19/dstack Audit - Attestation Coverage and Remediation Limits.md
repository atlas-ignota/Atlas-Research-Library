---
type: "source"
kind: "report"
title: "Audit of dstack"
author: ["zkSecurity"]
issued: "2025-05-26"
publisher: "zkSecurity; client-hosted by Phala Network"
link: "https://phala.com/dstack/dstack-audit.pdf"
accessed: "2026-10-19"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Audit of dstack

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/dstack Audit - Attestation Coverage and Remediation Limits.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: 39-page report, cover May 26, 2025; engagement May 26–June 13, 2025.

**Who is behind it.** zkSecurity engaged by Phala Network, two consultants named only by count in introduction. Third-party commissioned assessment of client software and recorded client responses; client-hosted public release has commercial context.

## Facts

- Two consultants conducted the audit between May 26 and June 13, 2025, at specific dstack/meta-dstack commits. Exact excerpt: "between May 26th, and June 13th, 2025 by two consultants" (Introduction, printed p.2; same paragraph lists be9d0476 and 5b63aec3). As of 2025-05-26/2025-06-13 engagement. Original commissioned assessor account. ^f1
- Finding #08's client response records a planned production logging change, not verified rollout or independent retest. Exact excerpt: "planned on disabling docker logs by default in production images" (Finding #08 Client response, printed p.31). As of June 2025 report; response individually undated. Assessor repeats client response, not independently measured deployment. ^f2

## Views

- zkSecurity recommends further review of excluded or incidentally examined components. Client responses documenting fixes or plans do not establish independent remediation retesting or production rollout. ^v1

## Summary

The commissioned audit examines selected dstack and meta-dstack versions and records concrete findings at their trust boundaries. The introduction identifies the engagement interval and tested commits. Finding severity counts were checked against individual finding headings, avoiding reliance on a flattened summary table. Client responses have different evidentiary strength: some assert a change, others agree to documentation, and a logging change remains planned. The report does not thereby establish independently retested closure of every finding. Its exclusions and recommendations also prevent incidental observations about neighboring libraries from being treated as complete coverage. This import sampled scope, findings and responses rather than closely reading every page, and did not inspect patches or deployments. It is a useful primary third-party audit with explicit software-version and coverage limits, rather than certification of current hosted services or model-weight protection.

## Key numbers

- Two consultants conducted the audit between May 26 and June 13, 2025, at specific dstack/meta-dstack commits. (see [[#^f1]]).
- Finding #08's client response records a planned production logging change, not verified rollout or independent retest. (see [[#^f2]]).

## Methods and limits

Read introduction/scope/method/recommendations, findings table, all finding headers/severities and selected #00/#07/#08 response passages. Searched full extracted text for confidentiality/redistribution notices; did not inspect all 39 pages closely, linked patches/repositories, deployments or retest evidence.

## Source and versions

- https://phala.com/dstack/dstack-audit.pdf
