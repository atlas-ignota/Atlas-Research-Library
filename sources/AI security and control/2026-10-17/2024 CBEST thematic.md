---
type: "source"
kind: "report"
title: "2024 CBEST thematic"
author: ["Bank of England","Prudential Regulation Authority","Financial Conduct Authority"]
issued: "2024"
publisher: "Bank of England"
link: "https://www.bankofengland.co.uk/financial-stability/operational-resilience-of-the-financial-sector/2024-cbest-thematic"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Mandatory adversary testing in financial supervision"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# 2024 CBEST thematic

**Provenance.** Official thematic, last updated 13 December 2024; read testing observations and threat-intelligence findings. Found through the regulator’s index.

**Who is behind it.** UK financial regulators with NCSC commentary; they run and endorse the programme. Anonymised participant observations, not representative sector statistics.

## Facts

- Testers encountered "a lack of detection of data exfiltration" (Detection and response). As of 2024 thematic; original findings, no prevalence supplied. ^f1
- Even after detection, there was "Insufficient containment of red team testers" (same section). Same date; original observed response weakness. Detection and containment are distinct outcomes. ^f2
- Poor response communication let intruders "view the coordination" of incident response (same section). Same date; original test finding about compromised coordination channels. ^f3
- Prevention gaps included "overly ‘flat’ networks" and weak privileged-access controls (Network security; Identity management). Same date; original qualitative observations. ^f4

## Views

- Regulators recommend practising detection and incident management alongside stronger foundational controls. Their commentary explicitly adds no new regulatory expectations. ^v1

## Summary

The report documents late/missed detection, missing exfiltration alerts and failed containment after detection. It also identifies credential, segmentation and threat-intelligence integration weaknesses. These are concrete mechanisms without numerical frequencies or a critical-service capture rate.

## Key numbers

- No overall test-count, attack-success or detection denominator is provided.

## Methods and limits

- No public closure/retest dataset establishes which remediation succeeded.
