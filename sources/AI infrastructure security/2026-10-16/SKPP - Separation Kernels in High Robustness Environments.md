---
type: "source"
kind: "standard"
title: "U.S. Government Protection Profile for Separation Kernels in Environments Requiring High Robustness, Version 1.03"
author: ["National Security Agency, Information Assurance Directorate"]
issued: "2007-06-29"
publisher: "National Security Agency"
link: "https://www.commoncriteriaportal.org/files/ppfiles/pp_skpp_hr_v1.03.pdf"
report-number: "SKPP v1.03"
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

# U.S. Government Protection Profile for Separation Kernels in Environments Requiring High Robustness, Version 1.03

**Provenance.** Original profile followed backward from NIAP's INTEGRITY-178B report. Read scope and targeted formal assurance/covert-channel requirements, assisted by a parallel reader.

**Who is behind it.** NSA Information Assurance Directorate's protection profile specifies properties and evidence for a separation-kernel component. It is not a product or system certification.

## Facts

- The profile states "this PP makes no EAL claim" (§1.3, paragraph 11, p.11). Original standard, June 2007. ^f1
- The functional covert-channel rule permits an assigned "metric establishing maximum covert channel capacity" (FDP_IFF.3.1, p.64). Original requirement, June 2007; the Security Target supplies the bound, rather than this profile imposing a universal number of bits per second. ^f2
- For corresponding formally specified representations the developer must "prove that correspondence" (ADV_RCR.3.2D, p.101), while the security-policy model must be formal (ADV_SPM.3, p.102). Original assurance requirements, June 2007. Formal and semiformal artifacts have distinct evidentiary obligations. ^f3
- Analysis must "identify covert channels and estimate their capacity" (AVA_CCA_EXP.2.1C, p.114), with worst-case estimates and selective NSA testing detailed on pp.114–115. Original requirements, June 2007. ^f4

## Views

- NSA warns that component conformity leaves the application-level security policy and coherent system configuration to the designer/administrator (§1.3 paragraph 10, p.11). Normative scope warning; no confidence probability. ^v1

## Summary

SKPP is a bounded assurance target for a separation kernel: it describes how to isolate partitions, constrain permitted communication and produce evidence about the implementation. Its assurance package uses explicit requirements beyond ordinary Common Criteria packages, so a shorthand EAL label is an unreliable substitute for the profile itself.

The formal requirements cover both a security-policy model and correspondence between representations. They should be read with the precise level of each artifact: demanding a formal model and selected correspondence proofs is not synonymous with a publicly replayable proof of every delivered hardware/software behavior. The profile separately requires covert-channel analysis, bandwidth estimates, worst-case assumptions and evaluator scrutiny. Its functional bandwidth bound is an assignment to be completed in a product's Security Target.

The system boundary remains consequential. A kernel can enforce its configured partition policy while the administrator chooses an unsuitable policy, a trusted component mishandles allowed information or a residual timing channel remains within an accepted bound. The profile explicitly leaves important deployment policy/configuration duties outside the component's claim.

## Key numbers

Version1.03, 29 June 2007. No universal covert-channel rate, certification cost or schedule established here.

## Methods and limits

Normative requirements, not measured performance. Targeted requirements read rather than all assurance work units. Historic profile; not evidence of current acceptance or RTB compliance.
