---
type: source
kind: standard
title: "NIST Cloud Computing Forensic Reference Architecture"
author: ["Herman, Martin", "Iorga, Michaela", "Salim, Ahsen Michael", "Jackson, Robert H", "Hurst, Mark R", "Leo, Ross A", "Mishra, Anand Kumar", "Landreville, Nancy M", "Wang, Yien"]
issued: 2024-07-30
publisher: "National Institute of Standards and Technology (U.S.)"
link: "http://dx.doi.org/10.6028/NIST.SP.800-201"
doi: "10.6028/nist.sp.800-201"
report-number: "NIST SP 800-201"
accessed: 2026-10-12
license: "Not subject to copyright in the United States"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Forensic preservation of GPU clusters and agent runtimes"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# NIST Cloud Computing Forensic Reference Architecture

**Provenance.** Official final report; read the PDF's challenge inventory, methodology, dataset and conclusion, following the vault's SOF feasibility research. [PDF](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-201.pdf). Bibliography verified against the DOI record on 2026-10-12 (not retracted); that record omits the first author, Martin Herman, who is named on the title page and in the PDF's "How to Cite", so he is kept in `author`; the title keeps the document's capitalisation. On 2026-10-12 the full-text pass checked f1, f2 and v1 against the PDF: f1 and f2 match; v1's location was corrected from "§4, pp.11–16" to the passages that actually encourage customisation (Executive Summary p.1, §5 p.17, §6 p.20), with §4 (pp.11, 16) kept as supporting; Key numbers were extended with located counts. Full text: NIST Cloud Computing Forensic Reference Architecture - SP 800-201 - Full text.

**Who is behind it.** NIST and cloud-forensics working-group specialists, including commercial and university contributors. Consensus architecture guidance; no GPU-cluster experiment.

## Facts

- The dataset combines 62 challenges and 347 capabilities into "21,514 challenge-capability pairings" (§5, printed p.17). July 2024; original expert mapping, not performance trials. ^f1
- Collection challenges include "Locating and collecting volatile data" (§2, p.7). July 2024; repeats [NIST IR 8006](https://doi.org/10.6028/NIST.IR.8006), not separately read here. ^f2

## Views

- NIST encourages tailoring its reference architecture to the deployment: users should "modify or customize NIST’s initial dataset for their specific situations and needs" (§5, p.17; also Executive Summary, p.1, and §6, p.20); §4 adds that "a different architecture of choice can be used" (p.11) and the method can be applied to other capability-challenge sets (p.16). Numerical confidence is unstated. ^v1

## Summary

The report maps forensic obstacles to architectural functions so designers and investigators can identify missing capabilities. Distributed artifact location, clock alignment, provenance and provider trust belong in readiness assessments. An architectural mapping does not establish that collection succeeds during an incident.

In more detail: the NIST Cloud Computing Forensic Science Working Group takes the 62 cloud forensic challenges it had already catalogued in IR 8006, grouped into nine categories (architecture, data collection, analysis, anti-forensics, incident first responders, role management, legal, standards, training), and crosses them with the 347 functional capabilities of the Cloud Security Alliance's Enterprise Architecture, which NIST uses only as a convenient example. For each of the 21,514 pairs the group asked whether overcoming the challenge would make a cloud forensic investigation of that capability easier. A flowchart first sorts challenges and capabilities into technical and non-technical groups and returns NO for mismatched pairs, deliberately keeping the mapping narrow so that broad issues such as training do not mark nearly every capability as affected. The result is a YES/NO mapping table, published as a downloadable workbook, plus a generic/quasi/specific label for each challenge according to how many capabilities it touches.

The report presents this as both a method and an initial dataset, aimed at cloud architects asking how forensics-friendly their design is, at investigators deciding what to expect in a cloud case, and at customers questioning providers. Users are told to delete, add or replace challenges and capabilities to suit their own systems. NIST expects the architecture to change over time and says methods for quantifying impact are still to come. The challenge list is a ready checklist (volatile data, multi-tenant integrity, cross-provider correlation, timestamp synchronisation, provider trustworthiness as first responder). The mapping itself is a readiness aid. It does not test whether evidence can actually be obtained.

## Key numbers

- 62 challenges and 347 capabilities (§5, p.17); their product matches ^f1.
- 21,514 challenge-capability pairings evaluated (§5, p.17); see ^f1.
- Mapping Table of 347 rows by 62 columns (§4, p.12).
- IR 8006 originally listed 65 challenges; 3 were deleted as obsolete, and the original numbering (FC01–FC65) is kept (§5, p.17).
- Nine challenge categories (§2, p.7); seven CSA EA domains (§3, p.10).

## Methods and limits

Expert classification; not measured acquisition latency, reconstruction accuracy or first-hour evidence survival. The YES/NO entries are working-group consensus judgements, made through a flowchart that rules out cross-group pairs (technical vs non-technical) before the main question is asked. That choice makes the mapping narrow on purpose and may understate broad effects. Impact is not quantified (only generic/quasi/specific labels), and the capability set comes from one architecture (CSA EA v1.1), which NIST says it uses for convenience. §5 says pairs were evaluated "using the flowchart in Fig. 1"; the flowchart is Fig. 2, so this looks like a slip in the text.
