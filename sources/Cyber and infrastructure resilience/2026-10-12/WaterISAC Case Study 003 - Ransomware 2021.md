---
type: source
kind: report
title: "Water Sector Cybersecurity Incident Case Study #003: Ransomware – 2021; SCADA, Switched to Manual and Increased Operator Rounds"
author: ["WaterISAC"]
publisher: "WaterISAC"
link: "https://www.waterisac.org/wp-content/uploads/2025/09/003-Ransomware-%E2%80%93-2021-SCADA-Switched-to-Manual-and-Increased-Operator-Rounds.pdf"
accessed: 2026-10-12
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Near-miss and incident sharing among infrastructure operators"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# WaterISAC Case Study #003: Ransomware – 2021

**Provenance.** Three-page public anonymized incident case study, all pages read by root and parallel reader. Publication date unstated: 2021 identifies the incident; upload directory is not used as issued. Found in WaterISAC's incident-learning material.

**Who is behind it.** WaterISAC compiles an unnamed utility's experience and refers to FBI forensic analysis. The original operator record and FBI report were not obtained. Anonymization protects participation but prevents independent identification and corroboration of this case.

## Facts

- The superintendent "notified other regional sewer operators" after the compromised HMI was isolated (Response, p.2). As of the 2021 incident; WaterISAC repeats the anonymous operator's account. ^f1
- Alarm/monitoring/control restoration took "approximately three months"; sewer operation continued manually with extra rounds (Impact, p.2). As of 2021; repeats the operator account. This is not three months without sewer service. ^f2
- The utility "moved to a more secure SCADA remote access" method with individual accounts and passwords (Lessons Learned, p.3). Incident-follow-up account; completion date and detailed validation absent. ^f3

## Views

- WaterISAC recommends sharing with peers, recognizing suspicious screens, maintaining manual operation and hardening access (Lessons Learned, p.3). Practical lessons from one case; not comparative effectiveness results. ^v1

## Summary

This case contains both a reported correction and outward notification. The affected utility changed its remote-access method and account practices after its own incident, while the superintendent warned other sewer operators. Those are useful, distinct observations. The source does not say that any warned operator applied a corresponding fix, or that WaterISAC dissemination caused the affected utility's action.

An operator learning from its own failure is not the same outcome as one operator avoiding failure because another shared a precursor. This report demonstrates an incident-to-local-action loop and a notification step. It leaves the recipient-action and avoided-harm steps unobserved.

Operational outcomes also need careful definition. Loss of the centralized computer impaired alarm reporting, monitoring and control, and required more operator rounds. Manual local control preserved sewer-system operation during a much longer computer restoration interval. Neither describing the incident as harmless nor calling that interval a service outage captures the record accurately.

For a precursor-learning pilot, this suggests obtaining evidence from receiving operators as well as incident narrators: applicability decisions, configuration or process changes, completion dates and a test of the exposed failure mode. That is a library inference. Anonymous case studies can teach practical behavior, but their public form may omit exactly the records needed to evaluate causal benefit. The forensic entry route was uncertain in the source, and this note makes no claim that the shared case solved a verified common vulnerability across utilities.

## Key numbers

- Approximately three months to upgraded SCADA computer reintegration and resumed alarms/monitoring/control (p.2; f2).
- One unnamed utility; no peer-recipient count or observed peer-fix rate.

## Methods and limits

Anonymized incident narrative, repeating operator experience and summarized FBI analysis. No underlying forensic report, recipient audit, comparison group or quantified security improvement. Deserves reading as a case, not a sector-wide prevalence estimate.
