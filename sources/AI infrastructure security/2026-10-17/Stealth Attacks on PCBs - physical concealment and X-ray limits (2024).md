---
type: source
kind: paper
title: "Stealth Attacks on PCBs: An Experimental Plausibility Analysis"
author: ["Kabin, Ievgen", "Schaeffner, Jan", "Sigourou, Alkistis", "Petryk, Dmytro", "Dyka, Zoya", "Klein, Dominik", "Freud, Sven", "Langendoerfer, Peter"]
issued: 2024-09-02
publisher: "2024 IEEE International Conference on Cyber Security and Resilience (CSR)"
link: "https://doi.org/10.1109/CSR61664.2024.10679465"
doi: "10.1109/csr61664.2024.10679465"
accessed: 2026-10-17
license: "https://doi.org/10.15223/policy-029"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware supply-chain implants and component authentication"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Stealth Attacks on PCBs: An Experimental Plausibility Analysis

**Provenance.** Read author's accepted [PDF](https://www.researchgate.net/profile/Zoya-Dyka/publication/384314625_Stealth_Attacks_on_PCBs_An_Experimental_Plausibility_Analysis/links/67a4e9a4461fb56424cc7741/Stealth-Attacks-on-PCBs-An-Experimental-Plausibility-Analysis.pdf) through browser; helper returned 403. Byline checked; bibliographic title verified.

**Who is behind it.** IHP, BTU and German BSI researchers; controlled feasibility work.

## Facts
- Experiments use a nonworking Dell Latitude E6410 motherboard; "none of the manipulations was functional" (§I). As of 2024; original physical demonstrations. ^f1
- Under coil compound, "the IHP chip is not visible, while the Infineon chip is visible." (Fig. 9). IHP also escaped visual identification under a coil housing, unlike NXP (§III). Original radiographic observations, 2024. ^f2

## Views
- Authors regard concealment as feasible; explicitly do not confirm or refute Bloomberg's allegations (§IV). ^v1

## Summary
Small dies and aluminum bond wires can blend into radiographic background. Gold wires make comparators more conspicuous. Optical inspection misses hidden locations.

## Key numbers
- Four chip candidates (Fig. 4). Dimensions are printed beside the figure, but visual alignment was not recovered reliably; no size-to-result mapping claimed here.

## Methods and limits
- No blinded sensitivity/FPR measurement or AI-server board. Fig. 12 is an image-processing illustration, not a fabricated BGA implant. These observations are not a universal X-ray detection floor.
