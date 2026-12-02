---
type: "source"
kind: "post"
title: "[Security Advisory] Supply Chain Attack on reviewdog GitHub Actions during a specific time period"
author: ["haya14busa"]
issued: "2025-03-18"
publisher: "GitHub / reviewdog"
link: "https://github.com/reviewdog/reviewdog/issues/2079"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Machine-identity abuse detection and cloud monitoring"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# [Security Advisory] Supply Chain Attack on reviewdog GitHub Actions during a specific time period

**Provenance.** Read the maintainer's original issue and March 23 investigation updates through fetch-source. Found while tracing stolen CI/GitHub token detections. The issue quotes the [Wiz investigation](https://www.wiz.io/blog/new-github-action-supply-chain-attack-reviewdog-action-setup); this note attributes discovery statements to the maintainer rather than treating quoted third-party analysis as an independent measurement.

**Who is behind it.** reviewdog maintainer haya14busa reports on a project they administer, with first-party access and reputational incentives. Other participants' questions appear in the thread; findings here use the named maintainer's statements. GitHub support's underlying records are described, not fully reproduced.

## Facts

- The opening credits external discovery: "We have recently been informed by Wiz Research" (issue body). The stated malicious-tag interval is March 11, 2025, "between 18:42 and 20:31 UTC" (What Happened?). Original victim statement as of March 18, 2025, with no notification/first-alert timestamp. ^f1
- The March 23 update identifies a contributor's compromised PAT used to overwrite the v1 tag (Identification of Contributor and Compromised PAT). Another maintainer comment says GitHub support supplied tag reflog information, then the contributor consented to provision of PAT audit logs corroborating the overwrite. As of March 23, 2025; original first-party investigation account. ^f2
- The maintainer corrects an initial API hypothesis: the overwrite was "performed using a simple git push with PAT"; "regular git push updates to tags just aren't included in GitHub's publicly visible activity" (haya14busa's detailed March 23 comment). Original investigation as of March 23, 2025; absence from public activity was not absence from provider-held records. ^f3

## Views

- The maintainer initially suspected automated contributor invites or an existing contributor compromise; the later PAT investigation narrows that uncertainty. They recommend pinned commit hashes and reduce write permissions (issue body; March 23 update). These are retrospective explanations/recommendations, not tested detection improvements. ^v1

## Summary

This is useful primary victim evidence on how a stolen token's abuse was discovered and reconstructed. The project learned of the incident from Wiz Research, rather than claiming its own monitoring alerted on a PAT changing a release tag. The public issue gives a precise malicious-tag interval but leaves the first notification time unstated.

Provider-held records made a material difference. Public activity did not show ordinary tag pushes, leading the maintainer to suspect REST or GraphQL changes. GitHub support's reflog and the contributor's PAT audit records instead established a normal git push using the stolen PAT. That distinction is about retrospective visibility and attribution; it does not prove an online provider detector caught the push when it happened.

The identity is a human contributor's personal token used programmatically. It belongs in machine-usable credential literature, but it is not a clean service-account detector experiment. Neither the elapsed time to the March 18 advisory nor the March 23 attribution update can be labelled time to detection without knowing when researchers first identified and reported the activity.

## Detection measures and limits

Discoverer: Wiz Research, according to victim maintainer; original automatic trigger/time not specified. Ground truth: malicious tag/commit evidence and support-provided reflog/PAT records reviewed retrospectively. Detection rate, FAR and measured TTD: unreported. No complete attempted-abuse or benign-use denominator. March 11→18 is seven calendar days to the public issue, not detector latency.
