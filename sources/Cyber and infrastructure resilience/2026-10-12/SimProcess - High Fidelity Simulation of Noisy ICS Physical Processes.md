---
type: source
kind: paper
title: "SimProcess: High Fidelity Simulation of Noisy ICS Physical Processes"
author: ["Donadel, Denis", "Crestanello, Gabriele", "Morandini, Giulio", "Antonioli, Daniele", "Conti, Mauro", "Merro, Massimo"]
issued: 2025-08-25
publisher: "Proceedings of the 11th ACM Cyber-Physical System Security Workshop"
link: "http://dx.doi.org/10.1145/3709017.3737711"
doi: "10.1145/3709017.3737711"
arxiv: "2505.22638"
accessed: 2026-10-12
license: "CC BY-NC-SA 4.0"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS honeypot realism and detection"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# SimProcess: High Fidelity Simulation of Noisy ICS Physical Processes

**Provenance.** Parallel reader read arXiv v1 HTML and 13-page PDF; this note uses that reading. [Author-hosted proceedings PDF](https://francozappa.github.io/publication/2025/simprocess/paper.pdf) is another edition of the same work. Bibliography verified by bib on 2026-10-12 against the ACM DOI (CPSS '25 proceedings, issued 2025-08-25); the arXiv v1 (2025-05-28) carries the same camera-ready layout. On 2026-10-12 the full-text pass checked f1–f3 and v1 against the arXiv v1 PDF; all quotes and locations match (§5.1.2 is on PDF p.6, Table 2 on PDF p.10, §4.1.3 on p.4, §5.3.3 on p.10); one location fixed in Key numbers: the eight 30-minute EPIC scenarios are described in §5.1.1 (PDF p.5), not merely "§5.1". Full text: SimProcess - High Fidelity Simulation of Noisy ICS Physical Processes - Full text.

**Who is behind it.** Verona, Padua and EURECOM researchers evaluate their own simulator. Disclosed support: EU ORSHIN, ANR NF-HiSec and SERICS.

## Facts

- Evaluation targets noise, "not on the exact values of the process itself" (§5.1.2). As of 2025-05-28; original stated scope. ^f1
- Best joint-variable GMM score is 0.418, a "probability of misclassification as real" (Table 2, PDF p.10). Same date; original classifier result. ^f2
- Windows overlap "80%" (§4.1.3); dynamic tests add 4 A or remove 3 A (§5.3.3). Same date; original setup. ^f3

## Views

- Authors argue that process-appropriate noise improves concealment; confidence rests on statistical discrimination of reference traces rather than attacker observations. ^v1

## Summary

Physics simulations combine with additive or recurrent-autoencoder noise, using EPIC traces as reference. Dynamic tests withhold newly loaded signals from training.

SimProcess is a benchmarking framework for the physical-process layer of high-interaction ICS honeypots. Instead of modelling the plant with differential equations, it needs only a reference timeseries from the real process. It estimates noise as the difference between the raw signal and a filtered (Kalman) version, splits signal and noise estimate into overlapping windows (20 samples at 1 Hz in the case study), drops windows containing large swings, and extracts noise-oriented features: tsfresh-selected features of the noise estimate plus nine hand-picked signal features and two mean-ratio features. A classifier (the authors prefer Random Forest or AdaBoost) is trained to separate real from simulated windows; the averaged probability that a simulated source's windows are labelled "real" is that source's fidelity score.

The case study uses the EPIC power-grid testbed dataset (eight 30-minute scenarios) as ground truth and Pandapower and Mosaik simulations of part of that grid, overlaid with ten static noise variants (uniform, two Gaussian levels, Poisson, Laplace, pink, a GMM fitted to an EPIC trace and three mixtures) and a variational recurrent autoencoder trained on estimated EPIC noise. Classifiers reach recall up to 1.0 on real samples. The best-fitting noise differs by measurement: GMM or the autoencoder for voltages and frequency, the wider Gaussian (σ = 0.05) for currents and for real and apparent power, Laplace+uniform for reactive power. Across all values together GMM scores best (0.418). When a load is connected (+4 A) or disconnected (−3 A) and those traces are withheld from training, scores rise somewhat but rankings stay nearly unchanged; the change is 0.04–0.08 for voltages, currents and powers, 0.119 for all values and 0.233 for frequency.

The defensive lesson the authors draw is that honeypot builders should tune noise per signal rather than apply one global model, and that generative noise may adapt better to interactive changes. They name attacker-side noise fingerprinting of simulations as future work, which marks this as a step in an arms race rather than a settled concealment method.

**Library assessment:** this is useful evidence about a subtle fingerprint, but 0.418 is a classifier score rather than a human or AI attacker's deception rate. A low-confidence classifier can still leave detectable cues for a different probe. Noise realism also differs from multi-sensor invariants or correct intervention trajectories. The study discards sharp transitions during preparation and assumes network realism, so its positive results should not be projected onto abnormal transients or complete honeypot concealment.

## Key numbers

- Eight 30-minute reference scenarios (§5.1.1, PDF p.5).
- Joint GMM score 0.418 (Table 2, PDF p.10; Fact f2).
- Dynamic changes +4 A/−3 A (§5.3.3; Fact f3).
- Window overlap 80% (§4.1.3; Fact f3); window size 20 chosen as default (§5.2.2, PDF p.8).
- Recall on real samples "up to 1.0" (Abstract; §1).
- Best V1 noise GMM 0.267 vs autoencoder 0.265 (§5.3.2, PDF p.9); highest single-measurement score 0.707 for real power with Gaussian2 (Table 2).
- Largest dynamic-scenario delta 0.233 for frequency (Table 2, PDF p.10).

## Methods and limits

Reference-noise modeling and classifier tests; overlapping windows, removed transitions, no reported blinded observers or AI-versus-human traffic classifier.

One testbed only (EPIC power grid; eight 30-minute scenarios sampled at 1 Hz), with scarce real data augmented by SMOTE for training only; split of 90/10 for real data and 30/35 for simulated data (§5.2.1). The simulations replicate only part of EPIC, with base values (20 A, 240 V, 50 Hz) estimated from the data (§5.1.2). Window pruning (ε = 0.1 per value, 0.3 for all values) removes peaks and large variations by design (§4.1.4, §5.2). Fidelity is an averaged classifier probability from models tuned to maximise recall on real samples, not an attacker success rate. The authors assume network-level anti-fingerprinting is already handled (§3) and list scarce real-system datasets and imperfect replication of EPIC as limitations (§7).
