---
type: source
kind: paper
title: "TPUXtract: An Exhaustive Hyperparameter Extraction Framework"
author: ["Kurian, Ashley", "Dubey, Anuj", "Yaman, Ferhat", "Aysu, Aydin"]
issued: 2024-12-09
publisher: "IACR Transactions on Cryptographic Hardware and Embedded Systems"
link: "https://doi.org/10.46586/tches.v2025.i1.78-103"
doi: "10.46586/tches.v2025.i1.78-103"
accessed: 2026-10-19
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Physical side channels against neural-network accelerators"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# TPUXtract: An Exhaustive Hyperparameter Extraction Framework

**Provenance.** Primary experimental paper, found from the lane's lead and followed through its references. Read the complete published paper, pp.78–103, from the [Newswise-hosted publisher PDF](https://www.newswise.com/pdf_docs/173401285914180_Aysu%20model%20theft%202024%20FINAL.pdf). DOI helper metadata matches it: published December 9, 2024, in volume 2025(1); the December 12 university announcement is a separate date.

**Who is behind it.** North Carolina State University electrical and computer engineering researchers reporting their own experiments. Funding disclosed: NSF award 1943245 and Google Research Scholar program; acknowledgments include Google researchers' feedback. The authors report disclosing the vulnerability to Google (§10). This is an academic attack demonstration, with no independent replication established here.

## Facts

- The recovered objects are layer configurations, not trained weights or biases: "does not target the extraction of model parameters" (§8.4, p.99). As of December 9, 2024; original scope statement. Targets include layer types, node/filter counts, kernel sizes, strides, padding and activation functions in compiled CNN/MLP models. ^f1
- The physical target in every experiment is the Coral Dev board's Google Edge TPU: "we use in all our experiments" (§2.1, p.80). As of publication; original experiment. This is an edge inference ASIC, with no experiment on Google's data-centre TPUs. ^f2
- Proximity is only one of the required capabilities. The threat model assumes the ability to deploy multiple models on the device and "nullify weights/biases of the target model" (§2.3, p.83), together with software-environment knowledge and known-dimension inputs. As of publication; original assumptions. Inference outputs need not be obtained. ^f3
- The setup goes beyond observing a closed enclosure: researchers "removed the cooling fan and the heat sink" (§3, p.83), placed a near-field probe above a chip hotspot, and used model execution, GPIO triggering and board communication (§7.1, pp.95–96). As of publication; original setup, including flashing Mendel Linux and board-shell access. The authors say this does not require root privileges; that does not eliminate the other capabilities. ^f4
- The reported aggregate is hyperparameter extraction success, "averaging 99.91%" (§7.2, p.96), evaluated using operation-sequence edit distance and the models listed in Table 3. As of publication; original measurement. It is neither recovered weight fraction nor the task accuracy of an independently stolen trained model. ^f5
- Non-sequential connectivity is incompletely resolved. Selective nullification "proves ineffective for the concatenate layer" (§6.2, p.95); the real-model experiments assume correctly guessed add/concatenate input connections. As of publication; original limitation. Applying proposed input control or fault injection to nullify a black-box target's weights is outside this work (§6, p.93). ^f6
- Per-layer processing is "approximately 3 hours" (§8.1, p.97): about 2.75 hours building templates and 0.25 hours predicting hyperparameters, with approximately three times the layer count in hours for a complete run. As of publication; original reported computational cost. One EM trace per template suffices (§7.2, p.96); that is not one total measurement for the extraction campaign. ^f7

## Views

- Kurian and colleagues argue that online, layer-by-layer templates handle configurations absent from an offline classifier's training set, while accounting for earlier layers' effects on each layer's waveform (§§4–5). Their transferability claims require new templates and potentially retuned heuristics; transfer to another accelerator is argued, not demonstrated (§8.2). No numerical confidence is stated. ^v1
- The authors propose dummy operations during quantization or between layers, varied execution order, concurrent random operations, ensembles and layer fusion/obfuscation to disrupt segmentation or template matching (§8.3, p.98). These are proposals: this paper gives no experimental defense efficacy, overhead, or adaptive-attack evaluation. ^v2

## Summary

TPUXtract reconstructs the configuration of a compiled neural network executing on a Google Edge TPU by matching electromagnetic measurements against templates constructed on the device. Its main methodological change is to build templates online after recovering preceding layers. Earlier layers determine the shape and work of subsequent ones, making a comprehensive offline classifier impractical as the combination space grows.

The published 99.91% average measures hyperparameter/operation reconstruction across the computer-vision models in Table 3. It does not show extraction of numerical weights, biases or training data. The paper explicitly excludes parameter extraction and distinguishes it from architecture recovery. Its experiments use an exposed Coral development board, a chip-surface probe, oscilloscope and alignment equipment, and the ability to execute candidate models. Therefore its use of black box describes undisclosed accelerator internals and initially unknown model architecture, while substantial device access remains available.

The non-sequential result also needs qualification. Add and concatenate operations can be detected, but their incoming connections can produce indistinguishable waveforms. A selective weight-nullification heuristic can resolve an add example; it does not resolve concatenate inputs, and establishing that nullification capability against a protected target is outside the experiment. The larger evaluations assume correct connection guesses. The roughly three-hour per-layer cost includes online template generation, which remains essential even though individual templates use a single measurement.

The proposed mitigations attack temporal alignment or make layer signatures ambiguous. They are useful defense leads rather than measured protections. All demonstrations use an edge device; application to data-centre TPUs or frontier model weights remains untested here.

## Key numbers

- 99.91% average hyperparameter extraction accuracy (§7.2, p.96; Table 3, p.97); see f5 for denominator and exclusions.
- Approximately 3 hours per layer: 2.75 hours template generation plus 0.25 hours prediction (§8.1, p.97).
- One measurement per template (§7.2, p.96), with thousands of candidate configurations per layer (§4.1, p.85).

## Methods and limits

- Online Pearson-correlation matching and sliding alignment; thresholds for quantization removal and detecting remaining layers are heuristic (§5).
- Numerical claims above come from prose, avoiding the flattened PDF tables. The basic sequential configuration space is 5,528 in §4.1; §8.1 uses 5,530 in the expanded framework.
- Requires close physical access plus model deployment and input capabilities; does not establish extraction by a passive observer outside an ordinary operational enclosure.
- No data-centre TPU, distributed model, LLM, numerical weight recovery or evaluated mitigation.
