---
type: source
kind: report
title: "TRITON Malware Remains Threat to Global Critical Infrastructure Industrial Control Systems (ICS)"
author: ["Federal Bureau of Investigation"]
issued: 2022-03-24
publisher: "FBI, coordinated with DOE and DHS/CISA"
link: "https://www.ic3.gov/CSA/2022/220325.pdf"
report-number: "PIN 20220324-001"
accessed: 2026-10-16
license: "US government work; TLP:WHITE"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial safety-system compromise, bypasses and independence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# TRITON Malware Remains Threat to Global Critical Infrastructure Industrial Control Systems (ICS)

**Provenance.** Official public FBI notification issued with indictment unsealing. Read complete five-page text.

**Who is behind it.** FBI warning coordinated with industry, DOE and DHS/CISA; attribution and incident reconstruction are government assessments drawing on earlier investigation, not an independent new experiment.

## Facts

- Describes June and August 2017 targeting of a Middle Eastern plant's safety controllers; the plant "automatically entered a safe state" after malware bugs caused detected anomalies (Threat, PDF p. 2). Repeats government investigation of the 2017 incident, not a new attack. ^f1
- Says older controller versions "remain in use" (Summary, PDF p. 2). Government warning as of March 2022; supplies no installed-base count or independently audited upgrade denominator. ^f2
- Recommends "a unidirectional gateway" for SIS-data consumers, isolated safety networks and engineering workstations, physical access control and key-state change management (Recommendations/SIS Best Practices, PDF pp. 3–4). Original guidance, 2022. ^f3

## Views

- FBI judges that a similar attack could be designed against other vendors' SIS and warns of continuing energy-sector targeting. This is a threat assessment, not documentation of additional successful SIS defeat. ^v1

## Summary

This follow-on warning is useful for what survived the original remediation: older versions still operating and the continued relevance of network/physical separation. It explicitly says automatic shutdown and malware detection prevented the attack reaching full capability. Statements about potential injury or damage concern conditional consequences if the plant enters an unsafe state.

The document recommends both technical restrictions and organizational practices, including routine assessment of personnel access and contingency exercises. Its advice therefore does not reduce protection to an isolated controller or one keyswitch. The historical events remain the same two 2017 trips described in the indictment, rather than two more incidents in 2022.

## Methods and limits

Government warning and prior-investigation synthesis; no field test under adversarial control, representative prevalence survey or AI-enabled attack measurement.
