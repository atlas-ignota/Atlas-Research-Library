---
type: "source"
kind: "report"
title: "Investigation of Cloud Workload Security: Development and Evaluation of Micro-Attacks to Assess the Threat Detection Capabilities of Microsoft Azure"
author: ["Kuß, Manuel"]
issued: "2025"
publisher: "TU Wien"
link: "https://repositum.tuwien.at/handle/20.500.12708/220449"
doi: "10.34726/HSS.2025.128287"
accessed: "2026-10-16"
license: "In Copyright (repository rights statement)"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Machine-identity abuse detection and cloud monitoring"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Investigation of Cloud Workload Security: Development and Evaluation of Micro-Attacks to Assess the Threat Detection Capabilities of Microsoft Azure

**Provenance.** Read the repository record and original diploma thesis's setup, security-testing method/results and detection optimization (especially printed pp.73,79–85,87–91). DOI helper verified title/byline/year. The English title page dates the work August 8, 2025; bibliographic year retained. This is a thesis, despite the helper's generic article-journal CSL type. A full PDF is openly linked from the repository; the review did not reproduce the whole thesis.

**Who is behind it.** Manuel Kuß, TU Wien diploma student supervised by Edgar Weippl. The acknowledgements say Austrian Power Grid AG supported the project, funded cloud infrastructure and contributed security/cloud operational advice (p.vii). This is a small student-run infrastructure evaluation, with no independent replication reported; the author expressly limits generalization.

## Facts

- The controlled tenant includes Defender for Cloud, Defender XDR, Sentinel, connected diagnostic logs and 104 analytics rules from selected Microsoft content packs (pp.79–80). The premise is a human insider: "a malicious insider has legitimate access to an Azure Tenant" (p.81). As of August 8, 2025; original setup, not a non-human-only population. ^f1
- Twelve Atomic Red Team microattacks include service-principal role assignment, storage Shared Key enumeration/download and two function-code injection variants that steal a managed-identity access token (Table 7.2, p.73; pp.81–83). The first phase executes all twelve; "Only ATOMIC_1 was detected in Microsoft Sentinel", yielding "8.33 % (1/12)" (p.84). The MicroBurst enumeration alert originated in Defender for Cloud, passed through XDR and appeared in Sentinel. Original controlled observations as of August 8, 2025. ^f2
- Adding two purpose-written rules catches the token-theft code injections, resulting in "25 % (3/12)" over the full test set (p.91). Phase two reruns only four atomics and assumes unchanged outcomes for the others (pp.83,85). Original small-sample evaluation as of August 8, 2025; not twelve fresh independent confirmations after tuning. ^f3
- The author classifies six atomics as non-trivial: restricting the denominator to those changes coverage from "16.67 % (1/6) to 50 % (3/6)" (p.91; rationale pp.87–88). The other six are legitimate administrative operations that need not generate alerts. Original author's denominator judgment as of August 8, 2025, not an objective universal suspicious-attack universe. ^f4
- Custom-rule "frequency is set to 10 minutes" with an eleven-minute lookback (p.91). As of August 8, 2025; original configuration, not observed time to detection. The execution workflow waits for alerts and correlates log times, but publishes no attack-to-alert distribution (pp.83–85). ^f5

## Views

- Kuß argues correlation rules improve detection of the specific function-injection privilege-escalation scenario, while stating that the small sample cannot establish "general threat detection capabilities of Azure" (p.91). The reasoning is the small/nonrepresentative test set; no statistical confidence bound is supplied. ^v1

## Summary

This thesis builds an Azure test infrastructure and evaluates twelve microattacks rather than relying solely on a provider coverage catalogue. It includes actions relevant to workload credentials: listing or assigning service authority, obtaining storage keys, and injecting function code to retrieve managed-identity tokens. Baseline Microsoft products and selected Sentinel rule packs surface one MicroBurst enumeration incident. Two custom rules are then designed around the function-code injection scenario and detect both variants in a second test phase.

The headline increase from one of twelve to three of twelve is useful evidence of a particular setup's blind spots and tuning response. It is an unsuitable estimate of cloud monitoring's overall sensitivity. Half the atomics are administrative acts the author considers legitimate and appropriately unalerted; the suspicious subset instead yields one of six to three of six. Moreover, only four atomics are rerun in phase two. There is no benign background workload from which to estimate false positives or precision, and no published measured detection delay.

A human account starts each scenario with authorized tenant access. Catching code injection used to steal a managed-identity token does not establish that a detector recognizes an AI agent misusing that token through ordinary APIs. This remains a narrowly scoped, reproducible evaluation lead rather than a general non-human identity detection result.

## Key numbers and detection measures

| Measure | Finding |
|---|---|
| Ground truth | Deliberately executed known microattacks; incident/log correlation; no benign comparison set. |
| Baseline sensitivity | 1/12 atomics (8.33%); suspicious/non-trivial subset 1/6 (16.67%), author's classification. |
| After tuning | 3/12 (25%); subset 3/6 (50%); four tests rerun and remaining outcomes carried forward. |
| False-alarm rate / precision | Not measured. |
| Time to detection | Not measured; ten-minute schedule/eleven-minute lookback is configuration. |
| Who detects | Baseline Defender for Cloud→XDR→Sentinel; custom Sentinel correlation rules for the added detections. |

## Methods and limits

One controlled tenant, twelve selected atomics, no randomized sample of attacks, no reported repeated-trial confidence intervals and no human-versus-machine identity comparison. The six-operation denominator correction materially changes interpretation. Printed page numbers are used, not physical PDF page numbers (e.g., printed p.84 is physical p.98). The whole document's redistribution rights were not independently cleared; the repository explicitly says In Copyright, which alone is not a publication ban.
