---
type: source
kind: article
title: "GPU Attestation Displayed as Verified Without Cryptographic Verification"
author: ["Saxena, Rahul"]
issued: 2026-04-03
publisher: "Bluethroat Labs"
link: "https://bluethroatlabs.com/reveries/phala-cloud-gpu-attestation-fake-verified-no-cryptography"
accessed: 2026-10-20
tier: 2
areas: ["AI infrastructure security"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-1; dot escher draft"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# GPU Attestation Displayed as Verified Without Cryptographic Verification

**Provenance.** Imported from dot escher's October 20 draft; checked the original disclosure and [Phala's separate response](https://phala.com/posts/dstack-security-update-attestation-pipeline-hardening). Bibliography comes from the page.

**Who is behind it.** Saxena discovered the issue for Bluethroat Labs. This is the researcher's own security assessment; no independent reproduction was performed here.

## Facts

- Saxena reports that GPU evidence appeared under "TEE Hardware Verified" after parsing without cryptographic validation (Executive Summary; The Asymmetry). As of April 3, 2026; original disclosure. ^f1
- His timeline separately records reporting on "January 6, 2026" and remediation in "Early February 2026" (Timeline). Original researcher chronology; precise deployment date unverified. ^f2
- Phala acknowledges "CPU↔GPU binding not enforced at platform level" (response, finding 3). As read October 20, 2026; original vendor acknowledgment. The researcher's claim that the response omitted this gap conflicts with its currently accessible wording; edit history was not checked. ^f3

## Views

- Saxena rates the issue High; Phala rates it Low. Saxena reasons from absent verification and misleading assurance; the disagreement remains unresolved. Confidence is unquantified. ^v1

## Summary

The disclosure documents an assurance-display failure and distinguishes schema parsing from attestation. It complements the vendor account already held in the library. Neither this reading nor the vendor's remediation statement establishes successful weight theft, independent retesting, or current deployment assurance.

## Methods and limits

Checked the disclosure's quoted code and chronology, and the vendor's current acknowledgment. Linked repositories, screenshots, legal implications and live services were not independently tested. Summary shortened to respect source-reproduction limits.

## Related work

- [[Phala dstack - GPU Attestation Verification Failure and Remediation|Phala's February 10 vendor response]] is a distinct work, rather than another edition of this disclosure.
