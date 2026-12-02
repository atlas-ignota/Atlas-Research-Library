---
type: "source"
kind: "post"
title: "Shai-hulud npm attack: What you need to know"
author: ["Zanki, Karlo"]
issued: "2025-10-10"
publisher: "ReversingLabs Blog"
link: "https://www.reversinglabs.com/blog/shai-hulud-worm-npm"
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
# Shai-hulud npm attack: What you need to know

**Provenance.** Detector’s retrospective technical analysis, found through CISA/GitHub citation trails. Current captured page is dated October 10, although it describes detection September 15; do not date the article to the detection day.

**Who is behind it.** Zanki is a ReversingLabs reverse engineer. The firm analyzes software packages and markets artifact-security products; detection and attribution claims are its own.

## Facts

- The earliest compromised package known to this team was rxnt-authentication 0.0.3: "published on September 14 at 17:58:50 UTC" (Patient Zero; as of 2025-09-14; original reporting). ^f1

- RL says its researchers detected the worm the following day: "researchers detected a first of its kind self-replicating worm on the npm open-source registry on September 15." (Opening; as of 2025-09-15; original reporting). ^f2

- RL verified at least one successful package-to-package propagation: "We have identified at least one package in which autospreading has occurred" (Autospreading functionality; as of 2025-10-10; original reporting). ^f3

- An initially reported exposure population is not stable after victims clean up: "search results show only the currently active repositories" (A massive theft of developer secrets; as of 2025-10-10; original reporting). ^f4

## Views

- Zanki treats automated token reuse across package dependencies as a qualitatively harder containment problem than one malicious release. He raises a registry-wide emergency publishing halt as a question, not an existing or evaluated control. ^v1

## Summary

The report reconstructs a postinstall payload that searches a compromised environment for credentials, publishes collected data through the victim’s GitHub account, and adds the same payload to other packages the victim can publish. It supplies a precise earliest-known malicious publication and direct evidence that the replication mechanism actually worked. The article qualifies that starting point as the first package for which RL had information; it does not prove the globally first foothold.

The detector’s September 15 date and GitHub’s September 14 notification are different milestones and cannot support a claim that RL was the first party anywhere to detect the incident. With day-only detection precision, the elapsed interval from the September 14 17:58:50 UTC package is approximately 6–30 hours if the reporting day is interpreted in UTC; that interpretation is not specified, so no exact latency is asserted. The report has no per-package removal times, defensive token revocation times or final infection timestamp. Millions of ordinary weekly downloads indicate potential reach, not successful infections.

## Key numbers

rxnt-authentication 0.0.3: September 14 17:58:50 UTC; researcher detection September 15. Exact detection interval, full registry removal and final infection remain unspecified.

## Methods and limits

Reverse engineering and searches of surviving public GitHub repositories. Deleted/private exfiltration repositories make observed counts incomplete; initial access remains unconfirmed.
