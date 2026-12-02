---
type: source
kind: webpage
title: "Amazon Linux 2 Security Advisory: ALAS2-2022-1773"
author: ["Amazon Web Services"]
issued: 2022-04-19
publisher: "Amazon Linux Security Center"
link: "https://alas.aws.amazon.com/AL2/ALAS2-2022-1773.html"
accessed: 2026-10-15
tier: 3
areas: ["AI security and control"]
topics: ["Rapid software dependency assessment and incident scoping"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Amazon Linux 2 Security Advisory: ALAS2-2022-1773

**Provenance.** Read the original vendor advisory, release/update date April 19, 2022. Found through the Unit 42 hotpatch report and advisory identifier.

**Who is behind it.** Amazon Linux security maintainers document their own security correction. Primary release evidence, without independent verification of deployment at customer sites.

## Facts
- Version 1.1-16 changes the hotpatch to "explicitly mimic the Linux capabilities and cgroups" of its target Java process (Issue Overview). As of 2022-04-19; original vendor fix description for CVE-2022-0070. ^f1
- Customers are instructed to "update your system" using the package/advisory update command; selected AL1/AL2 ARM kernel versions are prerequisites (Issue Overview; Issue Correction). As of the advisory; original instructions. Publication does not demonstrate receipt/installation. ^f2

## Views
- Amazon rates this advisory Important (Severity). The page does not quantify exploitation, installed base or residual risk. ^v1
