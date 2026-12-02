---
type: source
kind: report
title: "CISA Red Team Shares Key Findings to Improve Monitoring and Hardening of Networks"
author: ["Cybersecurity and Infrastructure Security Agency"]
issued: 2023-02-28
publisher: "Cybersecurity and Infrastructure Security Agency"
link: "https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-059a"
report-number: "AA23-059A"
accessed: 2026-10-17
license: "U.S. federal government publication; TLP:CLEAR"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Cybersecurity control effectiveness and insurance evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# CISA Red Team Shares Key Findings to Improve Monitoring and Hardening of Networks

**Provenance.** CISA's primary account of its requested assessment of an unnamed U.S. critical infrastructure organization in 2022. Found through the assigned advisory identifier; read the official HTML, checked its PDF and visually verified Table 1 p.10. Full text: CISA Red Team Shares Key Findings - AA23-059A - Full text.

**Who is behind it.** The U.S. government team that performed the assessment, publishing in coordination with the assessed organization. No product vendor grades its own product here. The organization is unnamed; this is a selected case, with no population sampling frame, independent audit or complete production alert stream.

## Facts

- CISA conducted the assessment "over a three-month period in 2022" (Technical Details, Introduction). Phase I sought persistent access while evading detection; Phase II deliberately provoked defenses. This is the exercise window, not a measured time until eventual detection. Original account; as of 2022. ^f1
- The summary says the organization "did not detect the red team’s activity throughout the assessment"; Findings more precisely says the team received "no deconflictions or confirmation" of caught activity throughout Phase I (Summary; Findings, Key Issues). Preserve the event-level exceptions below rather than interpreting this as absence of every alert. Original assessment. ^f2
- Phase II comprised "13 measurable events" (Phase II introduction). Counting Table 1's Reported Reactions cells gives ten with "None"; the other three are host isolation, antivirus removal and user reports, which are different endpoints. These are events, sometimes containing multiple ATT&CK techniques, not thirteen independent technique-recall trials. Original table; lane count. ^f3
- AD/host enumeration: "Collection process stopped before completion. Host isolated and sent for forensics." (Table 1, p.10). The same table gives "None" for internal scanning and mock 1 GB exfiltration. Row and response columns checked visually in the PDF and against the HTML. The isolation demonstrates a response to this event, not removal of all access. Original assessment. ^f4
- The known-malware test produced "Malicious file was removed by antivirus"; the simulated ransomware event produced "Four users reported event to defensive staff" (Table 1, trigger-host-protection and ransomware rows; HTML). The simulation did not encrypt files. These are automated prevention and human reporting respectively; no published complete containment time. Original assessment. ^f5
- The missed activities included credential abuse, lateral movement and persistence: "Generation and use of the golden ticket", "DCSync" and "Anomalous LDAP traffic" (Findings, Key Issues). CISA also reports undetected MDM abuse that gave root on managed workstations. Original account, as of exercise. ^f6
- Sensitive-system access was bounded: "An MFA prompt blocked the team from moving to SBS 2" and Phase I ended before its SBS 1 plan could be implemented (Post-Exploitation). Do not turn compromise of adjacent workstations into demonstrated compromise of both SBSs. Original assessment. ^f7

## Views

- CISA recommends baselining traffic, tuning host and network tools, alerting on domain-controller authentication events, monitoring identity use and treating endpoint-management systems as high-value assets (Mitigations, Table 2). Its mechanism is the gap between collected logs and detection of AD, administrative-tool and egress misuse; no numerical confidence or measured post-remediation gain is supplied. ^v1

## Summary

The team gained entry through spearphishing, compromised AD through delegation and credential weaknesses, and used forged tickets and management infrastructure to cross sites and reach workstations adjacent to sensitive systems. The defenders' existing penetration tests, external hardening, strong service-account passwords and partial MFA did impede parts of the attack, while monitoring did not expose the persistent campaign to the red team.

The most valuable evidence is the contrast between stealthy Phase I and the deliberately conspicuous Phase II events. Table 1 documents some response even though the summary uses a broad undetected description. An analyst should preserve the difference between a file being deleted, a user reporting a simulation, and an investigated host being isolated. Ten rows report no reaction, but that is neither a false-negative rate over all techniques nor proof that no logs or alerts existed.

The advisory proposes defensive changes; it does not document implementation or a repeat trial measuring improvement. The three-month window therefore supplies a case of sustained access during an exercise, with neither a subsequent discovery deadline nor an eradication measurement.

## Key numbers

- Three-month assessment, in 2022 (Introduction).
- Thirteen Phase II events; ten Table 1 reaction cells say None (Phase II; count by this lane).
- Mock 1 GB exfiltration: no reported reaction; four ransomware-simulation user reports (Table 1).

## Methods and limits

Two-phase adaptive red team against one requested, anonymized organization. Findings are the assessor's account, not an independently observed full alert-to-containment pipeline. No technique-by-technique execution denominator for Phase I, false-positive burden, timing for each alert, or verified post-exercise eradication. Changes in Mitigations are recommendations, not demonstrated victim actions.
