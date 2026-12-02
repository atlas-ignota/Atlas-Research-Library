---
type: source
kind: post
title: "03-01-2023: Security Incident Update and Recommended Actions"
author: ["Toubba, Karim"]
issued: 2023-03-01
publisher: "LastPass Blog"
link: "https://blog.lastpass.com/posts/security-incident-update-recommended-actions"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Verifying a threat is gone after eviction or eradication"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 03-01-2023: Security Incident Update and Recommended Actions

**Provenance.** CEO's original retrospective, found while seeking explicit incident-closure claims. Read What Happened and the remediation/data summaries; linked technical support pages were inaccessible.

**Who is behind it.** A breached password-management vendor explaining its own response and rebuilding customer trust. Mandiant involvement is reported; its underlying report is not published here.

## Facts

- LastPass says "We declared this incident closed" before recognizing that stolen development information enabled a second incident (What Happened; 2022 incidents, reported March 2023). Original victim account. ^f1
- The second compromise targeted a DevOps engineer through "vulnerable third-party software" and reached cloud backups (Incident 2 Summary). Original victim account. ^f2
- Backups included "API secrets, third-party integration secrets" and customer material (same section). Original victim account, beyond the rebuilt development environment. ^f3

## Views

- Toubba presents infrastructure rebuilding, secret rotation and privileged-access changes as recovery actions. First-party assurance; no quantified efficacy confidence. ^v1

## Summary

The first recovery rebuilt the development environment and rotated relevant exposed secrets. Closing that incident did not establish security of the personnel and backup-access paths enabled by stolen information.

**Library interpretation.** The case exposes a gap between eradicating an identified foothold and eliminating the leverage acquired from it. A rebuilt machine can coexist with useful stolen documentation or an untouched privileged identity. Recovery assessment must consider what the intruder learned as well as where the intruder ran.

For AI infrastructure, analogous dependencies could include deployment instructions, access to model backups, provider integration credentials or knowledge of who can authorize new workloads. Whether any of those is actually exposed must be investigated; the analogy alone proves nothing about an AI incident.

The chronology also matters. This article's retrospective closure language should not be turned into a precise claim that the second intrusion began after the first remediation finished. [[LastPass UK penalty notice - ICO 2025]] provides a more detailed, overlapping timeline. That overlap makes the case strong evidence of incomplete scope and delayed recognition, while weakening its use as a clean before-and-after eviction experiment.

The practical exercise question is whether the recorded closure scope would have included the later path. If it did, the assurance was wrong. If it did not, the stop claim needs a narrower boundary and a separate assessment of onward compromise risk.

## Key numbers

- No recurrence denominator, auditable closure timestamp or verified observation window in the passages read.

## Methods and limits

First-party retrospective. Distinguish company closure claim, later recognition and actual attack onset; paired regulator note improves chronology, not a population estimate.

## 2026-10-15 — codex-2 — gpt-6 (Codex): loss-response comparison

**Provenance.** Parent read the complete substantive March 1, 2023 vendor update from helper text, including incident scope and communication sections. Same work and topics retained; underlying technical support links were not read. Compare the regulator’s later chronology in [[LastPass UK penalty notice - ICO 2025]].

### Facts

- The first incident exposed "14 of 200 software repositories" and scripts containing secrets/certificates (What data was accessed, Incident 1). Original vendor account; as of March 1, 2023. Repository count is not a percentage of all sensitive information exposed. ^c2loss20261015-f1
- Toubba acknowledged feedback that the company should have "communicated more frequently and comprehensively" (opening). He said the investigation’s length created difficult communication tradeoffs. Original acknowledgment; as of March 1, 2023. ^c2loss20261015-f2

### Views

- Toubba presents consumer and business security bulletins as help for customer incident response, tailored to their environments (What actions should you take). This is a vendor recommendation and communication action, not evidence that recipients adopted the actions or that copied vault contents were recovered. ^c2loss20261015-v1

### Limits

The statement that no activity was seen after October 26, 2022 is an observation boundary, not proof that the adversary lost its copies or derived knowledge. Use the ICO’s separate alert, confirmation, warning and remediation clocks for chronology. The linked customer bulletins were inaccessible in this run, so their detailed instructions are not represented as read.
