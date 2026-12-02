---
type: "source"
kind: "article"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Supplier backdoors and post-incident integrity reforms"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "The Athens Affair"
author: ["Prevelakis, Vassilis","Spinellis, Diomidis"]
issued: "2007-07"
publisher: "IEEE Spectrum"
doi: "10.1109/mspec.2007.376605"
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
link: "https://doi.org/10.1109/MSPEC.2007.376605"
---

# The Athens Affair

**Provenance.** DOI verified. Read [author PDF](https://www.prevelakis.net/Papers/IEEE-SpectrumJuly07.pdf), pp. 26–33, through parallel reader and checked extracted passages. [Publisher version](https://spectrum.ieee.org/the-athens-affair). Reproduction permission unverified.

**Who is behind it.** Security academics reconstruct parliamentary depositions, documents and interviews; not the original investigators. Attribution remains unknown.

## Facts
- Runtime patches hijacked Ericsson AXE interception, concealed targets and suppressed logs (pp. 29–31). "periodic dumps" exposed rogue executables, reverse-engineered into about 6,500 PLEX lines (p. 31). Original reconstruction from investigators' accounts. ^f1
- Timeline (pp. 28–29): installation in three exchanges August 4–10, 2004; fourth exchange used for tests October 27–29; SMS failure January 24, 2005; Ericsson identified unauthorized code March 4; isolation March 7/removal order March 8; disclosure February 2, 2006. Quote anchor: "4–10 Aug". About seven months to identification; calculated, not time to public disclosure. ^f2
- Four switches and roughly 100 target phones were involved (pp. 27–28). "no one has found any recordings" (p. 27). Installed-system reach, selected targets and recorded calls differ. ^f3

## Views
- Authors criticize lost logs and premature removal, which prevented tracing live shadow phones (p. 32). ^v1

## Summary
Operational failure prompted vendor dump analysis and reverse engineering; neither routine review nor journalism initially detected the tap. Exact entry access and perpetrators remain unproved.

## Key numbers
Four switches; about 100 targets; 6,500 reconstructed lines.

## Methods and limits
P32 dates deactivation March 7, whereas narrative/timeline give March 8: retain discrepancy. ADAE separately identifies 106 numbers.
