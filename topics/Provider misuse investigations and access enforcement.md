---
type: topic
title: "Provider misuse investigations and access enforcement"
areas: ["AI infrastructure security"]
updated: 2026-10-17
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Provider misuse investigations and access enforcement

**Scope.** Developer investigation methods, external leads, account/network bans, attempted return and independent observations of downstream content. [[AI-assisted cyber misuse incidents]] covers misuse mechanisms; [[Detection to verified stop in AI agent incidents]] covers verified response endpoints.

**Read this first.** This note organizes the linked library readings; it does not repeat their primary-source checks. Measurements, proposals, provider claims and legal instruments retain the dates and limits stated in those readings.

## Overview

- **External initial lead.** OpenAI says a WhatsApp lead initiated its Cambodia-linked scam investigation and it banned the network. The external discovery route is documented without a precise account total or tested exclusion of regained access. [Disrupting a Cambodia-based criminal scam operation (July 2026) f1](../sources/AI%20infrastructure%20security/2026-10-17/Disrupting%20a%20Cambodia-based%20criminal%20scam%20operation%20(July%202026).md).
- **Partner-assisted discovery.** OpenAI says Meta supplied the No Bell lead and one ChatGPT account was banned. This separates external discovery and enforcement from unverified local-model claims or durable termination of the wider operation. [Disrupting malicious uses of AI - February 2026 f1](../sources/AI%20infrastructure%20security/2026-10-17/Disrupting%20malicious%20uses%20of%20AI%20-%20February%202026.md).
- **Attempted return.** OpenAI says High Five repeatedly tried to regain access after bans, assessed through technical and behavioural indicators. The report provides qualified recurrence evidence without attempt dates, exact counts or persistence duration. [Disrupting malicious uses of AI - June 2025 f1](../sources/AI%20infrastructure%20security/2026-10-17/Disrupting%20malicious%20uses%20of%20AI%20-%20June%202025.md).
- **Independent content observation.** VIGINUM, FCDO and EEAS observe sharply reduced AI-image use after provider disclosures and suggest account suspension as the cause. Their longitudinal content evidence does not verify loss of every alternative model-access route. [African Initiative - From Public Diplomacy to Covert Influence Oper f3](../sources/AI%20infrastructure%20security/2026-10-17/African%20Initiative%20-%20From%20Public%20Diplomacy%20to%20Covert%20Influence%20Operations.md).

## Facts

### Detection methods and external leads

- Anthropic describes Clio, summarization, classifiers and investigation seeking harms missed by scaled detection. The report records developer investigation methods without case-level classifier performance, removal latency or verified downstream cessation. [Detecting and countering malicious uses of Claude - March 2025 f1](../sources/AI%20infrastructure%20security/2026-10-17/Detecting%20and%20countering%20malicious%20uses%20of%20Claude%20-%20March%202025.md).
- OpenAI says a WhatsApp lead initiated its Cambodia-linked scam investigation and it banned the network. The external discovery route is documented without a precise account total or tested exclusion of regained access. [Disrupting a Cambodia-based criminal scam operation (July 2026) f1](../sources/AI%20infrastructure%20security/2026-10-17/Disrupting%20a%20Cambodia-based%20criminal%20scam%20operation%20(July%202026).md).
- OpenAI says Meta supplied the No Bell lead and one ChatGPT account was banned. This separates external discovery and enforcement from unverified local-model claims or durable termination of the wider operation. [Disrupting malicious uses of AI - February 2026 f1](../sources/AI%20infrastructure%20security/2026-10-17/Disrupting%20malicious%20uses%20of%20AI%20-%20February%202026.md).
- OpenAI reports terminating accounts associated with five state-linked groups after Microsoft collaboration. Five counts groups rather than accounts; partner-assisted enforcement does not establish cessation of the actors' wider operations. [Disrupting malicious uses of AI by state-affiliated threat actors f2](../sources/AI%20infrastructure%20security/2026-10-17/Disrupting%20malicious%20uses%20of%20AI%20by%20state-affiliated%20threat%20actors.md).
- OpenAI attributes DPRK-associated discovery to an industry-partner tip and task-scam discovery to Meta. The external initial leads do not supply exact ban counts/dates or durable post-ban exclusion. [Disrupting malicious uses of our models - February 2025 update f1](../sources/AI%20infrastructure%20security/2026-10-17/Disrupting%20malicious%20uses%20of%20our%20models%20-%20February%202025%20update.md).

- The December 2025 Google transparency assessment scored disclosure of an acceptable-use enforcement process positively but Gemini enforcement-frequency disclosure negatively; its reproduced classifier, logging and employee-review workflow is a company description, rather than independent evidence of named-case detection or bans. [Foundation Model Transparency Index 2025 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/Google%20Transparency%20Report%20-%20FMTI%20December%202025.md).
- GTIG's May 2026 tracker describes attempted premium-account cycling and a relay aggregating accounts across Gemini, Claude and OpenAI; its broader-network enforcement discussion supplies an access mechanism, without quantified evasion success, ban totals or a dated migration sequence. [Google Threat Intelligence Group 2026 f2, f3, f4](../sources/AI%20infrastructure%20security/2026-10-17/GTIG%20AI%20Threat%20Tracker%20-%20Vulnerability%20Exploitation%20and%20Initial%20Access%20(May%202026).md).
- Anthropic's LLM ATT&CK Navigator analyses a selected subset of 832 investigated and banned accounts discovered through automated safeguards and threat-intelligence investigations; its scores measure coded activity rather than predict successful attacks or verified downstream harm. [Guru 2026 f1, f2, f4](../sources/AI%20infrastructure%20security/2026-10-17/Mapping%20AI-enabled%20cyber%20threats%20-%20LLM%20ATT%26CK%20Navigator%20(June%202026).md).
- OpenAI's February 2026 account reports DeepSeek-associated access through obfuscated routers and unauthorized reseller networks, with heuristics, machine learning, manual review and account bans; it provides no network or traffic denominator, ban total, cutoff latency or verified post-action access-loss measure. [OpenAI 2026 f1, f2, f3, f4](../sources/AI%20infrastructure%20security/2026-10-17/OpenAI%20House%20China%20Committee%20update%20-%20Routers%20and%20reseller%20circumvention%20(2026).md).

### Enforcement endpoints and recurrence

- OpenAI reports disabling an intermediary's API access in its Doppelganger investigation. This is a specific provider endpoint, without an exact action date, detection-to-ban interval or later test excluding replacement access. [AI and Covert Influence Operations - Latest Trends (May 2024) f3](../sources/AI%20infrastructure%20security/2026-10-17/AI%20and%20Covert%20Influence%20Operations%20-%20Latest%20Trends%20(May%202024).md).
- OpenAI reports recently banning a ChatGPT-account cluster supporting Russian influence. Its August 2026 disclosure omits account totals and intervention date; website registration does not date first model use. [Disrupting a new covert influence campaign from Russia (August 2026 f1](../sources/AI%20infrastructure%20security/2026-10-17/Disrupting%20a%20new%20covert%20influence%20campaign%20from%20Russia%20(August%202026).md).
- OpenAI reports banning Dark Clark and Bogus Bylines in October 2026. Two counts operations, not accounts; article-publication endpoints do not establish continuous model use or time to detection. [Disrupting AI-enabled false front operations (October 2026) f1](../sources/AI%20infrastructure%20security/2026-10-17/Disrupting%20AI-enabled%20false%20front%20operations%20(October%202026).md).
- OpenAI says High Five repeatedly tried to regain access after bans, assessed through technical and behavioural indicators. The report provides qualified recurrence evidence without attempt dates, exact counts or persistence duration. [Disrupting malicious uses of AI - June 2025 f1](../sources/AI%20infrastructure%20security/2026-10-17/Disrupting%20malicious%20uses%20of%20AI%20-%20June%202025.md).
- OpenAI assesses Stop News as continuing an operation disrupted in October 2024. Cross-report recurrence lacks established operator continuity, exact accounts, repeated-ban timestamps or verified migration to another provider. [Disrupting malicious uses of AI - October 2025 f1](../sources/AI%20infrastructure%20security/2026-10-17/Disrupting%20malicious%20uses%20of%20AI%20-%20October%202025.md).

- GTIG's November 2025 tracker reports disabling one UNC1069 account and additional disruption following exposed operational details; the disclosed discovery dates and prompt-derived leakage supply neither a measured ban interval nor proof the underlying actors stopped. [Google Threat Intelligence Group 2025 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/GTIG%20AI%20Threat%20Tracker%20-%20Advances%20in%20Threat%20Actor%20Usage%20of%20AI%20Tools.md).
- GTIG's February 2026 tracker reports disabling all identified Xanthorox accounts and AI Studio projects and recognizing a large distillation campaign in real time; neither claim discloses a suspension interval, complete operator-stop test or demonstrated post-ban provider migration. [Google Threat Intelligence Group 2026 f2, f3, f4](../sources/AI%20infrastructure%20security/2026-10-17/GTIG%20AI%20Threat%20Tracker%20-%20Distillation%20and%20Continued%20Adversarial%20Integration%20(2026).md).
- GTIG's September 2026 tracker describes account cycling, hijacked registrations and local open-weight inference on compromised infrastructure; these observed access mechanisms extend beyond one account suspension, without proving that a particular ban caused migration or measuring post-ban return. [Google Threat Intelligence Group 2026 f1, f2, f3, f5](../sources/AI%20infrastructure%20security/2026-10-17/GTIG%20AI%20Threat%20Tracker%20-%20From%20Prompting%20to%20Autonomy%20(September%202026).md).
- Microsoft describes new stolen credentials appearing after investigators revoked an initial stolen key in an image-abuse network; this demonstrates recurrence after one revocation, without counting new customer accounts or proving access survived every later credential replacement. [Microsoft 2025 f1, f2](../sources/AI%20infrastructure%20security/2026-10-17/How%20Microsoft%20is%20taking%20down%20AI%20hackers%20(May%202025).md).
- Qian describes modular suppliers, relays and resellers offering discounted nominal Claude credits and qualitatively rapid replacement; the reporting does not verify equivalent model service, a ban-to-return distribution or systematic harvesting and resale of user logs. [Qian 2026 f1, f2, v1](../sources/AI%20infrastructure%20security/2026-10-17/How%20to%20Buy%20Cheap%20Claude%20Tokens%20in%20China%20-%20Transfer%20station%20economy%20(2026).md).
- Ottinger, Schneider and Qian report discounted Claude mirrors, relay offers and visible transaction counters in China; these advertised prices and counters show a resale ecosystem without auditing unique users, equivalent capability or post-suspension continuity. [Ottinger 2025 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/How%20to%20Use%20Banned%20US%20Models%20in%20China%20-%20Taobao%20market%20(2025).md).
- Microsoft investigator Jason Lyons alleges cleanup attempts after notice of a domain intervention and quotes user claims of alternative Claude sources; the declaration supports a substitution hypothesis, without telemetry proving successful migration or complete destruction of the original service. [Lyons 2025 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/Jason%20Lyons%20declaration%20-%20preliminary%20injunction%20and%20Claude%20substitution%20(January%202025).md).
- Microsoft's Azure abuse complaint alleges late-July 2024 discovery and credential invalidation or replacement against activity spanning July–September; the month-level chronology does not supply an exact stop date, verify inference through the final communications date, or demonstrate intervention-caused migration to another provider. [Microsoft Corporation 2024 f1, f2, f3, f4](../sources/AI%20infrastructure%20security/2026-10-17/Microsoft%20v%20Azure%20abuse%20network%20-%20original%20complaint%20(December%202024).md).
- OpenAI reports fully disrupting a July 2026 distillation campaign through account, signup, infrastructure and third-party controls, while defining extraction counts as attempts and leaving wider attribution uncertain; the endpoint is a provider operational claim rather than a ban count or proof all alternative access ended. [OpenAI 2026 f1, f2, f3, f4, v1](../sources/AI%20infrastructure%20security/2026-10-17/OpenAI%20coordinated%20distillation%20campaign%20-%20July%202026%20enforcement.md).
- OpenAI reports banning two PRC-linked influence-operation account clusters and observing related X accounts independently suspended; neither observation establishes coordinated intervention or cessation of the underlying organizations. [OpenAI 2026 f1, f3, v1](../sources/AI%20infrastructure%20security/2026-10-17/PRC-linked%20influence%20operations%20are%20targeting%20AI%20debates%20in%20the%20US.md).
- Microsoft reports revoking abusive AI-service access and obtaining an order to seize a website used by the operation; its announcement supplies no precise discovery/revocation timestamps or evidence that the operators ceased activity. [Masada 2025 f1, f2](../sources/AI%20infrastructure%20security/2026-10-17/Taking%20legal%20action%20against%20abusive%20AI-generated%20content%20(Microsoft%20January%202025).md).

### Independent downstream observations

- VIGINUM, FCDO and EEAS observe sharply reduced AI-image use after provider disclosures and suggest account suspension as the cause. Their longitudinal content evidence does not verify loss of every alternative model-access route. [African Initiative - From Public Diplomacy to Covert Influence Oper f3](../sources/AI%20infrastructure%20security/2026-10-17/African%20Initiative%20-%20From%20Public%20Diplomacy%20to%20Covert%20Influence%20Operations.md).

## Views

## Contradictions

## Key numbers

- The February 2024 OpenAI report's five counts state-linked actor groups, rather than accounts. [Disrupting malicious uses of AI by state-affiliated thr f2](../sources/AI%20infrastructure%20security/2026-10-17/Disrupting%20malicious%20uses%20of%20AI%20by%20state-affiliated%20threat%20actors.md).
- No Bell's February 2026 disclosure reports one banned ChatGPT account; it does not count the whole operation's resources. [Disrupting malicious uses of AI - February 2026 f1](../sources/AI%20infrastructure%20security/2026-10-17/Disrupting%20malicious%20uses%20of%20AI%20-%20February%202026.md).

## Open questions

None linked.

## Gaps

Most reports omit exact discovery/ban times, account counts, exposure denominators and independently tested exclusion of replacement access. Provider visibility is limited to its own service.

## Sources

- [African Initiative: From Public Diplomacy to Covert Influence Operations](../sources/AI%20infrastructure%20security/2026-10-17/African%20Initiative%20-%20From%20Public%20Diplomacy%20to%20Covert%20Influence%20Operations.md) · tier 1 · report · 2025
- [AI and Covert Influence Operations: Latest Trends](../sources/AI%20infrastructure%20security/2026-10-17/AI%20and%20Covert%20Influence%20Operations%20-%20Latest%20Trends%20(May%202024).md) · tier 1 · report · 2024
- [Complaint — Microsoft Corporation v. Does 1–10 Operating an Azure Abuse Network](../sources/AI%20infrastructure%20security/2026-10-17/Microsoft%20v%20Azure%20abuse%20network%20-%20original%20complaint%20(December%202024).md) · tier 1 · report · 2024
- [Declaration of Jason Lyons in Support of Microsoft’s Request for Preliminary Injunction](../sources/AI%20infrastructure%20security/2026-10-17/Jason%20Lyons%20declaration%20-%20preliminary%20injunction%20and%20Claude%20substitution%20(January%202025).md) · tier 1 · testimony · 2025
- [Detecting and countering malicious uses of Claude: March 2025](../sources/AI%20infrastructure%20security/2026-10-17/Detecting%20and%20countering%20malicious%20uses%20of%20Claude%20-%20March%202025.md) · tier 1 · report · 2025
- [Disrupting malicious uses of AI: June 2025](../sources/AI%20infrastructure%20security/2026-10-17/Disrupting%20malicious%20uses%20of%20AI%20-%20June%202025.md) · tier 1 · report · 2025
- [Disrupting malicious uses of AI: October 2025](../sources/AI%20infrastructure%20security/2026-10-17/Disrupting%20malicious%20uses%20of%20AI%20-%20October%202025.md) · tier 1 · report · 2025
- [Disrupting malicious uses of our models: an update, February 2025](../sources/AI%20infrastructure%20security/2026-10-17/Disrupting%20malicious%20uses%20of%20our%20models%20-%20February%202025%20update.md) · tier 1 · report · 2025
- [Disrupting malicious uses of our models: an update, February 2026](../sources/AI%20infrastructure%20security/2026-10-17/Disrupting%20malicious%20uses%20of%20AI%20-%20February%202026.md) · tier 1 · report · 2026
- [GTIG AI Threat Tracker: Advances in Threat Actor Usage of AI Tools](../sources/AI%20infrastructure%20security/2026-10-17/GTIG%20AI%20Threat%20Tracker%20-%20Advances%20in%20Threat%20Actor%20Usage%20of%20AI%20Tools.md) · tier 1 · report · 2025
- [GTIG AI Threat Tracker: Adversaries Leverage AI for Vulnerability Exploitation, Augmented Operations, and Initial Access](../sources/AI%20infrastructure%20security/2026-10-17/GTIG%20AI%20Threat%20Tracker%20-%20Vulnerability%20Exploitation%20and%20Initial%20Access%20(May%202026).md) · tier 1 · report · 2026
- [GTIG AI Threat Tracker: Distillation, Experimentation, and (Continued) Integration of AI for Adversarial Use](../sources/AI%20infrastructure%20security/2026-10-17/GTIG%20AI%20Threat%20Tracker%20-%20Distillation%20and%20Continued%20Adversarial%20Integration%20(2026).md) · tier 1 · report · 2026
- [GTIG AI Threat Tracker: From Prompting to Autonomy – The Evolution of Adversarial AI](../sources/AI%20infrastructure%20security/2026-10-17/GTIG%20AI%20Threat%20Tracker%20-%20From%20Prompting%20to%20Autonomy%20(September%202026).md) · tier 1 · report · 2026
- [Mapping AI-enabled cyber threats: Insights from the LLM ATT&CK Navigator](../sources/AI%20infrastructure%20security/2026-10-17/Mapping%20AI-enabled%20cyber%20threats%20-%20LLM%20ATT%26CK%20Navigator%20(June%202026).md) · tier 1 · report · 2026
- [PRC-linked influence operations are targeting AI debates in the US](../sources/AI%20infrastructure%20security/2026-10-17/PRC-linked%20influence%20operations%20are%20targeting%20AI%20debates%20in%20the%20US.md) · tier 1 · report · 2026
- [Disrupting a coordinated model-distillation campaign](../sources/AI%20infrastructure%20security/2026-10-17/OpenAI%20coordinated%20distillation%20campaign%20-%20July%202026%20enforcement.md) · tier 2 · post · 2026
- [Disrupting malicious uses of AI by state-affiliated threat actors](../sources/AI%20infrastructure%20security/2026-10-17/Disrupting%20malicious%20uses%20of%20AI%20by%20state-affiliated%20threat%20actors.md) · tier 2 · report · 2024
- [Google Transparency Report](../sources/AI%20infrastructure%20security/2026-10-17/Google%20Transparency%20Report%20-%20FMTI%20December%202025.md) · tier 2 · webpage · 2025
- [How Microsoft is taking down AI hackers who create harmful images of celebrities and others](../sources/AI%20infrastructure%20security/2026-10-17/How%20Microsoft%20is%20taking%20down%20AI%20hackers%20(May%202025).md) · tier 2 · article · 2025
- [How to Buy Cheap Claude Tokens in China](../sources/AI%20infrastructure%20security/2026-10-17/How%20to%20Buy%20Cheap%20Claude%20Tokens%20in%20China%20-%20Transfer%20station%20economy%20(2026).md) · tier 2 · article · 2026
- [How to Use Banned US Models in China](../sources/AI%20infrastructure%20security/2026-10-17/How%20to%20Use%20Banned%20US%20Models%20in%20China%20-%20Taobao%20market%20(2025).md) · tier 2 · article · 2025
- [Taking legal action to protect the public from abusive AI-generated content](../sources/AI%20infrastructure%20security/2026-10-17/Taking%20legal%20action%20against%20abusive%20AI-generated%20content%20(Microsoft%20January%202025).md) · tier 2 · post · 2025
- [Updated Stakes for American-Led, Democratic AI](../sources/AI%20infrastructure%20security/2026-10-17/OpenAI%20House%20China%20Committee%20update%20-%20Routers%20and%20reseller%20circumvention%20(2026).md) · tier 2 · report · 2026
- [Disrupting a Cambodia-based criminal scam operation](../sources/AI%20infrastructure%20security/2026-10-17/Disrupting%20a%20Cambodia-based%20criminal%20scam%20operation%20(July%202026).md) · tier 3 · post · 2026
- [Disrupting a new covert influence campaign from Russia](../sources/AI%20infrastructure%20security/2026-10-17/Disrupting%20a%20new%20covert%20influence%20campaign%20from%20Russia%20(August%202026).md) · tier 3 · post · 2026
- [Disrupting AI-enabled “false front” operations](../sources/AI%20infrastructure%20security/2026-10-17/Disrupting%20AI-enabled%20false%20front%20operations%20(October%202026).md) · tier 3 · post · 2026
