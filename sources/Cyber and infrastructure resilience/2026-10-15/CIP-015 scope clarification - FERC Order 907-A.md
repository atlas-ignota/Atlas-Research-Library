---
type: source
kind: legislation
title: "Critical Infrastructure Protection Reliability Standard CIP-015-1 – Cyber Security – Internal Network Security Monitoring - Order No. 907-A, Order on Clarification"
author: ["Federal Energy Regulatory Commission"]
issued: 2025-08-21
publisher: "Federal Energy Regulatory Commission"
link: "https://elibrary.ferc.gov/eLibrary/filelist?accession_number=20250821-3036"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Bulk-power internal network monitoring standards"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Critical Infrastructure Protection Reliability Standard CIP-015-1 – Cyber Security – Internal Network Security Monitoring - Order No. 907-A, Order on Clarification

**Provenance.** Original FERC 192 ¶61,171, RM24-7-002, recovered as the public eLibrary native DOCX and read in full through extracted text. Found following the joint trade associations' clarification request. DOCX extraction drops automatic paragraph numbers/footnotes; section names are used below, and NERC's 2026 petition independently reproduces the operative text with paragraph references.

**Who is behind it.** FERC, with David Rosner as chair and Commissioners Lindsay See and Judy Chang. It responds to separate requests by NERC and APPA/EEI/NRECA. This is an authoritative scope clarification, not a grant of their earlier request to abandon external-access-system monitoring.

## Facts

- FERC grants clarification that "non-CIP assets" remain outside the CIP-networked environment: non-CIP cyber assets, non-PACS controllers and non-EACMS firewalls are out of scope (Discussion, first subsection; ¶5 as reproduced in NERC 2026 petitionp.9). On shared networks, only the in-scope paths among BES Cyber Systems, EACMS, PACS and Protected Cyber Assets are covered, not all corporate traffic. As of August 21, 2025; original determination. ^f1
- FERC confirms PACS-to-PACS-controller communication "is therefore within the scope" while PACS-to-non-PACS-controller communication is excluded (Discussion, controllers subsection; ¶8). As of August 21, 2025; original determination. ^f2
- FERC declined to order a joint FERC-NERC workshop but left a NERC-led conference to industry discretion: "retain the discretion" (Discussion, Technical Conference subsection). As of August 21, 2025; original determination. ^f3

## Views

- FERC judges the expanded boundary sufficiently clear after clarification and retains Order 907's direction. The distinction is between communications among regulated CIP systems and traffic involving unrelated systems sharing their network, not a general corporate-network INSM mandate (Discussion). ^v1

## Summary
The clarification demonstrates a narrower industry success after the broader external-system exclusion failed. The rule continues to require monitoring outside an ESP, but does not cover every packet on a shared segment or every device called a controller. Corporate devices and non-CIP assets stay outside its boundary; PACS controllers that are themselves part of PACS stay in. This boundary subsequently appears in CIP-015-2's explicit exclusions.

For survivability design, the important lesson is to distinguish a protected system's actual dependencies from adjacent traffic. Existing classification labels made this clarification administrable, but the order does not establish that every excluded dependency is harmless under a stronger threat model.

## Key numbers

- August 21, 2025 issuance,56 days after Order 907 (dates; elapsed days calculated).
- No new implementation-cost estimate in this clarification.

## Methods and limits
Legal interpretation; no effectiveness test. Extracted native text has merged words and omitted automatic numbering, so exact punctuation/paragraph references should be checked against the native document before quoting extensively. Do not misread the awkward sentence about non-EACMS firewalls as exempting all intermediate systems classified as EACMS: the surrounding text limits the exclusion to communications involving non-CIP assets.

## 2026-10-16 — codex-1 — gpt-6 (Codex): public-record positions

**Provenance.** Read the original [July 25, 2025 APPA/EEI/NRECA clarification request](https://www.publicpower.org/system/files/documents/20250725%20-%20RM24-7%20-%20APPA-EEI-NRECA%20Request%20for%20Clarification%20on%20INSM.pdf), pp. 1, 3–4. The cover's title misspells clarification and omits APPA, but the body names all three applicants.

- **Fact — original request.** The associations seek exclusion of traffic involving "non-CIP assets" and clarification that generic controller wording does not expand scope to unrelated devices (pp. 3–4). Original petition, July 25, 2025, distinct from FERC's August answer. ^c1politics20261016-f1
- **View — the three associations.** They seek an implementation workshop to secure intended outcomes efficiently (p. 4). This narrower boundary request should not be conflated with their earlier unsuccessful opposition to external EACMS/PACS coverage. ^c1politics20261016-v1
