---
type: source
kind: webpage
title: "AWS Key Management Service FAQs"
author: ["Amazon Web Services"]
publisher: "Amazon Web Services"
link: "https://aws.amazon.com/kms/faqs/"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Model-weight and datacentre security engineering"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AWS Key Management Service FAQs

**Provenance.** Official service FAQ, found while checking RAND weight-custody owners; read 2026-10-13.

**Who is behind it.** AWS describes its own paid service. This establishes advertised functionality, not an independent frontier-lab security assessment.

## Facts
- KMS uses envelope encryption: "The AWS service then decrypts your data and returns it in plaintext" (General, How does AWS KMS work?). As of access; original provider description. ^f1
- AWS reports "FIPS 140-3 Security Level 3 validated HSMs" (Security, migration question), with the stated China-region exception. As of access; original provider claim, certificate not separately examined. ^f2

## Views
- No independent assessment is presented. AWS recommends centrally managed customer-controlled keys (General). ^v1
