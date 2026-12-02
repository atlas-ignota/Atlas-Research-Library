---
type: "source"
kind: "paper"
title: "Analysis of a Digital Twin Model Power System Cyber-Attack to Develop a NIST Cybersecurity Framework Control Profile"
author: ["Stich, K.","Manbachi, M.","Nayak, J.","Vankayala, V."]
issued: "2023"
publisher: "2023 CIGRE Canada Conference & Exhibition"
link: "https://cigreconference.ca/papers/2023/paper_583.pdf"
accessed: "2026-10-19"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial safety-system compromise, bypasses and independence"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
report-number: "CIGRE-583"
---

# Analysis of a Digital Twin Model Power System Cyber-Attack to Develop a NIST Cybersecurity Framework Control Profile

**Provenance.** Original conference PDF read in browser (summary and experiment pp. 1–3); helper download failed with an expired-certificate error. PDF title differs from the conference catalogue's shorter paper-583 label; document title retained.

**Who is behind it.** SUBNET Solutions and British Columbia Institute of Technology authors describe their own training platform; no utility field incident.

## Facts

- Platform combines RTDS with physical protection devices; the attack host was "physically placed in the network" (printed pp. 2–3). As presented September 2023; original experiment. Network insertion was supplied. ^f1
- Modified GOOSE messages issued "a false trip signal" and disconnected modeled loads (p. 3, Fig. 1(c)). Same experiment; not a demonstrated outage of a live utility. ^f2

## Views

- Authors advocate mapping observed attack behavior into a cybersecurity control profile (Summary); a training/defence proposal, not measured field efficacy. ^v1

## Summary

A rogue or compromised network host modifies protection traffic so a simulated line-to-ground fault trips the breaker. The example demonstrates a network-origin false protective action within a specific co-simulation.

## Key numbers

- One described false-trip scenario; no success-rate or fleet denominator.

## Methods and limits

- The described relay operation is simulated. Physical IEDs in the wider platform do not make this an energized field-breaker test. No claim that all IEC 61850 deployments lack authentication.
