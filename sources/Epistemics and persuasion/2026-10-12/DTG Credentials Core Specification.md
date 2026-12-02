---
type: source
kind: standard
title: "DTG Credentials Core Specification"
author: ["Gore, Glenn", "Kolpondinos, Martina", "Leon, Alberto", "Miller, Brendan A.", "Reed, Drummond", "Turk, Geoff", "Trust Over IP Decentralized Trust Graph Working Group"]
publisher: "Trust Over IP (ToIP), Decentralized Trust Graph Working Group"
link: "https://trustoverip.github.io/dtgwg-cred-spec/"
accessed: 2026-10-12
license: "CC BY 4.0 (specification text); Apache 2.0 (source code)"
tier: 2
areas: ["Epistemics and persuasion", "AI policy and governance"]
topics: ["Personhood credentials and remote identity verification"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# DTG Credentials Core Specification

**Provenance.**
- A Trust Over IP working-group specification published on GitHub Pages. The header gives "Document Status: Working Draft 0.6.0" and "Version: 1.0". The 1.0 is the release the draft is converging toward, not one that has been ratified.
- It supersedes the v0.3 proposal draft. The page shows "Copyright © 2026" but no publication date, so `issued` is left out. The page is mutable, and the version read is the one live on 2026-10-12.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the following with `fetch-source`:
  - the front matter, Introduction, Related Specifications and Specification Versioning;
  - the Correlation Scope section, the delegation glossary entry and Supporting Concepts (PHC, trust registries, zero-knowledge);
  - the Security, Privacy and Governance Considerations, Conformance and Acknowledgements.
- The credential schemas, examples and the detailed VAC/VSC sections were not read.
- All five of the dot's quotes are verbatim. One location was corrected: "Personhood laundering" sits under Security Considerations › Delegation (VDC), not at a numbered "item 15". The dot's "Library inference" was removed.
- Lowered from tier 1 to 2: an unratified working draft. Its value is in its distinctions and warnings, not in any record of deployment.

**Who is behind it.**
- The editors and their affiliations:
  - Glenn Gore (Affinidi Pte Ltd);
  - Martina Kolpondinos (Kosma Connect);
  - Alberto Leon and Brendan A. Miller (Applied Technology Lab at Harvard University);
  - Drummond Reed (First Person Cooperative);
  - Geoff Turk (ic3 Software).
- The contributors are Sankarshan Mukhopadhyay (QBF Consulting LLP) and the working group's participants.
- It is produced under the Joint Development Foundation charter for ToIP, an industry and community standards body. Several editors work for identity firms that could implement it.
- No funding or competing-interest statement appears.
- The Introduction cites Adler et al. 2024 ([[Personhood Credentials - Artificial Intelligence and the Value of Privacy-Preserving Tools to Distinguish Who Is Real Online]]) for zero-knowledge proof of personhood.

## Facts

- **Scope.** It defines "seven DTG Core Credential types, expressed as W3C verifiable credentials". They cover a graph of trust relationships among "people, communities, devices, and software agents (including AI agents)" (Abstract). ^f1
- **Not ratified.** Version 1.0 is "the release this Working Draft is converging toward; it is not yet ratified" (Specification Versioning). "Before this Working Draft’s first ratification, a breaking change MAY be released as a MINOR increment" (Compatibility Rules). "Conformance test suites for this specification have not yet been defined" (Conformance Tests). ^f2
- **Personhood is set by governance, not by format.**
  - A personhood credential is a community-issued membership credential from a community whose governance enforces "Real human personhood" and "Exactly one membership per person".
  - "PHC status is determined by governance and trust registries, not by credential structure". A "PersonhoodCredential" type label is only "a non-authoritative hint" (Supporting Concepts › Personhood Credentials (PHC)).
  ^f3
- **Delegation is not authority.**
  - Under the delegation credential's definition: "Neither implies the other", and "a delegate cannot do in the delegator’s name what the delegator could not do itself" (Terminology, "verifiable delegation credential").
  - Security Considerations warns that a verifier "that treats a valid VDC as sufficient grounds to proceed lets a delegate do in the delegator’s name what the delegator could not do itself" (Delegation (VDC)).
  ^f4
- **Personhood laundering.**
  - A verifier that cannot tell delegate from delegator "may credit an agent with its principal’s personhood, and may credit several agents of one person as several people".
  - Verifiers "must treat an act performed under a VDC as an act by the delegate in the delegator’s name — never as an act by the delegator in person". Communities "should state whether delegated acts are recognized at all" (Security Considerations › Delegation (VDC), "Personhood laundering via delegation").
  ^f5
- **The privacy machinery is not yet specified.**
  - An editor's note says the listed zero-knowledge predicates "are requirements on the schemas rather than constructions" and "should not be read as describing machinery that exists today".
  - Four predicates rest on a common-control primitive that "no DTG specification yet defines".
  - Until that exists, requirements are checked by presenting the credentials themselves: "The cost is privacy rather than correctness".
  - Digest values are unsalted, so "a digest over low-entropy content can be reversed by enumeration" (Supporting Concepts › Zero-Knowledge and Selective Disclosure).
  ^f6
- **Privacy limits outside the holder's control.**
  - "A declared scope binds its holder’s own disclosure. It does not bind what a counterparty does with the identifier once disclosed." A community issuing memberships "MUST therefore publish ... whether member identifiers are disclosed beyond the VTA and to whom" (Correlation Scope › Scope the holder cannot declare alone).
  - Revocation checks leak too: "whoever hosts the status list learns which verifier checked which credential, and when" (Privacy Considerations › Delegation and authority chains).
  ^f7
- **Informative sections bind verifiers.** Security, Privacy and Governance Considerations and Supporting Concepts are each marked "This section is informative". Conformance nonetheless requires a conforming verifier to "implement the verification requirements of the Security Considerations" (Conformance Targets). ^f8

## Views

- **The editors: zero-knowledge presentation should be the default.**
  - ZKPs are "the only inherently privacy-preserving option for proof of personhood with DTG credentials" (Introduction, citing Adler et al. 2024).
  - "Implementations should use ZKP presentation by default so that privacy preservation does not require any extra effort on behalf of users" (Privacy Considerations › Disclosure).
  ^v1
- **The editors: ship the rules before the zero-knowledge form exists.** "Implementations should not defer shipping a rule of this specification on the grounds that its zero-knowledge form is unspecified" (Zero-Knowledge and Selective Disclosure). They accept the privacy cost in the meantime. ^v2
- **The editors: policy belongs to each community.** "This specification deliberately delegates most policy decisions to the governance frameworks of individual VTCs and VTNs" (Governance Considerations). This includes identity-proofing requirements and "whether delegated acts are recognized at all where personhood is required". ^v3

## Summary

The specification sets out W3C-style verifiable credentials for a "decentralized trust graph" of people, communities, devices and AI agents. There are seven credential types, covering relationships, community membership, delegation, invitation, personas, signed statements and authority.

The draft matters less for its schemas than for three distinctions that it states carefully.

- **Personhood.** A credential counts as a personhood credential only because the issuing community's governance promises one membership per real human. Nothing in the data structure enforces this.
- **Delegation and authority.** These are separate questions. Being appointed to act in someone's name says nothing about whether the act is permitted, and a verifier must check both.
- **Personhood laundering.** The draft names a specific failure: crediting an AI agent with its principal's personhood, or counting several agents of one person as several people. It tells verifiers never to treat a delegated act as the principal acting in person.

The draft is candid about what is missing. Its zero-knowledge predicates are requirements, not constructions. A primitive needed for four of them (proving that two identifiers are under common control) is not yet defined, and some digests are unsalted. Until that work lands, holders satisfy predicates by disclosing the credentials, which costs privacy. It also notes privacy leaks that no holder setting can fix: what a community does with member identifiers, and who learns of revocation-status lookups.

Most policy (who may issue, identity-proofing levels, whether delegated acts count) is pushed to each community's governance framework. No conformance tests exist yet.

## Key numbers

- Seven core credential types (Abstract; Introduction).
- Document Status: Working Draft 0.6.0. Target Version: 1.0, not ratified (header; Specification Versioning).
- Four zero-knowledge predicates depend on an undefined common-control primitive (Zero-Knowledge and Selective Disclosure).
- Conformance test suites: none defined yet (Conformance Tests).

## Methods and limits

- **A design document, not evidence.** It contains no implementation results, adoption figures or security analysis.
- **Mutable and unratified.** Breaking changes may still arrive as minor versions before ratification.
- The personhood, security and privacy material sits in sections marked informative, although Conformance pulls the security checks in for verifiers.
- **Interested editors.** The editors come from identity companies and a Harvard lab. The text read gives no independent review.
- **Partial read.** The detailed credential schemas and VAC/VSC sections were not read.
