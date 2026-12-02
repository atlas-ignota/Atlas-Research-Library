---
type: source
kind: webpage
title: "Google Distributed Cloud air-gapped Service Specific Terms"
author: ["Google Cloud"]
issued: 2026-04-22
publisher: "Google Cloud"
link: "https://cloud.google.com/terms/gdcag/service-terms"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Private authority and advance agreements for AI shutdown"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Google Distributed Cloud air-gapped Service Specific Terms

**Provenance.** Read the dedicated GDC air-gapped general and service-specific terms, current last-modified April 22, 2026, and the same work's July 31, 2025 version: https://cloud.google.com/archive/terms/gdcag/service-terms-20250731 . Found through deployment-document links. This is public standard contract language, not a signed agency order.

**Who is behind it.** Provider-drafted commercial terms allocating rights and customer duties. They establish stated legal conditions, not evidence of technical enforcement or compliance.

## Facts

- Foundation models in the Agent Platform API (formerly Vertex AI API) are "only available as part of a Google-Operated Solution" (Service Terms §10); offered as a service, not software licensed for download. As of 2026-04-22; original terms, same restriction in July 2025. This qualifies general platform permission for other infrastructure operators. ^f1
- Safety-filter modification is contemplated only "if permitted by the Generative AI Service" (§9(h)); customer responsibility attaches to outputs when the customer, or Google at its instruction, disables/modifies filters or disregards safety documentation. Same date; original responsibility allocation, not proof that every filter is optional. ^f2
- General §1(g) requires customer installation of notified releases "within 30 days" for deployments outside the Google-operated model; Google can require upgrade for stated security, legal or infringement grounds. Same date; contractual obligation, not a remote patch mechanism or a clause automatically applicable to Google-operated Gemini. ^f3
- Breach of customer security measures permits Google to "immediately suspend or terminate" use of Google Models (General §4(f)). Same date; contractual remedy, no technical cutoff or latency established. ^f4
- General §4 requires controlled designated-person access, digital access logs, physical protection, prompt incident reporting and cooperation; Service Terms §11 requires model cessation/deletion on termination. Same date; original terms. Exact access-control role label: "Designated Persons". ^f5

## Views

No separate safety effectiveness assessment; the terms allocate authority and responsibility.

## Summary

The dedicated air-gapped contract distinguishes deployment location from inference operation. Its foundation-model API is restricted to a Google-operated solution and supplies a service without licensing the model for download. Thus a Gemini endpoint in a customer's facility is not, on this evidence, customer-operated inference. The general GDC platform supports other operating modes, but that broader permission does not override the foundation-model clause.

Google retains contractual suspension/termination rights and security obligations, while customers must restrict access and report incidents. The text conditionally contemplates filter modification and places resulting output responsibility on customers. It does not identify the classifiers delivered with Gemini, their mandatory settings, or the records Google can inspect. The general update deadline belongs to non-Google-operated deployments, so applying it to all Gemini customers would overstate the evidence.

A contractual cutoff right is also distinct from an installed remote enforcement mechanism. Termination/deletion obligations and the incorporated reporting-verification reference do not reveal how a disconnected system is stopped or how compliance is verified. The underlying Agreement's reporting-verification text and any government-specific amendments were not obtained.

## Key numbers

- 30-day notified-release installation duty for the specified non-Google-operated deployments (General §1(g)).
- Current edition 2026-04-22; compared historical edition 2025-07-31.

## Methods and limits

Public terms only; no executed order, classified authorization, enforcement test, customer logs or complete incorporated Agreement. No claimed live abuse monitor is established by the training-data limitation in §7.
