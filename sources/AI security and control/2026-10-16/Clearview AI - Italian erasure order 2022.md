---
type: source
kind: report
title: "Ordinanza ingiunzione nei confronti di Clearview AI - 10 febbraio 2022"
author: ["Garante per la protezione dei dati personali"]
issued: 2022-02-10
publisher: "Garante per la protezione dei dati personali"
link: "https://www.garanteprivacy.it/home/docweb/-/docweb-display/docweb/9751362"
report-number: "Registro 50; docweb 9751362"
accessed: 2026-10-16
tier: 2
areas: ["AI security and control"]
topics: ["Auditing model-weight custody and retirement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Clearview AI: Italian erasure order

**Provenance.** Original Italian regulatory decision. Delegated reader read investigation, corrective measures and penalty reasoning; parent checked operative remedies and documented-response paragraph in the downloaded original.

**Who is behind it.** Italian data-protection authority deciding complaints and its investigation. This supplies an issued duty and enforcement reasoning, not subsequent technical confirmation.

## Facts

- Operative (b) "ordina la cancellazione dei dati, comuni e biometrici" processed through Clearview's recognition system for people located in Italy, while preserving responses to pending rights requests. As of February 10, 2022; original order. Translation: orders deletion of ordinary and biometric data. It does not expressly order destruction of the general recognition algorithm. ^f1
- The concluding implementation paragraph requires a response within 30 days after receipt, "fornendo riscontro adeguatamente documentato" (adequately documented response). As of issuance; original reporting requirement under GDPR 58(1)(a), rather than an independent audit result. ^f2
- The initial administrative sanction is €20 million: "euro venti milioni" (operative monetary order). As of issuance; original penalty for underlying violations, not a later assessment for failing to erase under this decision. ^f3

## Views

- Library inference: the evidence requirement gives the regulator a way to challenge a bare assurance, but the inspected remedy does not specify a copy manifest, backup purge method, independent examiner or recovery test. General GDPR recipient and processor duties must be considered separately. ^v1

## Summary

Italy couples a ban on further scraping and processing of Italian persons' images/metadata and biometric data with erasure of the existing regional records. Its object is personal data produced and held through the recognition service, not an expressly enumerated family of trained weight files. Pending access and other rights requests must still receive a response.

The authority asks Clearview to document measures implementing the prescriptions within 30 days. It warns that failure to answer that information request can itself trigger sanctions. Those are enforceable reporting and remedial duties; they are not evidence that a report was received, that the authority accepted it, or that recovered copies were tested.

The broader decision describes potentially serious consequences for ignoring its processing prohibition, including national criminal-law and GDPR administrative provisions. This run did not locate a later official Italian technical deletion report, a subsequent assessed penalty specifically for breaching this erasure order, or a payment/collection record. The initial €20 million sanction should therefore not be presented as proof that deletion noncompliance was subsequently punished.

## Key numbers

- 30 days from receipt: documented implementation response; separately, EU representative appointment within 30 days (operative (c)).
- €20 million: initial sanction, not later noncompliance enforcement.

## Methods and limits

Original Italian text checked; English glosses are translations. No claimed audit or complete-copy outcome. Lack of an explicit backup clause does not authorize backup retention; see the existing GDPR note for general recipient/processor duties.
