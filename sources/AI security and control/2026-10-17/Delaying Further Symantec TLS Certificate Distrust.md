---
type: "source"
kind: "webpage"
title: "Delaying Further Symantec TLS Certificate Distrust"
author: ["Thayer, Wayne"]
issued: "2018-10-10"
publisher: "Mozilla Security Blog"
link: "https://blog.mozilla.org/security/2018/10/10/delaying-further-symantec-tls-certificate-distrust/"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["Certificate transparency, CA failures and trust enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Delaying Further Symantec TLS Certificate Distrust

**Provenance.** Mozilla's explanation of its delay, found while checking the original Firefox 63 plan. Read the article and companion [Firefox 64 release notes](https://www.mozilla.org/en-US/firefox/64.0/releasenotes/) and [Firefox 64 Released](https://hacks.mozilla.org/2018/12/firefox-64-released/).

**Who is behind it.** Thayer speaks for Mozilla's CA programme, weighing security and disruption in its own rollout. Website prevalence is Mozilla's reported measurement; the article does not provide a reproducible sampling method.

## Facts

- The next phase was already enabled "On August 13th" in Firefox Nightly (opening, as of 2018-10-10). This predates broad Stable enforcement. Original operational report. ^f1
- Mozilla reported "well over 1% of the top 1-million websites" still using affected Symantec certificates (second paragraph). Approximate prevalence at publication; original Mozilla measurement, denominator is sites rather than certificates or users. ^f2
- The planned move was to Firefox 64 Beta in mid-October rather than Firefox 63 (rollout paragraph). Actual Firefox 64 first release was "December 11, 2018" in the companion release record, which also confirms Symantec TLS distrust. These are distinct planned/test/stable dates. ^f3

## Views

- Mozilla judged delay until later 2018 in users' overall interests despite additional security risk, citing the many sites that had not replaced certificates, even with free DigiCert replacements (rollout rationale). No quantified tradeoff or confidence interval. ^v1

## Summary

The post corrects a superficially straightforward enforcement timeline. Mozilla had activated final distrust in Nightly and intended Firefox 63 rollout, but postponed broad delivery while affected sites migrated. Developer/test deployment therefore did not equal Stable-user enforcement. The case shows that imposing distrust on a CA can require coordinated subscriber replacement and may be slowed by the remaining dependent population, even when replacement certificates are offered free. The later Firefox 64 release record establishes the eventual browser release marker; it does not establish when every installed client updated.

## Key numbers

- Nightly 2018-08-13; delay announced 2018-10-10; Firefox 64 Stable 2018-12-11.
- More than 1% of the top million websites still affected at announcement (f2).

## Methods and limits

Primary rollout account with a companion release confirmation; no independent counterfactual analysis of the delay. Do not retain the superseded Firefox 63 date from the issue dossier as final execution.
