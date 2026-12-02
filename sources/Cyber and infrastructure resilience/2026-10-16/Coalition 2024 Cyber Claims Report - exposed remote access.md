---
type: "source"
kind: "report"
title: "2024 Cyber Claims Report"
author: ["Coalition"]
issued: "2024"
publisher: "Coalition"
link: "https://cdn.intelligencebank.com/us/share/NMXD/aP6w/eRRO0/original/Coalition_2024-Cyber-Claims-Report"
accessed: "2026-10-16"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Cybersecurity control effectiveness and insurance evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# 2024 Cyber Claims Report

**Provenance.** Read the official report PDF, linked from Coalition's download confirmation page, with detailed reading of exposed-technology results and methodology. Separate work from the existing Coalition MDR product webpage. No explicit confidentiality or redistribution prohibition found in the report. Coalition 2024 Cyber Claims Report - exposed remote access - Full text

**Who is behind it.** Coalition is an insurer and security-services provider analyzing its own policyholders, and markets scanning, incident response and Active Insurance. Its underwriting actively selects and remediates risks; performance cannot automatically be attributed to the services it sells.

## Facts

- Reported claims from 1 January–31 December 2023 are events that “incurred a gross loss” (p. 21). Experience is evaluated at six months of development, rather than ultimate loss projections. Policy count, claim count and exposure-specific subgroup Ns are not published. Original claims analysis, 2024. ^f1
- “Policyholders using internet-exposed RDP were 2.5 times more likely to experience a claim in 2023” (p. 9). Internet-exposed Fortinet devices were about twice and Cisco ASA devices nearly five times as likely (pp. 8–9). These compare each group with the **whole policy portfolio**, not otherwise comparable firms without the device. Original frequency associations; not device-attributed claim severity. ^f2
- The methodological baseline is frequency “across all policies” (p. 21). Coalition routinely scans for exposed Cisco ASA web panels (p. 8); exposure indicators are external technology observations, with no separate per-indicator validation protocol disclosed. Original measurement description, 2024. ^f3

## Views

- Coalition interprets exposed remote-access technologies as persistent underwriting risks and recommends remediation and broader security controls. It attributes portfolio performance to selection as well as policyholder engagement (pp. 6, 19); no statistical design separates their contributions. ^v1

## Summary
This is evidence linking a detected exposure with insured outcomes, but the reported risk multiple is often misread. A 2.5 ratio against the portfolio average is not a 2.5 ratio against absence of RDP. The portfolio average includes exposed and unexposed policies and depends on their mix. Without exposure prevalence, baseline absolute frequencies and adjusted comparisons, one cannot derive the causal reduction from closing an RDP port.

The source's strengths are real loss-bearing claims and technology observations from scans, rather than purely subjective control ownership. Its limitations include undisclosed sample sizes, active underwriting and remediation requirements, missing adjustment for company size or exposure, and no confidence intervals for device comparisons. Claims need not have been caused by the detected device: the report's own Cisco case originally lacked sufficient logs to establish a root cause and later identified a likely source.

Loss measures are also bounded by the report's six-month development approach, and historical figures are revised under a newer methodology. Report-wide ransomware severity trends do not provide severity by control and are not copied here as control efficacy. Later reports are leads for updated frequencies; these 2023 associations remain tied to that threat and underwriting environment.

## Key numbers

- 2023 gross-loss claims; total and subgroup N undisclosed (p. 21).
- Exposed RDP 2.5×, Fortinet about 2×, Cisco ASA nearly 5× versus the whole portfolio (pp. 8–9).
- No published absolute control-specific frequency or severity estimate.

## Methods and limits
External exposure scanning plus insurer claims records. Exact exposure-measurement timing relative to each claim is not disclosed. Descriptive relative frequency; no matching, regression, adoption/underwriting-selection correction or device-specific CIs disclosed. Gross claim losses differ from total social losses. No utility/OT estimate, and no measured effect of installing/removing a technology.
