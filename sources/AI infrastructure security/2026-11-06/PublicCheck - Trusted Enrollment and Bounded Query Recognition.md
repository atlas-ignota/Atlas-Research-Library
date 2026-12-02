---
type: source
kind: paper
title: "PublicCheck: Public Integrity Verification for Services of Run-time Deep Models"
author:
  - Wang, Shuo
  - Abuadbba, Sharif
  - Agarwal, Sidharth
  - Moore, Kristen
  - Sun, Ruoxi
  - Xue, Minhui
  - Nepal, Surya
  - Camtepe, Seyit
  - Kanhere, Salil
issued: 2022-03-21
publisher: arXiv
link: http://arxiv.org/abs/2203.10902
doi: 10.1109/SP46215.2023.10179380
arxiv: "2203.10902"
accessed: 2026-11-06
license: arXiv perpetual non-exclusive distribution licence; no additional prohibition or plain All rights reserved notice found in inspected PDF
tier: 2
areas:
  - AI infrastructure security
topics: ["Query-based model integrity and tamper detection"]
found-by: codex-1
written-by: gpt-6
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# PublicCheck: Public Integrity Verification for Services of Run-time Deep Models

## Provenance

Original arXiv v6 (20 December 2022), found in the dot draft; original methods and attack sections read and Table II visually checked. Bibliography records first submission on 21 March 2022. Other version: IEEE S&P 2023, DOI https://doi.org/10.1109/SP46215.2023.10179380. No artifacts were run.

Read edition: [https://arxiv.org/pdf/2203.10902v6](https://arxiv.org/pdf/2203.10902v6).

## Who is behind it

CSIRO Data61/Cybersecurity CRC, IIT Delhi and UNSW. Cyber Security Research Centre Limited support, partially funded by Australian Government Cooperative Research Centres Programme, disclosed (Acknowledgement, printed p.14). Authors propose and evaluate their own method.

## Facts

- A "Trusted third-party verification server" receives the licensed model and encrypted sampled training data. Session/decryption-key handling supports the client interface; black-box client access retains trusted enrollment infrastructure. (III.A, p.3). As of 2022-12-20; original author research/account. ^f1
- Fingerprint entries average "1,000 repetitions" of augmentation and selection rather than independently attacked models. Five queries achieve perfect detection in selected settings; restricted one-class enrollment first reaches 100% at seven, with five yielding 99.2% ± 0.3%. (Appendix D, p.16; Table II, p.11). As of 2022-12-20; original author research/account. ^f2
- At the "same reconstruction error threshold", over 91.2% of 1,000 pixel-perturbed comparison samples are recognized versus under 2.3% of 1,000 structural samples. Recognizing about 90% of verification samples incurs roughly 50% ordinary-sample false positives. (V.H, p.13). As of 2022-12-20; original author research/account. ^f3
- Selected adaptive exposure reaches 2,000 generated samples "for each class", with 20% of original data. The tested recognizers remain near chance; this is bounded attack evidence rather than universal query indistinguishability. (V.H, p.13). As of 2022-12-20; original author research/account. ^f4

## Views

- Wang and colleagues argue decision-boundary fingerprints can give public integrity checks with few black-box queries and resist the selected query-recognition attacks. Their evaluation supports a sampled detector under its trusted setup; it does not cryptographically bind every production response to approved weights. ^v1

## Summary

PublicCheck generates fingerprint queries near a reference classifier’s decision boundary and exposes verification to clients with black-box model access. The service still requires a trusted verification server holding the licensed reference model and encrypted sampled training data. This enrollment arrangement is part of the assurance, even though clients need not inspect the model.

Experiments on selected image classifiers report high detection with a few queries. Their repeated-trial denominator is augmentation and sample selection: 1,000 repetitions per fingerprint result, not 1,000 independently compromised models (Appendix D). A restricted one-class enrollment condition requires seven queries for the first reported perfect result, rather than the general five-query headline (Table II).

The source also tests whether an adversary can recognize verification samples. At one shared threshold, structural samples are recognized less often than pixel-perturbed comparators; raising recognition of structural samples causes many ordinary samples to be rejected (§V.H). Adaptive exposure is limited to selected data volumes and recognizers. These experiments do not prove indistinguishability against all providers. Threat-model exclusions, unclear tuning separation and an unestablished intact-model false-positive trial denominator limit inference about every production request.

## Key numbers

- 1,000 augmentation/selection repetitions per reported fingerprint entry (Appendix D).
- One-class enrollment: five queries 99.2% ± 0.3%; seven queries 100% (Table II).

## Methods and limits

- Communication/session-key attacks and denial of service excluded; enrollment server remains trusted.
- Bounded query-recognition tests and unclear held-out tuning separation do not establish every-request model identity.
