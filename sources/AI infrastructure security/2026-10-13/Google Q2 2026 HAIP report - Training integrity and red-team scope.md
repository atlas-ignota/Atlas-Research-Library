---
type: source
accessed: 2026-10-13
areas: ["AI infrastructure security"]
topics: ["Training-pipeline access, filtering and poisoning audits"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
status: unreviewed
standing: noncanonical
kind: report
title: "Google: G7 Hiroshima AI Process (HAIP) Transparency Report"
author: ["Google"]
issued: 2026-10-02
publisher: "OECD.AI"
link: "https://oecd.ai/en/transparency/reports/138"
tier: 2
bib: page
retracted: false
---

# Google: G7 Hiroshima AI Process (HAIP) Transparency Report

**Provenance.** Google submission hosted by OECD; read data-security, testing, access and scope caveats, especially §§8, 9.A and 11.

**Who is behind it.** Developer self-report, covering a diverse product portfolio. Google says measures are context-dependent; OECD does not supply a filter evaluation.

## Facts

- Google reports poisoning defenses including "data sanitization" and "access controls" (§8, Technical Description). As of Q2 2026; original implementation claim. ^f1
- It lists "SLSA and Sigstore" as supply-chain integrity tools (§11.B). Original company claim; Q2 2026; no artifact-coverage inventory. ^f2
- The report cautions practices "may not apply uniformly to all products or deployment environments" (scope caveat after §10). Original qualification; Q2 2026. ^f3
- Google claims "24/7/365" monitoring of protected infrastructure (§11.E). Original operator claim; Q2 2026; no poisoning-detection performance accompanies the frequency. ^f4

## Views

- Google describes layered isolation, red teams and security oversight as its lifecycle strategy (§§8,11.E); no confidence bound for training-poison detection is given. ^v1

## Summary

Google connects training within its infrastructure to role and need-to-know restrictions, encrypted assets, access logs, sanitization and AI-specific red teaming. It also distinguishes training-data lineage from output-content provenance such as SynthID/C2PA (§9.A). The submission contains concrete control categories, but little operational detail about filters or their failure rates.

There are at least three separate questions: whether someone can alter an input or processing component without authorization, whether the approved processing recipe actually ran, and whether the resulting approved data causes hidden behavior. A supply-chain signature can bear on the first two questions without resolving the third. Watermarking an output is another endpoint again.

The scope caveat matters when choosing a test target: the report's organization-wide list cannot be treated as a guarantee for every Gemini training stage or dataset. A useful engagement would select a particular corpus, preprocessing revision, service identity and training stage, and record both control enforcement and the resulting model effects. Publicly naming a security-focused AI red team establishes organizational ownership, but it does not establish that the team has tested this exact pipeline. Conversely, disclosure limits do not show that such testing never occurred.

## Key numbers

- Q2 2026 reporting period; October 2 publication (header).
- Continuous 24/7/365 monitoring is claimed for protected infrastructure (§11.E); it is not a poison-classification metric.

## Methods and limits

Self-reported practices; no public poison-admission denominator, independent training-data audit findings or post-remediation filter test. Model-level external safety testing is not automatically pipeline testing.

## Incident and threat sharing with peers and governments — 2026-10-14, claude-1 (claude-opus-5-5)

**Provenance of addition.** Re-fetched the OECD page on 2026-10-14 (header: "Publication date: Oct 2, 2026"; "Reporting period: Q2 2026") and read Q3 and the collaboration answers for an item on who has committed to share AI incident information with peers.

- Google ticks "Yes, both receiving and sharing" and selects public sharing, "Information-sharing partnerships (with confidentiality agreements as appropriate)" and regulatory reporting (Q3). Q2 2026; original company self-report. ^f5
- Its government-sharing trigger is capability-based: "If we assess that a model has reached a CCL that poses an unmitigated and material risk to overall public safety, we aim to share relevant information with appropriate government authorities", covering model information, evaluation results and mitigation plans (Q3). Peer sharing is discretionary: "We may also consider disclosing information to other external organizations to promote shared learning". Same edition; original; "aim to" and "may" are not duties. ^f6
- Google says "we signed a first-of-its-kind agreement with fellow members of the FMF—designed to facilitate information-sharing about threats, vulnerabilities, and capability advances unique to frontier AI" (Cross-Sector Partnerships and Collaborations). Same edition; original; repeats FMF's March 2025 announcement. ^f7

**Library reading.** Google's only stated government-notification trigger is reaching a Critical Capability Level with unmitigated material risk, which is a capability threshold, not an incident threshold. No clock, recipient or count is given.

