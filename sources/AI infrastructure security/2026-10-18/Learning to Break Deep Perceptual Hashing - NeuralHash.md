---
type: "source"
kind: "paper"
title: "Learning to Break Deep Perceptual Hashing: The Use Case NeuralHash"
author: ["Struppek, Lukas","Hintersdorf, Dominik","Neider, Daniel","Kersting, Kristian"]
issued: 2022-06-20
publisher: "2022 ACM Conference on Fairness Accountability and Transparency"
link: "https://doi.org/10.1145/3531146.3533073"
doi: "10.1145/3531146.3533073"
arxiv: "2111.06628"
accessed: 2026-10-18
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Client-side content scanning and safeguards"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Learning to Break Deep Perceptual Hashing: The Use Case NeuralHash

**Provenance.** Read authors' FAccT 2022 PDF, especially introduction, §3 experiment and §§7–8 limits/conclusions. DOI metadata verified with bib. Extended preprint arXiv 2111.06628 is another version of this work. Open author copy: https://ml-research.github.io/papers/struppek2022facct_%20hash.pdf. No shadow-library route used.

**Who is behind it.** TU Darmstadt, Max Planck Institute for Software Systems and University of Oldenburg researchers; German BMBF KISTRA/ATHENE support disclosed. They test an extracted NeuralHash component and oppose client-side scanning. This is their own adversarial experiment, not an independent test of Apple's entire proposed reporting pipeline.

## Facts

- Authors explicitly describe the Apple system as "not in production yet" (§1). June 2022; original scope disclosure. ^f1
- Their surrogate database uses 20,580 Stanford Dogs images and attacks the first 10,000 ImageNet test images (§3, Experimental Setup). They force collisions in "about 90%" of images (§3, Results). Same date; original component-level experiment, not an operational innocent-account report rate. The prose value is used; flattened Table 1 was not independently relied on. ^f2
- The study also demonstrates evasion and some image-content inference from "hash values" (§§4–6). It does not show an innocent person passing Apple's second-hash, 30-match and human-confirmation pipeline and being reported. Same date; original study endpoint and stated experimental scope. ^f3

## Views

- Struppek and colleagues argue manipulability and scope expansion make deployment unsafe, and recommend against client-side scanning in its current form (§§7–8). Their concerns include access to the hashing model and targeting databases; they discuss extra server hashing, adversarial training and database controls as mitigations. ^v1

## Summary

The experiment attacks perceptual-image representations rather than their surrounding PSI protocol. Images can collide with chosen hashes, evade a match or reveal limited semantic information through their hashes. These results are relevant to the robustness of shared fingerprints and the distinction between ordinary false matches and adversarial manipulation. Their quantitative collision success cannot be transferred to PhotoDNA or to Apple's complete reporting architecture. The authors' general warnings about framing are broader than their demonstrated endpoint.

## Key numbers

- 20,580 surrogate target images; 10,000 test images; about 90% forced collisions (§3; f2).

## Methods and limits

Extracted component, surrogate content/database and attacker access assumptions. No original CSAM database or production deployment tested. No field precision/recall or confirmed criminal cases.
