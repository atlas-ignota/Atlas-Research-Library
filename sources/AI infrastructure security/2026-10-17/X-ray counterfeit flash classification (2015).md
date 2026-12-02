---
type: source
kind: paper
title: "Real-time automated counterfeit integrated circuit detection using x-ray microscopy"
author: ["Mahmood, Kaleel", "Latorre-Carmona, Pedro", "Shahbazmohamadi, Sina", "Pla, Filiberto", "Javidi, Bahram"]
issued: 2015-04-03
publisher: "Applied Optics"
link: "https://doi.org/10.1364/AO.54.000D25"
doi: "10.1364/ao.54.000d25"
accessed: 2026-10-17
license: "OSA Open Access License v1; attributed noncommercial reuse, including accepted manuscripts"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Hardware supply-chain implants and component authentication"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Real-time automated counterfeit integrated circuit detection using x-ray microscopy

**Provenance.** Read [university-hosted accepted manuscript](https://repositori.uji.es/server/api/core/bitstreams/3164ea70-e393-4775-8845-4aa09af0ebd5/content). Bib verified title; the byline displays Pedro Latorre-Carmona. Publisher [open route](https://opg.optica.org/viewmedia.cfm?uri=ao-54-13-D25&seq=0).

**Who is behind it.** Connecticut/Jaume I imaging researchers; a laboratory classification study.

## Facts
- Experiment used "32 Intel Flash TB28F400 series ICs" (§4), split equally into training/testing, each with seven authentic and nine counterfeit chips. As of 2015; original. ^f1
- SVM classified 14/16 test chips correctly (87.5%); the deep network classified 16/16, "an accuracy of 100%" (§4). As of 2015; original. ^f2
- Runtime is "approximately 2 seconds for each IC sample" (§4); examples differ in die or bond-wire configuration, rather than demonstrated malicious logic. As of 2015; original. ^f3

## Views
- Authors recommend automated X-ray classification as rapid authentication; confidence is conditional on these specimens. ^v1

## Summary
Registered radiographs feed local-binary-pattern features, then PCA/SVM or autoencoder/deep-network classifiers. This distinguishes supplied genuine/counterfeit flash packages.

## Key numbers
- 32 total; 16 test devices; §4. Confusion matrices visually checked.

## Methods and limits
- Small single-family sample; positive class is authentic in the matrices. SVM's table has 9/9 counterfeit specimens recognized and 5/7 authentic; overall accuracy must not be relabeled counterfeit recall. No minimum implant size, multilayer server-board validation or malicious-chip recall established.
