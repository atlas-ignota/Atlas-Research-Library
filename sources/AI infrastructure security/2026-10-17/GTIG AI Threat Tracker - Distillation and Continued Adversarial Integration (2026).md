---
type: source
kind: report
title: "GTIG AI Threat Tracker: Distillation, Experimentation, and (Continued) Integration of AI for Adversarial Use"
author: ["Google Threat Intelligence Group"]
issued: 2026-02-12
publisher: "Google Cloud Blog"
link: "https://cloud.google.com/blog/topics/threat-intelligence/distillation-experimentation-integration-ai-adversarial-use"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Provider misuse investigations and access enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# GTIG AI Threat Tracker: Distillation, Experimentation, and (Continued) Integration of AI for Adversarial Use

**Provenance.** Original February 2026 GTIG report, read for its Q4-2025 actors, multi-provider wrappers and mitigation endpoints. Full text: GTIG AI Threat Tracker - Distillation and Continued Adversarial Integration (2026) - Full text.

**Who is behind it.** Google Threat Intelligence Group reports on Google's own platforms, combining threat tracking, private provider data and Mandiant incident-response expertise. It has strong visibility into known actors and a commercial interest in demonstrating useful security products and effective enforcement. No independent audit of its detection or shutdown claims is supplied.

## Facts

- HONESTCUE was observed in September 2025, COINBAIT identified in November 2025 and shared-chat ClickFix observed in early December 2025 (case sections). As of February 2026; original observation/discovery dates, no corresponding account-ban timestamps. Source wording: “first observed in early December 2025” ^f1
- For Xanthorox, Google disabled “all identified accounts and AI Studio projects associated with Xanthorox” (Xanthorox mitigation). As of February 2026; original enforcement scope with no disclosed count or final operator-stop test. ^f2
- A distillation campaign exceeded100,000 prompts; Google says systems recognized it “in real time” (Distillation outcome). As of February 2026; original volume and qualitative detection claim concerning reasoning-trace protection, not a measured suspension interval. ^f3
- ClickFix used shared chats from ChatGPT, Copilot, DeepSeek, Gemini and Grok; Xanthorox relied on commercial-model wrappers (case sections). As of February 2026; original multi-service observations, with no demonstrated post-ban provider switch. Source wording: “including ChatGPT, CoPilot, DeepSeek, Gemini, and Grok” ^f4

## Views

- GTIG expects commercial wrappers and distillation to remain adversarial tools. Its mitigation argument draws on blocking model outputs, advertising and hosting assets as well as account access; these effects should not be combined into a single stop rate. ^v1

## Summary

Seven named actor groupings—UNC6418, Temp.HEX, APT42, UNC2970, APT31, UNC795 and APT41—are accompanied by asset-disabling claims, generally without numbers, exact dates or an explanation of the initiating alert. Xanthorox explicitly identifies both accounts and projects, providing a clearer boundary but no denominator. Repeated use multiple days per week for UNC795 describes frequency, not time to detection.

This report also shows why output protections and account enforcement need separate entries. Real-time recognition of distillation lowered reasoning-trace leakage; it does not establish when an operator's customer access was removed. ClickFix combined multiple providers' shared-chat features and distribution services before any reported action. Collaboration with Ads and Safe Browsing is not itself evidence that a partner first tipped the investigation.

## Key numbers

- More than100,000 distillation prompts; no number of accounts banned in that case (f3).
- All identified Xanthorox accounts/projects is unnumbered identified coverage, not complete actor coverage (f2).

## Methods and limits

Selected platform/threat observations centered on Q4-2025. No detection denominator, false positives, casewise first-use/alert/ban pairs, account-replacement results or verified provider-wide cessation. Named dates retain their source-specific endpoints.
