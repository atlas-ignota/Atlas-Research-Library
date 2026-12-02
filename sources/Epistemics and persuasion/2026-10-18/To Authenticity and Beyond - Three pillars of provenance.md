---
type: "source"
kind: "paper"
title: "To Authenticity, and Beyond! Building Safe and Fair Generative AI Upon the Three Pillars of Provenance"
author: ["Collomosse, John","Parsons, Andy"]
issued: "2024-05"
publisher: "IEEE Computer Graphics and Applications"
link: "https://doi.org/10.1109/MCG.2024.3380168"
doi: "10.1109/mcg.2024.3380168"
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html (bib metadata; manuscript requires redistribution permission)"
accessed: "2026-10-18"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Content provenance standards, deployment and limits"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# To Authenticity, and Beyond! Building Safe and Fair Generative AI Upon the Three Pillars of Provenance

**Provenance.** Architecture paper found through durability references. Read author manuscript https://www.collomosse.com/pubs/Collomosse-IEEECGA-2024.pdf, especially pp.2–6, cache f964ca9436a9e5cf.txt. DOI verified. Its notice says "republication/redistribution requires IEEE permission" (page footers); no full text is reproduced.

**Who is behind it.** Collomosse is an Adobe Research principal scientist, University of Surrey professor and C2PA task-force leader. Parsons directs Adobe's Content Authenticity Initiative. Acknowledgments cite Adobe/CAI and UKRI/AHRC-funded work. This is an implementer/advocate's architecture account, not an independent deployment evaluation.

## Facts

- The illustrated recovery path combines metadata, "watermark ID" lookup, a manifest repository and a fingerprint anti-spoofing comparison (Figure 3, p.4). As published May/June 2024; original architecture/prototype, not a platform-wide measurement. ^f1
- Fingerprint-only lookup raises discovery, privacy and scale problems: "one cannot tell whether the metadata was stripped, or was simply never present" (p.4, Watermarking to Complete the Triad). Same as-of; authors' explanation of a passive fingerprint's information limit. ^f2

## Views

- Collomosse and Parsons advocate three complementary pillars: signed metadata for detailed provenance, watermarks to signal and route recovery, and fingerprints to check the retrieved record against visible content. They also propose decentralized rights/attribution infrastructure; those economic applications are proposals, not established outcomes. ^v1

## Summary

The paper explains why embedded manifests alone are brittle in ordinary distribution, and how a durable credential can reconnect an asset to externally stored provenance. In the illustrated browser workflow an invisible watermark yields an identifier, a registry resolves it to a manifest, and a visual fingerprint checks the returned association before display. Fingerprints alone require searching every apparently unmarked image, making both load and privacy consequential. The architecture separates recovery from cryptographic verification: a perceptual match is not identical to a hash of the original file. The discussion is valuable for the mechanism behind durable credentials but supplies no representative platform-roundtrip survival rate. Its authors are central promoters and developers of the approach.

## Methods and limits

- Prototype description and cited component methods; no independent end-to-end social-media benchmark read.
- Do not treat a recoverable external manifest as proof the original embedded manifest survived upload.
