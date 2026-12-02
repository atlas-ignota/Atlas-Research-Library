---
type: "source"
kind: "post"
title: "Harden-Runner detection: tj-actions/changed-files action is compromised"
author: ["Sharma, Varun"]
issued: "2025-03-14"
publisher: "StepSecurity"
link: "https://www.stepsecurity.io/blog/harden-runner-detection-tj-actions-changed-files-action-is-compromised"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Machine-identity abuse detection and cloud monitoring"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Harden-Runner detection: tj-actions/changed-files action is compromised

**Provenance.** Read original vendor discovery account and dated updates, attack/token linkage and detection explanation through fetch-source. Found through the GitHub-token incident search. Same incident as the library's Unit 42 analysis, but a distinct first-detector account.

**Who is behind it.** Varun Sharma reports for StepSecurity, whose Harden-Runner product is credited with discovery. The post promotes a StepSecurity replacement action and commercial protections. Treat efficacy and timing as vendor claims, with linked public code/workflow evidence but no independent monitoring benchmark.

## Facts

- StepSecurity says its product detected the issue when "an unexpected endpoint appeared in the network traffic" (Introduction; How Harden-Runner detected this incident). As of the updated March 2025 report; original vendor claim about CI runtime anomaly detection. It is not a claim that a PAT-use anomaly flagged the earlier release-tag change. ^f1
- The post estimates attack start as March 14, 2025, "4:00 PM" UTC and records "5:00 PM UTC" as investigative confirmation that most action versions were compromised (Introduction; Timeline of Key Updates). Original vendor chronology, as of March 2025; approximately one hour to confirmation by calculation, without the raw first-alert timestamp. ^f2
- The attacker used a PAT linked to the "@tj-actions-bot bot account" to change release tags; the post says the exact token-compromise method is unknown (Summary of the incident). As of the report; original vendor analysis. Malicious execution then dumped runner secrets into workflow logs, while the detected outbound activity fetched attacker-controlled content. ^f3

## Views

- StepSecurity attributes discovery to its network behaviour monitoring and recommends adopting its replacement action and monitoring controls. This is a vendor grading and marketing its own product; no stated statistical confidence or general catch-rate evidence accompanies the single case. ^v1

## Summary

The account connects a stolen bot PAT to a detected downstream supply-chain attack. Release tags were redirected to malicious code, which then executed in consumers' workflows and exposed secrets in build logs. StepSecurity credits its runtime network anomaly detector with seeing an unexpected endpoint, enabling investigation of the compromised action.

The point in the chain matters. Monitoring a workflow's new destination can catch malicious code introduced using a stolen token without ever recognizing misuse of that token at the repository platform. This source is evidence of one claimed runtime anomaly catch after bot-token abuse, not evidence of measured bot-identity behavioural sensitivity.

The approximate hour separates the vendor's estimated campaign start from its first published investigative-confirmation milestone. It is not a measured automatic-alert delay: no exact alert timestamp or trace of the discovery workflow is supplied. Public malicious code, tag references, leaked workflow logs and a linked exploit reproduction give some independently checkable artefacts, but there is no complete attack/benign test set. Repository adoption figures measure potential reach rather than detected victims or recall.

## Detection measures and limits

Discoverer: third-party StepSecurity Harden-Runner, according to its own report. Ground truth: malicious commit/tags and observed workflow behaviour; separate linked reproduction is not the original detection event. Detection rate/FAR: unreported. Time: about one hour estimated start→investigative confirmation; automatic TTD unknown. This is a runtime/secret-exposure detector, with no evaluated detection of downstream use of the newly leaked credentials.
