---
type: source
kind: dataset
title: "IM3 Open Source Data Center Atlas"
author: ["Mongird, Kendall", "Vernon, Chris", "Burleyson, Casey", "Akdemir, Kerem Ziya", "Rice, Jennie"]
issued: 2026
publisher: "Pacific Northwest National Lab (United States)"
link: "https://www.osti.gov/servlets/purl/3017294"
doi: "10.57931/3017294"
accessed: 2026-10-13
license: "Open Database License 1.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Infrastructure attribution, contacts and physical dependencies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: dataset
---

# IM3 Open Source Data Center Atlas

**Provenance.** Existing-location dataset documented by [official application About text](https://immm-sfa.github.io/datacenter-atlas/) and [repository README](https://github.com/IMMM-SFA/datacenter-atlas). Read indexed About text and the README; the application's direct rendering was blank and the DOI landing page failed. No raw-data completeness audit was made.

**Who is behind it.** PNNL's IM3 project is supported by DOE Office of Science research in MultiSector Dynamics. It processes OpenStreetMap information; crowdsourced upstream coverage limits remain.

## Facts

- Existing-site locations were sourced from "OpenStreetMap" (About, existing centres). Original compilation from named upstream data; documented v2026.02.09, layer updated February 9, 2026. ^f1
- README identifies the FCC National Broadband Map as the source for "Fiber density" (Data Layers). Original layer documentation; this is service-provider coverage/density, not conduit geometry. ^f2
- Transmission routes come from HIFLD (README, Data Layers): "Transmission lines". Original layer provenance; an overlay does not prove a facility's serving connection. ^f3

## Views

- The creators describe overlays as "additional data layers that provide context" (About). No guaranteed coverage or actual-connection accuracy is claimed in the text read. ^v1

## Summary

The atlas provides existing data-centre locations and available footprints, together with infrastructure context. Its fiber layer counts providers offering high-speed service in an area. This is a different data object from the conduit maps in the metro-fiber literature. Transmission lines likewise show regional infrastructure rather than a verified edge from a facility to a serving utility asset.

This is a useful starting inventory and screening interface. A future dependency register could retain facility identifiers and geometry from this dataset, then attach specific source records for power and communications. That additional step should be explicit. Finding a facility inside a service area or near a transmission corridor gives a lead to investigate; it does not prove that the facility uses the mapped infrastructure.

The application also displays modeled future sites. These must remain distinct from observed existing locations. A plausible planning location is not an announced project, an operating site or evidence of a present connection. Dataset version and layer vintage should accompany any extracted claim, particularly when combining layers updated at different times. Raw downloads, site omissions and metadata correctness remain untested in this reading. The ODbL terms on existing locations also need to accompany reusable derivative datasets.

## Key numbers

Version v2026.02.09 and February 9 layer update are from the application's existing-data citation. No independently verified total facility count was read.

## Methods and limits

OSM-derived inventory and contextual overlays; no observed contact response, circuit tracing or serving-feeder validation. DOI-helper verification completed on 2026-10-13 and returned `retracted: false`.

## Versions

Original existing-location v1: 2025-06-06, DOI [10.57931/2550666](https://doi.org/10.57931/2550666); current existing-location v2026.02.09: DOI above. The projected-location dataset, DOI [10.57931/3020186](https://doi.org/10.57931/3020186), is a separate modeled work, not another version of this inventory.
