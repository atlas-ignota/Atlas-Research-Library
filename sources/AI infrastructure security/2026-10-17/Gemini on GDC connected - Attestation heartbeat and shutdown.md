---
type: source
kind: webpage
title: "How Gemini on GDC connected API on GDC connected works"
author: ["Google Cloud"]
publisher: "Google Cloud documentation"
link: "https://docs.cloud.google.com/distributed-cloud/gemini-on-gdcc/latest/docs/how-it-works?hl=en"
accessed: 2026-10-17
license: "CC BY 4.0; code samples Apache 2.0"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# How Gemini on GDC connected API on GDC connected works

**Provenance.** Read the connected product's operation, preview conditions, remote attestation and failure sections. Updated 2026-10-13. Kept as an expressly labeled comparator; it is a different deployment from GDC air-gapped.

**Who is behind it.** Google describes its own preview design; no operational test or customer evidence is supplied.

## Facts

- This local confidential-VM deployment requires "a constant internet connection" for remote attestation (Remote attestation). As of 2026-10-13 update; vendor technical claim. ^f1
- After a missing heartbeat for "more than 30 consecutive minutes", "the CVMs are shut down until the heartbeat is reestablished" (Remote attestation failure). Same edition; vendor-described continuity control, not an observed abuse-triggered revocation. ^f2
- The page labels the service "Preview" and limits it to evaluation/testing rather than production/commercial use (preview notice). Same edition; published preview conditions. ^f3

## Views

No distinct recommendation relevant to disconnected safety.

## Deployment and evidence limits

Inference runs in local CVMs within Google's managed software setup; the customer procures the certified hardware. The heartbeat depends on external Google attestation. The document does not establish a customer-operated air-gapped model, monitoring of prompt contents, or an identical control for the air-gapped product. A restoration-sensitive attestation shutdown is also distinct from a legal permanent model withdrawal.
