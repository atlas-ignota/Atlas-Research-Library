---
type: source
kind: webpage
title: "Embed AI agents in playbooks"
author: ["Google Cloud"]
issued: 2026-10-13
publisher: "Google Cloud Documentation"
link: "https://docs.cloud.google.com/chronicle/docs/soar/respond/working-with-playbooks/agentic-automation"
accessed: 2026-10-19
license: "CC BY 4.0; code samples Apache 2.0"
tier: 2
areas: ["AI security and control"]
topics: ["Automated security actions authority and recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Embed AI agents in playbooks

**Provenance.** Original technical documentation, English version read after a bare helper request redirected to German. Last updated October 13, 2026.

**Who is behind it.** Google describes its own playbook integration; example branches are configurations, not observations of safe production operation.

## Facts

- Agent steps can be automatic or manually run; "Permissions for AI agents in playbooks are managed by Google." (Case Overview and Visibility; Configure the Agent step). As of October 13, 2026; original specification, specifically for these embedded agents. ^f1
- The guide suggests routing True Positive results to "Isolate Host" or "Block User", high-confidence false positives to closure, and lower-confidence false positives to review (Example Logic). These are example downstream playbook actions, not all actions performed directly by TIN. Original documentation revised October 13, 2026. ^f2
- Failure behavior can "Stop the playbook" or "Skip to the next step"; retry covers failed agent execution rather than a particular failed tool (Configure the Agent step). Current forward-execution controls. Original documentation revised October 13, 2026. ^f3

## Views

- Google recommends choosing branches from verdict and confidence outputs rather than relying only on static inputs. No false-action rate is reported. ^v1

## Summary

The page explains how autonomous investigation can feed deterministic response logic. A playbook waits asynchronously for TIN's verdict, confidence and evidence, then follows configured branches. Tenant opt-in is required. Unsupported alerts can stop or bypass the agent step. Permissions managed by Google for the agent are not a guarantee about every downstream integration's permissions or approval rules. Stopping, skipping and retrying describe future execution; they do not promise to reverse an already-completed isolation or user block.

## Methods and limits

Configuration guide, without a tested recovery exercise. Pair with [[Google SecOps Response Agent - risk thresholds overrides and stop limits]]; these agents have different roles.
