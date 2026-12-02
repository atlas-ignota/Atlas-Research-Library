---
type: "source"
kind: "paper"
title: "Generalizability of FDA-Approved AI-Enabled Medical Devices for Clinical Use"
author: ["Windecker, Daniel","Baj, Giovanni","Shiri, Isaac","Kazaj, Pooya Mohammadi","Kaesmacher, Johannes","Gräni, Christoph","Siontis, George C. M."]
issued: "2025-04-30"
publisher: "JAMA Network Open"
link: "http://dx.doi.org/10.1001/jamanetworkopen.2025.8052"
doi: "10.1001/jamanetworkopen.2025.8052"
license: "CC BY 4.0"
accessed: "2026-10-19"
tier: 1
areas: ["AI security and control"]
topics: ["Product recalls and safety-stop implementation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Generalizability of FDA-Approved AI-Enabled Medical Devices for Clinical Use

**Provenance.** Original cross-sectional FDA-public-record study, found through the recall-study citation chain. Read Europe PMC JATS XML (PMC12044510), including main text, structured Table and disclosures. [Publisher](https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2833324); [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12044510/). Bibliographic fields verified with bib.

**Who is behind it.** University of Bern cardiology and neuroradiology researchers, with French neuroradiology affiliations. Kaesmacher reports outside grants including Siemens and Boehringer Ingelheim; Gräni reports research funding from public, foundation and pharmaceutical sources and editorial roles. The paper focuses on generalizability and transparency, not adjudication of particular injuries.

## Facts
- **Device cohort:** “all AI-enabled medical devices” listed from registry inception “to August 31, 2024” were included (Methods, AI-Enabled Medical Devices). Results describe 903 devices; 877 (97.1%) used 510(k), 22 De Novo, two PMA, and two 510(k)-exempt (Results, General Characteristics; structured Table, submission-type rows). Original abstraction; August 31, 2024 snapshot. Table columns and submission rows were read from the original structured XML, not inferred from flattened PDF text. ^f1
- **Three distinct clinical-evidence states:** “A clinical performance study was reported for 505” devices (55.9%); 218 submissions (24.1%) “explicitly stated that no such study had been conducted,” while 180 (19.9%) did not specify whether one had been performed (Results, Clinical Performance Studies). These states must not be collapsed into one no-validation category. Original abstraction; August 2024. ^f2
- **Recalled devices:** “43 of 903 devices (4.8%) had been recalled” (Results, Recalled Devices). The paper reports devices with a recall, not the total number of recall events. This is a cross-sectional historical cohort, not a one-year incidence estimate. Original FDA-record analysis; August 2024. ^f3
- **Lag:** “The median (IQR) time lag between the decision of acceptance and the recall date was 1.2 (0.7-2.9) years” (Results, Recalled Devices). This concerns the recalled-device subset; it is not the median safe lifetime of all devices. Original analysis; August 2024. ^f4
- **Clinical evidence among recalls:** “Clinical performance studies had been reported in 13 of the recalled devices (30.2%)” (Results, Recalled Devices), denominator 43; only four of those 13 specified study design. Reported study presence is not equivalent to prospective validation or successful external clinical validation. Original abstraction; August 2024. ^f5

## Views
- Windecker and colleagues recommend ongoing performance monitoring and re-evaluation because population, equipment and acquisition changes can undermine generalizability. Their descriptive study establishes public-reporting gaps, not the causal benefit of a specific monitoring policy (Discussion, Clinical Evaluation of Devices; Conclusions). ^v1

## Summary
This study characterizes 903 AI-enabled devices on the FDA website as of August 2024. It is valuable for distinguishing an explicitly absent clinical performance study from missing public information. Of the cohort, 505 have a reported study, 218 explicitly have none, and 180 leave the matter unspecified. Even when a study is reported, its design and population details are often absent.

The recall analysis identifies 43 devices with a recall, with a median decision-to-recall lag of 1.2 years. Thirteen recalled devices have a reported clinical performance study. These are device counts, not recall events or units withdrawn. The article does not supply an AI-specific cause classification, and being recalled does not necessarily mean permanent market withdrawal or that the learned component failed.

Nearly all devices use 510(k). This means the title's generic “FDA-Approved” language must not be mistaken for a cohort confined to the PMA pathway. The authors intentionally use the broad FDA AI list, which covers heterogeneous software and combined hardware/software products.

Public FDA documents alone cannot reveal all evidence submitted privately, and the authors did not search other publication sources for clinical evaluations. Some functions may establish substantial equivalence without clinical performance studies. The study supports careful documentation of evidence availability and follow-up, rather than a blanket inference that every device without a reported study lacked adequate validation.

## Key numbers
- 903 listed devices; 43 with recalls (4.8%), median lag 1.2 years (IQR 0.7–2.9) (f1, f3–f4).
- Reported clinical study / explicitly none / unspecified: 505 / 218 / 180 (f2).
- 13/43 recalled devices with a reported study; four of those 13 specify design (f5).

## Methods and limits
- Descriptive device-level public-record analysis. No comparison cohort of unapproved AI devices or devices in other jurisdictions; no exposure denominator.
- Main Table's clinical-study and recall relationships are retained in the full text as the original XML table, preserving headers and row spans.
- Ren 2026 reuses this 903-device cohort and its 43 recalled devices; it is additional analysis, not an independent replication or another set of 43 failures.
