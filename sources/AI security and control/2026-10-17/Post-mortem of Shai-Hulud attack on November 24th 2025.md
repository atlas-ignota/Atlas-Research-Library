---
type: "source"
kind: "post"
title: "Post-mortem of Shai-Hulud attack on November 24th, 2025"
author: ["Browne, Oliver"]
issued: "2025-11-26"
publisher: "PostHog"
link: "https://posthog.com/blog/nov-24-shai-hulud-attack-post-mortem"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Package-registry compromise, removal and residual propagation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---
# Post-mortem of Shai-Hulud attack on November 24th, 2025

**Provenance.** Affected publisher’s postmortem, found through Wiz’s source links. This is a publisher-specific clock, not the global worm start.

**Who is behind it.** PostHog’s own engineering account. It discloses a mistakenly dismissed static-analysis warning and vulnerable workflow review, but has an incentive to reassure users about its hosted services.

## Facts

- PostHog timestamps malicious npm publication to November 24 04:11 UTC: "At 4:11 AM UTC on November 24th" (Opening; as of 2025-11-24; original reporting). ^f1

- The team had removed malicious versions and revoked publishing tokens by 09:30 UTC: "By 9:30 AM UTC, we had identified the malicious packages, deleted them, and revoked the tokens used to publish them." (Opening; as of 2025-11-24; original reporting). ^f2

- Initial bot-token theft preceded worm publication by days: "At 5:40PM on November 18th" (How did it happen? (timezone not specified for this timestamp); as of 2025-11-18; original reporting). ^f3

- A security alert existed before the vulnerable workflow merged: "we explicitly dismissed the alert because we mistakenly thought our usage was safe." (Why did it happen?; as of 2025-11-26; original reporting). ^f4

- PostHog reports switching its own development installation defaults: "Switched to pnpm 10 (to disable preinstall / postinstall scripts and use minimumReleaseAge )." (How are we preventing it?; as of 2025-11-26; original reporting). ^f5

## Views

- Browne attributes the compromise to misunderstanding the relationship between pull_request_target’s trusted workflow definition and attacker-controlled checked-out code. Human review and a static warning both failed to correct that misunderstanding. ^v1

## Summary

The attacker first stole a broadly privileged GitHub bot token through an external-contribution workflow, then used it to run a workflow that exposed npm publication credentials. Malicious SDK releases followed November 24. PostHog’s containment completion is bounded by 09:30 UTC, giving at most 5 hours 19 minutes from its 04:11 first malicious publication to identified/deleted packages and revoked publication tokens. The report does not separately timestamp detection, deletion and revocation within that bound.

The report lists eight most-relevant package names and ten malicious versions, including three posthog-node releases; it does not claim that list is an ecosystem-wide tally or provide actual infected-download totals. It distinguishes browser script delivery, which does not run npm preinstall, from npm-installed SDK packages. Remediation includes moving publication toward trusted publishers, specific security review for workflow changes, pnpm 10’s script restrictions and release-age delay, and improved secret management. These are PostHog’s changes. The registry’s later global changes must be sourced separately.

## Key numbers

04:11 to by 09:30 UTC = ≤5 h 19 m for PostHog’s combined containment milestone; no separate detection timestamp or last new victim. Eight most-relevant package names / ten versions counted from opening list.

## Methods and limits

First-party forensic reconstruction with workflow history and screenshots. Initial Nov 18 timestamp lacks an explicit timezone; do not silently combine it with UTC timestamps. No independent downstream-install census.
