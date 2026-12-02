---
type: source
kind: report
title: "Cybersecurity for smart inverters :"
author: ["McCarthy, James", "Marron, Jeffrey", "Faatz, Don", "Rebori-Carretero, Daniel", "Wiltberger, Jonathan", "Urlaub, Nik"]
issued: 2024-12-20
publisher: "National Institute of Standards and Technology (U.S.)"
link: "http://dx.doi.org/10.6028/nist.ir.8498"
doi: "10.6028/nist.ir.8498"
report-number: "NIST IR 8498, Final, December 2024"
accessed: 2026-10-13
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Distributed energy resource compromise and grid stability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: report
oa-url: "https://doi.org/10.6028/nist.ir.8498"
oa-version: "publishedVersion"
bib-checked: 2026-10-13
---

# Cybersecurity for Smart Inverters: Guidelines for Residential and Light Commercial Solar Energy Systems

**Provenance.** Read [final December 2024 report](https://nvlpubs.nist.gov/nistpubs/ir/2024/NIST.IR.8498.pdf), particularly Appendix D. Excluded the initial public draft from the note. Bibliographic metadata verified with the supplied bib helper on 2026-10-13.

**Who is behind it.** NIST NCCoE and MITRE authors, with government, academic and vendor collaborators acknowledged. Guidance plus a small product-capability examination, not a representative market survey or grid-effect trial. Cover spells Wiltberger's given name Johnathan; inner title page uses Jonathan.

## Facts

- Five commercially available smart inverters were examined/tested; testing was "performed in Fall 2022" (Appendix D, p.27). Original tests, as of fall 2022, published December 2024. ^f1
- None of the five supports MFA in Table 4 (p.28); only one meets the security-event logging criteria: "fully supported the test criteria" (Appendix D.3, p.30). Original capability assessment, fall 2022. ^f2
- Two can disable unused interfaces/functions: "Only two of the tested inverters" (Appendix D.6, p.31); only one supports configuration backup/restore (D.5, pp.30–31). Original tests, fall 2022. ^f3

## Views

- NIST recommends credential changes, role-based access, security logs, authenticated updates, backups, unused-function disabling and communication isolation. Manufacturers must supply capabilities owners cannot add themselves; normative recommendations, not a measured resilience improvement. ^v1

## Summary

The report is useful because it checks whether homeowner-facing advice is technically possible. Five systems, spanning direct, gateway and cloud connections, differ in the defensive functions they support. The dated sample reveals practical limitations in logging, backups and function disabling, alongside support for updates and some role-based controls.

Absent capabilities can constrain procurement and recovery even when a customer follows reasonable security advice. A requirements list should therefore be accompanied by product verification. The existence of documented cellular connectivity is also ordinary product functionality, not evidence of covert radios.

The sample is small, anonymized and older than publication. It cannot establish the share of today's installed fleet that has these weaknesses. Examination of documentation and interaction with interfaces tests guideline support rather than proving a remote exploit. For gateway/cloud products, testing did not determine which component implemented each capability.

Use [[Summary Report on Photovoltaics - NTC 2026]] for newer empirical vulnerability findings and [[The Security Risks of Internet-Exposed Solar Power Systems]] for reachable-interface counts. Keep their denominators distinct. None supplies a universal grid-collapse threshold, but together they establish concrete questions about control authority, visibility and restoration.

## Key numbers

- Five systems, rated 5–15 kW (Table 3, p.28); testing in fall 2022: f1.
- MFA 0/5; security logging 1/5; backup/restore 1/5; function disabling 2/5: f2–f3 and Tables 4, 6, 8, 9.

## Methods and limits

Documentation examination and interface tests; anonymized convenience sample. No coordinated switching experiment or bulk-system simulation. Frontmatter metadata awaits bib, including the author-name discrepancy.

## Bibliographic verification

On 2026-10-13, the supplied bibliography helper verified identifier 10.6028/nist.ir.8498 and returned `retracted: false`. This pass read the registry output; the paper body was not reread. Existing edition-specific reading evidence remains dated to its original pass.
