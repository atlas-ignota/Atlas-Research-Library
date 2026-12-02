---
type: source
kind: report
title: "Enhancing Cyber Resilience: Insights from CISA Red Team Assessment of a U.S. Critical Infrastructure Sector Organization"
author: ["Cybersecurity and Infrastructure Security Agency"]
issued: 2024-11-21
publisher: "Cybersecurity and Infrastructure Security Agency"
link: "https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-326a"
report-number: "AA24-326A"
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

# Enhancing Cyber Resilience: Insights from CISA Red Team Assessment of a U.S. Critical Infrastructure Sector Organization

**Provenance.** CISA's primary account of an assessment requested by an unnamed U.S. critical infrastructure organization. Found by identifier; read official HTML and checked PDF Table 1 p.15 visually. The publication states an approximately three-month duration but does not date the assessment itself. Full text: CISA Enhancing Cyber Resilience - AA24-326A - Full text.

**Who is behind it.** Government assessors, publishing with the victim organization. Direct observations include offensive access and defender actions, but CISA explicitly lacked full defender visibility during measurable events. This is an anonymized case chosen for publication, not vendor self-scoring or a representative survey.

## Facts

- The RTA ran "over approximately a three-month period" (Introduction). In the legacy environment, persistence "went undetected throughout the assessment" (Defense Evasion and Victim Network Defense Activities). This is not an assertion that all activity everywhere was undetected for three months. Original account; assessment date unstated, published November 2024. ^f1
- CISA separately issued an official vulnerability/web-shell notification, which triggered hunting. The victim removed the public site but left the server running; "A week later" it declared an incident. Defenders cut much access over several weeks, then the trusted agents and red team agreed defenders would "stand down" and continue in monitoring mode (Phase I Overview; Initial Access note). Original sequence; later persistence must retain this agreed response constraint. ^f2
- The team reached multiple Linux servers and persisted on four "Within one week of initial access"; a Windows domain controller was compromised "Approximately two weeks" after initial access (Linux Lateral Movement; Windows Domain Controller Compromise). These are separate access milestones, not times until detection. Original exercise. ^f3
- Defenders detected abnormal root SSH-key use on Ansible Tower and used NetFlow to identify Linux persistence/lateral movement (Linux Lateral Movement; Defense Evasion). By the time its Ansible access was deconflicted, the red team had already supplied screenshots of access to six sensitive systems a week earlier. Required shutdown would have disrupted hundreds of systems; the advisory does not claim that shutdown occurred. Original assessment. ^f4
- EDR caught few payloads and a phishing alert was "neither read nor responded to" (Defense Evasion). Undetected Windows activities specifically include "S4U2Self", "asktgs", "dcsync", and golden tickets (same section); anomalous LDAP and DMZ traffic lacked effective detection. Original observation; product prevention and analyst response diverged. ^f5
- Phase II says "13 measurable events" but explicitly notes no full response visibility and no supporting white team (Phase II introduction). Its table groups workstation/DC lateral movement in one row; do not infer a recall fraction from its row count. Original methods disclosure. ^f6
- Table 1's mock 1 GB exfiltration was initially likely proxy-blocked, then succeeded in "100MB blocks"; only "Hours after the data exfiltration" did defenders block the C2 domain and host access (exfiltration row, pp.15–16; HTML). The response followed the mock loss. The row/column identity was checked on PDF p.15 and the continuation against HTML. Original event. ^f7
- AD account creation initially went undetected because its alert "was disabled"; after enabling it, a repeated action generated a dashboard alert (Table 1, AD Account Creation). Automated local-admin removal occurred without detections; known-malware execution caused file removal. These are distinct from a human investigating the intrusion. Original assessment. ^f8
- "Two out of nine users reported the event" in a ransomware simulation that did not encrypt files (Table 1, ransomware row). Defenders identified all executing hosts. The report gives no successful domain-wide eviction or measured complete containment deadline. Original event. ^f9

## Views

- CISA attributes weakness to overreliance on host-based EDR, missing network controls, inadequate identity monitoring, unreviewed alerts and management accepting known software risk (Lessons Learned, Findings 1–7). Its recommendations include segmentation, baselines, network monitoring, tuned alerts and adequate staffing/training; no quantified confidence or post-fix recall is given. ^v1

## Summary

Initial access used a web shell left by an earlier third-party assessment. Weak segmentation and credential exposure enabled Linux persistence and Windows domain compromise. The defenders did detect meaningful parts of the campaign after an external warning: they hunted, used network-flow and anomalous-credential evidence, and forced the attacker to rebuild access repeatedly. A second undisclosed endpoint product also blocked phishing payloads that had been tested against the visible product.

The case does not support a blanket description of three undetected months. Some legacy hosts remained unseen, Windows identity abuse largely escaped detection, and some generated alerts were not reviewed. Meanwhile Linux response reduced access and delayed sensitive-system targeting. Later in Phase I the exercise deliberately shifted to monitoring rather than continued eviction.

Phase II exposes separate detection and response failures: an oversized transfer was blocked but smaller chunks escaped; a domain-account alert worked only after a configuration change and rerun; local-admin policy enforcement removed privileges without producing detection; and user reporting identified simulated ransomware hosts. These observations are more informative than combining every reaction into a single catch rate. The advisory describes some victim actions and the enabled alert but supplies no comprehensive post-assessment remediation evaluation.

## Key numbers

- Approximately three-month exercise; four initial Linux persistence hosts within one week; Windows DC compromise at about two weeks (Introduction; Phase I).
- Mock 1 GB exfiltration completed in 100 MB blocks before response hours later (Table 1).
- Thirteen stated measurable events, with incomplete response visibility; two of nine simulation users reported (Phase II).

## Methods and limits

Adaptive red team, trusted agents and a negotiated monitoring-only interval. Incomplete defender visibility; no white team for Phase II; table count is not an executed-technique denominator. Legacy-host persistence, organic Linux detection, externally prompted hunting and post-change alert reruns are separate conditions. No confirmed access to underlying OT devices or internal OT subnet; access to an HMI and OT-derived data is described.
