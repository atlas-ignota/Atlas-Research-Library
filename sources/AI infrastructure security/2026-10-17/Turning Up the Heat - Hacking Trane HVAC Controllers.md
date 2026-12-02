---
type: "source"
kind: "post"
title: "Turning Up the Heat: Hacking Trane HVAC Controllers"
author: ["Zaltzman, Amir"]
issued: "2026-06-09"
publisher: "Claroty Team82"
link: "https://claroty.com/team82/research/turning-up-the-heat-hacking-trane-hvac-controllers"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Datacentre power and cooling management vulnerabilities"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Turning Up the Heat: Hacking Trane HVAC Controllers

**Provenance.** Original Team82 controller research, followed from CISA ICSA-26-071-01; complete article text read. [Trane’s September 2, 2025 release](https://www.trane.com/commercial/north-america/us/en/about-us/newsroom/press-releases/chiller-plant-control-for-data-centers.html), also read, independently establishes SC+ use for data-centre chiller-plant rotation, staging and sequencing. That vendor release is deployment context, not validation of this exploit.

**Who is behind it.** Amir Zaltzman of Claroty Team82, a security vendor’s research team. First-hand reverse engineering and lab tests with coordinated vendor remediation. It describes possible facility impacts; no production datacentre attack or hardware-destruction test is reported. CISA credits Noam Moshe for the coordinated submission; that differs from the article byline.

## Facts

- The root-shell route’s prerequisite is explicit: “SSH service is disabled by default” and the vulnerability is “only exploitable if the service has been manually enabled” (CVE-2026-28252). As of June 9, 2026; original lab research. An exposed controller or its default web interface alone does not establish this root-access route. ^f1
- The diagnostic challenge/response can be calculated without a private secret, and the demonstration caption says “giving us root-level shell access” (CVE-2026-28252). As of June 2026; original lab result, conditional on the enabled diagnostic service. No credentials or key material are reproduced here. ^f2
- A separate HTTP flaw “does not require any authentication” (CVE-2026-28253); the described result is an allocation failure and SIGABORT in the main server. As of June 2026; original controller DoS finding. It is not evidence of stopped chillers or damaged servers in a production facility. ^f3
- Unauthenticated APIs disclose controller/downstream information and cached assets “including floor plans, pictures etc.” (CVE-2026-28254). As of June 2026; original lab findings; the source also describes possible interaction with nested devices without measuring a full facility sabotage outcome. ^f4
- Version scope is internally inconsistent: executive summary says “up to version v5.20.1362”, introduction says “up to version v6.2”, and conclusion recommends “version v6.3 (released March 1, 2026) or later”. As of June 2026; exact article statements, not resolved here. Use the separate CISA note’s explicit product rows and per-CVE remediations. ^f5

## Views

- Team82 argues cooling controls deserve treatment as critical cyber-physical assets and that chaining disclosure, diagnostic access and stored secrets could threaten the wider automation network. These are conditional consequences, with no quantified probability or demonstrated equipment destruction. ^v1

## Summary

The research concerns Trane Tracer SC+ controllers, used to coordinate HVAC and, in Trane’s own product release, data-centre chiller plants. Team82 describes five weaknesses spanning diagnostic authentication, web-server denial of service, unauthenticated information APIs, shared credentials and stored cryptographic constants. The most powerful demonstrated result is root-shell access through a deterministic diagnostic authentication scheme. That route requires an SSH service disabled by default to have been manually enabled.

Other weaknesses do not share that prerequisite. The HTTP denial of service is pre-authentication and concerns the main process handling HTTP/BACnet. Unprotected API routes can expose information about connected building devices and management assets. Claims that an attacker could use these findings to manipulate cooling or cause physical damage are prospective impacts; the article does not show a measured chiller shutdown, equipment-loss experiment or actual data-centre incident.

The write-up’s version descriptions disagree, and its summary can obscure the diagnostic-service condition stated in the detailed section. Cross-reading the accompanying CISA advisory is therefore necessary for affected rows and remediation, while keeping its vulnerability report separate from the researcher’s original laboratory evidence.

## Key numbers

- Five CVEs: CVE-2026-28252 through CVE-2026-28256.
- Three inconsistent article version references preserved in f5; no fleet prevalence or facility damage counts.

## Methods and limits

- Firmware/binary analysis and lab reproduction, including root-shell demonstration and HTTP process failure.
- Image-only secrets are not copied. No operational facility test, attacker event or destruction measurement.
- A disabled-by-default service is material to root access; other paths have separate prerequisites.
