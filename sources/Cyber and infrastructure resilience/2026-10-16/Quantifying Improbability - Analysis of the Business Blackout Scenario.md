---
type: "source"
accessed: "2026-10-16"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["AI cyber risk assessments for critical infrastructure"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Quantifying Improbability: An Analysis of the Lloyd’s of London Business Blackout Cyber Attack Scenario"
author: ["Lee, Susan","Moskowitz, Michael","Pinelis, Jane"]
issued: 2018
publisher: "Johns Hopkins University Applied Physics Laboratory"
report-number: "NSAD-R-18-027"
link: "https://www.jhuapl.edu/sites/default/files/2022-12/QuantifyingImprobability.pdf"
---

# Quantifying Improbability: An Analysis of the Lloyd’s of London Business Blackout Cyber Attack Scenario

**Provenance.** Read original PDF pp.vii,1–7,17–22,41 via GovAI citation; results selectively skimmed. Alternate [official URL](https://www.jhuapl.edu/Content/documents/QuantifyingImprobability.pdf). Copyright reserved; full-text wanted records unestablished republication basis, not download failure.

**Who is behind it.** APL infrastructure-threat and statistical analysts; no external funding identified in passages read.

## Facts
- Assumes “18,000 megawatts” lost triggers a cascade (pp.3–7; 2018; inherited scenario assumption from [[Business Blackout - Lloyds and Cambridge 2015]], not validated physics). ^f1
- Explicitly assumes attackers “overcome the protective devices in every case; this overstates the risk” (p.20; 2018; original model limitation). ^f2

## Views
- Authors distinguish network-updateable protection from devices requiring physical access; coverage/diversity affect compromise probability (p.20). ^v1

## Summary
Stochastic reconstruction varies plant selection, compromise and generator limits. Results depend strongly on asset distribution and arbitrary scenario constraints; they are sensitivity illustrations, not calibrated real-attack probabilities.

## Key numbers
- 18GW cascade threshold remains untested (p.19). No AI capability threshold.

## Methods and limits
EIA plant/generator data plus hypothetical compromise rates. Assumes persistent access, omits detection/time, and models neither cascading physics nor restoration. Equipment damage prolongs recovery by premise; probability of defeating protection is not measured.

## 2026-10-17 — codex-2 — gpt-6 (Codex): protective-device diversity

**Provenance.** Parallel reader reread pp.3–4,19–20 of the original; parent checked the fetched p.20 passage. Existing topics retained.

### Facts

- APL distinguishes remotely updated protection from devices that “can be updated only through physical access” (printed p.20; PDF p.30). It calls for the “distribution of IEDs by manufacturer” (same page) and patch-frequency data to refine common-vulnerability estimates. As of 2018; original analysis/research requirements, not observed independence shares. ^c2plant-20261017-f1

### Views and limits

APL explicitly acknowledges its universal protective-device-defeat assumption, already quoted in this note's f2. Its statistical reconstruction does not validate the inherited 18 GW cascade threshold or electrical dynamics. **Library interpretation:** named platform penetration tests and actual protection configuration/access records are inputs this model leaves unresolved, not consequences established by its probabilities. ^c2plant-20261017-v1
