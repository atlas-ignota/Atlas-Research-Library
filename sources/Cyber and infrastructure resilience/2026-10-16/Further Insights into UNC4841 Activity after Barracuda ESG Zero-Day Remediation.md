---
type: "source"
kind: "report"
title: "Barracuda ESGのゼロデイ修復（CVE-2023-2868）後のUNC4841の活動についてのさらなる考察"
author: ["Larsen, Austin","Palmisano, John","Wolfram, John","Potaczek, Mathew","Raggi, Michael","Mandiant"]
publisher: "Google Cloud"
issued: "2023-08-29"
language: "ja"
link: "https://cloud.google.com/blog/ja/topics/threat-intelligence/unc4841-post-barracuda-zero-day-remediation?hl=ja"
related-link: "https://cloud.google.com/blog/topics/threat-intelligence/unc4841-post-barracuda-zero-day-remediation"
accessed: "2026-10-16"
tier: 2
areas: ["Cyber and infrastructure resilience","AI security and control"]
topics: ["Malware cleanup tests and recurrence evidence"]
found-by: "codex-2 (Escher import)"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot escher 2026-10-16/Further Insights into UNC4841 Activity after Barracuda ESG Zero-Day Remediation.md"
---

# Barracuda ESGのゼロデイ修復（CVE-2023-2868）後のUNC4841の活動についてのさらなる考察

## Provenance

Imported from the Escher draft; checked the publisher's Japanese abridged translation, especially DEPTHCHARGE. English retrieval failed, so no claim to have read the English investigation. Translations below are labelled.

## Who is behind it

Mandiant reports incident-response work with Barracuda and government partners. Named contributors are Austin Larsen, John Palmisano, John Wolfram, Mathew Potaczek and Michael Raggi. It is a vendor participant's forensic account with incomplete historical visibility.

## Facts

- The mechanism can infect clean/reissued appliances: "再発行されたアプライアンスまたはクリーンなアプライアンスに感染できるように" (DEPTHCHARGE opening; translation: so as to infect reissued or clean appliances). Original Mandiant observation reported 2023-08-29. The trigger resides in configuration database state; compromised backup restoration can carry it. ^f1

- Deployment was observed on "およそ2.64パーセント" of compromised appliances (DEPTHCHARGE; translation: approximately 2.64 percent). Original historical observations as reported 2023-08-29; this is not the proportion of replacements reinfected. ^f2

## Views

- Mandiant interprets selective deployment as preparation to survive remediation. It describes potential reinfection and victim notifications without giving a successful-reinfection count. ^v1

## Summary

The translated investigation describes backdoors intended to persist despite Barracuda ESG remediation. DEPTHCHARGE uses configuration state, so replacing an appliance can leave a reinfection route if the owner restores compromised settings. The reported deployment fraction concerns already compromised appliances. It is not a controlled estimate of restoration failure or the chance that a replacement will be reinfected. The source provides a concrete recovery-input hazard while leaving the absolute affected population and successful reinfections unquantified.

## Key numbers

- Approximately 2.64% of compromised appliances carried DEPTHCHARGE (named section).

## Methods and limits

Abridged translation, observational incident response and incomplete early visibility; no controlled restoration trials or present-product certification.
