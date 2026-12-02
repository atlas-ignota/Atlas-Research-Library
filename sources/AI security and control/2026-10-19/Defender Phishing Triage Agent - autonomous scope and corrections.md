---
type: source
kind: webpage
title: "Microsoft Security Copilot Phishing Triage Agent in Microsoft Defender"
author: ["Microsoft"]
issued: 2026-07-02
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/defender-xdr/phishing-triage-agent"
accessed: 2026-10-19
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

# Microsoft Security Copilot Phishing Triage Agent in Microsoft Defender

**Provenance.** Original technical guide; full cached article read, displayed update July 2, 2026. The page identifies the broader Security Alert Triage Agent as an extension in preview.

**Who is behind it.** Microsoft documents and promotes its own LLM-based phishing agent. Trust and productivity assurances are vendor assessments.

## Facts

- Permissions include "Alerts (manage)" and reading email content associated with alerts; a connected user identity passes its permissions to the agent (Assign identity/permissions). As read October 19, 2026; original specification. ^f1
- User-reported phishing triggers autonomous classification. False positives are resolved; for malicious verdicts the incident "remains open and in progress" for an analyst (Agent trigger and flow). This is alert-state authority, not documented endpoint isolation. Original specification as read October 19, 2026. ^f2
- Analysts can "Change classification"; administrators can pause or remove the agent, with removal stopping classification for "new incidents" while retaining prior history (Teach the agent; Remove the agent). Current documented correction/stop scope. Original specification as read October 19, 2026. ^f3

## Views

- Microsoft recommends a dedicated identity with minimal permissions (Assign an identity). ^v1

## Summary

The agent reads evidence, assigns verdicts and closes false alarms without stepwise approval. Humans can revise verdicts and choose whether correction teaches future decisions. Removal deletes learned feedback; neither removal nor pausing is described as undoing earlier classifications.

## Methods and limits

Product documentation, not an outage or independent safety evaluation. No cancellation-time bound or bulk reversal procedure stated.
