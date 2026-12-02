---
type: source
kind: paper
title: "Characteristics of Metro Fiber Deployments in the US"
author: ["Mani, Sathiya Kumaran", "Hall, Matthew Nance", "Durairajan, Ramakrishnan", "Barford, Paul"]
issued: 2020
publisher: "IFIP Network Traffic Measurement and Analysis Conference"
link: "https://dl.ifip.org/db/conf/tma/tma2020/tma2020-camera-paper35.pdf"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Infrastructure attribution, contacts and physical dependencies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Characteristics of Metro Fiber Deployments in the US

**Provenance.** Primary metropolitan fiber mapping study; read [author PDF](https://onrg.gitlab.io/pub/TMA2020-MetroFiber.pdf), particularly §II and scope caveats, after the publisher route failed. The full-text pass on 2026-10-13 successfully downloaded and checked the publisher's ten-page PDF, including the data-source appendix.

**Who is behind it.** Microsoft, Oregon and Wisconsin researchers. Most maps come from providers; Telecom Ramblings helps find them. Independent positional ground truth is unavailable.

## Facts

- Study assembled 204 maps spanning 368/381 lower-48 metropolitan statistical areas (§II, p. 2): "204 maps". Original; 2020 publication. ^f1
- These represent conduit geometry, rather than individual strands (§II footnote 2, p. 2): "metro fiber conduit". Original description. ^f2
- Added locations include 1,184 data centres and 6,224 PoPs (§II, p. 2): "DCs (1,184)". Original compilation; city-only locations were excluded from analysis. ^f3
- Most map timestamps are older than publication: the appendix identifies the "last full audit date of Aug, 2017", while selected Table V entries were updated in 2018 (pp.9–10). Original dataset documentation; 2020 publication, chiefly 2017 map audit with specified later updates. ^f4

## Views

- Authors warn: "nor can we assure the objective accuracy of our maps" (§II, p. 2). Their audit checks transcription against source maps. ^v1

## Summary

This work moves from the long-haul scale of InterTubes to metropolitan conduit geography. Researchers import KML or transcribe maps into GIS and audit the resulting geometry against originals. They add data-centre and point-of-presence locations, allowing comparisons between facilities, population and mapped infrastructure. The broad metropolitan coverage is useful but does not imply a complete census of deployed conduits.

The study suggests a tractable first layer of a facility-dependency programme. Published carrier maps and their source URLs can identify candidate infrastructure, while source-format and geocoding records help others reproduce the work. However, an accurate transcription can reproduce an inaccurate or schematic original. It also cannot establish which individual strands, services or contracts an operator currently uses.

An emergency connection register would therefore need a second layer: records explicitly connecting a named facility to its access infrastructure, followed by confirmation of operating status. The paper's data-centre locations provide candidates for that validation rather than proving all of their connections. Geographical coverage, positional accuracy, circuit use and completeness should remain separate measures. The source's city-only exclusions are particularly relevant when a downstream map presents an apparently precise facility point: coordinates assigned for convenience must not be promoted into evidence of a building-level connection.

## Key numbers

f1–f3: 204 maps, 368/381 metropolitan areas, 1,184 data centres and 6,224 PoPs. Counts describe the assembled dataset.

## Methods and limits

Provider-origin maps; manual GIS conversion; audit against originals. No comprehensive ground truth, strand capacity, tenant linkage or verified campus access census. Publication in 2020 does not mean all maps were measured in 2020: the appendix dates the last full audit to August 2017, with selected 2018 updates (f4).

## Versions

[Publisher PDF](https://dl.ifip.org/db/conf/tma/tma2020/tma2020-camera-paper35.pdf), [NSF copy](https://par.nsf.gov/servlets/purl/10177233) and author PDF are the same work. No DOI was located in this session.
