---
type: "source"
kind: "paper"
title: "DÏoT: A Federated Self-learning Anomaly Detection System for IoT"
author: ["Nguyen, Thien Duc","Marchal, Samuel","Miettinen, Markus","Fereidooni, Hossein","Asokan, N.","Sadeghi, Ahmad-Reza"]
issued: "2018-04-20"
publisher: "arXiv"
arxiv: "1804.07474"
link: "http://arxiv.org/abs/1804.07474"
license: "arXiv.org perpetual non-exclusive license"
bib: "verified"
retracted: false
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Botnet and malware takedowns"]
found-by: "codex-2"
written-by: "gpt-6"
status: "unreviewed"
standing: "noncanonical"
---

# DÏoT: A Federated Self-learning Anomaly Detection System for IoT

## Provenance
Primary detector study found through Mirai latency searches. Read [arXiv v5 HTML](https://arxiv.org/html/1804.07474v5), especially §§II–III,V–VII and Tables III/V. The bibliography helper supplies the initial 2018 date; measurements here are from the May 10, 2019 accepted manuscript. The arXiv record identifies the ICDCS 2019 proceedings as another version of this work.

## Who is behind it
TU Darmstadt and Aalto University security researchers test their own system. Acknowledgments name Academy of Finland, DFG, Intel collaborative institute and Cisco support. Its device-specific behavior models suit constrained consumer IoT; the authors' generalization to other malware is a hypothesis, not an additional evaluated attack population.

## Facts
- Table V reports Mirai scanning detection in 166 ms at 100% TPR, pre-infection in 524 ms at 100%, and binary-transfer infection in 272 ms at 93.45%. The table is titled "Average detection times" (§VI-A). Original v5 experiment, as of 2019-05-10; delays are estimated from packet counts/rates within 250-packet windows (§V-C), rather than completed quarantine. ^f1
- Low-traffic standby has 0.05 packets/s, 4,051,889 ms detection time (about 67.5 minutes) and 33.33% TPR (Table V, "standby"). The headline 257 ± 194 ms average and 95.60% TPR omit this separately listed state. Original v5 result, 2019-05-10. ^f2
- Evaluation reported "no false positives" over one week's deployment data for 14 devices/10 types (§VI-A). The benign deployment exposure is 2,352 device-hours and 2,286,697 packets (Table III); attack data came from five devices of three types. FPR is evaluated on 250-packet windows using four-fold validation (§V-C). Original v5 test, 2019-05-10; not proof that the underlying FPR is zero. ^f3
- The device-type identification component requires "30 minutes" and reports 98.2% accuracy (§II-C). DÏoT repeats the result from [AuDI, Marchal et al.](https://doi.org/10.1109/JSAC.2019.2904364), not independently evaluated here. Initial models assume devices begin uncompromised (§II-B). As of v5 2019-05-10; AuDI itself was not read in this session. ^f4

## Views
- Nguyen and colleagues argue that narrow, device-specific models improve the false-alarm trade-off. A single pooled model in their test gives FPR 0.67%, about eight daily alarms in their setup, compared with no observed alarms for device-specific models (§VI-D). This supports the architecture in the tested household setting, without establishing performance on arbitrary servers or adaptive AI traffic. ^v1

## Summary
DÏoT learns sequences of packet characteristics for each device type and raises an alarm when enough packets in a window look anomalous. A gateway monitors the traffic; federated learning combines models from multiple installations. The experiment combines household benign traces with separate controlled Mirai infection, scanning and denial-of-service traces.

The stage-specific results matter more than the short headline latency. Scanning produces a dense and unusual stream, while an infected device awaiting commands can remain quiet and only weakly detectable. The reported short delays assume a trained, correctly selected device model. Initial identification, model learning, escalation and isolation are different clocks.

This is evidence that a conspicuous replication transition can be recognized before completion under favorable conditions. It is also evidence that the same detector can miss many low-activity survivors. Its alarm measurements do not establish that a gateway blocks offspring in time or that a population has been removed. No detector-aware Mirai adaptation, active cleanup race or independent-inference payload was evaluated.

## Key numbers
- Scanning: 166 ms / 100% TPR; pre-infection: 524 ms / 100% (Table V; f1).
- Standby: 4,051,889 ms / 33.33% TPR, separately from headline average (Table V; f2).
- Benign deployment: 14 devices, one week, 2,352 device-hours, zero observed false-positive windows (Table III/§VI-A; f3).

## Methods and limits
Parameter selection uses laboratory activity/attack data; deployment results use four-fold cross-validation, not a prospective chronological holdout. The trusted gateway and initially benign devices are assumptions. Behavior drift, poisoned retraining and mimicry are discussed in §VII, without an adaptive adversarial evaluation. The detector models unusual behavior, not intent or authorization.
