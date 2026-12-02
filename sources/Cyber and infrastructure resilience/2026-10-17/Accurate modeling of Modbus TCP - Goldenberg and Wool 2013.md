---
type: source
kind: paper
title: "Accurate modeling of Modbus/TCP for intrusion detection in SCADA systems"
author: ["Goldenberg, Niv", "Wool, Avishai"]
issued: 2013-06
publisher: "International Journal of Critical Infrastructure Protection"
link: "https://doi.org/10.1016/j.ijcip.2013.05.001"
doi: "10.1016/j.ijcip.2013.05.001"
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

# Accurate modeling of Modbus/TCP for intrusion detection in SCADA systems

**Provenance.** Original journal study, found by following real-traffic Modbus anomaly-detection citations. Read the journal PDF from a [university teaching mirror](https://btbs.zaugg.ca/2018F/SCADA/files/Accurate%20modeling%20of%20Modbus%20TCP%20for%20intrusion%20detection%20in%20SCADA%20systems.pdf); DOI bib verified. Document says available online May 4, 2013; bib gives the June issue date. No open redistribution licence shown.

**Who is behind it.** Tel Aviv University electrical-engineering researchers evaluating their own DFA prototype on campus electricity-control traffic, assisted by the facility manager. No commercial monitoring product is independently evaluated.

## Facts
- The abstract reports "five of the seven PLCs" with no false alarm over 111 hours (p. 63). As of the 2012 recordings analyzed in 2013; original result. This is a selected-channel result, not all channels. ^f1
- For PLC 1, "one out of every three time frames" contained extra messages from normal fifteen-minute averaging (§8, p. 71). As of the second recording; original observation with facility-manager confirmation; locator visually checked. Frames were five minutes; these were benign process cycles, not intrusions. ^f2
- Authors "did not attempt to inject" malicious traffic (Conclusions, p. 74). As of the study; original limit. No attack recall is established. ^f3

## Views
- Authors regard channel-specific deterministic automata as sensitive models for periodic Modbus polling. They say multi-period patterns degrade performance and a hierarchical extension still needs tuning (pp. 72–74). ^v1

## Summary
The study learns an ordered model of each HMI–PLC communication channel. Symbols capture message features such as function, address and count; this is not a complete model of physical process values. Two production recordings, taken in January and June 2012, contain roughly twenty and 111 hours of traffic. The second recording follows an equipment/configuration upgrade and has newly learned models. It is not evidence that one unchanged baseline remained accurate across five months.

Five of seven PLC channels fit their respective second-recording models without unknown messages for 111 hours. Other channels expose the cost of a narrow periodic model: legitimate slow queries, daily resets and quarter-hourly averages create persistent deviations. PLC 1's unknowns occurred in roughly a third of five-minute frames until a hierarchical extension was introduced. This illustrates why a headline zero-false-alarm claim needs its channel selection and temporal scale.

Researchers investigated suspicious periods by meeting the facility manager and comparing observations with logs, identifying troubleshooting and configuration problems. Those are real anomalies, but calling them genuine does not make them malicious or necessarily events an operator should escalate. Human interpretation was essential and unquantified. There was no live malicious traffic experiment or timed analyst study.

## Key numbers
- Five of seven channels: no false alarms over 111 hours (abstract and §8, p. 71; f1).
- PLC 1: additional benign messages in one of three five-minute frames (§8; f2).
- Two recordings roughly five months apart, with models rebuilt for the changed second environment (§7).

## Methods and limits
One campus production system, offline model learning, no hostile attacks. Quiet-frame and unknown-message statistics do not directly measure false investigations/day. Technician-induced anomalies and configuration faults must remain distinct from real attacker detections.
