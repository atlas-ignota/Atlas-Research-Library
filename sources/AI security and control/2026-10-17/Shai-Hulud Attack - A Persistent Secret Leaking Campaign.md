---
type: "source"
kind: "post"
title: "Shai-Hulud Attack: A Persistent Secret Leaking Campaign"
author: ["Ferry, Gaetan"]
issued: "2025-09-16"
publisher: "GitGuardian Blog"
link: "https://blog.gitguardian.com/shai-hulud-a-persistent-secret-leaking-campaign/"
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
# Shai-Hulud Attack: A Persistent Secret Leaking Campaign

**Provenance.** Original leaked-secret analysis by GitGuardian, found by following September coverage to the vendor’s own post. Captured page includes a September 23 update; historical observations are explicitly time-bounded.

**Who is behind it.** Ferry is a GitGuardian security researcher with offensive-security experience. GitGuardian sells secrets detection; its own dataset is relevant but is not a registry-wide census.

## Facts

- Its first analysis window spans September 15 03:46 to September 16 13:42: "from September 15 at 03:46 to September 16 at 13:42." (Data analysis; as of 2025-09-16; original reporting). ^f1

- That snapshot comprised 46 publishing users, 226 injected workflows and 44 exfiltration files: "Only 46 users unwillingly published content to GitHub through this attack." (Data analysis; as of 2025-09-16; original reporting). ^f2

- The snapshot found 278 leaked secrets, including 139 temporary CI tokens: "139 of those secrets are temporary GitHub tokens used as part of the CI/CD run." (Data analysis; as of 2025-09-16; original reporting). ^f3

- Thirty-seven secrets were still valid at analysis: "37 of them remained valid." (Data analysis; as of 2025-09-16; original reporting). ^f4

- A later victim wave was visible after apparent initial containment: "we observed new victims starting at 18:00." (An Attack Still Collecting Secret; as of 2025-09-16; original reporting). ^f5

## Views

- Ferry initially calls the limited GitHub-user count evidence of rapid containment, but explicitly warns that new victims appeared after the initial phase and that any infected environment could restart propagation. ^v1

## Summary

GitGuardian separates local-environment exfiltration from secrets collected through injected GitHub Actions workflows. Its snapshot counted 90 locally sourced secrets and 188 workflow-sourced secrets, totaling 278. Many apparent credential successes were temporary CI tokens that expired at the end of their runs. That automatic expiry differs from incident-driven revocation by a custodian or owner. Thirty-seven valid credentials remained.

This report is particularly useful for the question’s last-new-infection clock. Observations initially stop at September 16 13:42 and the first phase is described as ending around 14:00, but new victims appeared at 18:00. That is evidence against taking the first quiet period as verified extinction. Combining the reported clock with RL’s earliest-known September 14 17:58:50 UTC publish would imply activity roughly 48 hours later, but GitGuardian does not label its clock’s timezone, so that cross-source interval is only approximate. The post never establishes the final infection or the time all tokens became unusable.

## Key numbers

46 observed GitHub users; 226 workflow files; 44 data.json files; 278 secrets = 90 local + 188 workflow; 139 temporary tokens; 37 still valid (Data analysis).

## Methods and limits

Public repository and secret analysis; snapshot dates, duplicated executions, temporary credentials and survivor bias constrain comparisons. The September 23 product update is not the observation time for every original number.
