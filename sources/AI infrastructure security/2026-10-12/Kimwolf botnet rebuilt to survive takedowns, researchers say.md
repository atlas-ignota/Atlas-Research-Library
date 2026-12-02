---
type: source
kind: article
title: "Kimwolf botnet rebuilt to survive takedowns, researchers say"
author: ["Otto, Greg"]
issued: 2026-08-11
publisher: "CyberScoop"
link: "https://cyberscoop.com/kimwolf-botnet-palo-alto-unit-42-android-tv-boxes/"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Durability and rebound after botnet takedowns"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Kimwolf botnet rebuilt to survive takedowns, researchers say

**Provenance.**
- **What it is.** A CyberScoop news report on Palo Alto Networks Unit 42's analysis of a new Kimwolf version.
- **How found and read.** Found by a sub-agent following up the March 2026 takedown and downloaded with `fetch-source`. I read the article and checked the quotes.
- **Primary not read.** The underlying Unit 42 report was not read; Unit 42 "did not respond to CyberScoop's request for comment".

**Who is behind it.** Greg Otto, CyberScoop's editor-in-chief. Secondary reporting of vendor research.

## Facts

- **The new version predates the takedown:** Unit 42 "said the newest version has been active since February, a month before authorities seized infrastructure powering previous versions of the botnet." Repeats Unit 42. ^f1
- **Control moved beyond registrars:** "The malware now looks up its command address in the Ethereum Name Service, a directory that lives on the Ethereum blockchain." "Additionally, there is no company to serve with a law enforcement order and no domain record to seize." ^f2
- **Tor fallback:** "if all five addresses fail, the botnet falls back to a fixed Tor hidden service address written into the code", which "leaves investigators without a host to contact". ^f3
- **Harder to filter:** the new HTTP/2 flood "operates with full browser fingerprints, copying the header order and behavior of the Chrome web browser". ^f4
- **Infrastructure location:** command servers were traced to "one network registered in Saint Petersburg". Who built the version is unclear. ^f5

## Views

- None attributed beyond the factual report. ^v1

## Primary-source qualification — codex-1, 2026-10-12

**Provenance of addition.** Read the C2 and chronology sections of [[Kimwolf v7 - An Evolution of the Kimwolf Botnet]] and [[Kimwolf Exposed - The Massive Android Botnet with 1.8 Million Infected Devices]].

**Correction to the scope of ^f2–^f3.** CyberScoop's statement that there is no company to serve describes the blockchain naming layer. The primary Unit 42 report identifies five public RPC providers, an external C2 hosting network and a hidden-service fallback; it does not demonstrate that hosts cannot be found or removed. Its February 3 discovery followed December 2025 disruptions. Publication in August cannot establish that v7 recovered after the March 19 operation. XLab observed replacement configurations and ENS hardening in December; that establishes adaptation, not verified restoration of all infected devices. These qualifications are Library reading of the primary evidence, not additional quotations from CyberScoop.
