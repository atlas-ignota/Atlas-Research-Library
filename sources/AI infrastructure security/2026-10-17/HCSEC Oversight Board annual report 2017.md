---
type: source
kind: report
title: "Huawei Cyber Security Evaluation Centre (HCSEC) Oversight Board: Annual Report 2017"
author: ["HCSEC Oversight Board"]
issued: 2017-07-21
publisher: "Cabinet Office / GOV.UK"
link: "https://www.gov.uk/government/publications/huawei-cyber-security-evaluation-centre-oversight-board-annual-report-2017"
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

# Huawei Cyber Security Evaluation Centre (HCSEC) Oversight Board: Annual Report 2017

**Provenance.** Third annual report, cover April 2017, published 21 July. Official series; technical-assurance sections read directly and in parallel. Printed page numbers match PDF page positions. Full text: HCSEC Oversight Board annual report 2017 - Full text.

**Who is behind it.** The Board is chaired by the government cyber-security authority and includes Huawei executives and UK operator/government representatives. HCSEC is Huawei-owned and company-funded, with government direction and required operational independence. The Board assesses this risk-mitigation arrangement; it is neither a vendor-independent product certification nor a whole-network inspection. GCHQ/NCSC technical judgments and the external management audit have different scopes. NCSC is the named technical assessor in the passages below.

## Facts

- The reconstruction problem is explicit: "the inability for HCSEC to consistently and easily reproduce a full product binary from the received source code" (§3.10, p.15). Published in 2017 about the investigation of preceding work; original disclosure. ^f1
- The investigation was directed, not just a paperwork review: "Under NCSC direction, HCSEC performed a focused set of works to understand the root cause" (§3.11, p.15). §3.6 dates significant effort to 2016. Original account of discovery. ^f2
- A first cause was variable build engineering: "on average the build processes are not conducive to the repeatable, deterministic production of binaries" (§3.12, p.15). As of the investigation reported in 2017; original finding across differing product groups. ^f3
- A second cause was incomplete source delivery: Huawei HQ delivered code for UK-procured features, "this being a subset of the code required to build the binary installed on the network elements" (§3.13, p.15). As of the 2017 report; original finding, also inconsistent across operator versions/releases. ^f4
- The consequence was unevaluated additional code: "The incomplete delivery of source code obviously means that HCSEC cannot provide assurance or risk management artefacts for the additional code" (§3.14, pp.15–16). As of publication; original stated coverage limitation. ^f5
- Huawei and the UK parties agreed full-source redelivery: "The redelivery process is intended to be complete by December 2017" (§3.15, p.16). As of publication; promised endpoint, not a completion measurement. ^f6
- Real deployment could precede a full solution evaluation: an SMSC could not be configured to match the intended deployment, and "The operator chose to deploy the solution regardless" (§3.2, p.13). As of 2016 work reported in 2017; original documented evaluation exception, with a lightweight threat assessment and one subcomponent evaluated instead. ^f7

## Views

- NCSC "does not believe this process is in any way malicious" (§3.14, p.16), based on targeted analysis of previously received source and corresponding binaries. It interprets the omission as delivery of only purchased features; this is a bounded assessment, not proof that omitted code was harmless. ^v1
- NCSC expected no national-security detriment, but stated: "we cannot be sure until the entire codebase is redelivered in full and analysis performed" (§3.15, p.16). Its expectation is explicitly conditional on further delivery and inspection. ^v2
- NCSC favoured assigning more repetitive equivalence work to Huawei R&D, with HCSEC independently verifying it (§3.16, p.16), to make the task sustainable with limited staffing growth. This was a process proposal, not completed correspondence. ^v3

## Summary

This report provides the first detailed public explanation in this series of the source-to-binary gap. HCSEC's attempts to reconstruct complete product binaries from the supplied source did not work consistently. Focused analysis under NCSC direction identified two different causes. Huawei's underlying engineering did not reliably produce repeatable binaries, and its source-delivery team extracted only code for features purchased by UK operators. Installed binaries contained additional feature code, so examination of the supplied subset did not cover everything that could execute.

The report carefully distinguishes confidence about intent from confidence about completeness. Targeted analysis led NCSC to regard the delivery practice as nonmalicious. But incomplete delivery still prevented assurance for the omitted code, and only full redelivery followed by analysis could settle its effects. The promised redelivery deadline was December 2017, with higher-risk products first. Work was divided so that Huawei R&D would perform more of the repetitive reconstruction task and HCSEC would validate the result.

The report also shows why product assessment is not a blanket deployment certificate. A virtualised SMSC solution could not be made representative of the operator's intended system; the solution evaluation was abandoned and the operator nevertheless deployed. These examples constrain interpretation of the Board's continued favourable view of HCSEC's competence. Competent inspection had found a problem that the wider assurance arrangement had yet to resolve.

## Key numbers

- December 2017: intended completion of complete-source redelivery (§3.15; f6).
- At least every two years: NCSC's stated product-evaluation intent for relevant UK products (§3.3), not inspection of every update or continuous runtime coverage.

## Methods and limits

Root-cause analysis of failed reconstruction plus targeted source/binary comparison; product details and raw differences are not published. The report does not quantify omitted code or show complete closure. Redelivery outcomes appear in [[HCSEC Oversight Board annual report 2018]].
