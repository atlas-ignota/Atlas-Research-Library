---
type: source
kind: paper
title: "TERMon: Detecting Persistent Behavioral Threats in Edge AI via Hardware-Native Ternary Runtime Monitor"
author: ["Sateesan, Arish", "Dushku, Edlira"]
issued: 2026-09-18
publisher: "arXiv; author version associated with AISec 2026"
link: "https://arxiv.org/abs/2609.21713"
doi: "10.1145/3847352.3848113"
arxiv: "2609.21713"
edition: "arXiv 2609.21713v1, September 18, 2026"
accessed: 2026-10-21
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security", "AI security and control"]
topics: ["AI monitor calibration and adversarial evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# TERMon: Detecting Persistent Behavioral Threats in Edge AI via Hardware-Native Ternary Runtime Monitor

## Provenance
Imported from the dot escher October 21 draft, checked against the [original v1 HTML](https://arxiv.org/html/2609.21713v1). The prescribed arXiv lookup verified authors, date and related ACM DOI. The HTML labels the work for AISec 2026 in November; that prospective event label does not change the September preprint date or establish that the event has occurred.

## Who is behind it
Arish Sateesan and Edlira Dushku list Aalborg University, Copenhagen. They evaluate their own FPGA monitor and software-assisted prototype. This is relevant hardware-design evidence, not independent evaluation or a deployed operating record. No funding attribution beyond what was read is inferred.

## Facts
- The principal evaluation uses one CIFAR-10 CNN and 18 corrupted checkpoints per weight format, comprising "three trajectories sampled at six flip counts" (§7.1). Each format's checkpoints share earlier flips within trajectories; they are not 18 independent samples. Each corrupted model is evaluated on the same 8,000 test inputs. As reported September 18, 2026; original experiment design. ^f1
- Ten harmful FP32 corruption checkpoints are flagged on "66.5–100% of inferences", with mean 88.1%; eight near-benign checkpoints remain near the clean flag rate (§7.2). The uncorrupted model's measured false-positive rate is 1.03% on 8,000 in-distribution test inferences (§7.1). As reported September 18, 2026; original per-inference measurements under the stated corruption setting, not general attack-detection sensitivity. ^f2
- The reported two-cycle latency runs from feature registers to per-inference flag, "excluding the feature extraction on the PS" (§6.1). CNN inference and feature extraction run on the processing system; monitor decisions run in FPGA programmable logic. The threat model excludes feature/monitor tampering and monitor-aware adversarial inputs (§3.1). As reported September 18, 2026; original prototype and scope description, not end-to-end hardware latency. ^f3

## Views
- Sateesan and Dushku treat behavior monitoring as complementary to weight-integrity checks. At the strict false-positive operating point, most tested OOD/adversarial inputs evade these features; they make no adversarial-robustness claim (§§7.4, 9). ^v1
- Their sequential alarm projections assume independent per-inference flags. They say deployment selection requires an explicit horizon, reset policy and ordered clean traces (§7.2). These projections are analytical estimates, not validated field false-alarm intervals. ^v2

## Summary
TERMon learns class-conditional ranges for a small set of inference features, encodes those ranges as ternary patterns and raises a flag when observed features fall outside the expected envelope. The core design turns a range decision into a compact hardware operation. It monitors behavior visible in the selected features rather than verifying every weight or reproducing the network computation.

Its strongest results concern damaging random weight faults in one CIFAR-10 CNN. Ten harmful FP32 checkpoints produce flags on 66.5–100% of inferences, while the measured clean false-positive rate is 1.03% (f2). These checkpoint results come from three cumulative trajectories, so checkpoints share faults and evaluations reuse test inputs (f1). Treating all 18 checkpoints as independent corruption samples would exaggerate the breadth of evidence.

The source reports weak per-input detection for distribution shift and adversarial examples at the same strict false-positive operating point. A temporal alarm could accumulate weak evidence about persistent changes, but the quoted false-alarm projections rely on independence and require deployment-specific trace validation. Detection of large accidental corruption therefore does not establish robustness against an informed adversary.

The two-cycle result also has a narrower boundary than a complete hardware monitoring path: inference and feature extraction still run on the processor, with only decision logic implemented in programmable hardware (f3). The paper establishes a prototype alarm mechanism. It does not demonstrate safe shutdown, a trusted response path, tamper-resistant feature delivery or the operating economics of false alarms in a live system.

## Key numbers
- 18 checkpoints per format represent three trajectories, six checkpoints each; 8,000 shared evaluation inputs (§7.1; f1).
- Harmful FP32 per-inference flag rate 66.5–100%, mean 88.1%; clean false-positive rate 1.03% (§§7.1–7.2; f2).
- Two cycles for the monitoring decision after feature delivery (§6.1; f3).

## Methods and limits
Read original threat-model/prototype passages, evaluation setup/results, selected alternative-design discussion and deployment limitations. Did not verify hardware, ordered traces, figure images, artifacts or funding beyond those passages. No independent replication. Tier 2 reflects the single-model and nonadaptive-attack scope; no full-text archive selected.
