---
type: source
kind: webpage
title: "Contain threats with the SecOps Response Agent"
author: ["Google Cloud"]
issued: 2026-10-13
publisher: "Google Cloud Documentation"
link: "https://docs.cloud.google.com/chronicle/docs/secops/response-agent"
accessed: 2026-10-19
license: "CC BY 4.0; code samples Apache 2.0"
tier: 1
areas: ["AI security and control"]
topics: ["Automated security actions authority and recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Contain threats with the SecOps Response Agent

**Provenance.** Original technical guide, found through approval/permissions searches; complete English article read. Last updated October 13, 2026. It describes Private Preview and requires tenant opt-in. Full text: Google SecOps Response Agent - risk thresholds overrides and stop limits - Full text.

**Who is behind it.** Google documents its own security product. Specific settings are useful vendor specifications; assertions of predictable, safety-checked neutralization are promotional and not empirical safety results.

## Facts

- Default mode requires approval: "Actions require explicit approval before execution." This is the default (Global execution modes). With an autonomous threshold, actions at or below Low, Medium or High Risk execute without a new approval. As of October 13, 2026; original documentation. ^f1
- At integration or action level, Autonomous overrides "Always runs automatically regardless of the global risk setting." Manual Approval overrides always require approval; Default inherits the global threshold (Per-tool overrides). As of the documented revision; original override precedence. Original documentation revised October 13, 2026. ^f2
- The risk mechanism considers operational impact, "reversibility", and scope of the action (Risk assessment mechanism). Examples compare password reset and device wiping; the page does not publish the classifier or quantitative thresholds. Original documentation revised October 13, 2026. ^f3
- Optional AI Script & Code Generation is "disabled by default"; when enabled, Gemini can generate code for actions absent from installed integrations (Stage 1). This extends the execution surface beyond existing response actions. Original documentation revised October 13, 2026. ^f4
- An administrator can set the Response Agent to "Enabled or Disabled" and restrict integrations/actions (Configure the Response Agent). Executed actions display individual success/failure status (Stage 2). No statement here guarantees that disabling cancels executing external actions or rolls back completed effects. Original documentation revised October 13, 2026. ^f5

## Views

- Google recommends completing relevant enrichment before the agent runs in a playbook, so its response plan has sufficient context (Before you begin). It presents tiered autonomy as a safety mechanism, without independent validation or reported false-action rates. ^v1

## Summary

The Response Agent can recommend or execute security responses through installed endpoint, firewall and identity integrations. Its two pathways are response to Triage Agent true-positive investigations and a playbook step that can run alongside deterministic logic. The guide gives unusually explicit precedence rules: a global risk ceiling determines autonomous actions only when a tool-specific override does not supersede it. A permissive per-tool override can therefore authorize unattended actions even under a more restrictive global setting.

Analysts can inspect plans, change target parameters and select individual actions before execution in the reviewed workflow. Configuration requires administrator permissions. Optional code generation can supply missing actions rather than limiting the agent to an enumerated integration catalogue.

These are documented controls, not evidence that the controls reliably prevent collateral harm. Reversibility contributes to risk scoring, but the guide gives no action-rollback procedure, restoration deadline, cancellation acknowledgement or measured effect of disabling during a running change. The Wiz path separately sends users to Wiz to finish cloud remediation. Private Preview availability and compatibility caveats prevent treating this as universal Google SecOps behavior.

## Key settings

- Four global modes: Manual Approval, Low Risk, Medium Risk, High Risk (Global execution modes).
- Three tool overrides: Autonomous, Default, Manual Approval (Per-tool overrides).
- Code generation initially off (Stage 1).

## Methods and limits

Current documentation read, without tenant access or control testing. No incidence rates, blast-radius ceilings, machine-count caps, or cancellation-time guarantees are specified on this page.
