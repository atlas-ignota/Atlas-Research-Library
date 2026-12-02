---
type: source
kind: standard
title: "Verifiable Credentials Data Model v2.0"
author: ["Sporny, Manu", "Longley, Dave", "Chadwick, David", "Herman, Ivan", "W3C Verifiable Credentials Working Group"]
issued: 2025-05-15
publisher: "World Wide Web Consortium (W3C)"
link: "https://www.w3.org/TR/2025/REC-vc-data-model-2.0-20250515/"
accessed: 2026-10-12
license: "W3C permissive document license"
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

# Verifiable Credentials Data Model v2.0

**Provenance.**
- The W3C Recommendation of 15 May 2025 (the dated version linked). The latest-version address is https://www.w3.org/TR/vc-data-model-2.0/, and the header notes "Errata exists". It has no DOI, so the bibliographic fields come from the page.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the following with `fetch-source`:
  - the front matter and status, §1.1 What is a Verifiable Credential, §5.1 Trust Model and §5.9 Authorization;
  - §§8.5–8.9 of the privacy considerations, §9.5.3 Spoofing Attack and the Acknowledgements.
- The normative data-model sections were not read.
- All five of the dot's quotes are verbatim. One location was corrected: abstract claims are §8.8 ("Favor Abstract Claims"), not §8.9. The dot's "Library inference" was removed.
- Lowered from tier 1 to 2: a general data-model standard.

**Who is behind it.**
- The W3C Verifiable Credentials Working Group.
  - Editors: Manu Sporny (Digital Bazaar), Ted Thibodeau Jr (OpenLink Software), Ivan Herman (W3C), Gabe Cohen (Block) and Michael B. Jones (Invited Expert).
  - Authors: Sporny, Dave Longley (Digital Bazaar), David Chadwick (Invited Expert) and Herman.
- Funding: "Portions of the work on this specification have been funded by the United States Department of Homeland Security's Science and Technology Directorate under contracts". Nine contracts are listed, plus the National Science Foundation under NSF 22-572 (Acknowledgements).
- Standards work with heavy industry participation.

## Facts

- **Verifiable does not mean true.** "Verifiability of a credential does not imply the truth of claims encoded therein". A verifier instead "validates the included claims using their own business rules" (§1.1). ^f1
- **Trust in issuers is left out.** "How verifiers decide which issuers to trust, and for what data or purposes, is out of scope for this recommendation" (§5.1). The standard therefore says nothing about identity-proofing quality or one-credential-per-person issuance. ^f2
- **No authorization.**
  - "Authorization is not an appropriate use for this specification without an accompanying authorization framework" (§5.9).
  - The data model "does not include a mechanism to ascertain the authorization of presented credentials" (§9.5.3 Spoofing Attack).
  ^f3
- **Unlinkability has limits.**
  - "Unlinkability is not a complete solution": even with unlinkable signatures, a credential "might contain other information that undermines the anti-correlation properties of the cryptography used" (§8.5, note).
  - Separately, "Using verifiable credentials cannot prevent the use of these other tracking technologies" such as IP tracking and browser fingerprinting (§8.7).
  ^f4
- **Data minimization.**
  - Issuers are encouraged to limit credential content "to the minimum required by potential verifiers for expected use" (§8.9).
  - They are also encouraged to use abstract claims such as `ageOver` in place of a birthdate (§8.8).
  - Selective disclosure is "considered best practice" (§8.9).
  ^f5
- **The relevant sections are non-normative.** §1.1, §5.1, §5.9 and §§8.5–8.9 are each marked "This section is non-normative". The conformance section adds that "all authoring guidelines, diagrams, examples, and notes in this specification are non-normative". ^f6

## Views

- **The Working Group: decoupling issuers from verifiers widens choice.** By separating issuer and verifier expectations, "a more flexible and dynamic trust model is created, such that market competition and customer choice is increased" (§5.1). ^v1
- **The Working Group: authorization will be layered on top.** The group "did consider authorization use cases" and "is pursuing that work as an architectural layer built on top of this specification" (§5.9). ^v2
- **The Working Group: prefer unlinkable presentations.** Where strong anti-correlation is needed, "verifiers are encouraged to prefer verifiable presentations that use this technology" (unlinkable disclosure such as BBS; §8.5). "Privacy-respecting systems ought to aim to prevent the combination of other tracking technologies with verifiable credentials" (§8.7). ^v3

## Summary

This is the core W3C standard for expressing credentials (a driver's licence, a degree, an age attestation) as machine-verifiable, tamper-evident data. It involves three roles: issuer, holder and verifier.

It matters mostly for what it explicitly does not do.
- A credential that verifies proves only that it is authentic and current. It does not prove that its claims are true. The verifier still applies its own rules.
- Which issuers to trust, and for what, is out of scope. So is whether an issuer proofed the subject carefully or limits people to one credential.
- Authorization is out of scope too. The data model gives no way to tell whether a presenter is entitled to present a credential, which bears directly on AI agents presenting credentials for people.
- The privacy sections concede that unlinkable signatures do not stop correlation through credential content, metadata, identifiers or device tracking. They recommend minimization, abstract claims (`ageOver`) and selective disclosure.

All of this sits in non-normative sections, and none of it measures what implementations achieve. The label "verifiable credential" therefore certifies a data format and a proof of origin. Issuer assurance, uniqueness, authorization and privacy each have to be established separately: by trust frameworks such as [[Digital Wallets - Trust Frameworks - Governing the Ecosystem]], by identity-proofing standards such as [[Digital Identity Guidelines - Identity Proofing and Enrollment (NIST SP 800-63A-4)]], and by proof systems such as [[Vega - Low-Latency Zero-Knowledge Proofs over Existing Credentials]]. Funding for parts of the work came from the US Department of Homeland Security and the NSF.

## Key numbers

- Recommendation dated 15 May 2025 (header).
- Funding: nine DHS Science and Technology Directorate contracts plus NSF 22-572 (Acknowledgements).
- No empirical results. It is a data-model specification.

## Methods and limits

- **Not evidence of outcomes.** A specification is not evidence that implementations meet its privacy aims. Implementation conformance is tracked in a separate test-suite report, which was not read.
- **Non-normative content.** The trust-model, authorization and privacy sections are non-normative guidance.
- **Partial read.** Only selected sections were read.
