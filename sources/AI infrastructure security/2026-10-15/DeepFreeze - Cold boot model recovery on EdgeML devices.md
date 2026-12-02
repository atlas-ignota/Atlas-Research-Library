---
type: "source"
kind: "paper"
title: "DeepFreeze: Cold Boot Attacks and High Fidelity Model Recovery on Commercial EdgeML Device"
author: ["Won, Yoo-Seung","Chatterjee, Soham","Jap, Dirmanto","Basu, Arindam","Bhasin, Shivam"]
issued: "2021-08-03"
publisher: "arXiv"
link: "http://arxiv.org/abs/2108.01281"
arxiv: "2108.01281"
read-edition-link: "https://arxiv.org/pdf/2108.01281"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware attacks on model custody and confidential computing"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
imported-from: "inbox/dot escher 2026-10-15/DeepFreeze - Cold Boot Attacks and High Fidelity Model Recovery on Commercial EdgeML Device.md"
status: unreviewed
standing: noncanonical
---

# DeepFreeze: Cold Boot Attacks and High Fidelity Model Recovery on Commercial EdgeML Device

## Provenance
Escher candidate, checked in the original arXiv PDF by a parallel reader; importer re-read attack assumptions and experimental-result passages. Read scope is sampled verification of pp.3–6 plus the paper's limits, rather than a new full replication. Bibliographic helper matched arXiv 2108.01281; read edition v1, dated 2021-08-03.

## Who is behind it
Researchers at NTU's Temasek Laboratories and engineering school; Basu also lists City University of Hong Kong. Singapore NRF's cybersecurity research program supported the work (Acknowledgment). The authors evaluate their own extraction method; this gives technical proximity, without independent prevalence or replication evidence.

## Facts
- OpenVINO host memory contains "decrypted model weights and architecture" even when stored model files are encrypted (§III-A, p.3). Original 2021 experiment targets Raspberry Pi host RAM, rather than direct recovery from the NCS accelerator's RAM. ^f1
- The adversary has "physical access" to the deployed, loaded inference device (§III-B–C, pp.3–4), with cold-boot memory-retention conditions. Original threat model, as of 2021; not a remote public-cloud attack. ^f2
- The baseline attack ran "100 times for each model" on six CIFAR10 models (§IV-B–C, pp.5–6). Architecture recovery after correction succeeded every time; weights retained about 0.04% errors and maximum relative accuracy drop was 0.005. Original experiment, 2021; the last value is a ratio, not 0.5 percentage points. ^f3
- Five repeated dumps had correlated corruption: "repetition does not help much"; majority voting left approximately 0.04% error (§III-C, p.4). Original experiment, 2021. ^f4
- Higher-error repair uses "softmax outputs from the teacher model" and similar unlabeled data (§V, pp.6–7). Original evaluated method, 2021; avoiding original training data does not remove teacher-query access. ^f5

## Views
- Won and colleagues present cold boot as a practical low-cost model-recovery route and propose distillation-assisted correction (§I; §V). Their reasoning rests on runtime host plaintext and experimental recovery; they leave larger-network scalability to future work (§VII). Confidence is not numerically calibrated beyond the reported trials. ^v1

## Summary
DeepFreeze demonstrates a model-custody failure on an inexpensive edge inference stack. A Raspberry Pi loads an OpenVINO model for an Intel NCS2 accelerator; decrypted architecture and weights remain in host memory. Physical access, cooling and a memory-retention attack allow the researchers to recover this host copy despite encrypted files at rest.

The baseline experiments use six CIFAR10 architectures and 100 attempts per model. Structural correction restores architecture in every trial, while small residual weight corruption remains. The models can preserve useful behavior without recovering every original byte. Repeating memory acquisition offers limited gains because error locations are correlated. This is why the paper's recovery metrics should not be collapsed into a claim of exact extraction.

A separate high-error analysis adopts error levels from prior cold-boot literature and adds knowledge distillation. It requires teacher softmax queries and similar data even when original training data is unavailable. It therefore adds capabilities and assumptions beyond the basic memory dump. The work establishes a concrete historical runtime-copy vulnerability under physical control, with much narrower conditions than datacenter or frontier-model theft. The authors identify larger-network scalability as future work; this reading does not supply it.

## Key numbers
- Six models; 100 baseline attacks/model; 100% corrected architecture recovery (§IV; f3).
- Approximately 0.04% residual weight error; maximum RAD 0.005 (§III-C/IV-C; f3–f4).

## Methods and limits
Physical cold-boot experiments and correction, followed by higher-error model-repair evaluation. No importer replication, plot validation, frontier-scale extraction test or contemporary production deployment survey. The high-error arm should not be presented as a separately established physical trial at every tested error rate.
