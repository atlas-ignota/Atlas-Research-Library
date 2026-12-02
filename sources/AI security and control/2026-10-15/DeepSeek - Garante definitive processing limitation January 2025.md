---
type: "source"
kind: "legislation"
title: "Provvedimento del 30 gennaio 2025 [10098477]"
author: ["Garante per la protezione dei dati personali"]
issued: "2025-01-30"
publisher: "Garante per la protezione dei dati personali"
link: "https://www.garanteprivacy.it/home/docweb/-/docweb-display/docweb/10098477"
report-number: "33/2025; docweb 10098477"
accessed: "2026-10-15"
tier: 1
areas: ["AI security and control"]
topics: ["Model and API withdrawal, migration and service continuity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Provvedimento del 30 gennaio 2025 [10098477]

**Provenance.** Original bilingual order read from the Garante's site. Both language versions anomalously date the reviewed privacy policy 5 December 2025, after this January order; preserved as a source inconsistency, not silently corrected.

**Who is behind it.** The Garante's full board, acting against Hangzhou DeepSeek Artificial Intelligence and Beijing DeepSeek Artificial Intelligence. The order is the authority's own investigation and legal assessment; its evidence includes service checks and a company reply, not a published forensic dataset.

## Facts

- The authority requested information on 28 January, received a reply on 29 January and acted on 30 January. DeepSeek said it had not entered/planned to enter Italy and disputed GDPR applicability. "29 January 2025" (English reply recital). As of 2025-01-30; original procedural record. ^f1
- The Garante verified app-store removal but also found continuing web and existing-user access. "still accessible through the website" and "still accessible for users who had previously registered" (English findings). As of 2025-01-30, before/immediately around the order; original access observations. Registration difficulties were attributed to reported attacks, not the regulator's block. ^f2
- The authority applied GDPR Article 3(2)(a) despite the company's territorial denial. It cited failures under Articles 31, 12–14, 6, 32, 27 and Chapter III, including cooperation, transparency, processing basis, security, representation and rights. "Article 3(2)(a)" (English territorial recital). As of 2025-01-30; original legal findings. ^f3
- Under Article 58(2)(f), it ordered "definitive limitation" of personal-data processing for data subjects located in Italy in the DeepSeek service, immediately upon receipt. "immediate effect" (English operative order). As of 2025-01-30; original legal act. It names the controllers and service; it does not direct all independent hosts of DeepSeek weights to stop. ^f4
- The closing notice allows ordinary-court opposition within 30 days, or 60 for an overseas applicant. "sixty days" (English appeal notice). As of 2025-01-30; original appeal route, not evidence a stay was granted. ^f5

## Views

- The Garante rejected DeepSeek's territorial denial because it found the service offered to people in Italy, and judged the deficient reply and policies sufficient for immediate action while investigating further. No quantified probability of harm or numerical evidence threshold was specified. ^v1

## Summary

This is an unusually clear record of the difference between distribution removal and stopping service. DeepSeek's own reply already claimed app-store removal. The regulator checked that Apple/Google listings and the site's QR-code route no longer supplied the app, yet confirmed the website and registered accounts remained usable. Those findings established ongoing territorial processing, undermining the company's argument that it was outside the Italian market.

The legal restriction was broader than delisting. It covered the named controllers' processing through the service, whose modalities included app, website, software and related services. It neither supplied a technical shutdown protocol nor demonstrated downstream coverage. Its definitive character also differs from the provisional ChatGPT order: the text contains no automatic expiry or seven-item restart checklist, while reserving later determinations after inquiry.

The published evidence is mainly legal/documentary, augmented by direct access checks. It should not be described as a measured model-security failure or proof that storage in China alone is always unlawful. The order specifically made findings about this service and its safeguards. [[DeepSeek Italy - Reuters records access after the order]] adds next-day evidence that the restriction had not stopped all first-party use. Searches in this session did not locate an authoritative later lifting/modification order or stay; that absence does not establish unchanged status as of October 2026.

## Key numbers

- 28 January request → 29 January reply → 30 January order: two calendar days request-to-order (recitals).
- Immediate upon receipt; 30/60-day judicial-opposition windows (operative text).
- Privacy-policy date printed as 5 December 2025: unresolved internal date anomaly.

## Methods and limits

Original act; no receipt timestamp, post-order compliance audit, nationwide access rate, ISP filtering evidence or measured traffic to alternative hosts. Do not count app removal, order issuance and actual cessation as the same event.
