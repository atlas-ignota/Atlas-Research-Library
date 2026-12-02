---
type: "source"
kind: "post"
title: "The Shai-Hulud 2.0 npm worm: analysis, and what you need to know"
author: ["Tafani-Dereeper, Christophe","Obregoso, Sebastian"]
issued: "2025-11-25"
publisher: "Datadog Security Labs"
link: "https://securitylabs.datadoghq.com/articles/shai-hulud-2.0-npm-worm/"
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
# The Shai-Hulud 2.0 npm worm: analysis, and what you need to know

**Provenance.** Technical analysis and cross-vendor IOC consolidation, found during final checks for package-name versus version totals and last observed malicious publication. Captured page contains updates through November 26.

**Who is behind it.** Datadog cloud-security researchers; the firm sells detection products. Consolidated counts incorporate other vendors rather than constituting seven independent discoveries.

## Facts

- The consolidated corpus contains 796 package names and 1092 versions: "796 unique npm packages containing the Shai-Hulud 2.0 worm, affecting a total of 1,092 unique package versions." (Consolidating a cross-vendor list; as of 2025-11-26; original reporting). ^f1

- The IOC consolidation spans seven vendors plus manual validation: "a deduplicated list of IOCs spanning 7 vendors." (Consolidating a cross-vendor list; as of 2025-11-26; original reporting). ^f2

- The last malicious package publication observed by this team was November 24 at 18:00 UTC: "The last affected package we have witnessed was published at 6 p.m. UTC on November 24" (Key points and observations; as of 2025-11-25; original reporting). ^f3

- The ordinary reach figure exceeds 20 million weekly downloads: "These packages total over 20 million weekly downloads." (Key points and observations; as of 2025-11-25; original reporting). ^f4

## Views

- The authors infer that npm may have prevented further backdoored publication after their 18:00 observation. Their wording is explicitly tentative; it does not establish complete removal or cessation of infections. ^v1

## Summary

Datadog reconstructs the worm’s credential collection, cross-victim exfiltration, self-hosted-runner backdoor and npm republication. Its important counting contribution is a deduplicated list of 796 names and 1092 versions spanning seven vendor lists, with additional manual validation. These are two distinct denominators; neither is a count of maintainers or infected machines. Its normal-download figure is exposure potential, not observed malicious installs.

The 18:00 UTCNovember 24 last-publish observation is a useful separate endpoint. Against Wiz’s approximate 03:00 same-day timeline it is about 15 hours after that proposed start, but conflicting earlier-onset reports preclude a definitive global duration. The authors tentatively attribute the lack of later observed publishes to npm intervention. They do not report the registry’s exact action or prove no unobserved package followed. Continued repository creation and the later DecemberIDE/cachetail show why this publication endpoint cannot be used as last new infection. Package removal and token revocation are not timestamped here.

## Key numbers

796 names; 1092 versions; 7 vendor lists. Last malicious publish observed 18:00 UTCNov 24; ordinary volume>20 million weekly downloads.

## Methods and limits

Reverse engineering, GHArchive and consolidatedIOCs. Sampling, duplicates, known-indicator coverage and tentative attribution limit containment inference.
