---
type: "source"
kind: "post"
title: "Shai-Hulud 2.0 Supply Chain Attack: 25K+ Repos Exposing Secrets"
author: ["Ramati, Hila","Bar, Merav","Benmocha, Gal","Tikochinski, Gili"]
issued: "2025-11-24"
publisher: "Wiz Blog"
link: "https://www.wiz.io/blog/shai-hulud-2-0-ongoing-supply-chain-attack"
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
# Shai-Hulud 2.0 Supply Chain Attack: 25 K+ Repos Exposing Secrets

**Provenance.** Wiz Research/CIRT’s evolving incident analysis, found through targeted vendor searches. Read captured article and its timeline. The page contains incompatible onset dates; both are retained below.

**Who is behind it.** Wiz’s incident responders and threat researchers use cloud/code telemetry and public GitHub data. Wiz sells cloud-security products; sampled customer prevalence is not general population prevalence.

## Facts

- The timeline’s earliest exfiltration repositories precede its earliest npm upload evidence: "01:22 UTC 11/24 - Earliest evidence of repositories being created on GitHub containing leaked secrets" (Timeline; as of 2025-11-24; original reporting). ^f1

- The timeline places first malicious npm uploads near 03:00 UTC November 24: "~03:00 UTC 11/24 - Earliest evidence of malicious package versions being uploaded to npm." (Timeline; as of 2025-11-24; original reporting). ^f2

- Elsewhere the same page says uploads occurred on November 21–23, conflicting with its timeline: "uploaded to npm between November 21-23, 2025." (What is this campaign?; as of 2025-11-24; original reporting). ^f3

- GitHub notification/removal/revocation was observed beginning around November 26 09:00 UTC: "it has begun removing repositories related to this activity and revoking leaked GitHub tokens." (Timeline, ~09:00 UTC 26/11; as of 2025-11-26; original reporting). ^f4

- Some malicious versions remained available on November 27 11:00 UTC: "only ~15 malicious package versions remain available on npm" (Timeline; as of 2025-11-27; original reporting). ^f5

## Views

- Wiz warns that cross-victim exfiltration prevents affected organizations from relying on repositories owned by their own accounts to determine whether secrets leaked. ^v1

## Summary

The report distinguishes exfiltration repositories, compromised users, package prevalence and still-valid credentials. Its headline and body use different evolving counts: the subtitle says approximately 350 users, the takeaways approximately 500, and package counts grow from about 700 toward nearly 800. None is a verified tally of maintainers who published malware or of unique infected machines.

For containment, the strongest observations are late: GitHub Support starts notifying victims about repository removal and token revocation around November 26 09:00 UTC, and roughly 15 malicious package versions still remain November 27 11:00. Measured from the timeline’s approximate November 24 03:00 upload, these are about 54 and 80 hours respectively, calculated; the latter is a lower bound on complete removal. The conflicting November 21–23 sentence prevents treating those as definitive global durations. Credential abuse continued after these actions. This source reports the beginning of revocation, not completion, and does not identify a final infection. Later Wiz reports extend the observed tail into December.

## Key numbers

Timeline-clock calculations: ~54 h to observed start of GitHub response; ~80 h and still incomplete npm removal. These rely on the page’s ~03:00 November 24 start, which conflicts with another paragraph.

## Methods and limits

GHArchive, direct GitHub observations, vendor telemetry and payload reconstruction. Repositories may contain another victim’s data; totals are time-varying and duplicated.
