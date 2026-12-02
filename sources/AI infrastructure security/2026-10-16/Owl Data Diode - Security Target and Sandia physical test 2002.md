---
type: "source"
kind: "report"
title: "Owl Computing Data Diode Common Criteria Security Target (EAL2), Version 4.0"
author: ["Science Applications International Corporation"]
issued: "2002-10-31"
publisher: "Owl Computing Technologies"
link: "https://www.commoncriteriaportal.org/nfs/ccpfiles/files/epfiles/st_vid4000-st.pdf"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Cross-domain channel assurance and deployment"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Owl Computing Data Diode Common Criteria Security Target (EAL2), Version 4.0

**Provenance.** Public Security Target prepared by SAIC for Owl, found through the 2002 validation package. Targeted scope and vulnerability sections read through parallel reader; note author rechecked the original extracted paragraph. Certification result is in separate [[Owl Data Diode - NIAP EAL2 validation 2002]].

**Who is behind it.** Commercial laboratory preparing assurance evidence for the vendor. It repeats a Sandia independent-test report not available in the public package; mechanism and remediation details cannot be audited from this paragraph.

## Facts

- The target says Sandia testing identified "potential vulnerabilities whereby the photo-detector could, under extreme circumstances, emit light" (§7.2.6, p.28/PDF31). Repeats Sandia's Test Report, original unavailable; statement as of31 October 2002. ^f1
- It says the possibility and "remedy to thwart this vulnerability" are discussed in that report (§7.2.6, p.28). Same provenance/date; no public attack procedure, measured leakage bandwidth or field exploitation is supplied. ^f2

## Views

- The Security Target presents the vulnerability analysis and remedy discussion as support for satisfying assurance requirements (§7.2.6). Sponsor/laboratory assessment, without public quantitative confidence. ^v1

## Summary

This small disclosure is the strongest primary lead located for a physical reverse-emission concern in a diode that received a public CC evaluation. It matters because it replaces the informal argument that a photodetector can never emit with an explicit need to consider component behavior under extreme conditions. The document attributes the finding to independent Sandia testing and refers to a remedy.

Its evidentiary boundary is equally important. It says potential vulnerabilities, without revealing triggering conditions, exploitability in the evaluated deployment or an actual observed end-to-end information leak. No operator incident is reported. The paragraph cannot support a statement that an attacker defeated the certified configuration after deployment, or that the remedy failed.

The associated NIAP validation concerns EAL2 for specified 2002 NICs, with assumptions excluding physical tampering and alternate host-network paths. These are separate facts about the certification and threat model. Recovering the underlying report would be needed to distinguish a demonstrated physical effect, a theoretical concern and the efficacy of the remedy. This note does not infer any of them.

## Key numbers

2002 Security Target, §7.2.6 p.28. No verified attack rate, field incidence or remediation cost.

## Methods and limits

Security Target repeating a nonpublic original test; targeted sections read. All modern-product extrapolation is unsupported.
