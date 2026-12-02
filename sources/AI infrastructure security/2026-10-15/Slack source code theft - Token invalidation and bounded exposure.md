---
type: "source"
kind: "post"
title: "Slack Security Update"
author: ["Slack’s Security Team"]
issued: "2022-12-31"
publisher: "Slack"
link: "https://slack.com/blog/news/slack-security-update"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI infrastructure identity and supplier compromises"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Slack Security Update

## Provenance

Original Slack disclosure dated December 31, 2022, updated January 9, 2023. Read substantive account and response. The current page does not reveal which details were present in its initial edition.

## Who is behind it

Slack’s security team describes its own breach and a third-party vendor compromise. Direct investigative access and customer-trust incentives; no public underlying forensic report.

## Facts

- Private repositories were downloaded December 27 and Slack was notified December 29, 2022 (What happened): "downloaded private code repositories on December 27". Original vendor investigation; as of January 9, 2023. ^f1

- On notification Slack "immediately invalidated the stolen tokens" and also rotated relevant credentials (Our response and investigation). Token invalidation is dated relative to the alert; rotation completion has no separate timestamp. Original response report; as of January 9, 2023. ^f2

- Slack says no downloaded repository contained customer data, means to reach it or "Slack’s primary codebase" (What happened). Scope claim, not evidence that copied code was recalled. Original investigation; as of January 9, 2023. ^f3

- The updated account says "a third-party vendor was compromised" and reports working with the vendor on rotation (response). Original Slack finding, underlying vendor account not identified here; as of January 9, 2023. ^f4

## Views

Slack assesses no customer impact and no required customer action, and says it increased repository alerting. These are company assessments and response claims, without measured residual-risk confidence or alert coverage. ^v1

## Summary

Slack’s account provides a short timeline from copying to an actionable notification: two calendar days. Immediate token invalidation addressed continued use of those credentials, while coordination with a compromised vendor addressed a dependency outside Slack’s direct repository administration. Public disclosure followed on December 31, with more detail in the January 9 edition.

The case separates two sources of limited impact: response actions and the bounded repository contents. Slack’s primary codebase and customer-access mechanisms were reportedly absent. That scoping claim means this is not a test of containing theft of its most capable or sensitive artifact.

For model weights, a similar exercise should give the responding organization a partner-controlled access path and require verified acknowledgment and action by that partner. Merely recording that the organization invalidated a token is an incomplete endpoint if the partner can issue another one or if useful artifacts have already escaped. The post gives no evidence that the stolen code became unavailable to the adversary and no causal estimate of damage averted.

## Key numbers

- December 27 copying→December 29 warning: two calendar days; December 29 warning→December 31 publication: two calendar days (f1; article byline).

- No precise hours, number of repos, completed rotation timestamp or user-adoption denominator.

## Methods and limits

Current updated first-party page; initial edition not recovered. Scope and containment statements are uncorroborated by a published independent report.
