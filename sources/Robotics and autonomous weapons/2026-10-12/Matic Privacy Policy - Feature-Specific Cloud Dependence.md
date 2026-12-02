---
type: "source"
kind: "report"
title: "Privacy Policy"
author: ["Matic Robots Inc."]
updated: 2026-08-13
publisher: "Matic"
link: "https://maticrobots.com/privacy-policy"
accessed: 2026-10-15
tier: 1
areas: ["Robotics and autonomous weapons"]
topics: ["Robot behaviour under latency and loss of link"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Privacy Policy

## Provenance
Imported from `inbox/dot 2026-10-12/Matic Privacy Policy - Feature-Specific Cloud Dependence.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: Primary vendor privacy policy header, Summary and Information We Collect with Your Consent.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Policy read; first-party description, not a network audit. Vendor has incentives to emphasize privacy. Relevant to distinguishing local autonomy from cloud-dependent interfaces.

- August 13, 2026 is the policy's Last Updated date.
- Bibliographic/edition checks: kind: webpage; bib: page; 2026-08-13 is policy Last Updated date, state this explicitly.

## Facts
- The summary says All processing occurs locally on your Matic itself (Summary), but the consent section says voice commands are sent to Google for interpretation after local wake-word detection: send your spoken command in encrypted form to Google (Information We Collect with Your Consent). These statements need feature-specific qualification. Exact excerpt checked: "All processing occurs locally on your Matic itself" (Summary and consent voice-data bullet). [Read source](https://maticrobots.com/privacy-policy). Source edition inspected; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- Gesture recognition is described as local (Information We Collect with Your Consent: processed locally). Exact excerpt checked: "processed locally" (Consent gesture-data bullet and). [Read source](https://maticrobots.com/privacy-policy). Source edition inspected; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

The vendor presents local processing and consent as privacy safeguards. Useful architectural disclosure, insufficient to establish actual retention, outage behavior or safety performance. ^v1

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** Local maps use the home Wi-Fi network; the Summary distinguishes opt-in encrypted remote-app transport. Voice processing, gesture recognition and app connectivity therefore have different declared dependencies. ^f3

## Further draft analysis and links
The following interpretation, arithmetic and version comparisons are retained from the dot, without claiming that this importer independently audited them.

**Library interpretation.** Do not classify a whole robot as simply cloud-dependent or offline. A cloud-interpreted command interface can coexist with onboard movement and perception. This policy does not establish whether a issued action stops, finishes, or continues indefinitely when the remote interpreter disappears.

## Full-text upkeep — 2026-10-14

Readable edition retrieved, but no permission for full-text redistribution verified. This is not a download failure or an explicit document-wide prohibition.

Checked route: [https://maticrobots.com/privacy-policy](https://maticrobots.com/privacy-policy). The library does not contain a new complete reproduction from this pass.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): extended reading

**Provenance.** Privacy policy Summary, collection/consent clauses, uses, retention, sharing, user choices, security and transfer provisions; website promotional footer excluded. No explicit document-wide copying prohibition or confidentiality notice found. Exclude shopping/navigation and promotional counters from policy reproduction.

### Additional checked passages

- "All processing occurs locally on your Matic itself." (Summary). Original source; checked 15 October 2026. ^c2ft-20261015-summary-4-f1
- "send your spoken command in encrypted form to Google" (Information We Collect with Your Consent - Voice data). Original source; checked 15 October 2026. ^c2ft-20261015-summary-4-f2

## Summary

Matic's policy describes a mix of onboard processing, local-network communication and optional cloud services. Its summary says processing occurs on the robot and map data are streamed to the app through the home Wi-Fi network. Remote app use requires an explicitly enabled encrypted cloud connection. The consent section separately states that Matic Cues detects its wake word locally and then sends spoken commands encrypted to Google for interpretation. Gesture recognition is described as onboard and not cloud-transmitted. The broad local-processing statement therefore needs feature-specific qualification.

The policy also describes opt-in logging of device usage and diagnostic data, alongside account, transaction, website and app information. Its broad retention and service-provider-sharing clauses explain the company's stated information practices; they do not measure implementation. The useful distinction is between local sensing/control functions and interfaces that use external processing or transport. This policy alone cannot establish what the robot does when Wi-Fi, internet access, Google's interpreter or Matic's remote service disappears, nor whether an already issued action stops or continues.

## Key numbers

- Last Updated date: August 13, 2026. (Policy heading).
- No measured command latency, service availability, offline-duration limit or outage-response time is reported. (Summary; Information We Collect with Your Consent; policy as a whole).

## Methods and limits

- First-party policy disclosure, not packet capture, source-code inspection, controlled outage testing or an independent privacy/security audit.
- Voice interpretation, wake-word detection, gestures, local mapping/app traffic and remote-app transport have different declared dependencies; a single cloud/offline label would obscure them.
- Policy promises do not verify actual transmission, deletion, retention or behavioral safety; data-collection permissions are distinct from operational control dependencies.
- Material is a dated policy snapshot that may change; the policy itself disclaims a guarantee of personal-information security.
