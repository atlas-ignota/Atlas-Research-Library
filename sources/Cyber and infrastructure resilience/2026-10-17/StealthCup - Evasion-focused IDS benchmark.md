---
type: source
kind: paper
title: "StealthCup: Realistic, Multi-Stage, Evasion-Focused CTF for Benchmarking IDS"
author: ["Kern, Manuel", "Steffan, Dominik", "Schuster, Felix", "Skopik, Florian", "Landauer, Max", "Allison, David", "Freudenthaler, Simon", "Weippl, Edgar"]
issued: 2026-06
publisher: "Proceedings of the ACM Asia Conference on Computer and Communications Security"
link: "https://doi.org/10.1145/3779208.3806088"
doi: "10.1145/3779208.3806088"
arxiv: "2511.17761"
license: "https://creativecommons.org/licenses/by/4.0/legalcode (final-edition metadata; see Provenance)"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS intrusion detection evaluation and deployment evidence"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# StealthCup: Realistic, Multi-Stage, Evasion-Focused CTF for Benchmarking IDS

**Provenance.** Original IT/OT evasion competition, found during comparative IDS searches. Read edition: [arXiv 2511.17761v1, November 21, 2025](https://arxiv.org/abs/2511.17761). Bib verified both arXiv and final DOI; they identify the same work, so one note. Final publication is June 2026; its CC BY metadata does not establish that the preprint's restrictive notice has been replaced in the document read. Final ACM PDF returned HTTP 403. This preprint says posting or redistribution "requires prior specific permission" (p. 1), so no full text made. Table 2 visually verified on rendered PDF p. 9.

**Who is behind it.** Austrian Institute of Technology, FH Hagenberg and University of Vienna researchers. Products include anonymized commercial vendors and open-source systems. The researchers run the competition and score it; this is not a blinded field deployment or vendor self-grading.

## Facts
- Of 32 exercised techniques, "11 were not alerted by any" system (§6.2, PDF pp. 8–9). As of the reported competition; original analysis across seven configurations. This spans IT/OT and is not an OT-only miss rate. ^f1
- The reported false-positive ratio is the "fraction of alerts judged benign" (§6.2, PDF p. 9). As of the experiment; original definition. This is false discovery among generated alerts, not false alerts per benign packet or per hour. ^f2

| Configuration | Team 2 | Team 6 | Team 9 |
|---|---:|---:|---:|
| Wazuh default | 94.79% | 95.30% | 67.86% |
| Wazuh custom | 93.18% | 92.76% | 67.99% |
| Commercial EDR default | 0% | 0% | 0% |
| Same commercial EDR in prevention mode | 0% | 0% | 0% |
| Suricata custom | 0% | 13.53% | 0% |
| Suricata ET ruleset | 0% | 2.70% | 0% |
| Commercial NIDS default | 26.67% | 33.33% | 22.22% |

- "No real user activity was simulated" (§7.3, PDF p. 11). As of the experiment; original environmental limitation. ^f3

## Views
- Authors judge attacker adaptation and evasion incentives useful additions to scripted IDS testing. They acknowledge missing timestamped attacker actions and final-run-only writeups limit attribution and reconstruction (§7). ^v1

## Summary
Professional penetration testers attacked a virtual environment spanning Active Directory and an emulated industrial process. Detection penalties, feedback and reset opportunities encouraged teams to adapt their routes. Researchers compared final writeups, forensic traces and alerts rather than requiring a fixed attack script. Eleven of 32 exercised techniques produced no alert across all seven configurations.

The evidence is useful for the distinction between a detectable known procedure and an adaptive human attack. It is much weaker as a measure of OT monitoring in a plant: only one team completed the OT objective, and much of the activity concerns enterprise credentials and lateral movement. No real background user activity was simulated; anomaly-based production baselining is therefore outside what the study establishes. Products used different default/custom rules and sensor types.

The abstract's generalized statement about open-source false positives should not replace Table 2: high benign-alert shares mostly concern Wazuh; Suricata's table values are substantially lower. Zero benign-alert share also need not mean good recall. Authors note commercial systems emitted fewer alerts while missing more attacks. No detection-latency or person-hours benchmark is supplied.

## Key numbers
- 32 exercised techniques; 11 unalerted across every configuration (§6.2; f1).
- Alert-level benign shares above, Table 2, PDF p. 9; visual row/column check completed.

## Methods and limits
Evasion contest with defender feedback; unequal product configurations, final-run-only ground truth and sparse OT completion. Manual benign/likely-benign labeling introduces judgment. The absence of timestamped attacker logging precludes a reliable time-to-detect distribution.

## 2026-11-05 — codex-1 importer — gpt-6

**Provenance.** Checked the proposed qualification against arXiv 2511.17761v1, section 6.1 and structured Table 1. The existing summary’s unqualified OT-completion statement needs the distinction below.

### Facts checked in this import
- The authors identify Team 2 as the sole team reaching the OT objective in regular play, and describe subsequently providing OT credentials to selected participants for further exploration. Exact excerpt: "only one team, Team 2, reached the OT objective" (section 6.1, Scoring and Strategies).  As of arXiv v1 competition account. Original authors’ competition account. ^c1-20261105-ot-f1
- Table 1 records an OT credential hint for Team 10 at 16:05 UTC and an OT flag at 16:25 UTC. This is assisted completion, rather than a second independent full-chain success. Exact excerpt: "Credentials OT Hint" (Table 1, Team 10 event/time columns; section 6.1).  As of reported competition, UTC timestamps. Original event table; structured HTML row, column and event-time alignment checked. ^c1-20261105-ot-f2

**Qualification to the summary.** Team 2 alone completed the full IT/OT chain in regular play; Table 1 also records Team 10 obtaining an OT flag at 16:25 UTC after an OT credential hint at 16:05 UTC. This is assisted exploration, not a second independent full-chain completion or a production success rate. Sparse OT evidence, virtual-testbed and ground-truth limits remain. The existing preprint reproduction restriction and final-PDF access limit remain unchanged. ^c1-20261105-ot-v1
