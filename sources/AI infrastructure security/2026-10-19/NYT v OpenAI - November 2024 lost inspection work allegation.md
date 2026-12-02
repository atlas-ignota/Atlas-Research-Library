---
type: "source"
kind: "court-filing"
title: "The New York Times Company v. Microsoft Corporation — Plaintiffs’ Supplemental Status Update re Training Data Inspection"
author: ["Crosby, Ian B.","Lieberman, Steven"]
issued: "2024-11-20"
publisher: "United States District Court, Southern District of New York (filed by plaintiffs)"
link: "https://storage.courtlistener.com/recap/gov.uscourts.nysd.612697/gov.uscourts.nysd.612697.328.0.pdf"
report-number: "1:23-cv-11195-SHS-OTW, ECF 328"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Confidential inspection of AI training data and code in litigation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The New York Times Company v. Microsoft Corporation — Plaintiffs’ Supplemental Status Update re Training Data Inspection

**Provenance.** Two-page court-stamped plaintiffs’ letter, read in the Register-hosted PDF (https://regmedia.co.uk/2024/11/21/nyt-openai-deletion-letter.pdf). CourtListener docket confirms ECF 328 and filing date. Found through contemporaneous reporting; the note relies on the filing itself.

**Who is behind it.** Counsel for The New York Times and Daily News plaintiffs, seeking an order requiring OpenAI to search its datasets and identify training use of their articles. Adversarial allegations, supported by a cited declaration and correspondence not separately read here. OpenAI disputes their characterization in ECF 345.

## Facts

- The publishers report actual access through two dedicated VMs and 150 additional person-hours of searches since November 1: "two dedicated virtual machines" (p.1). As of 2024-11-20. Plaintiffs’ contemporaneous account; not independently verified. ^f1
- They allege a November 14 loss of search programs and results on one VM: "On November 14" (p.1). As of 2024-11-14. Plaintiffs’ account of the incident. ^f2
- The letter distinguishes partial recovery from loss of the organizational metadata needed to locate matches: "irretrievably lost" (p.1). As of 2024-11-20. Plaintiffs’ account of recovery as of filing. ^f3
- The publishers do not allege intentional deletion in this letter: "no reason to believe was intentional" (p.2). As of 2024-11-20. Plaintiffs’ stated position. ^f4

## Views

- Crosby and Lieberman ask that OpenAI search its own data and identify the works used (p.2). This is requested relief, not a finding of breach. ^v1

## Summary

The publishers allege that engineers erased their programs and search results from one inspection VM on November 14, leaving recovered results unusable because names and directory structure were lost. They seek producer-run searches instead of bearing the inspection burden. They expressly do not allege intentional erasure. OpenAI disputes loss of file contents and assigns responsibility differently in [[NYT v OpenAI - response on lost inspection metadata]]. Neither filing establishes a protective-order breach.

## Key numbers

- Two dedicated VMs; 150 additional person-hours since November 1, 2024 (p.1).
- Alleged deletion November 14; letter filed November 20 (pp.1–2).

## Methods and limits

Read both pages. Summary and quotations are shortened to respect reproduction limits. No VM logs or underlying training material examined. Declaration and exhibits are cited by the filing, not independently verified. No public exfiltration or protective-order violation is established by this letter.
