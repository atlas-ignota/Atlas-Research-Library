---
type: source
kind: report
title: "Cyber Attack Resilient HVDC System (CARDS) (Final Scientific/Technical Report)"
author: ["ABB Inc., Raleigh, NC (United States)", "Nuqui, Reynaldo", "USDOE Office of Electricity (OE)"]
issued: 2019-12-16
publisher: "Office of Scientific and Technical Information (OSTI)"
link: "http://dx.doi.org/10.2172/1810571"
doi: "10.2172/1810571"
report-number: "DE-OE0000824"
tier: 2
bib: verified
accessed: 2026-10-14
areas: ["Cyber and infrastructure resilience"]
topics: ["HVDC and inverter protection under compromised control"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# Cyber Attack Resilient HVDC System

**Provenance.** DOE-funded ABB final report, found through reference 45 of Presekal et al.'s author manuscript. Fetched from [OSTI's open PDF](https://www.osti.gov/servlets/purl/1810571); read the public reporting wrapper, physical PDF pp.1–9. No substantive confidential-appendix content is used here.

**Who is behind it.** ABB led the project with BPA, Argonne, UIUC and the University of Idaho. DOE award DE-OE0000824 funded it. The manufacturer reports its own technology-development achievements; the utility participated in a replica demonstration. This strengthens technical relevance but does not constitute independent deployment validation.

**Reproduction restriction.** The cover says distribution is unrestricted, but Appendix A carries a conflicting notice calling its information "proprietary and confidential to ABB Inc." (PDF p.12) and forbidding reproduction, use or disclosure without written consent. Under the library instructions no full text of this document is made.

## Facts

- ABB built a hardware-in-loop testbed with "commercially available" protection/control devices, including three PS700 main computers and real I/O hardware coupled to a simulated power system (public wrapper, PDF p.6). As of the December 2019 report; original project record, not operation of an actual energized HVDC link under attack. ^f1
- The wrapper describes a defense against "remotely controlled bit commands" attempting to block DC-line relay action (PDF p.7). As of December 2019; original project description. The text associates a successful attack with an HVDC blocking sequence; it does not demonstrate defeating all local semiconductor protection or destroying equipment. ^f2
- At Celilo the project used a "HVDC control replica system" with simulated measurements and programmed MACH3 controllers (PDF p.8). As of December 2019; original demonstration record. Location at a converter station should not be described as adversarial testing on its live power equipment. ^f3
- The reported emergency-power-command defense checks a "100 milliseconds" moving window of frequency, phase-angle and RMS-voltage changes (PDF p.7). As of December 2019; original algorithm description, not a measured guarantee that all attacks are caught. ^f4

## Views

- Nuqui/ABB advocate physics-based security checks near HVDC devices, implemented through upgrades to existing commercial firmware or embedded hardware (executive summary, PDF p.2). Their reasoning is that syntactically valid commands and data can still be dangerous in the physical system. No universal success probability is stated. ^v1
- The project regards secure configuration changes and inter-station protection data as separate defense targets (PDF pp.2,7). This is an engineering judgment grounded in its testbed work; it does not prove that redundant protection computers constitute software-independent channels. ^v2

## Summary

CARDS moves beyond studies that merely alter a variable inside a power-system simulation. The public project report identifies actual commercial HVDC computers, I/O devices and a communication network connected to a real-time simulated plant. It also describes work with BPA's Celilo control replica. These are useful forms of implementation evidence, although neither establishes destructive testing of an energized converter.

The project treats configuration changes, measurements, power orders, emergency commands and inter-station protection data as distinct attack surfaces. The public wrapper specifically discusses remote bits that can affect DC-line relay action. This is stronger evidence of a control dependency than a general statement that HVDC systems have remote access. Its stated adverse endpoint is converter blocking and compromised system security; the report should not be converted into evidence that remote attackers can suppress every protective shutdown and cause physical converter destruction.

Its proposed defenses are additional intelligence in existing equipment, using AC/DC physics, estimated measurements and contextual checks on commands. Such functions may improve resilience against the attacks tested. They remain programmable mechanisms unless a particular hardware implementation and its access controls demonstrate otherwise.

The public wrapper supports the first two and reports roadmap transfer. It does not supply a fleet adoption inventory or verify an immutable shutdown chain. The restricted appendix is neither reproduced nor used to fill those gaps.

## Key numbers

- Three PS700 main computers in the commercial-hardware testbed (PDF p.6; f1).
- 100 ms moving window for the emergency-command check (PDF p.7; f4).
- Report date: December 16, 2019 (cover and verified bibliography).

## Methods and limits

Project self-report; commercial-controller HIL and utility control-replica demonstration. Public-wrapper descriptions omit detailed adversarial access assumptions and exhaustive test coverage. No conclusion here relies on material marked confidential in Appendix A. The supplied bib helper verified the DOI and reported retracted: false.
