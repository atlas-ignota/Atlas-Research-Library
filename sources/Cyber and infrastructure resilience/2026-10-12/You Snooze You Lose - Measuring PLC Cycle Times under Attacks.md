---
type: source
kind: paper
title: "You Snooze, You Lose: Measuring PLC Cycle Times under Attacks"
author: ["Niedermaier, Matthias", "Malchow, Jan-Ole", "Fischer, Florian", "Marzin, Daniel", "Merli, Dominik", "Roth, Volker", "von Bodisco, Alexander"]
issued: 2018
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/woot18/presentation/niedermaier"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["OT asset discovery and active scanning risk"]
found-by: "codex-1"
written-by: "gpt-6 (Codex); full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# You Snooze, You Lose: Measuring PLC Cycle Times under Attacks

**Provenance.** Read §§4/5.3–5.4, Table 2 and figures' captions in the [original WOOT18 PDF](https://www.usenix.org/system/files/conference/woot18/woot18-paper-niedermaier.pdf), via NREL's references and parallel reading. On 2026-10-12 the full-text pass fetched the USENIX open-access PDF and checked f1–f3 and v1 against it; all match (f1's quote "the default configuration of the scanners was used" is exact in §5.3; f2's firmware "01.07.03(10)" is the Wago 750-880 (3) row of Table 2; the 30 s scan window is Fig. 15; f3's "16 devices from six vendors" is the abstract; v1's low-rate recommendation is the close of §5.3 and the rate-limit discussion is §5.4). Full text: You Snooze You Lose - Measuring PLC Cycle Times under Attacks - Full text.

**Who is behind it.** Augsburg/Freie Universität Berlin researchers; empirical security work. Deliberately conservative, application-neutral stress design rather than field incidence measurement.

## Facts
- Nmap 7.60, PLCScan 0.1 and RiskViz/ZGrab changed WAGO 750-880 output timing: "the default configuration of the scanners was used" (§5.3, p.9). As of August 2018; original experiment. ^f1
- Selected firmware was "01.07.03(10)" (Table 2, p.5). Scanner plots cover 30 seconds (§5.3, Figures 14–15). Same date; original configuration/results. ^f2
- Broad trial included "16 devices from six vendors" (abstract); it tested flooding separately from ordinary scans. Same date; original study. ^f3

## Views
- Authors recommend low traffic rates when scanning cannot be avoided (§5.3); device architecture and rate limits affect susceptibility (§5.4). No quantified field-risk estimate. ^v1

## Summary
Scan safety needs electrical-output measurements, not merely successful pings. Protocol-specific scanners also produced measurable timing effects on the selected susceptible controller. The paper's stopped-output flooding cases should not be counted as routine-scan crashes.

## Key numbers
- Three scanners/one selected PLC/30 seconds (§5.3); 16 PLCs/six vendors in wider flooding study.

## Methods and limits
Simple output toggle at maximum speed, direct electrical capture; rate limit disabled by default. No production process, damage or fleet failure denominator.
