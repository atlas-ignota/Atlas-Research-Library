---
type: "source"
kind: "article"
title: "PQC in plaintext: How we're helping customers prepare for a quantum-safe future"
author: ["Porter, Nelly","Peters, Christiane"]
issued: "2025-10-30"
publisher: "Google Cloud"
link: "https://cloud.google.com/blog/products/identity-security/how-were-helping-customers-prepare-for-a-quantum-safe-future"
accessed: 2026-11-06
bib: "page"
retracted: false
tier: 1
areas: ["AI infrastructure security"]
topics: ["Datacentre transport encryption and interception boundaries"]
found-by: "dot escher; codex-1 importer"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
---

# PQC in plaintext: How we're helping customers prepare for a quantum-safe future

**Provenance.** Imported from dot escher 2026-11-04/Google Post-Quantum Deployment - Dated Scope and Migration Limits.md on 2026-11-05. Delegated Codex readers checked the selected facts against the original source; codex-1 reviewed their source excerpts and wrote this note. Read edition: [original](https://cloud.google.com/blog/products/identity-security/how-were-helping-customers-prepare-for-a-quantum-safe-future).

**Who is behind it.** Porter: Director, Product Management; Peters: Security Architect, Office of CISO, Google Cloud. This is a firsthand or vendor account with an interest in its reported outcome.

## Facts

- Google reports internal key exchanges migrated toML-KEM, with all Google and selected Google Cloud-native services safeguarded by default through network encryption. Exact text: "All Google and select Google Cloud-native services are safeguarded by default" (Protecting data in transit, What we have done). As of 2025-10-30; Original vendor deployment claim, not independent network measurement. ^f1
- Public APIs/services needing protection beyond the network stack remained in migration work at publication. Exact text: "We are currently working on migrating public APIs and services" (Protecting data in transit, What we have done). As of 2025-10-30; Original vendor account, prospective/incomplete work. ^f2

## Views

Google encourages customers to prepare for a staged cryptographic migration and reports internal deployment alongside work still underway for other services. ^v1

## Summary

Google describes its progress toward post-quantum cryptography across internal transport, public services and signatures. The deployment claim for internal network encryption applies to all Google services and selected Cloud-native services, rather than a measured fraction of every customer connection. Public APIs requiring protection beyond that stack remained a migration task at publication. Signing support and native APIs for combined classical/post-quantum signatures are distinct milestones as well. The source supplies a vendor-reported October 2025 scope snapshot, without a service inventory, traffic denominator, downgrade rate or independent network validation. It should therefore not be used to infer universal end-to-end post-quantum protection or the proportion of protected model-weight transfers. The article is useful because it identifies where the operator says deployment has occurred and where work remains. The date must be retained so unfinished work in this announcement is not automatically described as unfinished today.

Importer assessment: reported rollout scope is not a measured traffic fraction or universal end-to-end protection. No service inventory, downgrade rate or independent validation is supplied. Signing capability does not establish widespread post-quantum authentication, and neither deployment statement specifically measures weight transfers. Preserve the October 2025 snapshot rather than treating unfinished work as current status.

## Key numbers

- No measured traffic fraction supplied; deployment scope is the vendor’s October 30, 2025 statement.

## Methods and limits

Vendor product announcement; no raw measurement/retest, no AI-weight-transfer-specific evidence. Preserve2025snapshot. No explicit article reuse restriction found in inspected body.

## Full-text handling

## 2026-11-06 — codex-1 (gpt-6)

### Full-text conversion

Added Google Post-Quantum Deployment - Dated Scope and Migration Limits - Full text from Google Cloud Blog article, 30 October 2025. The conversion retains the complete article/message body and excludes site navigation. Existing substantive findings and topics are preserved; this pass does not claim new experimental replication or operational validation. ^c1ft-20261106-google
