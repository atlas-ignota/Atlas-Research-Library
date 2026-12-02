---
type: source
kind: post
title: "The future of telecoms in the UK"
author: ["Levy, Ian","National Cyber Security Centre"]
issued: 2020-01-28
publisher: "National Cyber Security Centre"
link: "https://www.ncsc.gov.uk/blog-post/the-future-of-telecoms-in-the-uk"
accessed: 2026-10-17
license: "Open Government Licence v3.0, except where otherwise stated; Crown copyright"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Telecom supplier assurance and source-to-binary correspondence"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The future of telecoms in the UK

**Provenance.** Original Technical Director explanation published with the January 2020 high-risk-vendor decision, found through the official NCSC policy trail; substantive article read from original HTML. Full text: NCSC Levy on high risk vendors - January 2020 - Full text.

**Who is behind it.** Ian Levy, NCSC Technical Director, explains the agency's security analysis and defends its recommended UK-specific risk-management model. NCSC has technical and intelligence access unavailable to ordinary external researchers, but the full underlying analysis is not published because of security and market sensitivities.

## Facts

- Levy says Huawei had always received special treatment: "We’ve never ‘trusted’ Huawei" ('Huawei and other high risk vendors', first paragraph). As of 2020-01-28; original institutional account, referring to risk categorisation and mitigations rather than a newly discovered backdoor. ^f1
- The January policy had a "cap at 35%" for access-network presence ('Huawei and other high risk vendors'). As of 2020-01-28; original public explanation of the then-current policy. This is a supplier exposure cap, not a fraction of binaries checked. ^f2
- The approach required "an end-to-end mitigation strategy for your HRV including something like HCSEC that generates independent engineering and security artefacts" ('A UK solution for a UK context'). As of 2020-01-28; original account of prerequisites, not a demonstration of their completeness. ^f3

## Views

- Levy asks: "why would you believe the code they show you in the transparency centre is the code you’re running??" ('A UK solution for a UK context'). He reasons that code display alone does not manage a distrusted vendor; independent technical work, government expertise and continued oversight are required. ^v1
- Levy calls the activity "continuous, long term work" (same section). He warns other countries not to assume that copying headline restrictions reproduces the UK's protection, because regulatory strength, operator engagement and technical oversight also matter. ^v2

## Summary

This post explains why the UK's January 2020 decision allowed restricted use of high-risk suppliers while banning them from sensitive functions and limiting access-network exposure. Levy treats supplier risk as one part of a wider problem, alongside weak operator security and a concentrated supply market. NCSC's purpose was to reduce risk to an acceptable level through architecture, operating practices, specific vendor controls and continuous checks.

The most directly relevant passage distinguishes HCSEC's role from merely exposing source code to visitors. If a supplier is distrusted, viewing code does not establish that deployed equipment runs that code. Levy therefore describes a mitigation programme that must generate independent engineering and security artifacts and remain under expert government direction. This passage states the principle, while the annual reports document how incompletely it had been achieved in practice.

Levy also stresses that the arrangement is specific to UK institutions and network architectures. It is not a portable certificate of supplier safety. The exposure cap and exclusion of sensitive functions are controls on the potential consequences of failure; they are not measurements of evaluation coverage or proof that inspected and installed executables are identical. The post describes the January decision and predates the May sanctions that led NCSC to change its recommendations in July.

## Key numbers

- 35% January access-network exposure cap (f2), not a source/binary evaluation success rate.

## Methods and limits

Public explanation of institutional analysis, not its full evidence base or an independent trial. No all-product correspondence result, runtime-measurement inventory or false-negative rate. The updated formal guidance is [[NCSC high risk vendor advice - January and July 2020]].
