---
type: "source"
kind: "report"
title: "EU Digital Services Act: AWS Transparency Report"
author: ["Amazon Web Services"]
issued: 2025
publisher: "Amazon Web Services"
link: "https://d1.awsstatic.com/legal/trust-and-safety-center/aws-eu-dsa-transparency-report.pdf"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Abuse reporting and provider response","Malicious-site takedown latency and service coverage"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# AWS EU Digital Services Act Transparency Report

**Provenance.** Four-page official PDF read directly. Issued February 2025; covers 2024-02-17–2024-12-31. Newer 2025 report index found but its document was not retrieved.

**Who is behind it.** Provider's legally required self-report; no independent audit read.

## Facts

- Of 34,052 notices, AWS directly disabled content for "1,556 notices", with median "46 hours" (pp.3–4). Original 2024 EU sample. ^f1
- "AWS did not make any decisions to disable prohibited content using automated means." (p.4). Same original period; no DSA trusted-flagger notices received. ^f2
- One German terrorist-content order was acted on in "1 hour" (pp.1–2). Original 2024 sample, n=1. ^f3

## Views

- AWS argues customers can target their own content most precisely; it intervenes when they do not adequately address it (p.4). Provider rationale, no quantified confidence. ^v1

## Summary

Most reported matters were resolved through customer action. The 46-hour median covers AWS's own disabling actions, not all notices or customer-remediation times. The one-hour compulsory-order result is a separate small sample.

This report is useful because it preserves an action denominator and distinguishes automation from manual decisions. It is evidence about a historical provider process, not a current maximum delay. A median permits substantial slower mass, and lack of a complete distribution prevents sizing the worst-case propagation window. It also cannot evaluate DSA trusted flaggers when none were present.

## Key numbers

- 34,052 notices; 1,556 direct actions; 46-hour median; one order/one hour: ^f1–^f3.

## Methods and limits

Self-report of action on content. No detection timestamp, verified compute-stop endpoint, recurrence measure or causal comparison. Read [[AWS Abuse reporting FAQs]] for current published process.
