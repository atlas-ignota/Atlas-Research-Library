---
type: topic
title: "Covert-channel capacity and assurance limits"
areas: ["AI infrastructure security","AI security and control"]
updated: 2026-11-05
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Covert-channel capacity and assurance limits

**Scope.** Formal capacity models, short-message limits, threat-dependent leakage budgets and historical covert-channel assurance records. [[Covert egress and cross-run channels from agent sandboxes]] covers concrete agent-environment routes; [[Physical and removable-media channels across isolated computers]] covers physical carriers; [[Cross-domain channel assurance and deployment]] covers evaluated transfer products.

## Overview

- **Requirements and guidance.** DoD's 1985 TCSEC distinguishes covert-channel search, bandwidth estimation and class-specific formal analysis, while treating restriction as a security/performance tradeoff; its historical rate thresholds do not supply a finite-message latency or fidelity criterion. [United States Department of Defense 1985 f1, f2, f3, f4, v1](../sources/AI%20infrastructure%20security/2026-10-17/TCSEC%20-%20Orange%20Book%20covert-channel%20requirements%20and%20guidance.md).
- **Model assumptions.** The covert-channel capacity paper equates capacity with output-language entropy for input-deterministic channels under synchronous, nonprobabilistic assumptions without receiver feedback; its general unrestricted-computability claim remains a conjecture rather than a universally established capacity algorithm. [Asarin 2010 f1, f2, v1](../sources/AI%20infrastructure%20security/2026-10-17/On%20the%20computation%20of%20covert%20channel%20capacity.md).
- **Threat-specific budgets.** NCSC's 1993 covert-channel guide labels generic numerical limits as recommendations outside TCSEC requirements and assigns accreditors threat-specific choices; contrasting key and image examples show why information value, exploitability and exposure duration matter alongside worst-case aggregate channel capacity. [National Computer Security Center 1993 f1, f2, f3, f4, f5, v1](../sources/AI%20infrastructure%20security/2026-10-17/NCSC-TG-030%20-%20Covert%20channel%20analysis%20and%20threat-based%20bandwidth%20limits.md).
- **Useful communication.** Millen argues that information-theoretic channel capacity may not translate directly into useful attacker communication and emphasizes recurrence and accuracy; his cited pre-1999 attack evidence is explicitly secondhand and lacks a publicly examined incident record. [Muehlhauser 2014 f1, v1](../sources/AI%20infrastructure%20security/2026-10-17/Jonathan%20Millen%20on%20covert%20channel%20communication.md).

- **Metere distinguishes audited carriers from disrupted channels.** His per-image capacity bounds do not claim complete closure. [Multi-Modal Reference Monitor f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Application-Layer%20Multi-Modal%20Covert-Channel%20Reference%20Monitor%20for%20LLM%20Agent%20Egress.md)

## Facts

### Capacity models and short-message limits

- Metere's default noise injection, scrambling and entropy scanning audit rather than enforce, so detection in tested trials does not establish channel disruption. The image mean-luma analysis bounds capacity at three bits per image for B=8 and one bit for B=2, explicitly short of complete closure. [Multi-Modal Reference Monitor f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Application-Layer%20Multi-Modal%20Covert-Channel%20Reference%20Monitor%20for%20LLM%20Agent%20Egress.md)

- Millen argues that information-theoretic channel capacity may not translate directly into useful attacker communication and emphasizes recurrence and accuracy; his cited pre-1999 attack evidence is explicitly secondhand and lacks a publicly examined incident record. [Muehlhauser 2014 f1, v1](../sources/AI%20infrastructure%20security/2026-10-17/Jonathan%20Millen%20on%20covert%20channel%20communication.md).
- Millen's finite-state covert-channel analysis calculates worst-case noiseless capacity from a determinant equation and shows coding can exceed equal-frequency averages; its numerical example is a theoretical rate under specified timing assumptions, rather than measured leakage from a deployed product. [Millen 1989 f1, f2, v1](../sources/AI%20infrastructure%20security/2026-10-17/Millen%20-%20Finite-state%20noiseless%20covert%20channels.md).
- NCSC's 1993 covert-channel guide labels generic numerical limits as recommendations outside TCSEC requirements and assigns accreditors threat-specific choices; contrasting key and image examples show why information value, exploitability and exposure duration matter alongside worst-case aggregate channel capacity. [National Computer Security Center 1993 f1, f2, f3, f4, f5, v1](../sources/AI%20infrastructure%20security/2026-10-17/NCSC-TG-030%20-%20Covert%20channel%20analysis%20and%20threat-based%20bandwidth%20limits.md).
- The covert-channel capacity paper equates capacity with output-language entropy for input-deterministic channels under synchronous, nonprobabilistic assumptions without receiver feedback; its general unrestricted-computability claim remains a conjecture rather than a universally established capacity algorithm. [Asarin 2010 f1, f2, v1](../sources/AI%20infrastructure%20security/2026-10-17/On%20the%20computation%20of%20covert%20channel%20capacity.md).

### Assurance standards and evaluated examples

- NCSC's 1986 Multics evaluation reports candidate covert channels using vendor engineering estimates and judges the identified configuration compliant with B2 analysis requirements; its classification and dispositions do not convert estimated bandwidth into measured end-to-end leakage or universally safe rates. [National Computer Security Center 1986 f1, f2, v1](../sources/AI%20infrastructure%20security/2026-10-17/Multics%20MR11.0%20-%20Final%20evaluation%20covert-channel%20categories.md).
- DoD's 1985 TCSEC distinguishes covert-channel search, bandwidth estimation and class-specific formal analysis, while treating restriction as a security/performance tradeoff; its historical rate thresholds do not supply a finite-message latency or fidelity criterion. [United States Department of Defense 1985 f1, f2, f3, f4, v1](../sources/AI%20infrastructure%20security/2026-10-17/TCSEC%20-%20Orange%20Book%20covert-channel%20requirements%20and%20guidance.md).

- CESG's 2008 XTS-400 STOP 6.4(UKE) certification acknowledges known covert channels and recommends operational controls, without numerical capacities in the reviewed passages; EAL certification is not a leakage-rate guarantee. [Certification Report No. CRP242: XTS-400 STOP Version 6.4(UKE), running on XTS-400 Model 3200UKE f3](../sources/AI%20infrastructure%20security/2026-10-17/XTS-400%20STOP%206.4%20UKE%20-%20Covert-channel%20evaluation%20disclosure.md)

## Views

- Jonathan Millen describes historical covert-channel rate thresholds as guidelines and challenges terminal-rate reasoning with a short-key example; his assessment motivates evaluating message consequence and exposure duration rather than treating an illustrative bits-per-second value as a certified safe threshold. [Millen 1999 f1, v1](../sources/AI%20infrastructure%20security/2026-10-17/Millen%20-%2020%20years%20of%20covert%20channel%20modeling%20and%20analysis.md).

## Contradictions

## Key numbers

## Open questions

None linked.

## Gaps

Historical evaluated configurations and formal channel models do not supply a measured aggregate leakage bound for a modern frontier-agent deployment.

## Sources

- [A Guide to Understanding Covert Channel Analysis of Trusted Systems](../sources/AI%20infrastructure%20security/2026-10-17/NCSC-TG-030%20-%20Covert%20channel%20analysis%20and%20threat-based%20bandwidth%20limits.md) · tier 1 · "report" · 1993
- [Certification Report No. CRP242: XTS-400 STOP Version 6.4(UKE), running on XTS-400 Model 3200UKE](../sources/AI%20infrastructure%20security/2026-10-17/XTS-400%20STOP%206.4%20UKE%20-%20Covert-channel%20evaluation%20disclosure.md) · tier 1 · "report" · 2008
- [Department of Defense Trusted Computer System Evaluation Criteria](../sources/AI%20infrastructure%20security/2026-10-17/TCSEC%20-%20Orange%20Book%20covert-channel%20requirements%20and%20guidance.md) · tier 1 · "standard" · 1985
- [Final Evaluation Report: Honeywell Information Systems Multics MR11.0](../sources/AI%20infrastructure%20security/2026-10-17/Multics%20MR11.0%20-%20Final%20evaluation%20covert-channel%20categories.md) · tier 1 · "report" · 1986
- [Finite-state noiseless covert channels](../sources/AI%20infrastructure%20security/2026-10-17/Millen%20-%20Finite-state%20noiseless%20covert%20channels.md) · tier 1 · "paper" · 1989
- [20 years of covert channel modeling and analysis](../sources/AI%20infrastructure%20security/2026-10-17/Millen%20-%2020%20years%20of%20covert%20channel%20modeling%20and%20analysis.md) · tier 2 · "paper" · 1999
- [Jonathan Millen on covert channel communication](../sources/AI%20infrastructure%20security/2026-10-17/Jonathan%20Millen%20on%20covert%20channel%20communication.md) · tier 2 · "post" · 2014
- [On the computation of covert channel capacity](../sources/AI%20infrastructure%20security/2026-10-17/On%20the%20computation%20of%20covert%20channel%20capacity.md) · tier 2 · "paper" · 2010
- [An Application-Layer Multi-Modal Covert-Channel Reference Monitor for LLM Agent Egress](../sources/AI%20security%20and%20control/2026-11-04/Application-Layer%20Multi-Modal%20Covert-Channel%20Reference%20Monitor%20for%20LLM%20Agent%20Egress.md) · tier 2 · paper · 2026
