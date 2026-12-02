---
type: "source"
kind: "webpage"
title: "CA/Camerfirma Issues"
author: ["Mozilla"]
publisher: "MozillaWiki"
link: "https://wiki.mozilla.org/CA/Camerfirma_Issues"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Certificate transparency, CA failures and trust enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# CA/Camerfirma Issues

**Provenance.** Mozilla's consolidated issue dossier, found through the distrust discussion. Stable edition: [oldid 1239772](https://wiki.mozilla.org/index.php?title=CA/Camerfirma_Issues&oldid=1239772). No publication date shown. Read the issue narrative, especially J, N, V, DD, JJ and LL. Underlying linked incidents were not all independently reopened.

**Who is behind it.** The root-store operator builds the case for reviewing trust; CA explanations are relayed and challenged. The opening calls these confirmed or suspected issues, not a homogeneous incident dataset. Mozilla has institutional authority over trust; Camerfirma has commercial reasons to favor remediation over exclusion.

## Facts

- Outsider CT research exposed roughly 15 problematic certificates in 2017: "security researchers examined Certificate Transparency databases" (Issue J). Camerfirma initially failed to respond; Mozilla filed the incident, after which revocation followed. Mozilla repeats the researchers' reports. ^f1
- Self-discovery followed a different path: Camerfirma's crt.sh checks found misissuance "in February and April 2018, which they did not report until June 2019" (Issue DD). This is CA discovery followed by late public reporting, according to Mozilla. ^f2
- The WebTrust-to-ETSI transition left "2018-04-14 to 2018-05-08, a 25-day period" without continuous audit coverage (Issue JJ). Mozilla reports a change from AUREN to AENOR; the source's day count is inclusive. ^f3
- The ETSI auditor detected major nonconformities and withheld certification: "Camerfirma first became aware of these non-conformities based on the auditor's investigation, as shared 2018-03-23" (Issue JJ). This is successful audit detection; it does not establish an auditor miss. ^f4
- Mozilla records an incomplete technical fix: promised 2019-10-25, "not actually completed until 2019-11-18" (Issue LL). The issue recurred in 2020 after profiles were overlooked and the lint check was not updated. Mozilla's synthesis of incident exchanges. ^f5

## Views

- Camerfirma explained earlier failures by relying on auditors to detect noncompliance (Issue N). Mozilla regarded those incidents as evidence of systemic problems and later noted continuing heavy reliance on audits despite prior warnings (Issue DD). Distinct CA explanation and root-programme assessment. ^v1
- Camerfirma said the gap arose from differing audit approaches and opted against parallel audits to save expense (Issue JJ). This is the CA's explanation; no independent cost analysis is provided. ^v2

## Summary

This dossier connects publicly visible certificate defects to reporting and organizational failures. CT supported both outside discovery and the CA's own checks. Discovery alone did not guarantee prompt disclosure, timely revocation or complete repair. Several incidents involved subordinate CAs whose controls and reporting Camerfirma was responsible for overseeing.

Audit evidence cuts both ways. The ETSI auditor found major nonconformities; certification was delayed while they were corrected. Camerfirma's transition planning then produced an unresolved gap in period coverage. Other cases concerned missing or mis-scoped audits and insufficient action on already disclosed findings. The history also allows corrective claims to be compared with recurrence: planned linting and revised contracts did not prevent later problems, and a fix announced as complete omitted some certificate profiles. These are documented mechanisms and individual cases, not a measured system-wide false-negative rate.

## Key numbers

- Approximately 15 certificates in the outsider CT episode; not a count of incidents (f1).
- 25-day inclusive audit gap, 2018-04-14–2018-05-08 (f3).
- The table of contents contains 26 issue headings; their units and periods differ, so they must not be reported as 26 uniform incident reports.

## Methods and limits

Retrospective browser dossier, with CA responses embedded. No census of all CA operations or counterfactual effect of reporting. See [[Action on Camerfirma Root CAs]] for the actual decision and [[Camerfirma response to compliance issues - December 2020]] for the CA's own account of controls.
