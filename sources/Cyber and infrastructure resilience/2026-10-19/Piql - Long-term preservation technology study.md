---
type: "source"
accessed: "2026-10-19"
areas: ["Cyber and infrastructure resilience"]
topics: ["Long-term digital preservation and integrity checking"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Piql. Long-term preservation technology study"
author: ["Sabliński, Jędrzej","Trujillo, Alfredo"]
issued: "2021"
publisher: "Archeion"
link: "https://doi.org/10.4467/26581264ARC.21.011.14491"
doi: "10.4467/26581264arc.21.011.14491"
license: "CC BY-NC-ND 4.0"
tier: 2
---

# Piql. Long-term preservation technology study

**Provenance.** Original vendor technology description, Archeion122, pp. 13–32. DOI verified. Relevant article pages read in the Polish State Archives' complete issue PDF after the article-only download failed certificate validation.

**Who is behind it.** Both authors are affiliated with Piql, the preservation-system vendor. The published technical description is useful for equipment and format requirements; it is not independent validation of the vendor's long-life claims.

## Facts

- Human-readable control metadata can be read with "a light source and a loop" [sic] (§2.1.3, p. 18). Original2021 design description; this does not mean that a loupe directly decodes digitally encoded file content. ^f1
- Digital retrieval uses scanning and decoding. The described reader includes mechanics, customized optics, LED illumination, a12K camera and a computer (§2.3, p. 22: "a high-performance computer"). Original2021 implementation. ^f2
- The authors say decoding/file-assembly source code is written on film and publicly available (§2.3, p. 23: "The code is written on the piqlFilm in readable format"). They identify boxing and afs repositories. Original vendor description; future reconstruction was not independently tested here. ^f3
- The claim of decoding after more than 1,000 years cites Norner's *Test Rapport (TR) for Longevity of the Photographic film P1 from Kodak*, project2222160, dated26October2021 (§3, p. 25, note13: "after more than 1000 years"). This repeats a test-report conclusion; the underlying report was not located/read. ^f4

## Views

- The authors argue human-readable recovery instructions make film self-contained. They recommend controlled storage and protective packaging (§5.3, pp. 28–29); this is a vendor's preservation design, not evidence the needed future engineering capacity will survive. ^v1

## Summary

The paper separates visual information, digitally encoded frames and control information on the same film. Digital readback involves locating frames, scanning, decoding, reassembling files and checking checksums. The design attempts to preserve instructions for rebuilding that process, but microscopes or loupes alone do not automatically yield the digital files.

The longevity claim is attributed to another work. That distinction matters because the public article gives a fuller retrieval architecture than it gives ageing data. Existing [[Data storage for the coming generations - Norner testing]] records the laboratory's public conditional projection; this article identifies the specific2021 report that would be needed to audit samples, conditions, endpoints and uncertainty. Those two accounts are not two independent replications.

## Key numbers

- More than 1,000 years is a cited projection (p. 25; f4), not elapsed observation.
- 12K camera is a reader specification (p. 22; f2), not an ageing endpoint.

## Methods and limits

- Vendor technical description; no independently reproduced reconstruction exercise or raw ageing dataset retained.
- Film material, processing, packaging, conditions and decoding capability are separate dependencies.
- This article does not establish Arctic World Archive's inspection or retrieval-success record.

## Versions

[Official issue PDF](https://archiwa.gov.pl/wp-content/uploads/2022/02/ARCHEION_122_2021.pdf); [article PDF](https://ejournals.eu/pliki_artykulu_czasopisma/pelny_tekst/7e57e35c-0d70-4e59-8795-8780b724b348/pobierz). Existing related works: [[Secure Data for the Future - A Risk Assessment]] and [[A risk assessment of the Piql Preservation Services]].
