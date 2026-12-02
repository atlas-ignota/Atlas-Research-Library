---
type: source
kind: paper
title: "PRADA: Protecting Against DNN Model Stealing Attacks"
author: ["Juuti, Mika", "Szyller, Sebastian", "Marchal, Samuel", "Asokan, N."]
issued: 2019-06
publisher: "2019 IEEE European Symposium on Security and Privacy (EuroS&P)"
doi: "10.1109/eurosp.2019.00044"
arxiv: "1805.02628"
link: "https://doi.org/10.1109/EuroSP.2019.00044"
edition: "arXiv v5, 2019-03-31"
license: "arXiv.org perpetual non-exclusive license (read preprint)"
tier: 1
accessed: 2026-10-17
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# PRADA: Protecting Against DNN Model Stealing Attacks

**Provenance.** Original PRADA paper, read as arXiv v5, with Tables VIII–IX visually checked. DOI helper verifies the conference identity and four authors. A mistaken candidate DOI ending 00020 resolved to SgxPectre and was discarded; the correct DOI ends 00044. Public preprint cached; full-text republication awaits permission or a suitable licensed edition.

**Who is behind it.** Aalto University security researchers proposing and testing their detector. Later references sometimes add an author absent from the read byline; the verified four-author record is used.

## Facts

- PRADA detects non-normal distributions of input-space distances in a growing set of each client's queries (§V-A), using "Euclidean" distance and Shapiro–Wilk after more than 100 distance observations. Main teachers are small CNNs averaging 98% MNIST and 95% GTSRB accuracy; substitute architectures match (§IV-A). It detects suspicious queries, rather than directly lowering student performance. Original experiments, as of 2019-03-31. ^f1
- Table VIII reports "FPR" 0% on MNIST at δ=.96 and detection after 5,560/120/130 queries for Tramer/Papernot/T-RND. GTSRB at δ=.87 detects Tramer/Papernot/COLOR after 5,020/430/550 but misses T-RND; δ=.94 detects T-RND after 440 with 0.1% FPR after excluding correlated road-sign sequences (p.13, visually checked). Original detector measurements, 2019-03-31. ^f2
- Author simulation grants full algorithm/threshold knowledge and estimates +300% to +1000% dummy-query overhead (Table IX). It manipulates distances "without generating queries" (§V-C, p.13): Papernot examples require 14,274 dummy values beyond 1,600 MNIST queries, or 41,160 beyond 6,680 GTSRB queries. These are lower-bound estimates, not a realized adaptive extraction run. Original simulation, 2019-03-31. ^f3
- Authors state "Using a sufficient number of clients, PRADA can be circumvented." (§V-C, p.14). They do not experimentally quantify that client count or the final student quality under such evasion. Original scope concession, 2019-03-31. ^f4
- Benign clients issuing 6,000 queries require an estimated 1.0–1.9 MB for digit workloads and 28.1–30.2 MB for traffic-sign workloads (§V-B, p.13). A more sensitive threshold raises alarms on correlated legitimate sequences and "may limit the usability"; no end-to-end latency or blocked-user loss is measured. Original collateral/scaling assessment, 2019-03-31. ^f5

## Views

- Juuti and colleagues recommend workload-specific calibration from benign traffic and propose blocking or poisoning after detection (§V-C). Those proposed interventions do not turn query-detection results into observed reductions in distilled-model utility. ^v1

## Summary

PRADA stores a per-client subset of queries, compares new samples with prior samples in the predicted class, and detects unusual distance distributions. The original image experiments often flag synthetic extraction strategies early. However, threshold selection depends on legitimate traffic: sequences of related road signs can resemble the suspicious concentration the detector seeks.

The paper considers an adaptive adversary, but its dummy-query analysis changes distance values rather than generating inputs with the required predictions and distances. Its quoted overhead is therefore an estimate. It also explicitly acknowledges evasion with enough identities.

PRADA leaves normal model predictions unchanged until a proposed downstream intervention, so its measured endpoint is detection. It supplies neither a deployed blocking experiment nor measured final student degradation under account pooling. Independent later natural-data and distributed tests should be read with their detector thresholds attached.

## Key numbers

- MNIST δ=.96: 5,560/120/130 queries to detection (Table VIII; f2).
- GTSRB δ=.87 misses T-RND; δ=.94 imposes workload-sensitive false positives (Table VIII; f2).
- +300–1000% simulated extra dummy queries; 1–30.2 MB per 6,000-query benign client (f3/f5).

## Methods and limits

False-positive units are fifty-query chunks, with a chunk positive if any alert occurs; workloads and exclusion matter. No account split was executed here. See [[ActiveThief - Model Extraction Using Active Learning and Unannotated Public Data]] and [[AI Model Extraction Attacks - Bypassing Single-Client Assumptions in Defenses]] for independently authored tests, plus [[Do Defenses Against LLM Extraction Work Across Attacks]] for an embedding-based LLM adaptation.
