---
type: "source"
kind: "post"
title: "Snipping the Long Tail of Shai-Hulud 2.0"
author: ["McCarthy, Rami"]
issued: "2025-12-30"
publisher: "Wiz Blog"
link: "https://www.wiz.io/blog/snipping-the-long-tail-of-shai-hulud-2-0"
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
# Snipping the Long Tail of Shai-Hulud 2.0

**Provenance.** Detector’s later longitudinal investigation, found by following the December 1 aftermath report. Credential table alignment was checked directly against the captured HTML table rows.

**Who is behind it.** McCarthy writes for Wiz Research, a commercial cloud-security vendor involved in response. Infection attributions and credential validity are vendor measurements, not an independently audited global census.

## Facts

- November 25–December 24 still produced roughly 100–200 new repositories daily: "approximately 100-200 new compromised repositories every day" (The Shape of the Long Tail; as of 2025-12-24; original reporting). ^f1

- Wiz attributes over 90% of long-tail infections to an installed OpenVSX extension: "Over 90% of long-tail infections originated from a single source" (OpenVSX asyncapi-preview; as of 2025-12-30; original reporting). ^f2

- The extension was pulled from its registry November 26 but remained installed: "Despite being pulled from the OpenVSX Registry on November 26th, the extension remained active on developer machines." (OpenVSX asyncapi-preview; as of 2025-11-26; original reporting). ^f3

- AsyncAPI published clean version 1.1.0 on December 24 after Wiz reported the persistence on December 23: "On December 24th, the AsyncAPI team published a clean version 1.1.0" (OpenVSX asyncapi-preview; as of 2025-12-24; original reporting). ^f4

- By December 29 activity fell to a handful, without reaching zero: "daily new repositories plummeted to just a handful" (The Shape of the Long Tail; as of 2025-12-29; original reporting). ^f5

- December 28 credential checks still found valid GitHub and npm tokens: "Dozens remain valid." (Unremediated Secrets, GitHub Tokens row (>95% revoked); npm row says >90% revoked and roughly a dozen valid; as of 2025-12-28; original reporting). ^f6

## Views

- McCarthy recommends synchronizing private mirrors with upstream removals, clearing caches and issuing a higher clean version to trigger installed-client updates. These are prescriptions informed by the observed tail; the post does not prove every client updated. ^v1

## Summary

This is the most useful source found for the question’s last-infection endpoint. It reports a month-long tail after primary containment. Roughly 5% of the observed tail was traced to private registries or caches retaining poisoned packages; over 90% was attributed to asyncapi-preview 1.0.1. Registry rollback left installed IDEs at a numerically newer malicious version, so removal alone did not cause an update. Wiz contacted AsyncAPI December 23 and the project published clean 1.1.0 December 24.

From the approximate November 24 03:00 UTC onset used in Wiz’s earlier timeline, these actions occur about 29 and 30 days later; the OpenVSX delisting was approximately two days after onset, at day resolution. New repositories still existed December 29, roughly 35 days after onset, so the last-new-infection interval is at least that long in this observation scheme, not exactly 35 days. Repeated executions and exfiltration repositories are proxies for infections. December 28 checks show high but incomplete npm/GitHub revocation; cloud credentials lag substantially. The dataset contains over 29, 000 repositories and over 12, 000 fingerprinted machines, rather than tens of thousands of distinct maintainers.

## Key numbers

~100–200 new repositories/day Nov 25–Dec 24; >90% tail attributed to IDE extension; ~5% mirrors/caches; clean update Dec 24; handful of new repositories Dec 29. Credential rows as of Dec 28: GitHub >95% revoked, npm >90%, cloud ~50%.

## Methods and limits

Longitudinal vendor corpus and credential checks. HTML table rows were checked for alignment. No universal final-infection time or exact completion of credential revocation is established. The Trust Wallet linkage is explicitly investigatory; it is not needed for the containment claims here.
