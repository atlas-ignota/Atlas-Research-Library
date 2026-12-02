---
type: source
kind: webpage
title: "UK and Allies urge critical sectors to improve defences against Russian intelligence targeting"
author: ["National Cyber Security Centre"]
issued: 2026-07-13
publisher: "National Cyber Security Centre / GCHQ"
link: "https://www.ncsc.gov.uk/news/uk-and-allies-urge-critical-sectors-to-improve-defences-against-russian-intelligence-targeting"
accessed: 2026-10-19
license: "Crown copyright; Open Government Licence v3.0"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial cyberattacks and manual service continuity"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# UK and Allies urge critical sectors to improve defences against Russian intelligence targeting

**Provenance.** Original government announcement found by following attribution forward from January reports. Read complete article in the helper extraction and browser. Full text: NCSC formal attribution of Poland energy attack - July 2026 - Full text. Site [terms, Use of website content](https://www.ncsc.gov.uk/section/about-this-website/terms-and-conditions) explicitly apply OGL v3.0 unless otherwise indicated; no different article notice found.

**Who is behind it.** UK NCSC, part of GCHQ, announcing a joint state attribution and related defensive advisory. Authoritative for the attribution decision, but underlying intelligence and confidence methodology are not released here. The page also promotes UK security-assurance programs.

## Facts

- NCSC announces that the UK and EU member states "formally attributed the December 2025 attack on Poland’s energy grid to Russia’s FSB Centre 16" (unheaded body, paragraph following sanctions announcement). Original announcement of a government decision dated July 13, 2026; not a new public forensic demonstration. ^f1
- NCSC maps Centre 16 to aliases including Berserk Bear, Dragonfly, Ghost Blizzard and Static Tundra (body, paragraph beginning Centre 16). Quote: "Centre 16, also known as Berserk Bear". Original government actor mapping, as of July 13, 2026. ^f2

## Views

- NCSC says full attacker success could have left 500,000 civilians without electricity (same attribution paragraph). This is an official counterfactual, with no calculation or service scenario supplied. It is neither an observed outage nor the same measure as CERT's nearly half-million large-CHP heat customers. ^v1

## Summary

The article supplies a later and more specific government attribution than Tusk's January reference to groups linked to Russian services. NCSC explicitly links the December 2025 Poland energy incident to FSB Centre 16 and says the UK and EU member states made that attribution. The companion [[EU statement on Russia cyber ecosystem - July 2026]] refers to Centre 16 sabotage of Polish infrastructure including CHP plants, but does not itself name the December date.

This is a state attribution record. It should stand alongside CERT's infrastructure-overlap assessment and ESET's medium-confidence attribution of the data-wiping component to Sandworm. It does not disclose evidence that independently resolves every intrusion stage, establish that only one actor participated, or provide a restoration history. Its broader router-hygiene advisory describes global Centre 16 activity; those general methods should not all be assigned to the Polish intrusion without incident-specific evidence.

## Key numbers

- 500,000 civilians potentially losing electricity, counterfactual only (attribution paragraph); no actual disconnected-customer count.

## Methods and limits

- Government announcement; underlying intelligence, attribution confidence scale and counterfactual modeling are not supplied.
- No device inventory, replacement/reflash quantities, site identities or communication/control recovery times.
