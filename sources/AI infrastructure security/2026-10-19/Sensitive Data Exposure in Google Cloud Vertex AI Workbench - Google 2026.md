---
type: source
kind: webpage
title: "Sensitive Data Exposure in Google Cloud Vertex AI Workbench"
author: ["Google Cloud"]
issued: 2026-02-26
publisher: "CVE Program (GoogleCloud CNA)"
link: "https://www.cve.org/CVERecord?id=CVE-2026-2244"
report-number: "CVE-2026-2244"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["GPU container and managed-AI isolation failures"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Sensitive Data Exposure in Google Cloud Vertex AI Workbench

**Provenance.** Read the complete CVE JSON from [the CVE Services API](https://cveawg.mitre.org/api/cve/CVE-2026-2244), including the GoogleCloud CNA and separately labeled CISA ADP record, and the February 20 entry in [Google's Workbench release notes](https://docs.cloud.google.com/vertex-ai/docs/workbench/release-notes#February_20_2026). The latter now redirects to Gemini Enterprise Agent Platform notebooks. Publication date is the CVE record's datePublished; no DOI/arXiv identifier applies.

**Who is behind it.** Affected cloud provider Google authored the CNA description and version boundary; the CVE Program distributes the record. CISA's appended assessment is a different publisher and dated observation. This is provider confirmation, not an independent impact audit.

## Facts

- Google says the flaw permits exfiltration of "valid Google Cloud access tokens of other users" (CNA descriptions[0]). Original affected-provider statement, published February 26, 2026, confirming a startup-script exposure rather than reporting weight theft. ^f1
- Google's affected interval is stated as "7/21/2025 to 01/30/2026" (same description). Its machine-readable affected range starts July 21, 2025 and ends before January 30, 2026. Original provider exposure-boundary claim as of February 26; not an observed attacker dwell interval. ^f2
- Patch boundary: "All instances after January 30th, 2026 have been patched to protect from this vulnerability." (same description). Original Google claim as of February 26; this supplies an earlier boundary than Tenable's February 17 fix-confirmation email. The wording does not give a rollout hour or image identifier. ^f3
- Required customer response: "No user action is required for this." (same description). Original provider instruction as of February 26, 2026. ^f4
- Google's release notes separately state "Fixed a vulnerability in Vertex AI Workbench for users utilizing" followed by "managed credentials." (February 20, 2026, v2 / Fixed). Original release-note announcement, not proof the rollout began February 20. ^f5
- Google's CVSS v4 score is 8.4 and userInteraction is ACTIVE (CNA metrics[0].cvssV4_0). Literal field values "baseScore":8.4 and "userInteraction":"ACTIVE" are in the JSON. Original provider severity metadata as of February 26, 2026; user interaction is consistent with Tenable's notebook-opening prerequisite. ^f6

## Views

- CISA's appended ADP assessment labels Exploitation as "none" (adp[0], SSVC options, timestamp February 26, 2026). This is CISA's dated assessment, not Google's statement and not a guarantee of no exploitation through October 2026. ^v1

## Summary

The Google-authored CNA confirms cross-user access-token exposure in Workbench and says all instances after January 30, 2026 were patched without user action. It identifies a July 21, 2025 start for the affected product-date range and assigns a High CVSS v4 score requiring active user interaction. The record links to a February 20 release-note entry that acknowledges the managed-credentials fix in general terms.

Together with [[Vertex AI Workbench cross-tenant credential theft - Tenable 2026]], these records distinguish four clocks: the researcher's November 23 report, Google's January 30 patch boundary, the February 17 private fix confirmation reported by Tenable, and public notices on February 20, 25 and 26. The provider record says tokens can be exposed; it does not enumerate compromised customers, copied models or a malicious campaign. The appended CISA exploitation assessment must remain tied to its February 26 timestamp.

## Key numbers

- Affected date range July 21, 2025 to before January 30, 2026; CVSS v4 8.4 with active user interaction (CNA affected, descriptions and metrics).

## Methods and limits

Original provider/CNA metadata and public release note, not a forensic report. The machine-readable end is exclusive; the description's phrase after January 30 is retained rather than expanded into an exact rollout timestamp.
