---
type: source
kind: paper
title: "Building a high-performance, programmable secure coprocessor"
author: ["Smith, Sean W", "Weingart, Steve"]
issued: 1999-04
publisher: "Computer Networks"
link: "http://dx.doi.org/10.1016/S1389-1286(98)00019-X"
doi: "10.1016/s1389-1286(98)00019-x"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights","Model-weight and datacentre security engineering","Delivery and accreditation of secure AI infrastructure"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "https://www.elsevier.com/tdm/userlicense/1.0/"
csl-type: journal-article
bib-checked: 2026-10-13
---

# Building a High-Performance, Programmable Secure Coprocessor

**Provenance.** Journal metadata from IBM; [author-hosted draft](https://www.princeton.edu/~rblee/ELE572Papers/building_hp_secop.pdf), October 16, 1998 revision, read by hardware reader. Draft and journal version are one work; bibliography pending. Validation endpoint checked separately in [NIST Jan–Feb 1999 News Brief](https://nvlpubs.nist.gov/nistpubs/jres/104/1/j41nbr.pdf), p.121.

**Who is behind it.** IBM design team giving firsthand engineering experience; product developers have a success-reporting perspective. NIST supplies an independent validation-date account.

## Facts
- IBM 4758 required "several-year research and development" and "reached market August 1997" (§1.2, draft p.1), following over fifteen years of prototype lineage. Original product history, reported 1998; exact project start and budget not given. ^f1
- Design includes conductive meshes, potting and a "grounded shield" (§4.2, draft p.11), with battery-powered detection, zeroization, environmental sensors, signed updates and remote authentication (§§4–10). Original manufacturable design description, 1998. ^f2
- NIST records first FIPS 140-1 Level 4 validation in "November 1998" (News Brief, p.121). Original regulator history; approximately 15 months after market entry is our cross-source arithmetic. ^f3

## Views
- Authors caution "no provably tamper-proof system exists" (§4.1, p.10). Their rationale is layered resistance and destructive response, not absolute physical invulnerability. ^v1

## Summary
The 4758 account describes an engineered, manufacturable secure coprocessor rather than a general research agenda. It combines physical detection and response with a programmable software/update architecture. The design's value for SL5 is the attention to integration: sensors must remain powered, secrets must disappear on the relevant event, and software changes must preserve the hardware boundary.

Its schedule evidence has two different clocks. The authors describe several years for the product project, preceded by more than fifteen years of prototype lineage. Separately, market entry in August 1997 precedes NIST's November 1998 Level 4 validation by about fifteen months. Neither interval should be rewritten as the total time required for a new high-assurance AI accelerator.

Library inference: a frontier inference appliance would inherit the need for an always-available response path, accepted environmental behavior and recoverable operational procedures. It would add very different power, cooling, interconnect and memory requirements. The established coprocessor design demonstrates that tamper response can be built and independently validated; it does not demonstrate enclosure feasibility for a dense accelerator rack.

The source provides no numerical development budget or precise start date. It also explicitly rejects an absolute tamper-proof guarantee. Use it as an engineering lineage and build-history analogue, and ask a prospective AI implementer to disclose which mechanisms transfer, which must be redesigned and what acceptance endpoint defines delivery.

## Key numbers
- Several-year project; >15 years prior prototypes (§1.2).
- August 1997 market; November 1998 validation; ~15-month interval (f1/f3).

## Methods and limits
Designer retrospective and selected technical sections; independent validation endpoint, not independent reconstruction of build duration. Draft pagination used; published pp.831–860 not equated to draft pages. Historical FIPS 140-1 is not current FIPS 140-3 status.

## Full-text edition — 2026-10-13

The companion conversion reproduces [this retrieved copy](https://www.princeton.edu/~rblee/ELE572Papers/building_hp_secop.pdf). The opening and bibliographic fields identify the retrieved edition; consult the companion's Converter notes. This may be an earlier manuscript or a later revision than the edition cited by the original facts. Their original citations remain edition-specific; the conversion does not certify agreement across versions. Full-text frontmatter identifies a manuscript edition separately where its title, author list, date or publisher differ.
