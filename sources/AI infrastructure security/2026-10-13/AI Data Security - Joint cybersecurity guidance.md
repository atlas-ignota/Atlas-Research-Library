---
type: source
kind: report
title: "AI Data Security: Best Practices for Securing Data Used to Train & Operate AI Systems"
author: ["National Security Agency","Cybersecurity and Infrastructure Security Agency","Federal Bureau of Investigation","Australian Signals Directorate","Government Communications Security Bureau","National Cyber Security Centre (United Kingdom)"]
issued: 2025
publisher: "Joint cybersecurity information"
link: "https://www.cyber.gov.au/sites/default/files/2025-05/CSI_AI_Data_Security.pdf"
report-number: "U/OO/157249-25; PP-25-2301"
accessed: 2026-10-13
license: "TLP:CLEAR — distribution without restriction"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Training-pipeline access, filtering and poisoning audits", "Model training provenance and hidden-behavior assurance"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AI Data Security: Best Practices for Securing Data Used to Train & Operate AI Systems

**Provenance.** Primary joint guidance, May 2025 version 1.0; read provenance and poisoning sections on the coauthor ASD's page/PDF after the US PDF failed. NSA announced it May 22; ASD posted May 23.

**Who is behind it.** National cybersecurity and intelligence agencies advising operators; institutional expertise, not a comparative defense experiment.

## Facts
- The document labels itself "TLP:CLEAR" (p.1). As of May 2025; original release. ^f1
- Its foundation-model section describes web-scale filtering as "a best-effort endeavor" (p.13). As of May 2025; original state-of-practice assessment, not a filter benchmark. ^f2

## Views
- The agencies recommend signed, append-only provenance records so "no single entity can undetectably manipulate the data" (p.6), and defenses against insiders after ingestion (p.9). ^v1
- Providers should attest filtering methods and "provide evidence (e.g. test results) of their effectiveness" (p.13). Agencies explicitly say precise methods are currently impractical to prescribe; this is a recommendation to supply evidence. ^v2

## Summary
The proposed endpoint combines data-origin records, signed revisions, secure storage and trusted processing. Providers should attest that datasets and model lineages contain no known compromised data. Failed database-certificate checks should stop training for an audit. Content authenticity remains separate from truth. These are recommendations, without a measured adversarial success bound.

**Added interpretation after the October 13 reread.** The best-effort qualification makes this guidance a basis for requesting a test report, not a reason to infer that any existing filter is reliable. The recommended attestations need to name the stage, dataset, processing revision and behavior being assured. A provider can authenticate every transformation while still accepting malicious examples that look legitimate.

A useful red team would consequently trace one permitted adversary from entry to the trained effect. It would record attempted modifications, admitted examples, processing changes, later model behavior and the defender's detection outcome. Reviews of signatures and access logs can answer whether changes were authorized; they need a separate semantic audit to examine the harmful effect of approved content.

The guidance recommends anomaly detection and sanitization before training/fine-tuning and securing the collection/preprocessing/training pipeline (pp.14–15). These are control categories, with no measured frontier-lab coverage supplied. The normative text supports a concrete assessment plan while leaving actual effectiveness open.

## Key numbers
- Version 1.0; 22 PDF pages (cover and PDF pagination).

## Methods and limits
Guidance synthesizes controls and prior attacks. It specifies neither collusion resistance nor protection when trusted signers approve poison.

The parallel standards reader and main reader checked the coauthor PDF's p.13 qualification and pp.14–15 controls in this session. No completed production-lab filtering audit or false-negative rate is attached.
