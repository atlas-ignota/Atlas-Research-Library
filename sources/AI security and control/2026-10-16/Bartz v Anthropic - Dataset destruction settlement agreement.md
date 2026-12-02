---
type: source
kind: report
title: "Bartz et al. v. Anthropic PBC: Class Action Settlement Agreement"
author: ["Andrea Bartz, Inc.","Graeber, Charles","MJ + KJ, Inc.","Anthropic PBC"]
issued: 2025-09-05
publisher: "United States District Court, Northern District of California / JND Legal Administration"
link: "https://assets-us-01.kc-usercontent.com/1eeb16db-4934-006e-40a6-38fa91285ebb/d8578720-9fd0-4c27-9c7f-041bac826869/Class%20Action%20Settlement%20Agreement.pdf"
report-number: "3:24-cv-05417-WHA; Document 363-3"
accessed: 2026-10-16
tier: 2
areas: ["AI security and control"]
topics: ["Auditing model-weight custody and retirement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Bartz v. Anthropic: dataset destruction agreement

**Provenance.** Filed settlement agreement obtained through the court-approved administrator's documents page. Parent checked §2.2 and §3.1; delegated reader checked the later July 20, 2026 final approval. See the separate [[Bartz v Anthropic - Final approval and model-deletion objections 2026]].

**Who is behind it.** Private copyright class-action parties, not a regulator. Anthropic's representations are party assertions, not independent verification of model lineage or deletion.

## Facts

- §2.2 covers original LibGen/PiLiMi torrented/downloaded work files and "any copies that originate from the torrented copies" (p.13), while expressly excluding scanned-origin copies. As of filed agreement September 5, 2025; original contractual scope, including source-dependent copies rather than all versions of a work. ^f1
- Destruction is due within 30 days of final judgment, with "written certification of this deletion to Class Counsel" (§2.2, p.13). Legal preservation and court orders under US/international law take precedence. Original contractual obligation; no actual certificate obtained. ^f2
- §3.1 says Anthropic represents that the relevant datasets or portions were not in the training corpora of "commercially released large language models" (p.14). As of agreement; a party representation, not a court-tested lineage audit or a requirement to destroy existing model weights. ^f3

## Views

- Library inference: source-lineage-defined deletion can reach copies without defining a provider-wide weight recall. Certification to counsel supplies an accountable recipient for proof but does not itself establish an independent technical test or public proof of execution. ^v1

## Summary

This later LLM-company settlement provides a concrete data-destruction obligation. Its scope is based on origin: original files obtained through the named pirate collections and copies originating from those downloads. Scanned copies and their descendants are explicitly excluded. A company could therefore retain a scanned-origin copy of the same work without violating this particular provision.

The agreement requires a written certificate to class counsel within 30 days after final judgment and preserves legal-retention obligations. It does not specify a sanitization standard, independent forensic auditor, backup inventory, onward-recipient census or customer-host recall process in the inspected clause. Its wording about copies is broader than merely deleting the originally downloaded file, but that wording alone does not prove a completed census of every storage location.

The model-training representation is also important to the remedy's interpretation. Anthropic says the specified datasets did not enter commercially released LLM training corpora. That is a representation in the settlement, not an independent investigation of every model. The final court approval rejected objectors' requests for broader model destruction and other additional relief, as described in its separate source note.

No public deletion certificate, preserved-copy inventory or independent erasure result was located. Since the certificate is served on counsel, absence from the public administrator site is not evidence that none was delivered. This is court-approved private data remediation, not an exercised regulator order to recall all trained LLM weights.

## Key numbers

- 30 days after final judgment: destruction and certificate (§2.2).
- July 20, 2026: later final approval/judgment, established by the separate final-order source.

## Methods and limits

Selected agreement clauses read; no certificate or underlying preservation inventory. Actual destruction, all-copy scope in implementation and legal-hold residuals remain unverified.
