---
type: source
kind: report
title: "Huawei Cyber Security Evaluation Centre (HCSEC) Oversight Board: Annual Report 2015"
author: ["HCSEC Oversight Board"]
issued: 2015-03-25
publisher: "Cabinet Office / GOV.UK"
link: "https://www.gov.uk/government/publications/huawei-cyber-security-evaluation-centre-oversight-board-annual-report-2015"
accessed: 2026-10-17
license: "Open Government Licence v3.0, except where otherwise stated; Crown copyright"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Telecom supplier assurance and source-to-binary correspondence"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Huawei Cyber Security Evaluation Centre (HCSEC) Oversight Board: Annual Report 2015

**Provenance.** First Board annual report, cover March 2015, published 25 March. Found through the official annual-report series; technical-assurance sections and summary read, with parallel reading of the report. References use one-based PDF pages. Full text: HCSEC Oversight Board annual report 2015 - Full text.

**Who is behind it.** The Board is chaired by the government cyber-security authority and includes Huawei executives and UK operator/government representatives. HCSEC is Huawei-owned and company-funded, with government direction and required operational independence. The Board assesses this risk-mitigation arrangement; it is neither a vendor-independent product certification nor a whole-network inspection. GCHQ/NCSC technical judgments and the external management audit have different scopes.

## Facts

- HCSEC's legal/funding position is explicit: "HCSEC is a part of Huawei and is fully funded by the company" (§1.6). As of the 2015 report; original institutional account. ^f1
- The evaluation covered selected products and deployments: "HCSEC completed four solution evaluations, with a fifth underway, as well as five product evaluations" (§2.3, PDF p.14), during 2014. Original programme count; this is not a count of all releases or running binaries. ^f2
- The tool portfolio included "tools to infer characteristics of binaries (including binary equivalence)" (§2.6, PDF p.15). As of work during 2014; original technical account. This documents tooling, not demonstrated correspondence across deployed products. ^f3

## Views

- GCHQ judged the assurance "of sufficient scope and quality as to be appropriate for the current stage" (§2.19, PDF p.19), reasoning from the evaluations, staff and developing tools. This is a stage-relative assessment, not a guarantee of absent hidden functionality. ^v1
- The Board concluded that 2014–15 HCSEC obligations had been fulfilled and national-security risks "have been sufficiently mitigated" (§4.3, PDF p.26). This favourable conclusion predates the detailed correspondence failures disclosed in later reports. ^v2

## Summary

The first report establishes the institutional and methodological baseline. HCSEC supplies product evaluations, generally performed in isolation, and solution evaluations in the context of an operator's wider network. Its outputs inform risk management by government, operators and Huawei rather than authorize every installation. In 2014 the programme completed four solution and five product evaluations, with another solution assessment underway. Its research tools automate parts of vulnerability discovery and binary analysis, leaving specialist analysts to perform deeper work.

Binary equivalence appears as a tool capability within a broader research programme. The report does not demonstrate that all delivered source could be rebuilt to the executables installed in UK networks. Equally, it does not contain the explicit later disclosure of incomplete source delivery and nonrepeatable builds. The contemporaneous favourable assessment therefore needs to be retained on its own terms, without importing the 2017 or 2019 findings into this report year.

The account also explains a recurring practical constraint: specialist recruitment and clearance requirements limit how quickly an evaluation team can scale. Engineering improvement at Huawei and a working vulnerability-response relationship are treated as necessary supports for the assurance arrangement, rather than consequences of source access alone.

## Key numbers

- Four completed solution evaluations, one underway, five product evaluations during 2014 (§2.3; f2).

## Methods and limits

Official self-report of a government-directed, vendor-funded arrangement. Evaluations are selected and deployment context matters. No fleet-wide source-to-binary coverage denominator, runtime-measurement protocol, false-negative rate or proof of absence of backdoors is supplied in the sections read. Later reports are separately noted; see [[HCSEC Oversight Board annual report 2016]] and [[HCSEC Oversight Board annual report 2017]].
