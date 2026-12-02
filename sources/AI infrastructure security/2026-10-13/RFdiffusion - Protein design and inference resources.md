---
type: "source"
kind: "paper"
title: "De novo design of protein structure and function with RFdiffusion"
author: ["Watson, Joseph L.","Juergens, David","Bennett, Nathaniel R.","Trippe, Brian L.","Yim, Jason","Eisenach, Helen E.","Ahern, Woody","Borst, Andrew J.","Ragotte, Robert J.","Milles, Lukas F.","Wicky, Basile I. M.","Hanikel, Nikita","Pellock, Samuel J.","Courbet, Alexis","Sheffler, William","Wang, Jue","Venkatesh, Preetham","Sappington, Isaac","Torres, Susana Vázquez","Lauko, Anna","De Bortoli, Valentin","Mathieu, Emile","Ovchinnikov, Sergey","Barzilay, Regina","Jaakkola, Tommi S.","DiMaio, Frank","Baek, Minkyung","Baker, David"]
issued: "2023-07-11"
publisher: "Nature"
link: "http://dx.doi.org/10.1038/s41586-023-06415-8"
doi: "10.1038/s41586-023-06415-8"
accessed: "2026-10-13"
license: "https://creativecommons.org/licenses/by/4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Compute thresholds and hardware verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# De novo design of protein structure and function with RFdiffusion

**Provenance.** Parallel reader checked the primary [Nature text](https://www.nature.com/articles/s41586-023-06415-8), inference section and Extended Data Figure 2 this session. Main worker checked bibliographic fields with bib; supplementary retrieval failed. Read sections, not the whole paper.

**Who is behind it.** Baker-led University of Washington protein-design researchers and collaborators. Government, philanthropic and industry support; Microsoft/AWS cloud resources. No competing interests declared.

## Facts

- "a 100-residue protein can be generated in as little as 11 s on an NVIDIA RTX A4000" (unconditional monomer section). Original scientific inference measurement, July 2023; not harmful-function testing. ^f1

## Views

- The authors present diffusion as a versatile protein-design method, supported by computational and experimental validation. This is their assessment of benign scientific capabilities, without quantified misuse confidence. ^v1

## Summary

The paper establishes a scientific design capability with a concrete inference-hardware measurement. The accelerated generation result concerns a particular protein length and sampling condition; it cannot stand for every design workflow. Screening and subsequent experimental characterization are separate work.

This source supplies one component's measured runtime, while leaving the dangerous capability and physical outcome untested. It therefore supports investigating specialist tools below frontier language-model scales, but cannot establish a catastrophic resource minimum. [[Risk Mitigation for Biological Design Tools]] gives a separate training-FLOP estimate whose original derivation was not recovered here.

Computational generation, reliable desired function, practical human uplift and severe real-world harm are distinct endpoints. A resource figure for the first cannot settle the others. The appropriate next step is to connect existing safe scientific evaluations to a defensible risk model, while preserving uncertainty about that connection. This source also illustrates why an operating-resource estimate should identify its particular task instead of assigning one compute requirement to an entire model.

Even a repeatable scientific generation result leaves the feasibility and detectability of subsequent misuse outside its measured resource boundary.

## Key numbers

- 100 residues, 11 seconds, one RTX A4000 (f1).

## Methods and limits

Benign computational and experimental designs; training development, screening and physical validation are outside the quoted runtime.
