---
type: source
kind: report
title: "Huawei Cyber Security Evaluation Centre (HCSEC) Oversight Board: Annual Report 2018"
author: ["HCSEC Oversight Board"]
issued: 2018-07-19
publisher: "Cabinet Office / GOV.UK"
link: "https://www.gov.uk/government/publications/huawei-cyber-security-evaluation-centre-oversight-board-annual-report-2018"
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

# Huawei Cyber Security Evaluation Centre (HCSEC) Oversight Board: Annual Report 2018

**Provenance.** Fourth annual report, cover July 2018, published 19 July. Official series; core technical sections read directly and full report read in parallel. Part II's internal heading says 2017, an apparent retained heading; cover, landing page and substance identify the 2018 report. Printed and PDF page positions match. Full text: HCSEC Oversight Board annual report 2018 - Full text.

**Who is behind it.** The Board is chaired by the government cyber-security authority and includes Huawei executives and UK operator/government representatives. HCSEC is Huawei-owned and company-funded, with government direction and required operational independence. The Board assesses this risk-mitigation arrangement; it is neither a vendor-independent product certification nor a whole-network inspection. GCHQ/NCSC technical judgments and the external management audit have different scopes.

## Facts

- Complete-source packages were redelivered early: "The redelivery of code packages was completed three months ahead of the deadline" (§3.10, p.14), referring to December 2017. Reported in 2018 about 2017 delivery; original programme result. ^f1
- The observation was more code, not completed correspondence: "all new packages contain more code" (§3.11, p.14). The same paragraph makes final verification conditional on successful completion of the Binary Equivalence Programme (BEP). As of the 2018 report; original finding. ^f2
- Huawei R&D's reproduction work showed that "the underlying engineering and build process was not repeatable" (§3.13, p.14). Four products from different product groups exposed similar problems (§3.14). As of work reported in 2018; original cross-product finding. ^f3
- Four pilots yielded "a single product that can be built repeatedly from source to the General Availability (GA) version as distributed" (§3.15, p.15). As of the report; original limited positive result. ^f4
- That successful build was not in UK operation: "This particular build has yet to be deployed by any UK operator" (§3.15, p.15). As of the report; original deployment-status limitation, distinct from f4. ^f5
- General rollout remained planned: "this will be completed by mid 2020" (§3.15, p.15), conditional on continued success of initial trials; wider engineering integration had not occurred. As of the report; Board/NCSC expectation, not a measured completion date. ^f6
- A September 2017 Shenzhen review found that "security critical third party software used in a variety of products was not subject to sufficient control" (§3.19, p.16). Reported in 2018; original finding from a technical visit reviewing redelivery and BEP. ^f7

## Views

- The Board could offer only limited assurance because of "the lack of the required end-to-end traceability from source code examined by HCSEC through to executables use by the UK operators" (§3.18, p.16; 'use' is the original wording). Full packages and one pilot did not satisfy that requirement. ^v1
- NCSC was less confident in long-term assurance because of recurrent critical engineering shortfalls, while still favouring this mitigation model (§3.28, p.18). It expressly says the risks did not arise from HCSEC staffing or capability. ^v2

## Summary

The report separates successful source redelivery from successful binary correspondence. Packages due by December 2017 were delivered three months early and contained additional code. That addressed the earlier delivery process, but did not make Huawei's engineering repeatable or demonstrate equivalence with all installed binaries. Huawei R&D and HCSEC examined four products across different groups and found reproduction problems across product lines.

One pilot could now be rebuilt to its generally available release. This was a real technical success, but no UK operator had deployed that build. Three other pilots, a second batch and eventual all-product coverage were still plans. The expectation of completion by mid-2020 depended on trial success; the engineering changes had not yet entered the broader development process. NCSC's intended scope was routine comparison for every deployed UK product version assessed by HCSEC.

The equivalence investigation also helped expose a separate lifecycle problem. A September 2017 technical visit reviewing source redelivery and BEP found insufficient control of security-critical third-party software. Support arrangements for some components would end before the containing products' lifetime. Together these problems weakened the sustainability of the entire mitigation approach.

The report's limited-assurance language therefore concerns a missing chain from examined source to operational executables and the engineering processes needed to maintain it. It does not establish malicious substitution. Nor does its account contain the later global $2 billion transformation promise, which belongs to subsequent statements and the 2019 report.

## Key numbers

- Four pilot products; one repeatable GA build; zero UK deployments of that particular build at reporting (§§3.14–3.15; f3–f5).
- December 2017 redelivery deadline completed three months early (§3.10; f1); mid-2020 broader BEP completion was conditional (§3.15; f6).

## Methods and limits

Cross-product reconstruction and technical visits, but no public raw test corpus or fleet-wide coverage fraction. Redelivery is not proof of completeness verified through a build. The next report identifies why the pilot could not be deployed: [[HCSEC Oversight Board annual report 2019]].
