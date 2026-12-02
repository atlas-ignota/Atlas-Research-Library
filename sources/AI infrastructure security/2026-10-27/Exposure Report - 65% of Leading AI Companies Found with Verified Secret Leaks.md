---
type: "source"
kind: "report"
title: "Exposure Report: 65% of Leading AI Companies Found with Verified Secret Leaks"
author: ["Berkovich, Shay","McCarthy, Rami"]
issued: 2025-11-10
publisher: "Wiz"
link: "https://www.wiz.io/blog/forbes-ai-50-leaking-secrets"
accessed: 2026-10-27
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI infrastructure identity and supplier compromises"]
found-by: "escher dot; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Exposure Report: 65% of Leading AI Companies Found with Verified Secret Leaks

## Provenance
Imported the Escher draft; original Wiz article, byline, date and measurement/remediation qualifications checked. No exposed credentials or affected repositories were accessed.

## Who is behind it
Commercial cloud-security vendor reporting its own investigation. The page promotes Wiz products, and verification and disclosure outcomes are researcher claims rather than independent confirmation.

## Facts

- Wiz reports 65% of its studied AI companies with verified secret leaks, while describing the Forbes AI50 population as "minus the few without a GitHub presence" (Overview; Findings and Analysis: Hidden Exposures Across the AI50). Original vendor report, 2025-11-10; the exact analyzed numerator and denominator are not stated in the inspected prose. ^f1

- "Almost half" of disclosure attempts did not reach a target or received no response, while some cases were "promptly fixed" (Disclosures and Interesting Leak Cases). Original vendor report, 2025-11-10; this is not a dated independent revocation retest. ^f2

## Views

- Wiz recommends broader secret detection and workable disclosure channels (Conclusions). This is a vendor recommendation informed by its investigation, with confidence not quantified. ^v1

## Summary
The report investigates secret exposure associated with a selected population of prominent AI companies, using public development material rather than a random industry sample. Its headline percentage is company-level, not the share of all credentials exposed. The article excludes some Forbes AI50 companies without GitHub presence but does not reconcile the resulting denominator in the inspected prose. That matters when comparing the headline with other prevalence claims. The disclosure discussion describes both communication failures and promptly repaired cases; it does not provide a complete dated chain from detection through revocation to independent rejection of an old credential. Publication date is therefore not an exposure date or an established remediation interval. The investigation is useful evidence of a concrete vulnerability class around AI organizations, but does not establish representative industry prevalence, successful model theft or continued validity of any particular secret. No underlying credentials were accessed or retained in this import.

## Methods and reading limits
Complete article prose read; images, underlying scan data and linked exposure material not inspected. Tier 2 reflects useful original but vendor-reported aggregate evidence with unresolved denominator and remediation limits.
