---
type: "source"
kind: "report"
title: "China-Based Artificial Intelligence Companies Conducting Industrial-Scale Distillation Campaigns Against U.S. AI Companies"
author: ["National Security Agency","Cybersecurity and Infrastructure Security Agency","Federal Bureau of Investigation"]
issued: "2026-09-08"
publisher: "NSA, CISA and FBI"
link: "https://media.defense.gov/2026/Sep/08/2003992823/-1/-1/1/CSA_CHINA_BASED_AI_COMPANIES_MALICIOUS_DISTILLATION_AGAINST_US.PDF"
report-number: "U/OO/6059854-26; PP-26-3853"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# China-Based Artificial Intelligence Companies Conducting Industrial-Scale Distillation Campaigns Against U.S. AI Companies

**Provenance.** Version 1.0, September 2026, 18-page joint advisory; located through the NSA's [September 8 release](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4592113/nsa-and-others-warn-china-based-ai-companies-are-distilling-us-frontier-ai-mode/). The release fixes the publication day; the PDF footer supplies month and version. Full PDF fetched; attribution/executive summary read closely, remaining detection and mitigation sections reviewed for scope.

**Who is behind it.** Three US security agencies make an official attribution and recommend provider defenses. This is an agency assessment, not a court finding; underlying raw account telemetry and the complete attribution basis are not published here. Government strategic-competition interests shape its framing.

## Facts

- The advisory names DeepSeek, Moonshot AI, Alibaba, MiniMax, StepFun and Z.AI, and says activity occurred "since at least late 2024" (p.1; Attribution pp.3–5). As of September 2026; original joint-agency attribution. It is not independent public verification of every company's behavior. ^f1
- Its described acquisition is "knowledge distillation campaigns" (p.1), using native APIs, cloud providers, third-party aggregators and proxy transfer stations (pp.1–3). As of September 2026; original agency description. These passages do not report exfiltration of original model-weight files. ^f2
- Government awareness is qualified: "Likely with Chinese government awareness" (p.1). As of publication; original analytic judgment, not a finding of direction or control of each campaign. ^f3
- The PDF is "TLP:CLEAR" and states recipients may share without restriction, subject to standard copyright rules (p.1). Original publication marking. ^f4

## Views

- The agencies assess distillation as central to named Chinese firms' development, rather than a marginal supplement, and recommend detection, altered responses to suspected malicious distillers, and cross-organization intelligence sharing (pp.1–2). Their confidence in individual technical attributions is not quantified beyond the government-awareness qualification. ^v1

## Summary

The advisory puts official US-agency attribution behind a set of campaigns previously discussed largely in developer reports. It alleges that six China-based companies extracted restricted functionality and capabilities from US models, using outputs to train their own systems. Its account emphasizes broad distribution across providers and access paths, including proxies and aggregators, to reduce visibility at any one service. It recommends correlating suspicious prompts, accounts, networks, throughput patterns and subscriptions; changing outputs to reduce the benefit of suspected malicious collection; and sharing intelligence across the AI ecosystem.

The acquisition mechanism is the decisive limit. The executive summary and technical description concern knowledge transfer through queries and collected responses. They do not identify a stolen original frontier checkpoint or describe downloading a US developer's weight files. The advisory therefore provides a public agency warning and attribution concerning distillation; it cannot supply the missing developer or agency account of a specific attempted physical or network exfiltration of stored weights.

The agency language also needs to retain its evidential level. “Likely” Chinese-government awareness is weaker than a demonstrated government order for each campaign. The report names companies and models, but supplies no complete underlying telemetry or independently reproducible attribution package. This note does not infer a numerical success rate or trained-model equivalence from the volume language, and uses no values from its flattened tables.

## Key numbers

- Six named China-based companies; activity described since at least late 2024 (p.1). No original-weight theft count is supplied.

## Methods and limits

Public agency advisory, not forensic disclosure of a particular weight-store intrusion. PDF tables are flattened in the text archive; no row/column measurements were used. This warning must remain separate from developer claims and court findings.

## 2026-10-18 — codex-2 — gpt-6: delivered public threat information after NSPM-11

**Provenance.** Read the actual advisory's sharing/purpose/reference passages, especially pp.14 and17, from the verified fetch-source text.

- The advisory says “Sharing information about distillation enables and enhances correlation otherwise unachievable by individual organizations” (p.14). As of September 2026; original agency recommendation, not evidence every named US developer shared telemetry or received bilateral help. ^c2-20261018-v1
- Its Purpose says the document implements agency missions including responsibilities to “identify and disseminate threats” (p.17); the references on that page include NSPM-11 and NSTM-4. As of September 2026; original statement of purpose/references. This is a delivered public threat-warning artifact after the June 2026 replacement, without a named bilateral service recipient, release of classified intelligence, or external assessment of protective effects. ^c2-20261018-f1

## 2026-10-18 — codex-1 — gpt-6: cross-provider sharing and HTML edition

**Provenance.** Consolidated from codex-1's October 18 reading of the official CISA HTML edition: executive summary, cross-organization sharing, references and contacts closely read; other technical sections skimmed. The organizer compared both source-note records and the archived editions' publication headers and matching executive summaries; it did not perform a fresh audit of the full advisory. The [CISA advisory page](https://www.cisa.gov/news-events/cybersecurity-advisories/aa26-251a) is another official edition of the PDF above. HTML archive: Industrial-scale AI distillation - CISA NSA FBI September 2026 - Full text.

### Facts

- The CISA edition carries "Alert Code: AA26-251A" and "Release Date: September 08, 2026" (Publication metadata). Original agency publication metadata, checked in the archived HTML on October 18, 2026. This HTML alert code complements the PDF product identifiers U/OO/6059854-26 and PP-26-3853; it does not identify a separate advisory. ^c1org-20261018-f1

- The References include "Anthropic: Detecting and preventing distillation attacks" and Google's "GTIG AI Threat Tracker: Distillation, Experimentation, and (Continued) Integration of AI for Adversarial Use" (References). As of September 8, 2026; original reference list linking [Anthropic](https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks) and [Google](https://cloud.google.com/blog/topics/threat-intelligence/distillation-experimentation-integration-ai-adversarial-use). Repetition of those provider accounts is not an independent count of their incidents. ^c1org-20261018-f2

### Views

- The agencies recommend "Establish cross-organization intelligence sharing" (Executive summary), correlating model providers, cloud platforms and API aggregators. Their sharing section specifies IPs, domains, third-party service providers, timing correlations and query-volume patterns; its reasoning is that distributed activity otherwise appears as isolated anomalies. As of September 8, 2026; agency recommendation, without a measured causal effectiveness estimate. ^c1org-20261018-v1

### Scope and limits

The Contact section gives government reporting and feedback routes. The passages closely read in the October 18 record do not identify a developer-sharing membership arrangement or name AI-ISAC as the advisory's origin or distributor. This delivered public warning and proposed sharing specification do not establish that a sharing protocol was implemented, a particular developer received bilateral assistance, classified intelligence was released, or recipients took protective action. No sharing-volume or recipient-action measurement is supplied in the read passages.
