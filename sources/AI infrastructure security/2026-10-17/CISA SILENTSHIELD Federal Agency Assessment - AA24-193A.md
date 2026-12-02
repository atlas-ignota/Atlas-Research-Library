---
type: source
kind: report
title: "CISA Red Team’s Operations Against a Federal Civilian Executive Branch Organization Highlights the Necessity of Defense-in-Depth"
author: ["Cybersecurity and Infrastructure Security Agency"]
issued: 2024-07-11
publisher: "Cybersecurity and Infrastructure Security Agency"
link: "https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-193a"
report-number: "AA24-193A"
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

# CISA Red Team’s Operations Against a Federal Civilian Executive Branch Organization Highlights the Necessity of Defense-in-Depth

**Provenance.** Primary CISA account of a no-notice SILENTSHIELD assessment at an unnamed large federal civilian agency in 2023. Found by its identifier and read official HTML, including Collaboration, Findings and Noted Strengths; PDF obtained. Full text: CISA SILENTSHIELD Federal Agency Assessment - AA24-193A - Full text.

**Who is behind it.** CISA performed the exercise and drafted the advisory with the assessed agency. Its operational access makes this unusually direct evidence, though the publication is selected, anonymized and not independently audited. CISA advocates behavior-based defense and secure-by-design software; no vendor is grading its own tool.

## Facts

- Assessment duration was "approximately eight-month" with three months of technical collaboration (Introduction). "Five months into the assessment" the red team officially notified the SOC; at that point there were no submitted deconflictions and no apparent active SOC investigation of SILENTSHIELD activity (Collaborative Phase). Original record of 2023; notification is not an organically detected alarm or an eight-month undetected interval. ^f1
- The team deployed "over seven different implants" with distinct signatures (Defense Evasion, Windows Domain). Targeted YARA found similar loaders but "failed to catch any of the other six C2 frameworks"; custom kerberoasting/BloodHound rules also missed the team's kerberoasting (Reliance on Known IOCs). Original assessment; no all-executed-techniques recall denominator. ^f2
- Windows tools did not classify C2 as anomalous even when an implant bug caused "8 GB of continuous network traffic" in one afternoon (Windows reconnaissance/initial access). Original exercise observation, not a measured exfiltration quantity. ^f3
- "EDR products detected and quarantined several of the red team’s tools" but daily procedures did not always include alert review (Regular Monitoring and Investigation Management). Thus campaign-level undetected language does not imply no product detections. Original account, 2023. ^f4
- Administrators investigated Solaris activity but the SOC had "no knowledge of the system administrator’s weeks long investigation". Observing forensic work, the team "reinstalled their persistence with a new redirector and file path" (same section). This is direct evidence of attacker adaptation to a partial, poorly coordinated response. Original assessment. ^f5
- The agency retained some logs for "only 60–90 days", and tools retained quarantined files for 30 days; other collected artifacts sat unanalyzed in cold storage (Log Collection; Finding 8). Sysmon rules were globally readable, tool-specific and over-permissive in their exceptions (Sysmon Misconfigurations). Original account; these are collection, retention and analysis gaps. ^f6
- The team left evidence available: "did not clean up or delete system logs" (Introduction, Adversary Emulation Phase). Full domain and parent-domain access and a pivot into a trusted external partner were demonstrated (Windows Domain; External Trusted Partners). Original exercise; not an unrestricted maximum-stealth attack. ^f7
- Documented victim changes include eliminating "over 30 percent of service accounts"; the source also says "over 85 percent have been changed since the publication of this report" about ongoing password changes (Noted Strengths). That latter timing is the source's wording, not a date independently verified here. The same section reports egress detection/prevention processes, rebuilt server clusters, changed Solaris passwords, removed SSH keys and restricted permissions. Additional identity monitoring remains planned. Original remediation account. ^f8

## Views

- CISA attributes poor coverage to narrow known-bad rules, decentralized responsibility, insufficient log use and limited SOC authority. It recommends combining host, network, authentication and egress evidence and using tool-agnostic behaviors (Executive Summary; Findings). This is an assessor's mechanism-based interpretation with no formal confidence estimate. ^v1
- CISA says weekly collaboration produced "measurable improvements in response times" and detection of previously unknown tradecraft (Collaborative Phase). It publishes no before/after times, counts or detection-rate denominator, so the improvement is reported qualitatively rather than reproducible numerically. ^v2

## Summary

This exercise began with two separate footholds: exploitation of an unpatched Solaris application server and phishing into Windows. Credentials and session-token abuse enabled broad Windows access; varied implants, trusted-looking connections and readable detection rules helped preserve access. Some identity controls impeded common pass-the-hash/pass-the-ticket use, but the team adapted through plaintext credentials, existing tokens and accounts outside identity-management coverage.

Five months passed before CISA formally notified the SOC. That interval describes the campaign-level recognition boundary, while the text separately records EDR quarantines and administrators' investigations. The red team saw defensive activity and changed infrastructure to bypass it. Partial local discovery therefore coexisted with a SOC that did not understand the scope of compromise.

The three-month collaboration phase is unusually useful follow-through. CISA initially withheld concrete indicators, helped the defenders combine evidence and improve routine alert review, and describes actual account, credential, egress and infrastructure changes. It also distinguishes planned identity monitoring from implemented changes. The assessment does not quantify how much recall improved, how quickly defenders could fully contain a new adaptive attack, or whether remediation was validated by another blind trial.

## Key numbers

- Approximately eight months total in 2023; official SOC notification after five; three collaboration months (Introduction; Collaborative Phase).
- More than seven implants; loader-specific signatures missed six other C2 frameworks (Defense Evasion; Reliance on Known IOCs).
- 8 GB accidental C2 traffic in an afternoon, not flagged as anomalous (Windows initial access).
- Service-account removal above 30%; password-change figure above 85%, with unusual timing wording preserved (Noted Strengths).

## Methods and limits

No-notice nation-state-style red team followed by collaboration. SOC nonrecognition differs from product alerts and administrators' local investigations. No per-technique coverage table with executed/alerted/acted-on/contained denominators. No published numerical response improvement or confirmed all-access eradication interval. Anonymity limits independent replication.
