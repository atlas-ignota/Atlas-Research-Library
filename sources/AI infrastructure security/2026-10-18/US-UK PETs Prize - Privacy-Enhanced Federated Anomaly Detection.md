---
type: "source"
kind: "paper"
title: "U.S.-U.K. PETs Prize Challenge: Anomaly Detection via Privacy-Enhanced Federated Learning"
author: ["Asif, Hafiz","Min, Sitao","Wang, Xinyue","Vaidya, Jaideep"]
issued: 2024
publisher: "IEEE Transactions on Privacy"
link: "https://doi.org/10.1109/TP.2024.3392721"
doi: "10.1109/TP.2024.3392721"
accessed: 2026-10-18
license: "CC BY-NC-ND 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Cross-institution financial-crime sharing and privacy safeguards"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# U.S.-U.K. PETs Prize Challenge: Anomaly Detection via Privacy-Enhanced Federated Learning

**Provenance.** Read the open accepted author manuscript from NSF's repository, particularly threat model, leakage analysis, experiment and limits (§§IV–V, VII). DOI metadata verified with bib. Manuscript is not fully edited and warns it may change before final publication. US-UK PETs Prize - Privacy-Enhanced Federated Anomaly Detection - Full text.

**Who is behind it.** Scarlet Pets/Rutgers researchers documenting their winning competition solution and self-evaluation. The financial task was supplied by competition organizers. Formal security analysis is conditional, and reported comparative rankings carry a platform-failure caveat.

## Facts

- Evaluation uses approximately 3M synthetic transactions with 1% anomalies (§V.A.1, p 12). Banks hold account features/flags; the payment network already holds transaction data.2024 manuscript; original experimental setup, not raw data hidden from every party. ^f1
- Experiment prose reports average precision increasing from 0.91 for network-only data to 0.97 with bank features, and comparable federated/centralized performance (Fig 5 discussion,§V.B.1, pp 13–14). Same edition; original AUPRC/AP result, not 97% precision at a chosen operating point or a 3% false-match rate. ^f2
- Security assumes the "semi-honest adversarial model" and, for the basic solution, no collusion (§IV, p 10). The authors explicitly analyse inevitable probabilistic bank-flag inference from a more useful classifier (§IV.B, p 12). Same edition; original assumptions and leakage analysis. ^f3
- Organizers chose "not to disclose the adversarial test details" (§V.B.3, p 13); consequently the paper cannot display those outcomes. Same edition; original evidence limit. ^f4

## Views

- Asif and colleagues propose secure rule mining, Bloom filters/aggregation and network-side DP classification; they argue this retains utility without pooling bank account data. They also identify rule informativeness, communication cost and utility/privacy tradeoffs as limits (§§IV.B, VII). ^v1

## Summary

This paper makes a competition precedent technically concrete. Banks jointly encode useful account attributes; the network derives features and classifies payments without receiving banks' full account tables. It is a mixed horizontal/vertical collaboration, with a payment-network hub already seeing transactions. Security does not mean every useful output conceals every association: extra anomalies can expose probabilistic flag information.

Competition-table extraction is unreliable and the manuscript itself notes discrepancies with the public leaderboard, attributing one failed case to a platform issue. This note uses experiment prose rather than silently reconciling those values. No deployment, SAR or confirmed-case result is established.

## Key numbers

- About 3M synthetic records; 1% anomalies (§V.A.1; f1).
- AP about 0.91→0.97 (Fig 5 discussion; f2), with no universal false-match operating point.

## Methods and limits

Builder-run simulated clients on a single machine, informative competition flags, semi-honest/noncolluding baseline. No public red-team details or real-bank performance benchmark; stronger privacy changes cost/utility.
