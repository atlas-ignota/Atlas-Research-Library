---
type: source
kind: report
title: "Deepfakes vs Biometric KYC Verification"
author: ["Sensity AI"]
issued: 2022
publisher: "Sensity AI"
link: "https://5865987.fs1.hubspotusercontent-na1.net/hubfs/5865987/report_v1_u16%20copy%202.pdf"
accessed: 2026-10-18
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Remote identity proofing and biometric injection resistance"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Deepfakes vs Biometric KYC Verification

## Provenance

Read the complete 11-PDF-page report (printed pages 1–9 after its cover), found through coverage of Sensity's 2022 KYC penetration tests and the originating company's [KYC page](https://sensity.ai/use-cases/kyc/). The downloadable report has a 2022 cover but no more precise publication date. Visually checked the result graphic on printed p. 7. No DOI or arXiv identifier. Report contains visible editing/SEO residue on p. 3; do not treat its prose as a polished academic methods report. No complete-reproduction grant verified; no full text copied into the published library.

## Who is behind it

Sensity sells deepfake detection and identity services, advertises its own solution at the end, and evaluates its own Deepfake Offensive Toolkit (DOT). This is an outside company's test of other vendors, **not** a neutral accredited-laboratory certification or vendor-independent academic replication. Target names, product versions, sampling frame, detailed trial counts and funding are not disclosed. The source has a strong commercial interest in portraying existing KYC as vulnerable and its own detection as necessary.

## Facts

- The report says it examined "ten" widely adopted biometric verification vendors (Contents, printed p. 1). It supplies neither a named vendor list nor a transparent selection method. As of the 2022 report; original company test claim. ^f1

- DOT explicitly substitutes media digitally: "Inject the new deepfake video" (printed p. 4), as a selfie or live stream. It is not merely holding a display in front of a camera, although p. 5 loosely calls its protocol presentation attacks. As of 2022; original tool/procedure description. ^f2

- Printed p. 7's result graphic reports Full KYC "4/4", ID verification "5/5", Active liveness "5/5" and Passive liveness "4/5" under SPOOFING SUCCESS. Label-to-value alignment visually checked. These are counts of tested solutions/functions reportedly spoofed; they are not per-attempt acceptance rates or ten end-to-end KYC systems. Categories can overlap. As of 2022; original company test results. ^f3

- The procedure calls for repeated attacks: "Multiple results are collected" (printed p. 5), but provides no per-target number of repeats, distribution, genuine-user baseline or uncertainty interval. The displayed results therefore do not support a precise success probability for a random fraud attempt. As of 2022; original methods statement and observed reporting limit. ^f4

## Views

- Sensity argues that active facial challenges are readily reproduced by real-time face manipulation and that most passive checks it tested also failed (pp. 6, 8–9). Its universal language about active liveness exceeds the unnamed sample and omitted version/attempt details. It offers no numerical confidence level. ^v1

- It argues that a relevant spoof must pass document verification, face matching and liveness together (p. 3). The distinction is valuable, but the graphic reports only four full-KYC targets, alongside separate component tests; these counts should not be collapsed. ^v2

## Summary

This is the original report behind widely repeated 2022 headlines that nine of ten liveness vendors were vulnerable to deepfakes. Sensity describes injecting real-time manipulated selfies or streams into commercial KYC flows. Its illustrated procedure manipulates the face shown in an identity document and uses the same identity for the applicant stream; it also discusses using a stolen document as an alternative. This makes it relevant to digital substitution rather than screen replay.

The report's clearest quantitative evidence is its results graphic: four of four full-KYC targets, five of five document-verification targets, five of five active-liveness targets and four of five passive-liveness targets were reportedly spoofed. Those categories are not an unambiguous ten-vendor end-to-end comparison. The report does not disclose target names, versions, attempt counts, pass thresholds, participants, repeated-trial results or a genuine-user error baseline. Its description that repetitions were collected does not supply those missing denominators.

Sensity is a competing detection/identity vendor and uses the report to advertise its service. Its evaluation is consequently useful as historical, commercially motivated failure evidence and a lead to possible underlying records, rather than a market-wide independently reproducible benchmark. The reported bank/industry reach and broad claims about all active systems should not substitute for product-specific measurements. Nor should the Chinese fraud case recounted on the final page be treated as an attack the researchers themselves conducted or independently verified.

## Key numbers

- Ten vendors claimed in the overview (Fact f1).
- Full-KYC 4/4; document verification 5/5; active liveness 5/5; passive liveness 4/5 (printed p. 7, Fact f3).

## Methods and limits

- Competitive vendor evaluation; no accredited scope, public target identities, version numbers or raw trials.
- Component/solution counts differ from attempts. No pooled 90% per-attempt failure rate is established.
- Background numbers on academic face matching and the taxation-fraud case repeat other sources and are not retained as independently checked facts here.
