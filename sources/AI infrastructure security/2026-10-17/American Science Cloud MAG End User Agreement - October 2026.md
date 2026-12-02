---
type: "source"
kind: "standard"
title: "American Science Cloud Model Access Gateway End User Agreement"
author: ["American Science Cloud"]
issued: "2026-10-05"
publisher: "American Science Cloud / U.S. Department of Energy"
link: "https://docs.amsc.energy.gov/assets/files/MAG_End_User_Agreement_v1.0-8c183c2d7d23b9d61f52e2ac4817d4bb.pdf"
report-number: "Version 1.0"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model-weight copies, hosting custody and inventory completeness"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# American Science Cloud Model Access Gateway End User Agreement

**Provenance.** Original publicly posted eight-page agreement, read in full with a parallel reader and parent check of original cached text. Also read the public Getting Started process, which currently restricts onboarding to approved Genesis RFA Phase I MAG teams. No signed master agreement with individual commercial providers was obtained.

**Who is behind it.** DOE laboratories and managing contractors operate AmSC/MAG; the provisioning laboratory administers the relevant provider agreement (§1.3). Commercial providers serve models. This is an actual user acceptance instrument, not independent verification of provider retention/security behavior.

## Facts

- Its banner reads "U.S. GOVERNMENT SYSTEM. FISMA LOW, OPEN SCIENCE ONLY." (p.1). MAG sends prompts/files/inputs to commercial AI/cloud providers. As of October 5, 2026; original explicit security and data-flow scope. ^f1
- Operators are DOE laboratories and managing contractors "that operate AmSC and MAG for DOE" (§1.3, p.2). Users must be approved project members under their own identities (§4, p.3). As of October 5, 2026; original operator/eligibility terms. ^f2
- Section 5.2 forbids unauthorized extraction of protected provider components, including "model weights" (pp.3–4). As of October 5, 2026; user restriction, not a transfer of weights to researchers or evidence weights run on a DOE-owned server. ^f3
- MAG is "authorized for non-sensitive, open-science data and FISMA Low use cases" (§6.1, p.4). Classified, CUI/UCNI and export-controlled information, including EAR/ITAR and 10 CFR 810/110 material, are prohibited (§6.2, pp.4–5). As of October 5, 2026; original authorization boundary. ^f4
- MAG may record inputs/outputs and identity, IP/project/provider/model/token/transaction information (§7.1, p.5); "Authorized DOE, laboratory, and contractor personnel" may access for operation, security, auditing, investigation and records purposes (§7.2). As of October 5, 2026; original privileged record-access scope. ^f5
- Provider arrangements aim to prevent general-model training/unrelated commercial use of content, but allow some abuse monitoring/flagged-content retention; "Zero-data-retention is not guaranteed for all MAG requests" (§7.4, pp.5–6). As of October 5, 2026; original qualification, not a universal no-retention promise. ^f6
- Operators can revoke API keys, SSO/workspace access and disable models/connectors "without prior notice" (§11.4.1, p.7), and reclaim project allocations (§11.4.2). As of October 5, 2026; original enforcement rights. ^f7

## Views

- AmSC intends its institutional provider arrangements to preserve rights in user content and limit secondary use (§7.4); the agreement explicitly qualifies that intent by provider/model-specific handling and retention. ^v1

## Summary

The Model Access Gateway is a government-operated access layer to third-party models and services, with a clearly limited authorization: non-sensitive open science on a FISMA Low system. It is not evidence that frontier weights have been moved into a classified national-laboratory enclave. Its terms prohibit model extraction and require project membership, attributable identity and compliance with provider/model rules.

Inputs and outputs may be logged and reviewed by authorized DOE, laboratory and contractor personnel. Commercial providers also receive the request content under institutional arrangements. The agreement aims to prohibit general training/unrelated reuse but preserves abuse monitoring and some retention. It does not promise zero retention for every request, and using MAG does not override the prohibition on sensitive material.

Operators retain practical enforcement authority over keys, identities, allocations, models and connectors. Users cannot accept new obligations on behalf of DOE or waive negotiated institutional protections. These rules reveal more about control over service access and research content than about who can access underlying model weights: no backend weight-custody roster or provider administrator policy is disclosed.

## Key numbers

- Version 1.0, October 5, 2026; FISMA Low is a stated category, not a quantitative security measurement.

## Methods and limits

Whole agreement and [Getting Started](https://docs.amsc.energy.gov/GM-getting-started/) procedures read. The latter's account/project approval workflow establishes an onboarding process, not classified clearance. No individual provider's signed enterprise agreement, technical audit or weight-access implementation was obtained.
