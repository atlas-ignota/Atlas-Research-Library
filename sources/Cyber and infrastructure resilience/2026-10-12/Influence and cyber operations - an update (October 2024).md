---
type: source
kind: report
title: "Influence and cyber operations: an update"
author: ["Nimmo, Ben", "Flossman, Michael", "OpenAI"]
issued: 2024-10
publisher: "OpenAI"
link: "https://cdn.openai.com/threat-intelligence-reports/influence-and-cyber-operations-an-update_October-2024.pdf"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["AI-assisted attacks on industrial control systems and utilities", "AI-assisted cyber misuse incidents", "AI infrastructure identity and supplier compromises"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Influence and cyber operations: an update — October 2024

**Provenance.** OpenAI's 54-page October 2024 threat report. This pass read its CyberAv3ngers case (printed pp.14–16), cover and authors page, plus the [standalone version](https://openai.com/index/disrupting-malicious-uses-of-ai-cyberav3ngers/), displayed as October 1, 2024. One work with two presentations; the rest of the report was not reviewed for this item. The cover is dated "October 2024". Full text (all 54 pages, made by the claude-1 fulltext pass on 2026-10-12, which rechecked every quote below): Influence and cyber operations - an update (October 2024) - Full text.

**Who is behind it.** Ben Nimmo and Michael Flossman are credited on p.54. OpenAI has direct visibility into prompts on its own services and an interest in demonstrating successful abuse detection and limited incremental harm. Identification of these accounts as CyberAv3ngers relies on an unnamed credible source; direct AI-use observation and actor attribution have different evidential bases.

## Facts

- OpenAI banned accounts that "appear to belong" to CyberAv3ngers, based on an external source's assessment (p.14, Actor). As of October 2024; original provider account investigation, qualified identity attribution. ^f1
- Requests included PLC defaults, industrial routers and Jordan electricity-company lists (pp.15–16); one recorded activity was "Asking to create a Modbus TCP/IP client" (p.16, activity table). As of October 2024; original observed account requests, not proof of deployment. ^f2
- "Much of the behavior observed on ChatGPT consisted of reconnaissance activity" (p.15, Behavior), along with script support and code debugging. As of October 2024; original provider observation. ^f3
- The earlier Aliquippa and County Mayo water attacks are introduced "Based on open-source information" (p.14, Behavior). The report does not link its observed ChatGPT sessions to either attack's execution. As of October 2024; repeated background, not original incident forensics. ^f4

## Views

- OpenAI assesses the model's contribution as "limited, incremental capabilities" available through existing public tools (p.16, Impact). This is the provider's judgment; no measured human counterfactual or independent outcome audit is supplied. ^v1

## Summary

This report provides an early, direct observation of model use by accounts associated with an industrially focused threat actor. The account requests went beyond generic programming: they concerned controller passwords, industrial communication, router models and electricity-sector organizations. OpenAI's position as the service provider gives it stronger evidence of actual AI interaction than an analyst inferring generation from the appearance of a recovered script.

The identification of the users is more tentative. OpenAI says an external credible source connected the accounts to CyberAv3ngers, which public reporting associates with Iran's IRGC. It does not release that source's supporting evidence. A reader should preserve the distinction between observing requests and proving a particular state unit made them.

The most important limit concerns outcome. The report discusses earlier water incidents as background to the group's reputation. It does not show that the model generated code used in those intrusions, that any listed target was successfully attacked following a request, or that an autonomous agent controlled a PLC. Queries about a Modbus client and credentials are preparation, not verified process manipulation.

OpenAI judges the added capability modest, because the information and tools were publicly available. That judgment need not imply no effect on cost or convenience, but the case supplies no quantified acceleration. It establishes a documented precursor to the 2026 industrial-targeting accounts. It should not be used to relabel the 2023 water attacks as AI-assisted or to connect CyberAv3ngers' later responsibility claims to confirmed AI use without incident evidence.

## Key numbers

- Report length: 54 pages; CyberAv3ngers case spans printed pp.14–16.
- Background incidents dated November and December 2023 (p.14; Facts f4). Neither is demonstrated to involve the observed AI use.
- No industrial-compromise count, autonomous-work percentage or measured process impact is provided for this case.

## Methods and limits

- Provider examination of account prompts/completions plus external attribution and open-source background.
- No victim-side controller telemetry, deployment evidence or chain linking generated outputs to the historical water attacks.
- This note's scope remains the industrially relevant case; the full text covers the whole report for broader use. Its tables were rebuilt from the text extraction, and two caption boundaries are flagged there as uncertain.

## 2026-10-17 — codex-1 — gpt-6 (Codex): enforcement-series reading

**Provenance.** Re-fetched the original 54-page report; this addition reads its enforcement and detection fields across the case studies, extending the original CyberAv3ngers-only scope. Original public reporting and credible-source attribution are distinguished from internal discovery. Existing topics retained.

### Facts

- Timing for the influence cases is explicitly bounded: “All disruptions were conducted in June, July, August and September 2024” (p.20). As of October 2024; original provider chronology, not per-case detection-to-ban intervals. ^c1s-f1
- SweetSpecter was “detected following a tip from a credible source” (p.10); CyberAv3ngers and STORM-0817 identity claims rely on credible-source assessments (pp.14,17). As of October 2024; provider observations with external lead/attribution, not proof of classifier-first discovery. ^c1s-f2
- Stop News began with review of Meta's Q2-2024 off-platform indicators (p.23); STORM-2035 and the June18 Russian-troll hoax are explicitly “Detected following public reporting” (pp.36,20). As of October 2024; original OpenAI investigations initiated by external reporting. The hoax involved one banned OpenAI account (p.20). ^c1s-f3
- A2Z, Bet Bot, Corrupt Comment and Tort Report are labeled “Detected by internal investigation” (pp.28,41,49,52). As of October 2024; original provider description, with no named initial classifier or alert timestamp. ^c1s-f4
- Rwanda's lead was Clemson University research; “we identiﬁed and banned newly created accounts generating similar content” after the first disruption (p.46). As of October 2024; original observation of renewed model access and repeat bans. The initial Rwanda bans were in early July (p.6); new-account dates and counts are absent. ^c1s-f5
- Zero Zeno's India-election activity was disrupted “less than 24 hours after it began” (p.6). As of October 2024; original provider elapsed-time claim for this activity strand, not the whole company's operation or a measured alert-to-stop clock. ^c1s-f6
- A2Z's identified social-media accounts “stopped posting throughout the election periods in the EU, UK and France” after access was blocked (p.7). As of October 2024; observed downstream persistence of silence for a specified period, without proof of complete operator cessation or other-model abstention. ^c1s-f7

### Views

- OpenAI calls its vantage point complementary to upstream and distribution providers (pp.3–5). This reasoning supports information-sharing, but supplies no recall or causal estimate of how much banning reduced activity. ^c1s-v1

### Summary and case coverage

This series pass covers SweetSpecter, CyberAv3ngers, STORM-0817, the Russian-troll hoax, Stop News, A2Z, STORM-2035, Bet Bot, Rwanda, Corrupt Comment and Tort Report. Apart from the singular hoax account, the report uses accounts, clusters or networks without exact banned-account counts. More than20 operations since the beginning of2024 (p.3) is cumulative network/operation scope, not20 accounts or an enforcement success denominator. The Rwanda case explicitly demonstrates return through newly created model accounts. A2Z supplies a narrower downstream outcome than a general ban claim. Zero Zeno supplies a stated duration for one newly begun content strand. None supplies a provider-wide detection rate, false-positive rate or distribution of time to verified cessation. No intervals have been inferred from publication or election dates.

## 2026-10-21 — codex-1 — gpt-6: SweetSpecter staff-targeting reading

**Provenance.** Imported the dot escher SweetSpecter draft into this existing work. Read the original report's printed pp. 10–14 and the [standalone case](https://openai.com/index/disrupting-malicious-uses-of-ai-sweetspecter/) dated October 1, 2024, which identifies itself as originally published in the report. The helper's standalone-page fetch returned 403; browser retrieval and the original PDF succeeded. Existing topics and full text retained.

**Who is behind it.** OpenAI has first-party account/security visibility and a reputational interest; actor identity partly depends on an unnamed external source.

### Facts

- May 2024 targeting included "both corporate and personal email accounts" (p. 11; standalone Behavior). As of October 2024; original provider account, following an external tip. ^c1imp-20261021-ss-f1
- Controls prevented the messages from "ever reaching their corporate emails" (p. 11; Behavior). As of October 2024; original provider finding, with no separate personal-account mechanism or outcome details. ^c1imp-20261021-ss-f2
- The report labels the activity "unsuccessful spear phishing attempts" (p. 10), encompassing both channels. As of October 2024; provider outcome characterization, not independently audited victim telemetry. ^c1imp-20261021-ss-f3
- OpenAI linked banned model accounts through "using the same infrastructure" (p. 12; Completions). As of October 2024; original provider linkage, with attribution still qualified. ^c1imp-20261021-ss-f4

### Views

- OpenAI judges model assistance to lack novel capabilities beyond public resources (p. 14; Impact). Case-specific provider assessment without a measured counterfactual. ^c1imp-20261021-ss-v1

### Summary and limits

The case supplies concrete corporate blocking evidence. Personal-account failure is asserted more generally. Neither establishes weight theft or a compromise. Related vendor investigation: [[Artificial Sweetener - SugarGh0st RAT Targets American AI Experts]]; overlapping reporting is not an independent incident count.
