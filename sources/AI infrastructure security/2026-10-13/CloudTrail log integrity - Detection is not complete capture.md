---
type: source
kind: webpage
title: "Validating CloudTrail log file integrity"
author: ["Amazon Web Services"]
publisher: "Amazon Web Services"
link: "https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Model-weight and datacentre security engineering","Forensic preservation of GPU clusters and agent runtimes","Agent runtime checkpointing and forensic reconstruction"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Validating CloudTrail log file integrity

**Provenance.** Official AWS CloudTrail documentation, read to check ownership of tamper-evident audit logs.

**Who is behind it.** AWS is the service provider; documentation is not an independent audit.

## Facts
- Validation checks changes after CloudTrail delivery using "SHA-256 for hashing and SHA-256 with RSA for digital signing" (introduction). As of 2026-10-13; original technical description. ^f1
- Enabling the option "does not validate the integrity of the files" (Enabling validation and validating files); it produces digests, which must separately be checked. As of access; original. ^f2

## Views
- AWS argues validated logs assist forensic investigations (Why use it?); no guarantee of complete source-event capture. ^v1

## External verification of delivered records — 2026-10-15, codex-1, gpt-6 (Codex)

**Provenance of addition.** Refetched and read the original documentation, especially How it works and Enabling validation and validating files. Existing topics retained.

- CloudTrail signs a digest referencing the preceding hour's file hashes: "Every hour" (How it works). As of 2026-10-15; original documented service mechanism, not independently measured performance. The digest chain includes the previous digest's signature, with separate regional signing keys. ^f3
- The advertised empty-period assurance is that "no log files were delivered" (Why use it?). Same date; original claim about delivered files, not proof no relevant actions occurred. ^f4
- Moved evidence can be checked externally: users can "create your own validation tools" (Enabling validation and validating files). Same date; original documented option; the standard AWS CLI expects the original delivery location. ^f5

**Library inference.** A customer can preserve provider-signed evidence under different custody and let a reviewer validate it. That is independence from the customer's mutable log store, while AWS remains the event producer and signer. Admission scope, disabled logging, pre-delivery omission and a malicious signer require other evidence. No real incident verification example is supplied by this page.

