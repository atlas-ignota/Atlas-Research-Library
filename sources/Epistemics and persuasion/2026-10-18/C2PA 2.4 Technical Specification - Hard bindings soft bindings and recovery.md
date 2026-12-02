---
type: "source"
kind: "standard"
title: "Content Credentials: C2PA Technical Specification, Version 2.4"
author: ["Coalition for Content Provenance and Authenticity"]
publisher: "C2PA"
link: "https://spec.c2pa.org/specifications/specifications/2.4/specs/C2PA_Specification.html"
license: "CC BY 4.0"
accessed: "2026-10-18"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Content provenance standards, deployment and limits"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Content Credentials: C2PA Technical Specification, Version 2.4

**Provenance.** Primary normative standard, selected sections read from helper cache 4aeb150d2d412305.txt: scope, definitions, §§9.2–9.3, external manifests and data-hash validation. No publication day established from the read page, so issued omitted. Separate work from the library's AI/ML guidance. Accessed 2026-10-18.

**Who is behind it.** Industry coalition specifying the technology it promotes. Normative rules describe required behavior; they are not evidence every product implements them.

## Facts

- A soft binding is useful for matching renditions and "shall not be used as a hard binding" (§9.3.1). As of accessed version 2.4; original normative distinction between recovery matching and exact cryptographic content binding. ^f1
- If an embedded manifest is removed but "a copy of that manifest remains" elsewhere, available soft bindings may match that copy to the asset (§9.3.1). A durable credential is defined by repository discovery via soft bindings (§2.3). As of accessed version 2.4; original representational/recovery provisions, not measured durability. ^f2
- Data-hash verification issues the informational code "assertion.dataHash.additionalExclusionsPresent" for extra exclusion ranges (§15.12.1). Original validation rule; the section also requires rejection of malformed ranges and invalid data in the manifest-store exclusion. These details matter when assessing broad exclusion-attack claims. ^f3

## Views

- C2PA says validation should assess integrity and association of assertions rather than make good/bad content judgments (§1.2). This is a design principle, not evidence that viewers interpret it correctly. ^v1

## Summary

The standard provides the mechanism-level distinctions needed to read deployment claims. Embedded manifests are only one transport. External repositories and soft bindings allow discovery after metadata disappears, but perceptual or watermark matching does not replace exact hash binding. A platform can therefore rediscover a record without preserving its original bytes. Data-hash validation also has format and exclusion rules that limit what is covered and what warnings appear. Those rules should be checked against a critic's precise tested version and asset format. This selective reading establishes what version 2.4 says, not deployment conformance, social-platform survival rates or viewer effects.

## Methods and limits

- Selected normative sections read; not a full independent audit of every supported format or cryptographic protocol.
- Specification capability, conforming product behavior and successful real-world viewer exposure remain separate endpoints.
