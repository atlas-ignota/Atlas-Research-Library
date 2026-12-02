---
type: source
accessed: 2026-10-13
areas: ["AI infrastructure security"]
topics: ["Training-pipeline access, filtering and poisoning audits"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
status: unreviewed
standing: noncanonical
kind: report
title: "Secure Software Development Practices for Generative AI and Dual-Use Foundation Models: An SSDF Community Profile"
author: ["Booth, Harold", "Souppaya, Murugiah", "Vassilev, Apostol", "Ogata, Michael", "Stanley, Martin", "Scarfone, Karen"]
issued: 2024-07-26
publisher: "National Institute of Standards and Technology (U.S.)"
link: "https://doi.org/10.6028/NIST.SP.800-218A"
doi: "10.6028/nist.sp.800-218a"
report-number: "NIST SP 800-218A"
license: "Not subject to copyright in the United States"
tier: 1
bib: verified
retracted: false
---

# Secure Software Development Practices for Generative AI and Dual-Use Foundation Models

**Provenance.** Final July 2024 NIST SSDF community profile. Parallel standards reader read relevant controls; main reader checked cover and cited passages. Helper verified DOI/date/publisher/retraction; its title omitted the subtitle and its authors omitted Booth, restored from the PDF cover.

**Who is behind it.** NIST, CISA and Scarfone Cybersecurity authors; public cybersecurity guidance, developed with stakeholder input. Not an audit of a named developer.

## Facts

- PO.5.1 R3 applies the "principle of least privilege" to pipelines and registries (p.10). As of July 2024; original normative text, not observed adoption. ^f1
- PS.1.2 R1 says "Continuously monitor" training/testing/fine-tuning/alignment data integrity (p.12). Original recommendation; July 2024. ^f2
- PW.3.1 R1 says "Verify the provenance (when known)" before using data (p.14); PW.3 adds tampering analysis and cleaning. Original guidance; July 2024. ^f3

## Views

- NIST recommends AI-specific threat assessment, adversarial testing, retesting after retraining/data-source changes and periodic audits (PW.8/RV.1.2, pp.17–18). No measured protection level is claimed. ^v1

## Summary

The profile extends SSDF to AI data, model artifacts and development environments. It covers separation and monitoring of environments, integrity protection, provenance checks, poisoning analysis, sanitization and human review. It also joins these preventive measures to model testing and recurring vulnerability assessment.

This creates a concrete basis for requesting evidence from a developer. Access permissions, dataset revisions and processing changes can each be inspected against an identified control. A red team can then evaluate whether the claimed control actually prevents its specified adversary from reaching a consequential training input. The profile's existence does not answer that empirical question.

A complete integrity assessment should distinguish unauthorized alteration from harmful authorized content. A valid provenance record may faithfully describe a poisoned origin; a clean access log may accompany an approved but compromised data contribution. Conversely, a semantic poison detector can miss an attack while storage integrity remains intact. These distinctions suggest independent tests, followed by one end-to-end exercise linking entry, admission, training effect and detection.

The document is reusable as a control map, not a certificate of present lab practice. Full text is queued for an authorized full-text worker under this lane's instructions.

## Key numbers

- July 2024 final edition, 30 PDF pages; printed body pp.1–22.
- Relevant control locations: PO.5 pp.10–11; PS.1.2 p.12; PW.3 pp.14–15; PW.8 p.17; RV.1.2 p.18.

## Methods and limits

Control-profile synthesis and recommendations. No lab sample, red-team experiment, poisoning false-negative estimate or adoption survey. Publication history and the final PDF, rather than a draft, were checked.
