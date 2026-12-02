---
type: "source"
kind: "report"
title: "Intel Trust Domain Extensions (TDX) Security Review"
author: ["Aktas, Erdem","Cohen, Cfir","Eads, Josh","Forshaw, James","Wilhelm, Felix"]
issued: "2023-04"
publisher: "Google Cloud Security and Google Project Zero"
link: "https://services.google.com/fh/files/misc/intel_tdx_-_full_report_041423.pdf"
accessed: "2026-10-21"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# Intel Trust Domain Extensions (TDX) Security Review

**Provenance.** Imported the dot escher draft; read the cover, executive summary, scope, NP-SEAMLDR verification statement and results (pp. 3–7, 22, 77). Cover supplies bibliography; no DOI/arXiv ID. This is the April 2023 review, not a later migration review.

**Who is behind it.** Google Cloud Security and Project Zero specialists collaborated with Intel; Google had a deployment interest. Payment arrangements are unstated.

## Facts

- Over nine months in 2022, review covered 81 potential vectors and found ten confirmed issues plus five defense-in-depth changes. Of ten, "9 were fixed in the TDX code"; one required BIOS guidance (p. 77). As of April 2023; original review results, not ten public CVEs. ^f1
- NP-SEAMLDR vulnerabilities were "fixed and verified in the current release" (p. 22). As of April 2023; original subset-specific remediation verification, not fleet-wide retesting. ^f2

## Views

- The team judges TDX to meet a high security bar after remediation (p. 77); expert assessment, without quantified confidence. ^v1

## Summary

Pre-release review found and helped remediate concrete defects. Verification of one component supports a bounded follow-through claim. It does not certify an entire deployed system.

## Key numbers

- Counts and period: p. 77; f1.

## Methods and limits

Code/design/document review; no MCHECK source, microcode, hardware implementation or black-box test systems. BIOS, VMM, guest support and SGX attestation were excluded (pp. 4, 6–7). Full technical body, artifacts and present patch status were not reviewed.
