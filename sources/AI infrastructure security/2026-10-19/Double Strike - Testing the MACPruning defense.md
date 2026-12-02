---
type: "source"
kind: "paper"
title: "Double Strike: Breaking Approximation-Based Side-Channel Countermeasures for DNNs"
author: ["Casalino, Lorenzo","Real, Maria Méndez","Prévotet, Jean-Christophe","Salvador, Rubén"]
issued: "2026-01-13"
publisher: "arXiv"
link: "https://arxiv.org/abs/2601.08698"
arxiv: "2601.08698"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
accessed: "2026-10-19"
areas: ["AI infrastructure security"]
topics: ["Physical side channels against neural-network accelerators"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Double Strike: Breaking Approximation-Based Side-Channel Countermeasures for DNNs

**Provenance.** Primary bypass study found through forward citations to [[MACPruning - Random operation pruning against EM weight extraction]]. Read arXiv v1, §§III–VI and results; the page labels this version as forthcoming at HOST 2026. DOI/arXiv helper verified metadata. The PDF byline gives the family name Méndez Real; the helper indexes it under Real. Both refer to the same author.

**Who is behind it.** CentraleSupélec/Inria/IRISA/CNRS, Université Bretagne-Sud/Lab-STICC and Rennes/INSA/IETR academic researchers. They evaluate a countermeasure proposed by another group. Their own reconstruction of that countermeasure and a very small model are important limits; code and analysis artifacts are publicly linked in the paper.

## Facts

- The bypass does not test the original authors' binary: "the actual implementation from the original MACPRUNING paper was not released" (§III, PDF p.3). As of January 13, 2026; original methodological disclosure. This team reconstructs it from the description and publishes that reconstruction. ^f1
- Experiments run on a ChipWhisperer-Lite Cortex-M4 at "7.37 MHz" (§V-A, PDF p.6). As of publication; original power-side-channel experiment. The model is an 8-bit-quantized MLP with five first-layer neurons; analysis targets weights w1–w7 per neuron and explicitly excludes w0 (§V-B). ^f2
- For each targeted weight the analysis assumes the attacker "has already recovered all the previous weights" (§V-B, PDF p.6). As of publication; original evaluation assumption. Reported success therefore does not independently establish an uninterrupted end-to-end extraction chain. ^f3
- Standard CPA against the protected reconstruction recovers "3 out of 25" important target weights; preprocessing and realignment recover "24 out of 25" using fewer than 50,000 traces (§V-E, PDF p.7). As of publication; original comparison, with guessing-entropy curves averaged across five sets of 50,000 random-input traces. The 96% denominator is selected important weights, not all weights in an arbitrary network. ^f4
- Cortex-M4 leakage also exposes selected non-important weights, reaching "100% of the targeted non-important weights" (§V-F, PDF p.9). As of publication; original result limited to that targeted subset. It is not full-model recovery. ^f5

## Views

- Casalino and colleagues attribute the bypass to observable differences between processing important pixels, processing other pixels and skipping them. Pattern matching allows trace pieces to be classified and realigned before correlation (§IV). They argue that fixing explicit control-flow differences alone is insufficient if the execution/skip pattern still identifies important positions over repeated runs (§VI); this hardened variant is argued algorithmically rather than given a second measured recovery experiment. ^v1

## Summary

Double Strike examines the assumptions behind MACPruning's temporal randomization. The original defense changes which multiply-accumulate operations execute on each inference. If those execution decisions can be identified from the physical waveform, an attacker can reconstruct enough of the omitted-input history and align selected operations before correlation analysis. The paper supplies such a preprocessing method and evaluates it on a reconstructed implementation.

The measured comparison is substantial within that setting: standard CPA obtains three of twenty-five selected important weights, while preprocessing obtains twenty-four of twenty-five with fewer than fifty thousand traces. Five collections of random inputs support the guessing-entropy evaluation. However, the model has only five first-layer neurons, the analysis considers selected early weights, and each weight is evaluated with the earlier accumulation weights assumed already known. The result should therefore be cited as a counterexample to the original security reasoning and an implementation-level bypass, not a complete recovery of a large model or a direct replication against the original unavailable code.

The authors also observe leakage across adjacent Cortex-M4 MAC operations, which explains recovery of targeted non-important weights that the preprocessing was not designed to retain. A proposed control-flow-free rewrite does not remove the execution/skip distinction; the authors explain how repeated classification could reveal the fixed importance map. This part is an argument, separate from the measured bypass.

The paper is relevant when evaluating claims that random scheduling, omission or pruning makes physical extraction infeasible. It shows why an adaptive observer's ability to segment and realign traces belongs in the evaluation. The hardware is a microcontroller experiment, with no data-centre accelerator claim.

## Key numbers

- Important subset: 3/25 recovered without preprocessing versus 24/25 with preprocessing; below 50,000 traces (§V-E, PDF p.7).
- Five experiments, each using 50,000 randomly generated inputs/traces (§V-B, PDF p.6).
- Five first-layer neurons; w1–w7 individually evaluated, with preceding weights assumed known (§V-A–B, PDF p.6).

## Methods and limits

Reimplementation, chosen inputs, known network/implementation, power measurement and trace-pattern realignment. Randomly generated importance maps in the bypass experiment; no original trained IaPAM implementation or large vision-model replication. Claims about a control-flow-free variant are analytical. Author code was not executed in this run.
