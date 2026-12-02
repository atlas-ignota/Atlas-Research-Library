---
type: "source"
kind: "webpage"
title: "Action on Camerfirma Root CAs"
author: ["Wilson, Ben","Wilson, Kathleen"]
issued: "2021-02-04"
publisher: "Mozilla dev-security-policy"
link: "https://groups.google.com/g/mozilla.dev.security.policy/c/PnAAWnxyosM"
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

# Action on Camerfirma Root CAs

**Provenance.** Mozilla's public decision, read in its [Mail Archive crosspost](https://www.mail-archive.com/dev-security-policy@lists.mozilla.org/msg14112.html) after Google Groups access failed. Ben Wilson posted and signed “Ben and Kathleen.” Implementation corroboration: [Bug 1692094](https://bugzilla.mozilla.org/show_bug.cgi?id=1692094), read this session; release date checked in [Firefox 88 release notes](https://www.mozilla.org/en-US/firefox/88.0/releasenotes/).

**Who is behind it.** Mozilla root-programme decision makers control trust bits. Their assessment follows community discussion; it is not Camerfirma's view or an independent technical audit.

## Facts

- Mozilla intended to "turn off the Websites trust bit" for Chambers of Commerce Root–2008 and Global Chambersign Root–2008 (decision paragraph, 2021-02-04). It expected Firefox 88; this is a TLS trust action on two roots. Original decision. ^f1
- The same roots' "Email (S/MIME) trust bit will continue to be enabled" (next paragraph). Older roots instead received a proposed S/MIME distrust-after date of March 1, 2021. Separate purposes and certificate cohorts must not be combined. Original decision, 2021-02-04. ^f2
- Mozilla required a 2020 audit, scope of controls, migration plan and improvement plan, and made new root inclusion/cross-signing conditional on remediation (closing list). Exact requirement: "An Improvement Action Plan". Original decision, 2021-02-04. ^f3
- Actual release marker: Firefox's release record labels 88.0 "April 19, 2021"; the linked implementation bug reports the change in NSS 3.63 (March 31 comment). These are companion implementation records, not dates stated in the February announcement. ^f4

## Views

- Mozilla concluded no available remediation sufficiently reduced the risk of continuing TLS trust. Reasons included missed rule changes, subordinate-caused problems, the unresolved audit gap, and weak incident response: "Root cause analysis results were not shared in a timely manner"; questions lacked prompt detailed answers and reports were delayed (reason list). Original root-programme assessment, 2021-02-04; no numerical confidence given. ^v1

## Summary

The decision makes reporting conduct part of the trust judgment. Mozilla cites more than certificate syntax: it assesses urgency, timely root-cause analysis, answers, recurrence prevention and the ability to track evolving requirements. Camerfirma had indicated it was exiting TLS. The action removed website trust for two newer roots while continuing their email trust under further conditions, and treated older email roots separately. Distrust was therefore purpose- and cohort-specific. The announcement supplies a decision date and planned release; the implementation bug and Firefox record supply the later implementation/release evidence.

## Key numbers

- Decision 2021-02-04; Firefox 88 released 2021-04-19; separate older-root S/MIME cutoff 2021-03-01.

## Methods and limits

Primary announcement with companion implementation records. It does not establish a unique first Camerfirma incident date; the dossier spans multiple years and incident types. Chrome's rollout was separate and was not verified to final completion here.
