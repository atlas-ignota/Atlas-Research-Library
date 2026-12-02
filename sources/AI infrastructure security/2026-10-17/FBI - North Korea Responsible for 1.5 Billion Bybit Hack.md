---
type: source
kind: report
title: "North Korea Responsible for $1.5 Billion Bybit Hack"
author: ["Federal Bureau of Investigation"]
issued: 2025-02-26
publisher: "FBI Internet Crime Complaint Center"
link: "https://www.ic3.gov/PSA/2025/PSA250226"
report-number: "I-022625-PSA"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# North Korea Responsible for $1.5 Billion Bybit Hack

**Provenance.** FBI attribution announcement, read on IC3 after the FBI.gov helper route returned 403. Same release also at https://www.fbi.gov/investigate/cyber/alerts/2025/north-korea-responsible-for-1-5-billion-bybit-hack . One work, two official publication routes.

**Who is behind it.** US federal law enforcement; authoritative evidence of the government’s attribution, with underlying intelligence and attribution method undisclosed. This is not a forensic postmortem of Safe’s signing infrastructure.

## Facts

- FBI attributes "the theft of approximately $1.5 billion USD in virtual assets" from Bybit to North Korea, dating it "on or about February 21, 2025" (opening paragraph). As of February 26; original official attribution and approximate valuation, not a blockchain-vendor estimate. ^f1
- FBI names the activity "TraderTraitor" (opening paragraph) and reports conversion to Bitcoin and dispersal across thousands of addresses (next paragraph). As of February 26; original investigative statement, with no disclosed confidence interval or tracing method. ^f2

## Views

- FBI recommends providers block transactions associated with the listed addresses (How You Can Help). This is a response recommendation, not evidence all listed assets were frozen or recovered. ^v1

## Summary

The release supplies government attribution and an approximate loss amount/date. It names the relevant DPRK activity cluster and publishes addresses for disruption. It gives no signer threshold, compromised-key count, initial-access date, detection latency or provider-remediation findings. Those mechanisms require the separate Safe, Sygnia and NCC accounts.

## Key numbers

- Approximately $1.5 billion; on or about February 21 (opening paragraph). Both are explicitly approximate.

## Methods and limits

Official conclusion without public supporting intelligence; no technical custody reconstruction. The linked 2022 TraderTraitor advisory describes broader tactics and should not be treated as the specific initial-access evidence for Bybit.
