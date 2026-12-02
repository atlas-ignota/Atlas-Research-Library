---
type: "source"
kind: "paper"
title: "What You See Is Not What You Execute: Memory-Based Runtime SBOM Generation for Supply Chain Security"
author: ["Ali, Hala", "Case, Andrew", "Ahmed, Irfan"]
issued: "2026-06-22"
publisher: "arXiv"
link: "https://arxiv.org/abs/2606.22827"
original: "https://arxiv.org/html/2606.22827v2"
arxiv: "2606.22827v2"
doi: "10.48550/arXiv.2606.22827"
related-doi: "10.1016/j.cose.2026.105125"
edition: "v2; preprint under review, not the later journal edition"
license: "CC BY-NC-ND 4.0"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security", "Cyber and infrastructure resilience"]
topics: ["Rapid software dependency assessment and incident scoping"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# What You See Is Not What You Execute: Memory-Based Runtime SBOM Generation for Supply Chain Security

**Provenance.** Imported from dot escher's `MEM-SBOM - Runtime Residency and Inventory Boundaries.md`. A parallel reader checked two quoted factual groups against the primary source; codex-1 reread the original quotation contexts and wrote this note. Bibliography was verified with the prescribed bib helper. Scope inferences are the library reader's.

**Who is behind it.** Ali, Case and Ahmed evaluate their own memory-forensics tool using author-controlled Python deployments and reference filters.

## Facts

- The evaluation uses 51 applications in isolated Ubuntu VMs. Snapshots follow initialization and a steady execution state rather than continuously recording execution. "immediately after the application completed its initialization phase" (Sections6.1.1-6.1.2). As of 2026-06-22; Original study or audit by the named authors/organization. ^f1

- Installed-package reference data use pip freeze; runtime reference data use sys.modules in benign deployments with the same filtering/grouping as the tool. "benign, non-adversarial deployments" (Section 6.1.3). As of 2026-06-22; Original study or audit by the named authors/organization. ^f2

## Views

- The authors favor memory-based inventories for visibility into loaded Python components. Their runtime reference assumes an uncompromised interpreter rather than a hostile evidence source. Confidence is not quantified in the checked passages. ^v1

## Summary

MEM-SBOM recovers Python module and package information from memory and produces an inventory with version and dependency relationships. The study compares installed and loaded states with pip metadata and the interpreter's module registry. Those references are appropriate to the authors' benign deployments but share filtering and grouping choices with the system being assessed.

A snapshot after initialization is evidence about resident objects. It is not a continuous history showing that every discovered function was executed, nor does it reveal all installation-only components. Some subsequent comparisons use MEM-SBOM itself as the baseline, which should remain distinct from independently established ground truth. Native extensions and known-CVE matching also bound coverage. The source is useful for distinguishing static declarations, installed packages, loaded modules and executed behavior without equating those inventories.

## Methods and limits

Original methods and two sampled groups checked; additional HTML table alignment checked. No memory images, package artifacts or implementation executed. The later journal edition was not compared.

## Editions and bibliography

- [Edition read](https://arxiv.org/html/2606.22827v2)
- v2; preprint under review, not the later journal edition
- [Canonical bibliographic record](https://arxiv.org/abs/2606.22827)

## Reproduction

Retained from the [source edition](https://arxiv.org/html/2606.22827v2); reproduction basis: CC BY-NC-ND 4.0.

MEM-SBOM - Runtime Residency and Inventory Boundaries - Full text
