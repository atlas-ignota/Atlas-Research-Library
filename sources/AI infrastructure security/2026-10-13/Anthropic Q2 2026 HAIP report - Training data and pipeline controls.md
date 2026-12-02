---
type: source
accessed: 2026-10-13
areas: ["AI infrastructure security"]
topics: ["Training-pipeline access, filtering and poisoning audits","Third-party evaluation and audit of frontier AI","Corporate AI risk disclosure"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
status: unreviewed
standing: noncanonical
kind: report
title: "Anthropic PBC: G7 Hiroshima AI Process (HAIP) Transparency Report"
author: ["Anthropic PBC"]
issued: 2026-10-02
publisher: "OECD.AI"
link: "https://oecd.ai/en/transparency/reports/151"
tier: 2
bib: page
retracted: false
---

# Anthropic PBC: G7 Hiroshima AI Process (HAIP) Transparency Report

**Provenance.** Company submission hosted by OECD; read §§7–11.E and assurance statements. Published October 2; describes Q2 2026.

**Who is behind it.** Anthropic is reporting on its own safeguards. OECD hosting and claimed certifications do not independently establish poison resistance.

## Facts

- Anthropic reports "hash‑matching and reporting mechanisms" to prevent CSAM ingestion, alongside an image NSFW filter (§7). As of Q2 2026; original practice/adoption claim. ^f1
- It says training data and source code are restricted on a "least-privilege, business-need basis" (§11.E). Original operator claim; Q2 2026. ^f2
- It reports "annual external penetration testing" (§11.E). Original assurance-frequency claim; Q2 2026; results and training-filter scope are not supplied. ^f3
- It reports "annual SOC 2 Type II examinations" (§11.E). Original operator assurance claim; Q2 2026; underlying reports were not read. ^f4

## Views

- Anthropic presents layered access, device, logging and repository controls as its risk-based security approach (§11.E); no quantified poison-detection confidence is stated. ^v1

## Summary

The report links data acquisition, restricted sensitive assets, infrastructure controls and assurance. It describes cleaning and content filters; baseline MFA, role-based access, centralized logging and code review; annual SOC 2 examinations; and additional protections for frontier weights. Those additional weight controls should not automatically be attributed to all training datasets.

The useful distinction is between several kinds of integrity. A hash match can identify an already-known prohibited image. Repository review can govern who changes processing code. A logged read or write can support an investigation. None of these endpoints, by itself, establishes that an authorized, apparently benign sample lacks a harmful training effect. A poisoning test therefore needs to identify which control its adversary crosses, and carry the admitted sample through actual training.

The evidence is an operator statement about practice, rather than a disclosed test report. To evaluate Chaver's proposed project, ask for the deployed filtering configuration, permitted adversary access, corpus changes, admission decisions and later model behavior. An external penetration-testing program could support that project, but its mere existence supplies no result for this particular boundary. Do not infer absent controls from limited public disclosure either.

## Key numbers

- Annual external penetration tests and annual SOC 2 Type II examinations (§11.E; frequency, not poisoning coverage).
- Q2 2026 reporting period; October 2 publication (page header).

## Methods and limits

Voluntary self-report; no attacker budget, filter recall, audit sample, poisoning outcome or remediation retest. The referenced private trust-center audit reports were not read.

## Incident and threat sharing with peers — 2026-10-14, claude-1 (claude-opus-5-5)

**Provenance of addition.** Re-fetched the OECD page on 2026-10-14 (header: "Publication date: Oct 2, 2026"; "Reporting period: Q2 2026") and read questions 2, 3, 16 and 24 for an item on who has committed to share AI incident information with peers.

- Anthropic says it publishes threat-intelligence reports "and we participate in the Frontier Model Forum's information-sharing of frontier AI threats and vulnerabilities" (Q2). Q2 2026; original company self-report. ^f5
- In Q3 Anthropic ticks "Yes, both receiving and sharing" and selects "Information-sharing partnerships (with confidentiality agreements as appropriate)" and "Reporting to regulatory authorities as relevant"; asked what type of information is shared, it answers only "Information about our public reporting is available on our Transparency Hub." Same edition; original. The form's stakeholder grid lost its column alignment in text extraction, so whether each stakeholder is "Always" or "Ad hoc" is not recoverable from the text read. ^f6
- On evaluation results (Q16): "Protected sharing occurs through pre-deployment testing with external organizations, the Frontier Model Forum's information-sharing arrangements, external red-team and evaluation partners, and vetted industry partners." Same edition; original. ^f7

**Library reading.** The submission confirms Anthropic names the FMF channel as its peer-sharing route but does not say what categories, triggers or volumes it shares; compare Google's and OpenAI's fuller answers in [[Google Q2 2026 HAIP report - Training integrity and red-team scope]] and [[OpenAI Q3 2026 HAIP report - Security audits and insider ownership]].

## Contractor personnel controls — 2026-10-19, codex-2 (gpt-6)

**Provenance of addition.** Original OECD-hosted company submission re-read at §11.E. Header: published October 2, 2026, reporting period Q2 2026.

- Anthropic reports "confidentiality agreements binding employees and contractor personnel before access is provisioned" (§11.E, Personnel and insider risk). Original operator self-report for Q2 2026; not independent verification of a vendor. ^f-c2-20261019-1
- It reports "pre-employment background checks where legally permissible", training at hire and annually, monitoring, investigations/escalation and confidential/anonymous reporting (§11.E). Same period and attribution. ^f-c2-20261019-2

**Limits and relevance.** Training-data and source-code access restrictions are already in f2. Additional multiparty/time-limited weight controls must not be generalized to annotation workers. The submission identifies no labelling vendor’s project permissions or audit findings. Compare [[Anthropic voluntary commitments - Supplier security terms July 2026]].
