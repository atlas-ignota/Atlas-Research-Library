---
type: source
kind: paper
title: "Computer Vision for Hardware Trojan Detection on a PCB Using Siamese Neural Network"
author: ["Piliposyan, Gor", "Khursheed, Saqib"]
issued: 2022-10-25
publisher: "2022 IEEE Physical Assurance and Inspection of Electronics (PAINE)"
link: "http://dx.doi.org/10.1109/paine56030.2022.10014967"
doi: "10.1109/paine56030.2022.10014967"
accessed: 2026-10-17
license: "https://doi.org/10.15223/policy-029"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Hardware supply-chain implants and component authentication"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Computer Vision for Hardware Trojan Detection on a PCB Using Siamese Neural Network

**Provenance.** Read [Liverpool's accepted manuscript](https://livrepository.liverpool.ac.uk/3164978/1/PAINE-2022_CR%20ver.pdf); visually checked Tables I and IV. Bib verified the title but returned `retracted: unknown`: retraction check could not complete.

**Who is behind it.** University of Liverpool researchers; internally funded engineering project.

## Facts
- The implants were synthetic: "The HTs have been added with the help of Flip library" (§IV, p. 4). One unnamed PCB photographed 101 times supplied a reference and backgrounds for 7,500 digitally contaminated images. As of 2022; original experiment. ^f1
- Table I groups surface areas as 4–9, 15–50 and 280+ mm²; Table IV reports respective effective accuracies 95.1%, 95.6%, 96.1%, overall 95.6% (§VI, pp. 4, 6). Quote: "effective accuracy of 95.6%" (§VII). Original 2022 results. ^f2

## Views
- Authors propose inexpensive optical inspection with a trusted reference; sub-4-mm² detection remains future work (§VII). ^v1

## Summary
A 12-megapixel camera, controlled lighting, image registration/subtraction and Siamese classifier detect pasted component images. “Effective accuracy” multiplies suspicious-region detectability by classifier accuracy; it is not independently measured deployment recall.

## Key numbers
- Sizes and accuracies above: Tables I/IV, checked against page images.

## Methods and limits
- No physical malicious circuit, named server-board model, external-board validation or separately reported overall false-positive rate. A single-board image experiment cannot establish AI-server inspection performance.
