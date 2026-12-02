---
type: "source"
kind: "paper"
title: "Applying Model Checking to Critical PLC Applications: An ITER Case Study"
author: ["Fernández Adiego, Borja","Darvas, Dániel","Blanco Viñuela, Enrique","Sallai, Gyula","Prieto Diaz, Ignacio","Lee, Gisik","Avinashkrishna, Bhimavarapu","Gaikwad, Yogesh","Sreekuttan, Sailaraj","Pedica, Riccardo"]
issued: 2018
publisher: "Proceedings of the 16th Int. Conf. on Accelerator and Large Experimental Control Systems"
link: "http://jacow.org/icalepcs2017/doi/JACoW-ICALEPCS2017-THPHA161.html"
doi: "10.18429/JACOW-ICALEPCS2017-THPHA161"
license: "CC BY 3.0"
tier: 2
bib: verified
accessed: "2026-10-12"
areas: ["Cyber and infrastructure resilience"]
topics: ["Formal verification of industrial and embedded control software","Formal verification effort and specification intent"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Applying Model Checking to Critical PLC Applications: An ITER Case Study

**Provenance.** Read [proceedings PDF](https://accelconf.web.cern.ch/icalepcs2017/papers/thpha161.pdf), pp.1792–1796. Conference 2017; later CERN-GSI bibliography identifies proceedings publication January 2018. `bib` was run on 2026-10-12 on the DOI: it verified the title, year, all ten authors' full names and no retraction, replaced the publisher "JACoW, ICALEPCS2017 proceedings" with the proceedings title, changed the link to the jacow.org DOI landing page and upper-cased the DOI prefix (DOIs are case-insensitive); it printed no licence, so the PDF's CC BY 3.0 notice stands. Bib lists the authors alphabetically after the first and garbles one name as "Darvas, DÃ¡Niel"; the byline order checked against the PDF and the spelling "Darvas, Dániel" are kept.

**Who is behind it.** CERN/BME verification researchers and PLC/protocol engineers from ITER contractors IBERINCO, Mobiis, Tata Consultancy Services and Vitrociset; firsthand development account.

## Facts

- The PLC model joins fail-safe and standard HIOC blocks: “about 1,500 lines” and more than 150 variables (§PLC Program Modelling, p.1794). Original 2017 project measurements. ^f1
- Checks found wrong message-order and ignored-abort traces, but “the SCADA implementation” was excluded (§Verification Results, p.1795). Original 2017 findings; domain experts still needed to classify them. ^f2
- Complete verification was “still in progress” (§Conclusions, p.1796). Original 2017 status; no deployment completion established here. ^f3
- A reduced nuXmv check returned in “29 seconds” (§Verification Results, p.1795). Original 2017 measurement; manual simplifications also required. ^f4

## Views

- Authors favor treating communication as an untrusted black channel while specifying PLC behavior and operator checks (§High-Integrity Communication Protocol). This is a safety-integrity approach; the paper does not establish attacker authentication. ^v1

## Summary

ITER's HIOC mechanism lets operators mask or force interlocks during exceptional operations. CERN checked the PLC-side implementation and discovered unexpected protocol traces. The project was still resolving whether particular counterexamples reflected implementation errors, requirement gaps or verification imprecision.

Library reading: this is a relevant component to investigate because maintenance and override paths can defeat a correctly functioning protection algorithm. Verifying only the normal trip behavior would miss the authority and sequencing rules that determine when protection is disabled. A useful specification should therefore include override entry, cancellation, timeout, reset and return-to-protection behavior.

The black-channel design moves assurance obligations to endpoints and procedures. A PLC theorem can establish how messages are interpreted, but an operator or compromised supervisory system may still issue a syntactically valid dangerous command. A cyber-resilience claim would require an explicit authorization property, an enforceable control on override authority and consideration of malicious insiders.

Checking the two PLC blocks jointly is also more informative than checking each independently with unrelated input assumptions. A proposed pilot should trace the result through the deployed endpoints and identify the external components still trusted.

The source is evidence that formal checking exposes useful interface corner cases. Its unresolved project status prevents using it as evidence of a fully verified ITER interlock deployment.

## Key numbers

- Approximately 1,500 SCL lines; >150 variables; one reduced nuXmv check returned in 29 seconds (§§Modelling, Results, pp.1794–1795).

## Methods and limits

PLCverif, nuXmv and CBMC; documented vendor functions reimplemented for modeling. Manual integer-width reductions and external unverified tools constrain the assurance claim.
