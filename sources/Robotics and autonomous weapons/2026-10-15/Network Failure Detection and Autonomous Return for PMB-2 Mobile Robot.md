---
type: "source"
kind: "paper"
title: "Network Failure Detection and Autonomous Return for PMB-2 Mobile Robot"
author: ["Bereznikov, Dmitry","Zakiev, Aufar"]
issued: "2020-01-13"
publisher: "Proceedings of International Conference on Artificial Life and Robotics"
link: "http://dx.doi.org/10.5954/icarob.2020.os18-5"
doi: "10.5954/icarob.2020.os18-5"
accessed: "2026-10-15"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot behaviour under latency and loss of link"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Network Failure Detection and Autonomous Return for PMB-2 Mobile Robot

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** Kazan developer demonstration, RFBR-funded. Legacy ROS implementation; uncontrolled evaluation.

## Facts

- seven experiments tested autonomous return ; all reportedly returned and docked. Table1 spans 4–40 meters, detection 12–16 seconds, return 10–60 seconds. Source text: "seven experiments" (§5, p3). source edition 2020-01-13; original documented statement; checked 2026-10-15. ^c2i-20261015-098-f1
- Authors state the robot stops without operator commands . Thus detection time is not time spent moving unsupervised, nor measured stopping latency. Source text: "the robot stops" (§5, p3). source edition 2020-01-13; original documented statement; checked 2026-10-15. ^c2i-20261015-098-f2

## Views

Authors argue local autonomy prevents loss of a disconnected robot. Evidence supports a bounded recovery demonstration using an existing navigation stack, not broad safety assurance or resistance to malicious commands. ^c2i-20261015-098-v1

## Summary

Return depends on a map accumulated during outward teleoperation and functioning perception/localization. Seven successful indoor tests do not establish reliability under changed obstacles, poor maps, environmental hazards or concurrent component failures.

Recovery is a distinct behavior from holding still. Returning to a base and automatically undocking need application-specific hazard assessment. A reachable operator computer need not imply a healthy control application or attentive operator. No false-alarm, injury or fleet-incident rate is established.

## Key numbers

- seven experiments tested autonomous return ; all reportedly returned and docked. Table1 spans 4–40 meters, detection 12–16 seconds, return 10–60 seconds. (§5, p3).

## Methods and limits

Dot reading record: Read proceedings text and table; figures/code uninspected. Kazan developer demonstration, RFBR-funded. Legacy ROS implementation; uncontrolled evaluation.

Root read two quoted passages and their surrounding primary text in this session; retained assessment is imported dot analysis, not a fresh full-paper review.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

The dot draft reported this broader reading scope: Read proceedings text and table; figures/code uninspected. Kazan developer demonstration, RFBR-funded. Legacy ROS implementation; uncontrolled evaluation.

## Versions and access

- https://alife-robotics.co.jp/members2020/icarob/data/html/data/OS/OS18/OS18-5.pdf
