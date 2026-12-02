---
type: "source"
kind: "report"
title: "Security Analysis of Azure Active Directory Logs using Machine Learning"
author: ["Cracea, Stefan"]
issued: "2023-11-15"
publisher: "Eindhoven University of Technology"
link: "https://research.tue.nl/en/studentTheses/security-analysis-of-azure-active-directory-logs-using-machine-le/"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Machine-identity abuse detection and cloud monitoring"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Security Analysis of Azure Active Directory Logs using Machine Learning

**Provenance.** Found by service-account anomaly/false-alarm searches. Read the original master's thesis's data preparation, test protocols/results and limitations, including printed pp.39–49,58–59,63–67, plus repository metadata. The repository gives award date November 15, 2023; title page says November 2023 and renders the author's given name with a diacritic. The [primary PDF](https://pure.tue.nl/ws/portalfiles/portal/319277764/Cracea_S.pdf) cover says "You may not further distribute the material"; no library full text is made. Numeric rows were checked in layout-preserving extraction against the page's headers and prose, rather than inferred from an unlabelled flattened stream.

**Who is behind it.** Stefan Cracea, TU Eindhoven master's student, supervised by Nicola Zannone and Emmanuele Zambon-Mazzocato. Industry log data and system-administrator input inform labels; student work, no independent replication. The repository notes that thesis quality varies and does not publish the awarded grade. No funding assertion is established here.

## Facts

- The password-spray test spans four days and contains "532 malicious events, out of which 455 were simulated"; 77 are real-world legacy-authentication campaign events (§4.5.1, p.58). Ground truth combines known injected actions, rule/indicator-based cleaning and administrator-confirmed trusted IP information (§§4.3.1–4.3.5). As of November 2023; original local evaluation, not independently labelled complete attack truth. ^f1
- A legitimate automation service account produced many failed sign-ins. The author writes "We filter these events from this account, even though they are considered legitimate" (§4.5.1, p.58). The same test attacks are evaluated with and without that account's traffic. Original experiment as of November 2023; no malicious service-account subset is separately evaluated. ^f2
- Autoencoder recall/FPR changes from 0.9586/0.7216 with service-account traffic to 0.9117/0.0349 without it (Tables 4.13–4.14, pp.58–59; named TPR/FPR columns). Its FP count falls from 2,115 to 45. Isolation Forest changes from 0.9511/0.6066 to 0.9079/0.0682; the rules retain 400 TP and 43 FP. As of November 2023; original held-out test results, not service-account-abuse recall. ^f3
- The illicit-consent test contains "100 legitimate events generated from legitimate real-world samples and 5 malicious events" (§4.5.2, p.59). Isolation Forest catches 4/5 with 6 false positives (recall 0.8, FPR 0.06); rules catch 1/5 with zero FP (recall 0.2, FPR 0); the autoencoder catches none (Table 4.15). Original simulation as of November 2023; consent-grant event detection, not downstream misuse of an authorized OAuth application. ^f4

## Views

- Cracea recommends filtering expected service-account traffic because it overwhelms the learned anomaly methods, and considers ML useful against low-and-slow password spraying after filtering (discussion, pp.63–67). This is a local tradeoff; excluding those events leaves their misuse untested. ^v1

## Summary

The study compares an autoencoder, Isolation Forest and simulated signature/heuristic rules on Azure AD sign-in and audit logs. It provides unusually explicit confusion matrices and a paired experiment showing how legitimate service-account behaviour changes apparent detector quality. With the automation account present, the autoencoder flags most benign test traffic. Removing that account sharply reduces false positives while slightly reducing attack recall. The rules' absolute true/false alert counts are unchanged, although their FPR increases when the benign denominator shrinks.

This is evidence that human-oriented anomaly models can misread automation, not evidence that filtering service accounts solves monitoring of those identities. No service-account attack recall is reported. The password-spray labels also depend partly on presumed trustworthy IPs and known indicators; unknown attacks can remain outside the positive universe.

The OAuth-consent test is a second, relevant but small experiment. It detects suspicious authorization events, using five malicious scenarios and synthetic legitimate events seeded from real samples. Isolation Forest identifies four malicious grants at the cost of six false alerts, while the rules identify one without false alerts. That says little about an already-authorized application performing subtle harmful work. The author acknowledges data snooping: legitimate audit samples help generate the whole synthetic consent dataset before splitting, with subsequent random perturbation offered as mitigation. No measured detection latency is supplied.

## Key numbers and detection measures

| Password-spray test | Recall / TPR | FPR | TP / FP / TN / FN |
|---|---:|---:|---|
| Autoencoder, service traffic retained | 95.86% | 72.16% | 510 / 2,115 / 816 / 22 |
| Autoencoder, service traffic removed | 91.17% | 3.49% | 485 / 45 / 1,245 / 47 |
| Isolation Forest, retained | 95.11% | 60.66% | 506 / 1,778 / 1,153 / 26 |
| Isolation Forest, removed | 90.79% | 6.82% | 483 / 88 / 1,202 / 49 |
| Rules, retained | 75.19% | 1.47% | 400 / 43 / 2,888 / 132 |
| Rules, removed | 75.19% | 3.33% | 400 / 43 / 1,247 / 132 |

Sources: Tables 4.13–4.14, printed pp.58–59 (physical PDF pp.66–67). FPR is FP/(FP+TN), not one minus precision. Retained test size is 3,463 events; removed size is 1,822. Discoverer is an experimental scoring method, not the original victim SOC. Neither experiment measures attack-to-alert time.

## Methods and limits

Real/synthetic mixture, local threshold tuning, inferred benign labels and no abuse-of-service-account subgroup. Removing service traffic also changes shared time-window features and classifications of other events; subtracting false-positive totals does not yield that account's own false-alarm rate. The consent experiment has only five positives and admits pre-split synthetic-data construction leakage (§5.3). A zero-positive autoencoder has precision listed as 1 in Table 4.15; its zero true positives and zero recall are the meaningful result here. Do not generalize the filtered human-account results to AI agents or assume application-only activity was monitored.
