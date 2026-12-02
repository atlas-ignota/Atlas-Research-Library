---
type: "source"
kind: "post"
title: "Malicious ML models discovered on Hugging Face platform"
author: ["Zanki, Karlo"]
issued: "2025-02-06"
publisher: "ReversingLabs"
link: "https://www.reversinglabs.com/blog/rl-identifies-malware-ml-model-hosted-on-hugging-face"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
read-edition-link: "https://www.reversinglabs.com/blog/rl-identifies-malware-ml-model-hosted-on-hugging-face"
---

# Malicious ML models discovered on Hugging Face platform

## Provenance

Dot Escher draft checked against Karlo Zanki’s original ReversingLabs Discussion and Responsible disclosure sections. The specimens, scanner change and platform logs were not tested.

## Who is behind it

Zanki is a ReversingLabs reverse engineer reporting his company’s discovery. Technical access is useful; the company also markets scanning products.

## Facts

- Zanki identifies "two Hugging Face models" containing code missed by platform scanners, but says they resemble "a proof-of-concept model" (Discussion, ¶¶1–2). Original source; as of 2025-02-06. ^f1

- He dates notification "on January 20" and reports removal in "less than 24 hours" (Responsible disclosure, ¶1). Original source; as of 2025-02-06. ^f2

## Views

- Library assessment: credit the reported intervention while retaining the proof-of-concept and response-clock qualifications. ^v1

## Summary

The account describes two malicious model artifacts missed by platform scanning and a reported response after notification. The author explicitly says the packages look like a proof of concept, which limits inference about an active campaign or victim population. Removal in under a day is a notification-to-removal claim made by the discoverer; it is not the time the artifacts were available before discovery. Reported Picklescan changes are a further response step, not independently measured eradication. The case supports keeping upload, detection, notification, removal and retest as distinct endpoints when assessing model-hub security. No durable absence of mirrors, reuploads or related variants was established in this reading.

## Key numbers

Two artifacts; notification January 20 and reported removal in less than 24 h (Discussion; Responsible disclosure; f1–f2).

## Methods and limits

Primary researcher narrative and artifact descriptions. No independent platform audit, exposed-user denominator, scanner retest or long-term follow-up was checked.
