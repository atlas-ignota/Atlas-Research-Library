---
type: "source"
kind: "report"
title: "Worldcoin Orb AppSec Code Review: Security Assessment"
author: ["Czarnota, Dominik","Cygan, Artur","Leightcap, Jack","Trail of Bits"]
issued: "2024-02-20"
publisher: "Trail of Bits"
link: "https://github.com/trailofbits/publications/blob/master/reviews/2023-08-worldcoin-orb-securityreview.pdf"
accessed: "2026-10-18"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Personhood credential transfer and Worldcoin security audits"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Worldcoin Orb AppSec Code Review: Security Assessment

**Provenance.** Primary commissioned audit reached from World's March 2024 announcement. Read executive summary, claims, scope and exclusions; skimmed findings/fix-review structure. Raw PDF: https://raw.githubusercontent.com/trailofbits/publications/master/reviews/2023-08-worldcoin-orb-securityreview.pdf. Filename is August 2023; comprehensive report cover dates 20 February 2024. No full text: copyright/reproduction notice, PDF p. 2, says "may not be reproduced or distributed" without written permission.

**Who is behind it.** Specialist external security firm, commissioned by Tools for Humanity for the Worldcoin Foundation; client-selected scope. External technical review, not an unaffiliated biometric field trial.

## Facts
- Review used source access and shell access to two devices; excluded "any of the back-end code" (Executive Summary, printed p. 6). Audit work dated 7–26 August 2023 there; timeline table separately starts 14 August. Original auditor account. ^f1
- Auditors found no directly exploitable violation of the scoped claims; opt-out data finding is confined to "the audited version" (Claim 1, printed p. 10). Original software assessment, not proof for all field devices or later releases. ^f2
- Explicit exclusions include "“Proving” any of the claims definitively" (Non-Goals, printed p. 9), field-device attestation, malicious employees and past/future versions. Original scope statement. ^f3

## Views
- Trail of Bits recommends hardening, native-library fuzzing and data-flow safeguards (Executive Summary). ^v1

## Summary
This is real external privacy/security scrutiny, with useful favorable findings inside a narrow scope. Backend matching was excluded. No participant cohort, duplicate-enrolment success rate or false-reject rate is reported in the reviewed assessment sections.

## Key numbers
- Two devices; six engineer-weeks (Executive Summary).

## Methods and limits
- Static/dynamic software testing; frozen version. Audit absence of an exploit is not biometric accuracy certification.
