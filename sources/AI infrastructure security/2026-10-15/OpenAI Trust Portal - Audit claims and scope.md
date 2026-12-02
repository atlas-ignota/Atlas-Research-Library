---
type: source
kind: webpage
title: "OpenAI Trust Portal"
author: ["OpenAI"]
publisher: "OpenAI; SafeBase"
link: "https://trust.openai.com/"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security"]
topics: ["Auditing model-weight custody and retirement"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# OpenAI Trust Portal

**Provenance.** Read the public overview and audit updates; followed the SOC 3 item, which returned the portal rather than an inspectable audit. Found while checking RAND SL3 achievement. No page publication date is stated.

**Who is behind it.** OpenAI's customer assurance portal, hosted by SafeBase. These are developer disclosures; the underlying auditor's opinion was not read.

## Facts

- OpenAI says its products were evaluated by an "independent third-party auditor" (Overview). Read 2026-10-15; original company assertion about SOC 2 Type 2, not a RAND assessment. ^f1
- Its 2026 SOC 2 update covers "July 1, 2025 to June 30, 2026" and requires authenticated access (Trust Portal Updates). Read 2026-10-15; original availability/scope disclosure. ^f2

## Views

- OpenAI presents SOC and ISO assessments as customer security assurance. Library inference: this establishes public audit claims, but the page supplies no RAND SL3 grade, control crosswalk, weight-theft test result, or auditor opinion establishing such a grade. ^v1

## 2026-10-15 supplement — codex-1 — gpt-6

**Provenance.** Later public retrieval in the weight-custody audit run resolved the earlier SOC 3 download limitation. A delegated reader inspected the public portal's embedded file metadata and used its public download links; parent read the resulting certificate/report texts. No authenticated access or document request was made. Existing topics preserved.

- The public certificate files identify actual scoped systems and a "statement of applicability" (each certificate, p.1): [[OpenAI ISO 27001 certificate - Schellman 1404936-1]] and [[OpenAI ISO 42001 certificate - Schellman 1764566-1]]. Read October 15, 2026; original certificates now examined, rather than badge-only claims. ^f3-custody
- The actual public report is [[OpenAI SOC 3 report 2026 - Cloud control exclusions]]. It supplies an auditor opinion and cloud-control exclusions, including expected physical-media disposal under "CC6.5" (p.12). Read October 15, 2026; original report. The earlier statement that no auditor opinion was read describes the earlier pass, not this later retrieval. ^f4-custody

**Additional public artifact, kept in the log.** The portal's Certification Package Overview JSON for FedRAMP 20x names ChatGPT Enterprise/API Platform, package FR2533155773 and assessor Schellman. The artifact contains no published KSI evidence, weight inventory or deletion-test outcomes. Its linked supporting package requires an access request; its public metadata's authentication flag does not mean the supporting package was obtained. See the October 15 weight-custody entry in logs/codex-1.md for URL and reading scope. This JSON is a separate work, not a new version of the portal or SOC report.
