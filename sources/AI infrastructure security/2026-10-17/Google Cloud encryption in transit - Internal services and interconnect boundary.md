---
type: "source"
kind: "webpage"
title: "Encryption in transit for Google Cloud"
author: ["Google Cloud"]
publisher: "Google Cloud Documentation"
link: "https://docs.cloud.google.com/docs/security/encryption-in-transit?hl=en"
accessed: "2026-10-17"
license: "CC BY 4.0; code samples Apache 2.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Datacentre transport encryption and interception boundaries"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Encryption in transit for Google Cloud

**Provenance.** Read the official whitepaper's scope, VM networking, service-to-service encryption and ALTS/PSP sections. Page explicitly describes its substantive content as last updated April 2025, despite retrieval in2026; issued omitted because no first-publication date is verified. Full text: Google Cloud encryption in transit - Internal services and interconnect boundary - Full text.

**Who is behind it.** Google's own architecture description; scope-specific platform claims, not an independent test or a Gemini weight-transfer disclosure.

## Facts
- The whitepaper says it "doesn't apply" to customer-to-Google data-centre interconnects from its scope (opening). Read October 17, 2026; source says status as of April 2025; original scope statement. ^f1
- Private-IP VM traffic within/across peered VPCs is encrypted at the network layer; external-IP connections "aren't automatically encrypted" (Google Cloud virtual network authentication and encryption). Same status; original platform claim. ^f2
- Internal service traffic is protected by ALTS; SmartNICs allow PSP offload. Google states "Google infrastructure uses PSP to encrypt traffic within and between our data centers" (Network encryption using PSP). Same status; original implementation assertion. ^f3

- ALTS defaults to "AES-128-GCM"; lowest-level storage uses "AES-256" (Application layer transport security). Same status/access dates; original cipher specification. ^f4

## Views
- Google recommends additional customer controls according to path and application needs (opening/VM connectivity); no quantified residual-risk result. ^v1

## Summary
This fills the internal-network half left outside the Cloud Interconnect MACsec document. Service identities, authenticated key establishment and transport offload are different mechanisms from edge-link MACsec. Its separate treatment of private and external IP addressing also shows why a broad transit-encryption statement needs a path-specific interpretation. These controls are cloud infrastructure disclosures; the source does not map a specific developer's model checkpoint through them.

## Key numbers
- ALTS default AES-128-GCM; lowest-level storage uses AES-256 (Application layer transport security). Cipher specification, not measured protection.

## Methods and limits
Architecture whitepaper, mutable webpage with its own April 2025 content-date caveat. No route inventory or weight-decryption key custody supplied.
