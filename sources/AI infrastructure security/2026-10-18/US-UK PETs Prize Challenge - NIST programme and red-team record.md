---
type: "source"
kind: "webpage"
title: "US-UK PETs Prize Challenge"
author: ["National Institute of Standards and Technology"]
issued: 2023-05-09
publisher: "NIST"
link: "https://www.nist.gov/itl/applied-cybersecurity/privacy-engineering/collaboration-space/challenges/us-uk-pets-prize"
accessed: 2026-10-18
tier: 2
areas: ["AI infrastructure security"]
topics: ["Cross-institution financial-crime sharing and privacy safeguards"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# US-UK PETs Prize Challenge

**Provenance.** Read NIST's competition page and team profiles, particularly financial Track A and ETH SRI red team. Page created May 9, 2023, updated August 29, 2025. This is the 2022–2023 competition record, not a subsequent production announcement.

**Who is behind it.** US government co-organizer NIST with NSF/OSTP and UK counterpart CDEI. Financial data provider Swift; regulator support included FinCEN, ICO, FCA and NECC. Team descriptions are attributed self-reports within the official page.

## Facts

- Track A sought private federated detection of "potentially anomalous payments" on "synthetic datasets created by Swift" (Track A). 2022–2023; original organizer task/data specification. No live SAR or confirmed-crime endpoint. ^f1
- The contest used concept papers, "prototype development" and an independent privacy-red-team phase (Competition Structure). US financial winners included Scarlet Pets, Rutgers; PPMLHuskies, UW Tacoma/Delft/Brasília; ILLIDAN, MSU/Calgary; Visa received special recognition. Same competition; original participant record. ^f2
- ETH SRI's red-team profile reports bank-flag inference attacks with "near-perfect accuracy" (ETH SRI, Summary of Approach). Same competition; original red-team claim hosted by NIST, with neither affected-team identities nor numeric denominators disclosed in this profile. It does not establish every winner leaked. ^f3

## Views

- NIST presents PETs as a route to collaborative utility while maintaining privacy; the red-team phase treats privacy as a separate evaluation rather than something implied by federation. ^v1

## Summary

The prize created implemented, adversarially tested prototypes. It did not certify production bank deployment. Financial evaluation concerned synthetic payment labels, with bank-held account attributes and network-held transactions. The official red-team account shows why keeping raw data at each institution is insufficient by itself: messages or useful outputs may reveal sensitive attributes. [[US-UK PETs Prize - Privacy-Enhanced Federated Anomaly Detection]] gives one winning team's measured utility and explicit leakage assumptions.

## Key numbers

- No numerical operational false-match rate or confirmed-crime count. The red-team's qualitative accuracy claim has no public denominator here.

## Methods and limits

Competition and team-profile record. Synthetic-label performance, privacy attacks and eventual real-world effectiveness are separate endpoints; no original detailed ETH attack report was located in this run.
