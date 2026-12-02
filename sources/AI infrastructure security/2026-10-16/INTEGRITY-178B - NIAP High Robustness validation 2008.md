---
type: "source"
kind: "report"
title: "Green Hills Software INTEGRITY-178B Separation Kernel: Validation Report"
author: ["National Information Assurance Partnership"]
issued: "2008-09-01"
publisher: "NIAP Common Criteria Evaluation and Validation Scheme"
link: "https://www.commoncriteriaportal.org/files/epfiles/st_vid10119-vr.pdf"
report-number: "CCEVS-VR-10119-2008"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Cross-domain channel assurance and deployment"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Green Hills Software INTEGRITY-178B Separation Kernel: Validation Report

**Provenance.** NIAP report found through the CC Portal and read in full through a parallel reader; note author rechecked evaluation scope, testing and validator comments. The proprietary underlying evaluation and covert-channel reports were not obtained.

**Who is behind it.** NIST/NSA NIAP validators oversaw SAIC's paid commercial evaluation, with NSA's own vulnerability testing. Green Hills sponsored the evaluation. Stronger evidence than a vendor press release, but detailed analyses are proprietary.

## Facts

- The report says the product "doesn’t technically satisfy any evaluation assurance level" (§1, p.1), while satisfying SKPP High Robustness. Original government validation, September 2008. This is the exact result behind vendor EAL6+ shorthand. ^f1
- SAIC's evaluation "was completed in April 2008" (§1, p.1); NSA vulnerability testing finished August 2008 (§8.3, p.11); report dated 1 September 2008. Original dated milestones, not a full elapsed-duration estimate. ^f2
- The evaluated combination is RTOS IN-ICR750-0101-GH01_Rel, PowerPC750CXe and Compact PCI card CPN944-2021-021 (§§1,9). The configuration is a "single instance" (§9, p.12). Original certified boundary, September 2008. ^f3
- Quantitative residual covert-channel limits require "further covert channel analysis" (§11, p.13); supporting developer analysis is available to customers contractually. Original validator warning, September 2008. No numerical public bound verified here. ^f4

## Views

- NSA concluded the evaluated configuration resisted an attacker with high attack potential after AVA_VLA_EXP.4 testing (§8.3, p.11). This is the assessor's tested-resistance conclusion within the configuration and assumptions, not evidence of every deployed guard's behavior. ^v1
- Validators warn that lowering covert-channel capacity affects performance and that ordinary administrator guidance does not provide the numerical relationships needed to optimize both (§11, p.13). Confidence not quantified. ^v2

## Summary

This is a concrete high-assurance component evaluation with identifiable software, CPU and board. SAIC exercised the complete automated developer suite, inspected test sources and performed some additional testing focused on configuration/deployment tools. NSA separately installed the evaluated configuration and performed high-attack-potential vulnerability testing. The evaluation used multiple CEM editions and additional methodology because SKPP contains explicit high-assurance requirements.

Its limits are unusually useful. It validates a particular kernel/platform combination and Security Target, not every guard application or subsequent hardware port. Trusted administrators and correctly chosen configuration vectors remain assumptions. Device drivers were outside the evaluated configuration's privileged code. Most importantly for rate-limited controllers, the public report acknowledges residual covert channels, a performance/leakage tradeoff and the need for further customer-specific quantitative analysis.

The result is SKPP High Robustness; both the profile and this report expressly avoid a standard EAL equivalence. A vendor may describe the result as EAL6+, but the government report is the appropriate source for the exact assurance package. No field incident, invoice or complete public proof artifact is supplied.

## Key numbers

April 2008 evaluator completion; August 2008 NSA testing; September 2008 report. See the separate 2009 CTO interview for a vendor-reported 2005 start and cost.

## Methods and limits

Certification report summarizing proprietary evidence; no independent reexecution here. Residual leakage capacities and test details not public in this report.
