---
type: "source"
kind: "post"
title: "Shai-Hulud 2.0 npm supply-chain attack"
author: ["Chehab, Sam"]
issued: "2025-11-24"
publisher: "Postman Engineering Blog"
link: "https://blog.postman.com/engineering/shai-hulud-2-0-npm-supply-chain-attack/"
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
# Shai-Hulud 2.0 npm supply-chain attack

**Provenance.** Publisher’s response post, followed from Wiz. The current page explicitly corrects its former 03:30 PT complete-containment claim. Its introductory sentence still repeats 03:30, so the detailed corrected timeline is the basis below.

**Who is behind it.** Postman’s own security/engineering communication. The company distinguishes compromised public npm packages from its hosted services; that scope assertion is self-reported.

## Facts

- The corrected timeline starts malicious publication November 23 21:00 PT: "11/23/25, 9:00pm PT: infected packages published" (Timeline; as of 2025-11-24; original reporting). ^f1

- Postman itself unpublished thirteen packages at 02:11 PT, but could not unpublish four with dependents: "The remaining four had public dependencies and could not be unpublished by Postman due to NPM restrictions" (Timeline, 02:11 PT; as of 2025-11-24; original reporting). ^f2

- npm Support removed the remaining versions at 07:58 PT: "11/24/25, 7:58am PT: NPM Support unpublished the remaining compromised versions." (Timeline; as of 2025-11-24; original reporting). ^f3

- The affected population is 17 package names and 51 versions: "17 packages have been affected with 51 versions published" (Affected list; as of 2025-11-24; original reporting). ^f4

- The original earlier containment statement was explicitly revised: "has been updated to reflect new information." (Correction at end; as of 2026-10-17; original reporting). ^f5

## Views

- Postman advises replacing compromised cached artifacts and says its production app and cloud services were not compromised; the latter is its investigative conclusion rather than independent validation. ^v1

## Summary

The corrected timeline is materially different from quotations circulating in early reports. November 23 21:00 PT is November 24 05:00 UTC. Owner unpublication of thirteen packages at 02:11 PT is 10:11 UTC, or 5 h 11 m after onset. The final four required npm Support because dependent packages prevented owner unpublication. Support’s 07:58 PT action is 15:58 UTC, or 10 h 58 m after onset. The article’s opening still says all packages were gone by 03:30 PT; its correction explicitly supersedes that claim, and the contradiction should remain visible.

The report’s list is clear about denominators: 17 names, with three versions each, totals 51 malicious versions. It does not publish a distinct detection clock or token-revocation clock. This means complete removal cannot stand in for restored account security. Its later root-cause analysis is a different work; that report discusses the initial foothold and credential rotation, rather than silently repairing this note’s timeline.

## Key numbers

05:00 UTC malicious publication; 10:11 UTC thirteen owner removals; 15:58 UTC final four npm removals. Intervals 5 h 11 m and 10 h 58 m. 17 names/51 versions. Earlier 11:30 UTC containment claim superseded.

## Methods and limits

First-party timeline explicitly revised; introductory statement left inconsistent. Precise removal here is publisher-specific, and no downstream victim total or final-infection endpoint is given.
