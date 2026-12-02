---
type: "source"
kind: "post"
title: "Congress’ Proposed Chip Security Act Threatens to Create New Cyber Vulnerabilities in U.S. Semiconductors"
author: ["O'Grady, Luke"]
issued: "2025-07-15"
publisher: "Center for Cybersecurity Policy & Law"
link: "https://www.centerforcybersecuritypolicy.org/insights-and-research/congress-proposed-chip-security-act-threatens-to-create-new-cyber-vulnerabilities-in-u-s-semiconductors"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI chip diversion and export verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Congress’ Proposed Chip Security Act Threatens to Create New Cyber Vulnerabilities in U.S. Semiconductors

## Provenance
Original opposition analysis, read complete article body in helper text d20ff1c9fe50aabf.txt after objections searches. Byline/date are on the page. Institutional context comes from the separately read [About page](https://www.centerforcybersecuritypolicy.org/about), helper 8586c8513a278dc8.txt.

## Who is behind it
O'Grady's relevant technical credentials are not stated in the post. The Center describes itself as a 501(c)(6) nonprofit established within Venable LLP's Cybersecurity Services group in 2017, convening industry and policymakers. It opposes encryption backdoors and extends that concern to proposed chip controls. No specific article funding disclosure or empirical hardware study is supplied.

## Facts
- The article distinguishes initial location-verification requirements from proposed study of additional controls, which it describes as "performance degradation or a kill switch" (What is the Chip Security Act?). As of July 15, 2025; author's description of then-proposed legislation, not an enacted shutdown requirement. ^f1

## Views
- O'Grady argues a vulnerability "could potentially access location data" in sensitive systems (Chip Security Mechanism Could Create New Cybersecurity Vulnerabilities). He further predicts exploitable controls could disable dependent systems and that legacy chips could preserve risks. These are prospective failure scenarios, not observed exploits. ^v1
- He predicts security, sovereignty, privacy and performance concerns "could make U.S. chips less appealing on the global market" (Requiring Chip Security Mechanisms Could Hinder U.S. AI Development), diverting sales and R&D resources. No quantified confidence or adoption evidence is supplied. ^v2

## Summary
The post combines two objections: a verification feature could introduce a vulnerability, and location alone cannot identify an authorized end user. It illustrates the latter with a Singapore cloud installation that might serve a legitimate provider or a Chinese shell company. It then reasons from possible future functionality restrictions and the Clipper episode to broader risks from intentional controls.

Its own account treats shutdown as a possible extension following a feasibility study. Statements later in the article implying manufacturers would install kill switches should therefore remain the author's forecast, not a description of an operative requirement. Likewise, its prediction that verification necessarily adds components, power use and overhead is unbenchmarked and does not establish the cost of software-only signed-ping designs.

## Key numbers
No exploit success rates, overhead benchmarks, customer refusal counts or supplier-switching estimates.

## Methods and limits
Advocacy and scenario analysis. Compare the distinct owner-controlled verification proposal in [[Location Verification for AI Chips - 2025 issue brief]], NVIDIA's subsequent read-only software announcement and the later industry letter acknowledging that its current bill version excludes kill switches. None supplies an independent test of every scenario raised here.
