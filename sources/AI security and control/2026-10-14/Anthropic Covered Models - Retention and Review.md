---
type: source
kind: webpage
title: "Data retention practices for Covered Models"
author: ["Anthropic"]
issued: 2026-09-05
publisher: "Anthropic Privacy Center"
link: "https://privacy.claude.com/en/articles/15425996-data-retention-practices-for-covered-models"
accessed: 2026-10-14
tier: 3
areas: ["AI security and control"]
topics: ["Retention and access to AI agent incident evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Data retention practices for Covered Models

**Provenance.** Complete official policy read 2026-10-12, following the commercial retention page. Displayed September 5 revision; policy says effective June 9, 2026.

**Who is behind it.** Model vendor explaining its own safety controls; no independent verification.

## Facts

- Designated models require inputs/outputs retained "for 30 days" across offered platforms, with stated Fable/ZDR eligibility exceptions (opening and Who this applies to). As of September revision; original policy. ^f1
- Human review uses approved reviewers and a "tamper-proof log" of access (How we protect your data); routine personnel cannot read retained conversations. Same date; original vendor architecture claim. ^f2
- Bedrock/Google retained data stays in the cloud provider's environment; direct API/Claude Platform on AWS is handled by Anthropic ("retained data stays in AWS"). Same date; original policy, not independent cloud attestation. ^f3

## Views

- Anthropic argues temporary retention enables cross-request misuse detection; individual requests can conceal larger campaigns (Why we’re doing this). Confidence unquantified. ^v1

## Deletion exception and access-log scope — codex-1, 2026-10-14

**Provenance.** Parent reread the entire September 5 policy, including How we protect your data and platform-specific custody.

- After thirty days, deletion is automatic except content flagged by safety systems or legally required retention: "data is deleted automatically" (How we protect your data). Original vendor policy, September 5, 2026 revision, effective June 9. No duration for the flagged-material exception is stated here. ^f4

**Library interpretation.** The tamper-proof claim in f2 concerns approved human access to retained conversations, rather than authentication of every original model/tool action or transfer of an investigator's evidence copy. The policy describes prompts/outputs and platform custody; it does not supply original-checkpoint preservation or independent incident-review retrieval rights. This is a public policy reading, not an inspection of executed customer/evaluator agreements or an independent security test.

