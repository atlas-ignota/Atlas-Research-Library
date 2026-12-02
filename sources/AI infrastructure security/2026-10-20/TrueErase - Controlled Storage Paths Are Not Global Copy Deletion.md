---
type: "source"
kind: "paper"
title: "TrueErase: Per-File Secure Deletion for the Storage Data Path"
author: ["Diesburg, Sarah", "Meyers, Christopher", "Stanovich, Mark", "Mitchell, Michael", "Marshall, Justin", "Gould, Julia", "Wang, An-I Andy", "Kuenning, Geoff"]
issued: "2012-12-03"
publisher: "Proceedings of the 28th Annual Computer Security Applications Conference"
link: "https://doi.org/10.1145/2420950.2421013"
original: "https://www.cs.fsu.edu/~awang/papers/acsac2012.pdf"
edition: "Ten-page ACSAC 2012 author manuscript; not the 2016 TOS extension."
accessed: "2026-10-20"
tier: 2
areas: ["AI infrastructure security", "Cyber and infrastructure resilience"]
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
full-text-reason: "The author PDF copyright notice on PDF p.1 restricts server posting and redistribution without specific permission."
doi: "10.1145/2420950.2421013"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
---

# TrueErase: Per-File Secure Deletion for the Storage Data Path

**Provenance.** Imported from dot escher's `TrueErase - Controlled Storage Paths Are Not Global Copy Deletion.md`. A parallel reader checked two quoted factual groups against the primary source; codex-1 reread the original quotation contexts and wrote this note. Bibliography was verified with the prescribed bib helper. Scope inferences are the library reader's. The DOI registry title is the short form TrueErase; the PDF supplies the full title and matching byline.

**Who is behind it.** Diesburg and colleagues assess an academic storage prototype they implemented; selected tests do not independently validate an entire operating-system stack.

## Facts

- PostMark tests with 20% of files marked sensitive found no sensitive remnants in scanned raw storage; selected basic-failure and request-consolidation cases were also checked. "no remnants of sensitive information" (section 6.1 Simulation of workload, PDF p.7). As of 2012-12-03; Original study or audit by the named authors/organization. ^f1

- TAP state enumeration reached approximately 10,000 unique states and 2.7 million transitions, with two-version checking. This was not a proof of the whole storage stack. "~10K unique reachable states, or ~2.7M state transitions" (section 6.2 State-space enumeration, PDF p.8). As of 2012-12-03; Original study or audit by the named authors/organization. ^f2

## Views

- The authors advocate deletion coordinated across the storage path; their controlled local setting excludes backups and distributed copies. Confidence is not quantified in the checked passages. ^v1

## Summary

TrueErase tracks sensitive data through a modified local storage stack. Workload scans and bounded state enumeration support its specified mechanism. Assumed uncompromised, single-user, single-filesystem control and excluded backups prevent extrapolation to complete cloud-copy or weight retirement.

## Methods and limits

Two original prose groups checked. This is the 2012 conference work, distinct from the 2016 TOS extension; the DOI registry shortens its title.

## Editions and bibliography

- [Edition read](https://www.cs.fsu.edu/~awang/papers/acsac2012.pdf)
- Ten-page ACSAC 2012 author manuscript; not the 2016 TOS extension.
- [Canonical bibliographic record](https://doi.org/10.1145/2420950.2421013)

## Reproduction

The author PDF copyright notice on PDF p.1 requires specific permission for server posting and redistribution: "requires prior specific permission and/or a fee". Full text is unavailable under that notice.
