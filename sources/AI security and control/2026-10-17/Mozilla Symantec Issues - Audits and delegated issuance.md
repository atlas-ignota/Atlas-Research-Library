---
type: "source"
kind: "webpage"
title: "CA/Symantec Issues"
author: ["Mozilla"]
publisher: "MozillaWiki"
link: "https://wiki.mozilla.org/CA/Symantec_Issues"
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

# CA/Symantec Issues

**Provenance.** Mozilla's consolidated investigation dossier, found through the 2017 distrust plan. Stable edition: [oldid 1239776](https://wiki.mozilla.org/index.php?title=CA/Symantec_Issues&oldid=1239776). No publication date shown; last-edit date is not treated as issuance. Read issue sections F, Q, T, V and W and their CA responses; some other sections skimmed. The page says Symantec confirmed its accuracy, with transcription errors remaining Mozilla's responsibility.

**Who is behind it.** Mozilla was deciding continued root inclusion. The record mixes Mozilla's assessments and quoted/summarized Symantec defenses, explicitly labelled. Symantec has a commercial interest in retaining trust; Mozilla also acknowledges its own earlier oversight choices. Underlying audit PDFs were not independently reopened for this note.

## Facts

- The 2015 audits explicitly flagged absent/invalid partner audits: "No audit report, or invalid audit report, obtained for 3 of 5 external partner sub-CAs" (Issue F, GeoTrust scope, 2014-12-01–2015-11-30). Mozilla repeats audit findings, also including unauthorized issuance access and unreviewed logs. These were detected problems, not clean opinions. ^f1
- Mozilla acknowledges its response: "Mozilla did not object to these qualifications" when the audit documentation arrived (Issue F, Further Comments). Original institutional admission about the 2015 audits. ^f2
- In contrast, the 2016 audit opinions lacked a relevant qualification: "None of the audits contain any qualification related to the audit status of the GeoRoot or RA program partners" (Issue Q). Mozilla's comparison of audit scope/findings; not a population-wide auditor miss rate. ^f3
- Mozilla describes CrossCert's limited audit scope: "CrossCert had the scope of the audit reduced for cost reasons" (Issue W). Certisur lacked a BR audit, and Certsuperior had used an unlicensed WebTrust auditor before 2016. These are Mozilla's findings, drawing on audits and Symantec's responses. ^f4
- The investigation expanded to "127 confirmed cases" of CrossCert misissuance (Issue T; January 2017 investigation). That is a certificate count, separate from all potentially affected issuance. Original compilation of underlying investigations. ^f5
- Symantec's stated response was to "shut down the RA program entirely" and revalidate CrossCert's 10,000+ certificates; review/revalidation of other RAs' 20,000+ depended on deficient validation (Issue T, Symantec Response). CA account relayed by Mozilla; these larger sets are not confirmed misissuance counts. ^f6

## Views

- Symantec argued WebTrust monitoring should have sufficed and that some defects were missed or fell outside an audit's timing; Mozilla judged its RA monitoring insufficient, citing deficient audit types/scopes and failure to supplement audit review (Issues T/W). This is a dispute over oversight, not an independent estimate of audit sensitivity. ^v1
- Mozilla called shutdown of the RA programme swift and comprehensive, while finding that absence of similar RA failures elsewhere could have been luck (Issue T, Further Comments). ^v2

## Summary

The dossier reveals several distinct assurance breakdowns. Some violations were found in formal audits, and both Symantec and Mozilla already knew about them. Other problems concerned what an audit covered: partners lacked the right audit, used an unlicensed auditor, or omitted some issuing roots from scope. Still others were not reflected as qualifications in the main operator's opinions despite deficient partner assurance. Treating all of these as an auditor giving a clean bill of health obscures the mechanisms.

The 2017 CrossCert investigation connected audit deficiencies to delegated issuance powers. RA-issued certificates were not separately marked, compliance warnings could be overridden, and Symantec did not review the relevant override logs. Its response ended the delegated RA programme and reviewed a much larger certificate population than the confirmed defective set. The record therefore supports concrete organizational change while preserving Mozilla's criticism that prior monitoring relied too heavily on audits. It does not show what fraction of all audited defects auditors missed.

## Key numbers

- Three of five GeoTrust external partner sub-CAs had missing/invalid reports in the 2015 qualifications (f1).
- 127 confirmed CrossCert misissuances; 10,000+ CrossCert certificates and conditionally 20,000+ other-RA certificates in the response populations (f5–f6).

## Methods and limits

Primary browser investigation with links to source records; no independent re-performance of audits. Known qualifications, audit-scope gaps and failure to act are separate categories. A struck-through issue is not a sustained finding. The page's Firefox 63 final schedule was superseded; see [[Delaying Further Symantec TLS Certificate Distrust]].
