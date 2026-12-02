---
type: "source"
kind: "post"
title: "Shai Hulud Launches Second Supply-Chain Attack: Zapier, ENS, AsyncAPI, PostHog, Postman Compromised"
author: ["Eriksen, Charlie"]
issued: "2025-11-24"
publisher: "Aikido Security"
link: "https://www.aikido.dev/blog/shai-hulud-strikes-again-hitting-zapier-ensdomains"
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
# Shai Hulud Launches Second Supply-Chain Attack: Zapier, ENS, AsyncAPI, PostHog, Postman Compromised

**Provenance.** Original detector account, found through November incident searches. Captured edition says last updated March 17, 2026; package-list counts reflect that evolving page, not necessarily its first publication.

**Who is behind it.** Eriksen is Aikido’s malware researcher. The post begins with his triage of malware-feed alerts and extensively promotes Aikido protection products.

## Facts

- Aikido timestamps first detected packages to November 24 03:16:26 UTC: "We detected the first packages starting at 11/24/2025 3:16:26 AM GMT+0" (Patient zero; as of 2025-11-24; original reporting). ^f1

- The first group included go-template and 36 AsyncAPI packages: "go-template, and 36 packages from AsyncAPI" (Patient zero; as of 2025-11-24; original reporting). ^f2

- It places PostHog’s packages at 04:11:55 UTC and Postman at 05:09:25 UTC: "4:11:55 AM GMT+0, and Postman packages at 11/24/2025  5:09:25 AM GMT+0." (Patient zero; as of 2025-11-24; original reporting). ^f3

- The page’s listed 492 packages ordinarily receive 132 million monthly downloads: "Between all these 492 packages, they have a total of 132 million monthly downloads" (Which packages are affected?; as of 2026-03-17; original reporting). ^f4

- The revised worm attempts more replication targets per victim: "It will infect up to 100 npm packages, compared to 20 last time." (Differences from last time; as of 2025-11-24; original reporting). ^f5

## Views

- Eriksen interprets the timing before npm’s announced classic-token sunset as an opportunity for attackers; this is an inference about motivation, not proof of their intent. ^v1

## Summary

The detector describes a new Bun-based loader running before installation completes, credential collection, cross-victim storage and automated publishing into additional packages. It gives precise first-detection times and named package clusters, making it more useful for onset than generalized reports of hundreds of packages. It also observes incomplete propagated packages that contain the loader without the main worm, so a poisoned-version count is not automatically a count of executable full infections.

Aikido’s 03:16:26 is a detection timestamp. Wiz later gives approximately 03:00 for earliest malicious npm uploads, but its narrative also says November 21–23, an unresolved conflict recorded in the Wiz note. No exact global publish-to-detection duration is therefore asserted. AsyncAPI’s own postmortem records a later 03:58:47 publish for its incident timeline; these populations and clocks must stay attached to their sources. The normal monthly download figure is a reach estimate, not a measured malicious-install total. Removal and token-revocation endpoints are supplied by maintainers’ reports, not this detector’s opening clock.

## Key numbers

First detection 03:16:26 UTC; PostHog 04:11:55; Postman 05:09:25 on November 24. Page list: 492 packages and 132 million normal monthly downloads. Up to 100 propagation targets per victim.

## Methods and limits

Automated vendor-feed alerts plus payload analysis; rolling package lists and publisher-specific sequences differ from a single global start clock.
