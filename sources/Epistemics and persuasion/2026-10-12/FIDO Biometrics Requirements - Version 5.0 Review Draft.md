---
type: source
kind: standard
title: "FIDO Biometrics Requirements (Version 5.0, Review Draft, 1 September 2026)"
author: ["Schuckers, Stephanie", "FIDO Alliance"]
issued: 2026-09-01
publisher: "FIDO Alliance"
link: "https://fidoalliance.org/specs/biometric/requirements/Biometrics-Requirements-v5.0-rd02-20260901.html"
accessed: 2026-10-12
license: "Review-only permission; no derivative works (Status of This Document)"
tier: 2
areas: ["Epistemics and persuasion", "AI policy and governance"]
topics: ["Remote identity proofing and biometric injection resistance"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# FIDO Biometrics Requirements (Version 5.0, Review Draft)

**Provenance.**
- What it is: the FIDO Alliance's requirements and test procedures for two certification programmes: biometric components of FIDO authenticators, and "Face Verification for Remote Identity Verification (IdV - Face)".
- Version: the review draft dated 1 September 2026; the URL marks it "rd02". The revision history lists version 5.0 on 2026-07-07. The previous published version is v4.1 (final draft, 2025-01-06), which was not read.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the following with `fetch-source` and checked all four of the draft's quoted facts, which all held:
  - the status, revision history and introduction;
  - §3 (requirements, levels, target of evaluation, FAR/FRR, PAD, injection, demographic option);
  - §§5.1.3 and 6.2.4–6.2.5;
  - Appendix A (PAI species for face).
- Fingerprint, iris and voice detail and the reporting sections were skimmed only.
- Lowered from tier 1 to 2: a draft standard, important for scope but not a performance source.
- `full-text: unavailable` because the document says: "This is a Review Draft Specification and is not intended to be a basis for any implementations as the Specification may change. Permission is hereby granted to use the Specification solely for the purpose of reviewing the Specification. No rights are granted to prepare derivative works of this Specification." (Status of This Document.)

**Who is behind it.**
- The FIDO Alliance, an industry association whose certification programmes vendors enter. The document is owned by its Biometrics Working Group.
- Current editor: Stephanie Schuckers, listed as "University of North Caroline at Charlotte" [sic]. Former editors came from the FIDO Alliance, iProov, Amazon and NIST. Michael Schuckers is acknowledged for statistics advice.
- Stephanie Schuckers co-wrote the GSA field study [[A large-scale study of performance and equity of commercial remote identity verification technologies across demographics]], so the same researchers shape evaluation and certification.
- The vendor is the "Party seeking certification. Responsible for providing the testing harness" (§2.5), and vendors define allowed integrations and thresholds. Testing is by FIDO-accredited third-party laboratories (§2.5).

## Facts

- **Status.** "This document was published by the FIDO Alliance as a Review Draft Specification" and "is intended to become a FIDO Alliance Proposed Standard" (Status). Version 5.0 "Added details for alignment with NIST 800-63-4; Replaced Monk Skin Tone with Colorimetric Skin Tone Scale" (Revision History). ^f1
- **Scope of IdV - Face.** In scope: matching a selfie to the face image on an identity document, and presentation attack detection. Out of scope: "Automatically verifying identity document authenticity", which is covered by [[Document Authenticity Verification Requirements]] (§2.2). Version 4.0 (2024-04-17) introduced the IdV - Face programme (Revision History). ^f2
- **Levels (§3.2, table).**
  - Level 1: 25 subjects for false accept and false reject rates (FAR/FRR); lab-tested FAR 1% and FRR 7%; documented vendor self-attestation of FAR ≤ 1/10000 is mandatory.
  - Level 2: 245 subjects; FAR .01% and FRR 1%.
  - PAD at both levels: 15 subjects, impostor attack presentation accept rate (IAPAR) "7% (per species), 4% (all species)", with 6 Level A and 8 Level B species.
  - "For IDV Face, Level 2 meets the thresholds that are required for NIST 800-63A-4, Section 3.11 #8" (§3.2). See [[Digital Identity Guidelines - Identity Proofing and Enrollment (NIST SP 800-63A-4)]]. ^f3
- **Statistics.** A system passes "if the upper bound of the 80% one-sided confidence interval derived from the bootstrap distribution is less than 1:10,000" (§5.1.3.1). In FIDO's simulation, 245 subjects give 298,900 impostor comparisons, and passing at the 80% bound corresponds to 23 errors, a mean FAR of about 1:13,000 (§5.1.3.1, table). ^f4
- **FAR is zero-effort only.** "This metric does not provide any information on how the TOE would behave in cases where an attacker mounts a dedicated attack" (§3.4.3). ^f5
- **Injection attacks (deepfakes fed past the camera).**
  - The draft describes the threat: "The attacker is attempting to use prior captured data or deepfake data in order to appear as if the real person is present at the time of capture" (§3.5.3).
  - The requirement is documentation only: "The vendor SHALL document the security protections implemented around the TOE to protect from injection and replay attacks", and "The FIDO certified Laboratory SHALL verify that the documentation meets the requirement" (§3.5.3).
  - On future testing: "Future drafts may include more extensive evaluation which could include penetration testing by the FIDO certified laboratory" (§3.5.3).
  - The NIST-derived note adds: "Additional independent laboratory testing around injection attacks is not required by NIST 800-63-4A at this time" (§3.5.3). ^f6
- **Deepfakes in PAD testing.**
  - Level A face attacks include "videos created by readily available, inexpensive deepfake tools which can animate a face based on a single photograph of an individual", displayed on a device to the camera.
  - "Injection attacks are out of scope for PAD testing" (Appendix A, PAI Species for Face).
  - The laboratory "SHALL select six Level A and eight Level B Presentation Attack Instrument Species to be used in the evaluation" (§6.2.5). Level C (silicone masks, more sophisticated deepfakes) is described in Appendix A but is not part of the required selection. ^f7
- **Rate limits and demographics.**
  - Rate limits: "IdV Face Verification solutions SHALL rate-limit user verification to a maximum of 5 transactions", but "For the purposes of biometric certification testing, rate limiting SHOULD be turned off" (§3.5.2.2).
  - Demographic testing is optional. Where chosen, FRR must be below 6% in each age, gender and skin-tone group (§3.6, §3.6.1). ^f8

## Views

- **FIDO Alliance: vendors over-engineer to pass.** The thresholds assume that "if a requirement is set at X%, vendors will target much stricter than X% to ensure that they do not risk not passing due to variability from one test to the next" (§3.4; restated for IAPAR in §3.5). This is a stated assumption, not evidence. ^v1
- **FIDO Alliance: challenge-response helps against injection.** "there are biometric-oriented approaches that provide an additional layer of security for injection attacks that typically involve challenge response of the biometric sample". Examples given are random colour illumination, unannounced phrases and visual nonces, which "may help prevent attacks, particularly those less sophisticated" (§3.5.3). ^v2

## Summary

This draft defines what a FIDO "IdV - Face" certificate means for remote identity verification: matching a selfie to the photo on an ID, plus liveness. Level 2 needs 245 test subjects and an FAR below 1 in 10,000 at the upper bound of an 80% one-sided bootstrap interval, with FRR below 1%. Liveness is tested on 15 subjects with six simple and eight moderate attack types. Each type must succeed no more than 7% of the time, and no more than 4% overall. The cheap-deepfake video replayed to a camera is now an explicit Level A attack.

- **Injection.** The main deepfake route, feeding synthetic video directly into the capture pipeline, is handled only by the vendor documenting its protections and the laboratory checking that documentation. Penetration testing is a possibility for "future drafts".
- **Sophisticated attacks.** Level C attacks are not in the required test set.
- **Small and lenient tests.** The FAR measures zero-effort impostors only. The PAD sample is small, and the confidence level is 80%, not 95%.
- **Fairness.** Demographic testing is optional.

A FIDO face-verification badge is therefore evidence of baseline matching and presentation-attack performance under test conditions. It is not evidence of independently tested resistance to injected deepfakes. Version, level, reference type (document photo versus NFC chip image) and the laboratory report all matter. Independent comparative data on the same components are in [[Results for 2025 Remote Identity Validation Rally Presentation Attack Detection Track]] and [[Results for 2025 Remote Identity Validation Rally Selfie Match to Document Track]].

## Key numbers

- IdV - Face Level 1: 25 subjects, FAR 1%, FRR 7%. Level 2: 245 subjects, FAR .01%, FRR 1% (§3.2).
- PAD: 15 subjects; 6 Level A and 8 Level B species; IAPAR ≤ 7% per species and < 4% across species (§3.2, §3.5.1.2).
- Confidence: 80% one-sided bootstrap upper bound. Passing corresponds to 23 errors in 298,900 comparisons, a mean FAR of about 1:13,000 (§5.1.3.1).
- Optional demographic test: FRR below 6% per group (§3.6.1).
- Production rate limit: 5 transactions (§3.5.2.2).

## Methods and limits

- **Draft status.** This is a review draft, explicitly not for implementation. Certified products may have been tested under v4.x, which was not read.
- **Requirements, not results.** The document holds no performance results. Actual outcomes are in laboratory reports, which are not public here.
- **Vendor-controlled settings.** Vendors set thresholds, allowed integrations and test harnesses, and the laboratory tests the configuration supplied.
- **Small samples, low confidence.** The PAD sample (15 subjects) and the 80% confidence level are small and lenient compared with the DHS rally's hundreds of volunteers.
