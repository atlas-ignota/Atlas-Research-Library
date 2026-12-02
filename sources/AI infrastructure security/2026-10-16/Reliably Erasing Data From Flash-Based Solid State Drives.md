---
type: "source"
kind: "paper"
title: "Reliably Erasing Data From Flash-Based Solid State Drives"
author: ["Wei, Michael","Grupp, Laura M.","Spada, Frederick E.","Swanson, Steven"]
issued: 2011
publisher: "USENIX"
link: "https://www.usenix.org/conference/fast11/reliably-erasing-data-flash-based-solid-state-drives"
original: "https://www.usenix.org/events/fast11/tech/full_papers/Wei.pdf"
venue: "9th USENIX Conference on File and Storage Technologies (FAST 11)"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Reliably Erasing Data From Flash-Based Solid State Drives

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://www.usenix.org/events/fast11/tech/full_papers/Wei.pdf.

## Who is behind it
UC San Diego researchers; partly NSF-funded; evaluate their proposed mechanisms.

## Facts

- Twelve devices; eight ATA-SECURITY reporters; one encrypted device unverifiable; four of seven evaluable implementations reliable. Exact wording: "only four" (§ 3.2.1, PDF p.5). As of 2011 study; original hardware experiment ^f1
- One tested drive retained about 1% after 20 full-drive passes; historical result, not current prevalence. Exact wording: "about 1% (1 GB)" (§ 3.2.2, PDF p.6). As of 2011 study; original hardware experiment ^f2

## Views

- Authors favor verifiable built-in erasure. Weight: direct chip-level recovery challenges controller acknowledgments; their proposed FTL extensions were performance-tested in simulation, not deployed drives (§§ 3.1,4.4). No numerical confidence in these recommendations was established by this import. ^v1

## Summary
Wei and colleagues investigate SSD sanitization below the normal drive interface using fingerprinted data, dismantled devices and raw flash access. This exposes cases in which a command or overwrite sequence does not remove every digitally recoverable remnant. Device support, implementation behavior and whether an encrypted device can be evaluated are distinct denominators. The work also distinguishes whole-device and single-file erasure, with recovery methods that can underestimate remnants. These are direct experiments on historical devices and firmware, rather than a present-day fleet estimate. The proposed controller mechanisms have a separate simulation-based evaluation. The study supports validating storage behavior below a success acknowledgment, while leaving analog remanence, key retirement and inventory of off-device copies as separate assurance problems.

## Key numbers

- Twelve drives; eight report ATA-security support; one encrypted drive cannot be evaluated, leaving seven evaluable implementations, four reliable (§ 3.2.1, PDFp.5). One drive retains about1% after twenty overwrite passes (§ 3.2.2, PDFp.6).

## Methods and limits
Fingerprint writes, drive dismantling and raw flash reads test digital remnants. Historical devices/firmware; not current-fleet prevalence. Analog remanence and reliable encryption-key destruction remain outside validated coverage (§§ 2.2,3.2.4).
