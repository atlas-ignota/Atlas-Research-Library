---
type: "source"
kind: "post"
title: "Details about the event-stream incident"
author: ["npm","adam-npm"]
issued: "2018-11-27"
publisher: "npm Blog Archive"
link: "https://blog.npmjs.org/post/180565383195/details-about-the-event-stream-incident"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Supplier backdoors and post-incident integrity reforms"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---
# Details about the event-stream incident

**Provenance.** npm Security’s first-party incident analysis, found through historical incident searches. Read the archived npm blog text; the archive is the publisher’s own surviving page.

**Who is behind it.** npm was the registry custodian. The byline is the handle adam-npm; the page does not expand it into a verified personal name.

## Facts

- npm says it received notification on the morning of November 26: "On the morning of November 26th, npm’s security team was notified" (Opening; as of 2018-11-26; original reporting). ^f1

- Registry response removed both malicious dependency and affected parent version: "removing flatmap-stream and event-stream@3.3.6 from the Registry" (Opening; as of 2018-11-26; original reporting). ^f2

- npm assumed ownership to prevent renewed abuse: "taking ownership of the event-stream package to prevent further abuse." (Opening; as of 2018-11-26; original reporting). ^f3

- The malicious code was in flatmap-stream 0.1.1: "The malicious package was version 0.1.1 of flatmap-stream" (Opening; as of 2018-11-27; original reporting). ^f4

- npm corrected early claims that compromised code never reached Copay releases: "the malicious code was deployed on versions 5.0.2 through 5.1.0." (Opening, quoting Copay; as of 2018-11-27; repeats Copay’s confirmation, linked from the original article). ^f5

## Views

- npm says most installations would not activate the targeted payload because it depended on a specific Copay build environment. This narrows successful compromise, not the number of poisoned downloads. ^v1

## Summary

This was a socially engineered transfer of maintainer authority, followed by a malicious dependency update. It was not an automatically replicating stolen-token worm. npm’s first-party account identifies the actions under registry control: removal and package takeover. Its September 9 date refers to adding flatmap-stream as a dependency of event-stream 3.3.6, not to first malicious publication. The October 5 malicious flatmap-stream release is independently reconstructed by Snyk and the EUROSEC study.

The report says notification and response happened November 26, but supplies no exact clock or token-revocation timeline. Snyk’s October 5 onset gives approximately 52 days to registry removal at date resolution; suspicion in public issues preceded npm’s reported notification by about a week. The parent version was still reachable through old semver ranges even after a clean major release. Confirmed Copay 5.0.2–5.1.0 distribution also shows that removing registry artifacts did not undo already-built software. No final downstream infection count or time is given.

## Key numbers

Malicious flatmap-stream 0.1.1; removed parent event-stream 3.3.6; downstream Copay 5.0.2–5.1.0. Registry actionNov 26; no exact removal or revocation clock.

## Methods and limits

First-party response plus attributed downstream confirmation. Do not mistake benign dependency introduction for malware onset or ordinary event-stream downloads for stolen-wallet counts.
