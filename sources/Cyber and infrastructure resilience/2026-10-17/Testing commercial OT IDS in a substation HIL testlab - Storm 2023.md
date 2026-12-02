---
type: source
kind: paper
title: "Testing Commercial Intrusion Detection Systems for Industrial Control Systems in a Substation Hardware in the Loop Testlab"
author: ["Storm, Jon-Martin", "Houmb, Siv Hilde", "Kaliyar, Pallavi", "Erdodi, Laszlo", "Hagen, Janne Merete"]
issued: 2023-12-21
publisher: "Electronics"
link: "https://doi.org/10.3390/electronics13010060"
doi: "10.3390/electronics13010060"
license: "https://creativecommons.org/licenses/by/4.0/"
accessed: 2026-10-17
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Cybersecurity control effectiveness and insurance evidence"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Testing Commercial Intrusion Detection Systems for Industrial Control Systems in a Substation Hardware in the Loop Testlab

**Provenance.** Original comparative experiment, found through commercial OT IDS evaluation searches. Full publisher PDF read; bib DOI lookup verified metadata. Published December 2023 in the 2024 volume. Tables 7–8 visually checked on rendered p. 12, including row/column alignment. Testing commercial OT IDS in a substation HIL testlab - Storm 2023 - Full text

**Who is behind it.** University of Oslo, Norwegian Water Resources and Energy Directorate, and NTNU researchers, with Institute for Energy Technology's Halden laboratory. Funding: Research Council of Norway CybWin project 287808 and NVE project 80166; authors declare no conflict. These are researchers comparing products, rather than vendors scoring their own products. Test-bed configuration problems remain a major confound.

## Facts
- Five scripted attacks ran "in a fifteen-minute window, constituting one experiment run" (§5.4, p. 9), repeated in five runs (§6). As of the experiment reported December 2023; original measurement. The whole sequence, not each attack, occupied fifteen minutes. ^f1
- Detection means "a Syslog message correctly alerting an attack" (Table 7, p. 12). As of the experiment; original operational definition. The following table gives percent of five runs producing such an alert, not percent of packets classified or operators responding. ^f2

| Product (paper's label) | 1 Reconnaissance interrogation | 2 Spoofed breaker command | 3 ARP breaker operation | 4 ARP DoS | 5 ASDU RESET flood |
|---|---:|---:|---:|---:|---:|
| Cisco Cyber Vision (A) | 0% | 0% | 0% | 0% | 100% |
| Omicron StationGuard (B) | 100% | 100% | 100% | 100% | 100% |
| Secure-NOK SNOK (C) | 0% | 100% | 100% | 100% | 100% |
| Suricata (D) | 40% | 0% | 0% | 0% | 0% |
| Wazuh (E) | 0% | 0% | 0% | 0% | 0% |

- The stronger endpoint is "Correctly classified within the ICS domain" (Table 8, p. 12). B correctly classified attacks 2, 3 and 5; A classified 5; C, D and E classified none. No system correctly classified attack 1; attack 4 is marked not ICS-specific. As of the experiment; original classification assessment, visually checked. Thus a received alert and correct process-context interpretation are distinct. ^f3
- Raw data are "not publicly available due to the sensitive and critical nature of the data" (Data Availability Statement, p. 15). As of publication; original access limitation on independent replication. ^f4

## Views
- Authors attribute weak anomaly-product results partly to the "extensive need for tuning and resetting" (§7.2, pp. 12–13) and unstable baselines. This is their explanation, not an isolated causal experiment. ^v1
- They conclude the changing environment prevented a conclusive assessment of learned-baseline systems; StationGuard was most consistent in this setup, with further stable-environment research needed (§8, p. 14). ^v2

## Summary
A digital-substation hardware-in-the-loop range at Halden combined physical control hardware with a simulated grid process. The scripted sequence mimicked reconnaissance, breaker manipulation and operator lockout. All network IDS received mirrored traffic from the relevant switches and router; host agents had equivalent privileges. Product labels and sensor types are explicit in §5.3, p. 8: A/B/D network, E host, C hybrid.

Table 7's apparently strong results for B and C require the second endpoint. C raised alerts for four attack types, yet none was classified correctly in ICS terms in Table 8. Even B's reconnaissance alert was not correctly classified. Conversely, the discussion's statement that only B classified ICS attacks is too broad: the rendered Table 8 also credits A for attack 5. This note follows the table.

The experiment supplies concrete measured misses and evidence of setup burden, but not a lasting product league table. Test-bed architecture changed shortly before testing, baselines required resets, only five runs were performed, and a complete SCADA HMI was absent. These conditions especially affect learned anomaly detection. The authors report total alert counts in Table 6, not a false-alarm denominator. They do not measure time to alert, analyst triage duration or successful intervention before process impact.

## Key numbers
- Five attacks per fifteen-minute sequence; five repeated runs (§5.4 and Table 7; f1–f2).
- All Table 7 percentages above were visually checked against p. 12.

## Methods and limits
Small, scripted HIL comparison with unstable configurations. No field attack incidence, false-positive rate, latency distribution or analyst-hours. Product versions and deployment choices constrain transfer to current deployments; performance should not be extrapolated across configurations.
