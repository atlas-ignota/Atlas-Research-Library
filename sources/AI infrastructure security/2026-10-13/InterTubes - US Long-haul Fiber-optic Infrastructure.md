---
type: source
kind: paper
title: "InterTubes"
author: ["Durairajan, Ramakrishnan", "Barford, Paul", "Sommers, Joel", "Willinger, Walter"]
issued: 2015-08-17
publisher: "Proceedings of the 2015 ACM Conference on Special Interest Group on Data Communication"
link: "http://dx.doi.org/10.1145/2785956.2787499"
doi: "10.1145/2785956.2787499"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Infrastructure attribution, contacts and physical dependencies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
csl-type: proceedings-article
oa-url: "https://dl.acm.org/doi/pdf/10.1145/2785956.2787499"
oa-version: "publishedVersion"
---

# InterTubes: A Study of the US Long-haul Fiber-optic Infrastructure

**Provenance.** Primary public-records cartography study; read [author PDF](https://cs.colgate.edu/~jsommers/pubs/intertubes.pdf), especially §§1–2 and 4. No full text made: its p. 1 ACM notice says server posting/republication "requires prior specific permission and/or a fee." DOI-helper verification completed on 2026-10-13 and returned `retracted: false`; its short Crossref title is retained in the frontmatter, while the paper's expanded title remains in this note.

**Who is behind it.** Authors affiliate with Wisconsin–Madison, comScore, Colgate and NIKSUN. Networking researchers studying resilience and shared infrastructure; their map is a research reconstruction, not an operator's current asset register.

## Facts

- Public carrier maps are supplemented with agency filings, environmental assessments, rights-of-way records and IRU agreements (§2, pp. 2–4): "public records". Original 2015 mapping method. ^f1
- Result: 273 cities/nodes, 2,411 links and "542 conduits" (§2.5, p. 4). Original; provider links can share physical conduits. ^f2
- The map finds 486 conduits shared by at least two providers (§4.2, p. 7): "486 conduits". Original; this is a selected long-haul map, not every US conduit. ^f3

## Views

- Authors judge the map useful for questions that do not require local metropolitan detail, while acknowledging incomplete coverage (§2.5). ^v1

## Summary

InterTubes reconstructs long-haul fiber geography by combining carrier maps with records that disclose routes and sharing. Its workflow starts with geocoded infrastructure, supplements schematic links and checks inferred geometry against public documents. Some validation also relies on alignment with known rights of way or other providers' paths. That is weaker than independent inspection of buried infrastructure.

The paper offers a demonstrated research workflow and a reason to preserve evidence at the level of each inferred connection. A mapped link should identify its source, date and inference method. A common corridor should also preserve possible infrastructure sharing, because multiple provider names can refer to the same physical dependency. The historical sharing count does not establish the current redundancy of any specific campus.

The major boundary is geographic scale. A long-haul map can help find relevant networks and public-record sources, but it does not by itself establish the route into a data-centre building, active circuits, current tenants or an emergency operator contact. Those require additional records and operational confirmation. The authors' own incompleteness statement should remain attached whenever the map informs a claim about containment or resilience.

## Key numbers

f2 distinguishes 2,411 logical/provider links from 542 physical conduits; f3 concerns sharing in that reconstructed map.

## Methods and limits

Manual georeferencing, documentary corroboration and inference from candidate rights of way. Local access largely excluded; wireless and satellite excluded; source ages vary; map incomplete.

## Versions

SIGCOMM 2015 paper and linked author PDF are the same work. Original dataset was advertised through DHS PREDICT; current download availability was not verified.
