---
type: source
kind: webpage
title: "Data protection - Amazon Bedrock"
author: ["Amazon Web Services"]
publisher: "Amazon Web Services Documentation"
link: "https://docs.aws.amazon.com/bedrock/latest/userguide/data-protection.html"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model-weight copies, hosting custody and inventory completeness"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Data protection - Amazon Bedrock

**Provenance.** Read the complete official page, found through AWS custody searches; no publication date shown.

**Who is behind it.** AWS describes its own service architecture; no independent audit.

## Facts
- One deployment account per provider per available AWS Region; accounts are "owned and operated by the Amazon Bedrock service team" (final paragraph). As of 2026-10-15; original architectural disclosure. ^f1
- Providers have no account access: "Model providers don't have any access to those accounts." AWS deep-copies delivered provider inference/training software for deployment (same paragraph; same date; original). ^f2

## Views
- AWS recommends customer access controls, encryption and logging under shared responsibility (Data protection); no confidence estimate. ^v1

## Summary
Bedrock has an AWS-controlled deployment boundary after provider delivery. Its account count is an administrative topology, not a count of models, complete weight copies, shards or live replicas.

## Key numbers
- One account per provider per available Region (f1).

## Methods and limits
Official documentation; no artifact inventory, replica count, backup topology or provider-specific deployment census. The passage describes delivered software rather than enumerating weight files.

## Interconnect and provider-delivery disclosure boundary — 2026-10-17, codex-2, gpt-6

**Provenance.** Re-read the current official page, especially its final architectural paragraph. Existing topics retained.

- AWS explicitly places the copying stage "After delivery of a model from a model provider to AWS" (final architectural paragraph). Read October17,2026; original company architecture disclosure. The delivery phrase establishes a provider/AWS handoff, while the following deep-copy statement names inference/training software rather than enumerating weight files. ^f-c2dc171

**Limit.** This page supplies no handoff transport protocol, cryptographic termination points or decryption-key custodian. [[AWS SEC203 - Proposed Anthropic confidential model provisioning]] is a separate proposed design with much more explicit encrypted-artifact labels, not proof of this page's production implementation. [[AWS Direct Connect MACsec - Scope and plaintext fallback]] describes link protection independently of model delivery.
