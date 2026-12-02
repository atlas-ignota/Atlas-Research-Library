---
type: "source"
kind: "paper"
title: "How effective is multifactor authentication at deterring cyberattacks?"
author: ["Meyer, Lucas Augusto","Romero, Sergio","Bertoli, Gabriele","Burt, Tom","Weinert, Alex","Ferres, Juan Lavista"]
issued: "2023-05-01"
publisher: "arXiv"
link: "https://arxiv.org/abs/2305.00945"
arxiv: "2305.00945"
accessed: "2026-10-16"
license: "CC BY 4.0"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Cybersecurity control effectiveness and insurance evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# How effective is multifactor authentication at deterring cyberattacks?

**Provenance.** arXiv metadata verified with the helper; read version 1's full five-page text, including estimation method and denominators. How effective is multifactor authentication at deterring cyberattacks - Full text

**Who is behind it.** All six authors work for Microsoft, across AI for Good, Identity Security and Customer Security and Trust. Microsoft operates the identity product and sells authentication services. This gives unusually direct telemetry and manual review, alongside a commercial interest in MFA adoption. It is an arXiv preprint, not identified here as an independent peer-reviewed replication.

## Facts

- Accounts reviewed for suspicious activity between 22 April and 22 September 2022 were classified by specialists; population estimates use the “benchmark multiplier method” (§3). Actual configured MFA and logs are provider observations, not customer questionnaire claims. Total active-account and random-sample counts are not disclosed. Original Microsoft study, May 2023. ^f1
- The estimated median compromise rates are 0.0079% with MFA and 1.0071% without MFA; reported relative risk reduction is “99.22%” (§4). This is account-compromise incidence across the measurement window, not a reduction in organization-level incidents, claims or financial loss. Original model estimates, 2023. ^f2
- A 128,000-account leaked-password sample yielded 7,861 MFA accounts where attacker password use was confirmed, examined for the 30 days before leak discovery. MFA prevented “98.6% of the attacks” in that selected subset (§5); the paper also gives the more precise 98.56%. This is the complement of failure among attacked MFA accounts, not a relative comparison with matched non-MFA accounts. Original observed subset, 2022 period. ^f3

## Views

- Meyer and colleagues recommend default MFA for commercial accounts and prefer dedicated authenticator applications to SMS (§6), reasoning from observed/configured factors and manual compromise review. They do not estimate organizational cost savings or transferability to every adversary class. ^v1

## Summary
Microsoft combines manual review of suspected compromises with random population samples and separate scaling factors for MFA and non-MFA accounts. The approach aims to handle undercounting of compromises that are never reported to the provider, and uses Monte Carlo uncertainty estimates. It is substantially stronger measurement than a self-reported checkbox, but MFA adoption is not randomized. The method corrects ascertainment/population scaling, not all differences in users, tenants, roles, administrative maturity or attacker targeting between adopters and nonadopters.

The paper supplies two different estimands. The broad population calculation compares estimated compromise rates between configured-MFA and no-MFA accounts. The leaked-password analysis narrows attention to known attempted use of stolen credentials, among accounts with MFA, to quantify prevention in a more clearly attacked subset. Neither is the proportion of all enterprise cyberattacks stopped, and neither estimates business-interruption or ransom losses. The 99.99% figure is the fraction of MFA accounts remaining uncompromised, which is also distinct from the relative 99.22% risk-reduction estimate.

## Key numbers

- Observation period: 22 April–22 September 2022 (§3).
- 0.0079% versus 1.0071% estimated compromise; 99.22% relative reduction (§4).
- 128,000 leaked-password accounts; 7,861 confirmed attacked MFA accounts; about 98.6% prevention (§5).

## Methods and limits
Provider telemetry plus human review; benchmark-multiplier estimator, random samples for scaling, 1,000 Monte Carlo runs. No randomized adoption, matching or adjustment for tenant characteristics is reported. The paper does not provide full sample counts for its population estimator, organization-level loss outcomes, or OT-specific evidence. Narrower technical-control evidence should be kept apart from Marsh's organization-level MFA association.
