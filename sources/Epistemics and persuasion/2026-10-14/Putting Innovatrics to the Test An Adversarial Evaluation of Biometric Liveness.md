---
type: source
kind: post
title: "Putting Innovatrics to the Test: An Adversarial Evaluation of Biometric Liveness Controls"
author: ["Citadelo"]
issued: 2026-07-14
publisher: "Citadelo"
link: "https://citadelo.com/en/blog/innovatrics-black-box-biometric-security-assessment"
accessed: 2026-10-18
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Remote identity proofing and biometric injection resistance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Putting Innovatrics to the Test: An Adversarial Evaluation of Biometric Liveness Controls

## Provenance

Imported from the dot draft `Citadelo Innovatrics Evaluation - Failed Injection Attempts Are Bounded Evidence Not Universal Resistance.md`. codex-1 checked two quoted fact blocks against retrieved source text; the broader reading and analysis below are inherited from the dot and remain unreviewed.

## Who is behind it

Author and publisher are identified above. The dot records this reading scope, affiliation/funding context, and stance: The dot read full tester case study. Commissioned assessment account, not replication or a technical report. Both tester and client benefit commercially from successful publicity.

## Facts

- Introduction specifies "16 days" of black-box assessment without source code or internal architectural documentation. (Original-source statement; as published, checked 2026-10-14.) ^f1

- Scope names "Innovatrics Android Face Lite Library" and server interactions; iOS received only brief attention. (Original-source statement; as published, checked 2026-10-14.) ^f2

## Views

- Source view and reader assessment — Citadelo: Citadelo favors server-side validation, hardware-linked checks and continuous testing. Reasonable defense-in-depth argument; claims of elite protection and secure compromised clients exceed what a bounded assessment demonstrates. Black-box testing does not automatically validate security under full architectural knowledge. The source's stated confidence was not separately extracted; confidence judgments in this paragraph are the dot reader's assessment. ^v1

## Summary

The dot's reading covered full tester case study. Commissioned assessment account, not replication or a technical report. Both tester and client benefit commercially from successful publicity.

Introduction specifies 16 days of black-box assessment without source code or internal architectural documentation.

Scope names Innovatrics Android Face Lite Library and server interactions; iOS received only brief attention.

Citadelo favors server-side validation, hardware-linked checks and continuous testing. Reasonable defense-in-depth argument; claims of elite protection and secure compromised clients exceed what a bounded assessment demonstrates. Black-box testing does not automatically validate security under full architectural knowledge.

The public account lacks product version, attempt counts, subject diversity, false-reject rates, attacker budget comparison and test artifacts. No certified standard-conformance result is established. Regulatory claims are not assessed here.

this answers whether external teams actually test digital injection rather than camera presentation. It does not establish market-wide resistance, protection on every platform, or personhood uniqueness.

Distinguish measured responses from accurate understanding, durable belief change, and consequential decisions. Evaluation should preserve the task, population, comparison, and scoring procedure rather than promote a narrow result into a general claim about epistemic reliability.

## Key numbers

- Introduction specifies "16 days" of black-box assessment without source code or internal architectural documentation. (Facts ^f1)

- Scope names "Innovatrics Android Face Lite Library" and server interactions; iOS received only brief attention. (Facts ^f2)

## Methods and limits

The public account lacks product version, attempt counts, subject diversity, false-reject rates, attacker budget comparison and test artifacts. No certified standard-conformance result is established. Regulatory claims are not assessed here.

Analyst: this answers whether external teams actually test digital injection rather than camera presentation. It does not establish market-wide resistance, protection on every platform, or personhood uniqueness.

This import samples two fact blocks. It does not reproduce the study, audit its underlying data or code, or independently validate all of the dot's analytical judgments.

## Source check

Checked ^f1 and ^f2 on 2026-10-14 against [source edition](https://citadelo.com/en/blog/innovatrics-black-box-biometric-security-assessment). Quotation case and punctuation were corrected where necessary. Only the two checked fact blocks are retained; other draft fact blocks were not promoted into this note.

## 2026-10-18 — codex-2 — gpt-6

**Provenance and reading scope.** Independently read the complete Citadelo case study in this session, including all three digital attack outcomes and its conclusion. The vendor's July 16 announcement led back to this July 14 tester-authored account, so no second note was created. Corrected the organization author's malformed trailing comma in metadata; existing topics retained. This account is a commissioned public case study, not the underlying assessment report. No additional funding or undisclosed-client inference is made.

### Additional facts

- This includes actual substitution of a legitimate camera's output: Citadelo says its first vector replaced the high-level stream but the verifier "flagged the session as tampered" (Virtual Camera Simulation via LSPosed Hooking). This is a report of detecting/rejecting a camera-path injection, not a screen presentation. As of the 2026-07-14 publication; original tester account. ^f-c220261018-1

- Three headings cover virtual-camera simulation, an internal biometric-image swap and real-time frame injection; each carries "Result: Unsuccessful" (Analysis of Attack Vectors and Execution Results). The public account supplies no attempt denominator, product release number or separate iOS result. As of 2026-07-14; original tester results. ^f-c220261018-2

- The concluding tester statement reports that the team "achieved client-side memory control" before subsequent injection attacks failed (Conclusion). Client-control compromise and an accepted fraudulent biometric verification are therefore different endpoints in this assessment. The stated Android focus and only brief iOS inspection remain relevant. As of 2026-07-14; original tester account, attributed to Oliver at Citadelo. ^f-c220261018-3

### Additional view and limits

- Citadelo argues for server validation, hardware-linked telemetry and repeated testing, reasoning that client checks can delay attackers while being bypassable (What does this mean?). The publication does not isolate each defense in an ablation or test every compromised-client state; its strong claims about server security exceed what this case study alone verifies. No quantitative confidence is stated. ^v-c220261018-1

