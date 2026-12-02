---
type: "source"
kind: "post"
title: "Shai-Hulud 2.0 Aftermath: Trends, Victimology and Impact"
author: ["Berkovich, Shay","McCarthy, Rami"]
issued: "2025-12-01"
publisher: "Wiz Blog"
link: "https://www.wiz.io/blog/shai-hulud-2-0-aftermath-ongoing-supply-chain-attack"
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
# Shai-Hulud 2.0 Aftermath: Trends, Victimology and Impact

**Provenance.** Original follow-up analysis of public exfiltration repositories, read after the November Wiz incident account. Repeated Postman timing is now superseded by Postman’s corrected original report.

**Who is behind it.** Wiz Research/CIRT personnel examining their incident corpus; commercial security vendor with partial but substantial observational coverage.

## Facts

- New repositories were still being created more than six days after discovery: "New repositories are still being created over 6 days later." (Infection Trends; as of 2025-12-01; original reporting). ^f1

- A December 1 spike exceeded 200 repositories in slightly over twelve hours: "over 200 new repositories in just over 12 hours." (Infection Trends; as of 2025-12-01; original reporting). ^f2

- The dataset included over 30, 000 repositories, but only about half of 24, 000 environment files were unique: "about 24,000 of these files, with about half of those being unique." (Victimology; as of 2025-12-01; original reporting). ^f3

- Over 60% of leaked npm tokens remained valid in this analysis: "over 60% of leaked NPM tokens are still valid." (Leaked Secrets; as of 2025-12-01; original reporting). ^f4

- GHArchive may lose a large fraction of activity: "the loss rate under certain conditions can be up to 50%." (Infection Trends; as of 2025-12-01; original reporting). ^f5

## Views

- The authors predict continued supply-chain attacks from the stock of harvested credentials, reasoning from valid secrets, recurring workflow weaknesses and the long observed tail. No probability or cessation forecast is supplied. ^v1

## Summary

Wiz combines the GitHub API with GHArchive and fingerprints environment files to reduce duplicate observations. It concludes that CI systems dominate its observed infections: only 23% are assigned to developer machines. Two packages, @postman/tunnel-agent 0.6.7 and @asyncapi/specs 6.8.3, account for over 60% of observed infection records. These are corpus-specific attributions, not population-wide infection rates.

The central contribution is continued spread well after first-day cleanup. The December 1 spike establishes a lower bound of roughly a week on observable activity; it is not a final endpoint. The leaked-secret set is noisy: scanner output includes many unverified values and duplicates, so hundreds of thousands of strings cannot be treated as working credentials. Conversely, more than 60% of the observed npm tokens remained valid. The article’s quotation of Postman’s 11:30 UTC containment claim is historical: Postman later corrected its timeline to registry removal of the last four packages at 15:58 UTC. The December 30 Wiz follow-up further revises understanding of OpenVSX persistence.

## Key numbers

>30, 000 total repositories; ~24, 000 environment.json files, ~half unique; 23% assigned to developer machines; >60% of observed infections from two packages; >60% of leaked npm tokens still valid (named sections).

## Methods and limits

Fingerprints from public environment data do not prove distinct people or organizations. GHArchive loss, repeated CI executions, cross-victim hosting and revised original reports limit certainty.
