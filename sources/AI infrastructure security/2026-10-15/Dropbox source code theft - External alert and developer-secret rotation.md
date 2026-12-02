---
type: "source"
kind: "post"
title: "How we handled a recent phishing incident that targeted Dropbox"
author: ["Dropbox Security Team"]
issued: "2022-11-01"
publisher: "Dropbox.Tech"
link: "https://dropbox.tech/security/a-recent-phishing-campaign-targeting-dropbox"
accessed: "2026-10-15"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI infrastructure identity and supplier compromises"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# How we handled a recent phishing incident that targeted Dropbox

## Provenance

Original Dropbox incident account; read entire substantive post. Found while tracing source-code losses discovered by third-party repository providers. The linked generic GitHub phishing campaign is context, not evidence that all affected organizations had the same response.

## Who is behind it

Dropbox’s security team reports its own investigation and outside forensic assistance. Direct access to internal logs, but reputational incentives; the outside experts’ report is not published.

## Facts

- GitHub warned Dropbox on October 14, 2022 about activity "that began the previous day" (opening chronology). Original vendor account of external alert; as of November 1, 2022. ^f1

- A phished GitHub organization allowed the attacker to "copy 130 of our code repositories" (What happened and our response). Included developer API keys and a few thousand contact records; core apps/infrastructure repositories were excluded by Dropbox’s investigation. Original findings; as of November 1, 2022. ^f2

- Attacker access was disabled "On the same day we were informed"; the team coordinated rotation of all exposed developer credentials (What happened and our response). This dates access disablement, not completed rotation. Original response statement; as of November 1, 2022. ^f3

- Dropbox stated "we have notified those affected" by publication (opening). Recipient coverage, exact notification date and acknowledgment were not supplied. Original notification claim; as of November 1, 2022. ^f4

## Views

Dropbox judged customer risk minimal, citing exclusion of core infrastructure and account contents, log review without evidence of successful abuse and outside forensic assistance. It recommended accelerating WebAuthn adoption after OTP phishing. This is a first-party risk judgment, not a measured response benefit. ^v1

## Summary

A repository provider’s alert gave Dropbox a useful intervention point: suspicious activity began October 13 and GitHub notified it October 14; Dropbox disabled access that day. The subsequent work involved credential inventory/rotation and identifying affected contacts. Public disclosure came November 1. The article says affected people had been notified, without dating those notices or documenting completed credential replacement.

The limited reported impact depended in part on what the stolen repositories did not contain. Core application and infrastructure code had more restricted access. It would therefore be a mistake to attribute the entire favorable outcome to prompt response. The copied material still included API keys and security-team tools/configuration, making repository theft a potential source of further access even when customer content is absent.

This is a good external-warning and dependency-inventory exercise: identify which credentials and operational knowledge accompany a copied artifact, assign owners and close the access routes. The public evidence establishes reported disablement of a foothold, not erasure of the attacker’s code copies, universal rotation completion or a causal reduction in later harm.

## Key numbers

- 130 repositories copied (f2); October 13 activity→October 14 external warning/access disablement: one calendar day (f1, f3).

- November 1 public post is 18 calendar days after the warning. Affected-party notices may have been earlier; their exact dates are absent (f4).

## Methods and limits

First-party retrospective, no precise hours or first-exfiltration timestamp. Coordinating rotation is not proof of completion; unspecified no-abuse log scope and unpublished independent review limit inference.
