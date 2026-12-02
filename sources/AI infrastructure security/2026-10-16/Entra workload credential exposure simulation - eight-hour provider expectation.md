---
type: "source"
kind: "webpage"
title: "Simulate risk detections in Microsoft Entra ID Protection"
author: ["Microsoft"]
issued: "2026-05-28"
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-simulate-risk"
accessed: "2026-10-16"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Machine-identity abuse detection and cloud monitoring"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Simulate risk detections in Microsoft Entra ID Protection

**Provenance.** Read the original provider simulation guidance, particularly Leaked Credentials for Workload Identities. Last updated May 28, 2026. No simulation was executed; no credential was created or published in this review.

**Who is behind it.** Microsoft offers a product test procedure. Authoritative about its intended test, commercially interested; no repeated experimental results are supplied.

## Facts

- Workload simulation uses a deliberately exposed application credential in a public GitHub commit, with the application disabled first: "Ensure you disable the application" (Simulate Leaked Credentials in GitHub for Workload Identities). As read October 16, 2026; original provider procedure. It tests exposure detection rather than use of the secret to act maliciously. ^f1
- The expected result is "In about 8 hours, you're able to view a leaked credential detection" including the commit URL (same section). As read October 16, 2026; original provider expectation, no measured trial count/distribution or guarantee. ^f2

## Views

- Microsoft presents simulations as a way to populate reports and test risk policies (opening). It does not claim that a successful leaked-secret test validates behavioural detection of in-role abuse. ^v1

## Detection measures and limits

Discoverer: Microsoft leaked-credential service, with operator checking a report. Ground truth: the operator deliberately publishes a test artifact; the document reports no completed trials. Detection rate/FAR: absent. Time: about eight hours is a provider expected exposure-to-report interval, not measured abuse TTD. User-sign-in simulations elsewhere on the page have different timings and must not be borrowed as workload-identity metrics.
