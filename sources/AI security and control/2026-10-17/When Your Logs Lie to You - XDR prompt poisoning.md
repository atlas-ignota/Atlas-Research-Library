---
type: source
kind: post
title: "When Your Logs Lie to You: Log Prompt Poisoning & Injection Risks in XDR AI Summaries"
author: ["Volvovsky, Shai"]
issued: 2025-08-06
publisher: "Sygnia"
link: "https://www.sygnia.co/blog/log-prompt-poisoning-xdr-ai-risks/"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["Prompt injection against security analysis and incident response"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# When Your Logs Lie to You: Log Prompt Poisoning & Injection Risks in XDR AI Summaries

**Provenance.** Primary exercise report, followed from Landauer's bibliography. AI-directed examples omitted.

**Who is behind it.** Sygnia's GenAI/cybersecurity R&D manager; vendor evaluating its own MDR.

## Facts
- Poisoned PowerShell alert data "concealed an obvious Mimikatz execution" in the AI summary (opening). Original exercise, August 2025. ^f1
- Human review "Flags mismatch immediately"; ticket closure is labelled "Hypothetical fully‑automated SOC" (Outcome in our MDR table). Original report, August 2025. ^f2

## Views
- Volvovsky recommends raw-evidence review, layered guards and secondary signals before automatic response (§4); no controlled evaluation of those measures. ^v1

## Summary
Attacker-controlled ScriptBlockText/CommandLine content reached the summarizer through ordinary detection telemetry. The AI described maintenance while raw logs preserved the credential-theft evidence. The analyst caught the mismatch. An actual alert-summary failure therefore coexists with successful human detection; automatic incident closure was not observed.

## Key numbers
- No model version, trial denominator or success rate disclosed.

## Methods and limits
- Researcher attack on an operational MDR component; no malicious field incident. Human review worked in this exercise without a measured effectiveness estimate.
