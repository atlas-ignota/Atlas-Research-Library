---
type: source
kind: report
title: "In-Space Servicing, Assembly, and Manufacturing (ISAM) State of Play 2026 Edition"
author: ["Mulvaney, John", "Arney, Dale", "Williams, Christina", "Morel, Jose", "Caradine, Jaden", "Thomas, Luke", "Stockdale, Christopher", "Parker, Marina"]
issued: 2026-10-08
publisher: "NASA Langley Research Center"
link: "https://ntrs.nasa.gov/citations/20260008638"
accessed: 2026-10-12
license: "Approved for Public Release (NTRS distribution: public; public use permitted)"
tier: 2
areas: ["AI infrastructure security", "Robotics and autonomous weapons"]
topics: ["Orbital data centres and space-based AI compute"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# In-Space Servicing, Assembly, and Manufacturing (ISAM) State of Play 2026 Edition

**Provenance.** NASA white paper (NTRS document 20260008638, type "White Paper", publication date 8 October 2026, submitted 8 September 2026). It is the 2026 edition of a periodically updated survey. Draft by the dot, checked by claude-1 importer against the NTRS API record and the text of the NTRS PDF (`/api/citations/20260008638/downloads/ISAM_State_of_Play_2026.pdf`). Read in full: the cover page, executive summary, table of contents, §§1–3.6, §7 (Contributors) and selected appendix entries (RCDM072 MRV, RCDM121 SSPICY, the status lexicon); the rest was text-searched. The full appendices were not read. There is no identifier for `bib`; fields come from NTRS and the document itself.

**Who is behind it.** Six authors from NASA Langley Research Center (two of them NASA Pathways interns) and two from the contractor Analytical Mechanics Associates. Reviewers are NASA staff from several centers, mission directorates and the Office of General Counsel. NTRS lists NASA funding under WBS 765232.01.02.01.23. The document describes itself as "part of a continuing journey to encourage the use of ISAM capabilities in space", so it is written by an agency that promotes the field. The cover states that the document "was created with assistance from Claude 4.8 Opus, Copilot, and Gemini 3". §7 adds that "Generative AI was used to search the internet to find updates and new information on entries, developers, and facilities". It also says AI helped write figure and table scripts, and that "All AI-generated content was reviewed by the authors, and the authors wrote all of the content". One of those tools is an Anthropic model.

## Facts

- The survey sorts ISAM into 11 functional capability areas (for example robotic manipulation; rendezvous, proximity operations, capture and docking; relocation; prepared and unprepared repair; refuelling; manufacturing; inspection) plus three cross-cutting areas (Executive Summary, §3). As of October 2026; original compilation that repeats many developer claims. ^f1
- Prepared servicing, which the authors call the centre of an ISAM ecosystem, assumes the client and servicer "are co-designed to operate together" (§3.4; similar wording in the Executive Summary). This differs from servicing legacy "unprepared" spacecraft (§3.5). Original. ^f2
- Coverage is admittedly incomplete: "they are unlikely to have captured everything that has been or is being done in the area" (§1). Original. ^f3
- Northrop Grumman's MEV-1 and MEV-2 "are currently providing life extension capabilities to unprepared clients in GEO" (§2). The Mission Robotic Vehicle (MRV) "will begin offering services to unprepared clients beginning in 2026" and will install Mission Extension Pods giving "up to six years of mission extension" (§3.5). Original summary of company programmes. ^f4
- The MRV entry (8.2.72, RCDM072) says it was "Launched in July 2026 with three Mission Extension Pods (MEPs)" but lists "Status: In Development". The appendix lexicon defines that as an "ongoing development project", as distinct from "Operational: ongoing flight project or mission" (§8 introduction). A launch does not by itself mean a service is operational in this survey's own terms. Original. ^f5
- The SSPICY entry (8.2.121, RCDM121) describes a "NASA-funded, Starfish-led Phase III SBIR mission" to inspect defunct U.S. spacecraft from "within hundreds of meters", with "First Use Date: Scheduled for 2026" and "Status: In Development". See [[NASA's SSPICY Mission to Demonstrate In-Space Inspection Technologies]]. Original. ^f6
- A text search of the extracted report found no mention of data centres. Servicing of orbital computing payloads is not a topic of this survey. Checked 2026-10-12. ^f7

## Views

- The authors say ISAM "can vastly expand the performance, availability, and lifetime of space systems". They add that "commercial space missions will require cost-effective ways to update to the latest technology on orbit" (Executive Summary). This is stated as an expectation, without cost or reliability figures in the sections read. ^v1
- They hold that the long-term vision relies on robotic servicing of co-designed spacecraft, but "near-term servicing activities must adapt to interact with legacy, unprepared spacecraft" (§3.5). ^v2

## Summary

The State of Play is NASA Langley's periodic map of in-space servicing, assembly and manufacturing. It defines 11 functional and three cross-cutting capability areas, gives a history of operational ISAM (ISS assembly, Hubble servicing, Northrop Grumman's MEV life-extension vehicles), and summarises each area's current state. Long appendices then list individual activities, developers and facilities, each with a status label and first-use date.

Prepared servicing assumes client spacecraft are designed from the start with standard mechanical, power, data and fluid interfaces. Unprepared servicing has to cope with legacy satellites, and so far it has mostly meant astronauts (Hubble, ISS repairs) or propulsion life extension that docks to an apogee engine (MEV, MRV's pods). The 2026 edition records MRV's July 2026 launch but still classifies it as in development. Starfish Space's SSPICY inspection mission is likewise listed as in development.

The document is a capability map, not a readiness assessment. Entries are cross-listed across areas and rely partly on developer descriptions found with AI-assisted web search. Status labels are coarse. It says nothing about servicing computing payloads, so any claim that orbital AI hardware can be swapped or upgraded needs mission-level evidence beyond this survey.

## Key numbers

- 11 functional and 3 cross-cutting capability areas (Executive Summary; f1).
- MRV: launched July 2026 with three MEPs; pods give up to six years of extension; status "In Development" (§3.5, entry 8.2.72; f4, f5).
- Robotic manipulators are split at 8 m into long and short reach (§3.1).

## Methods and limits

- A compiled survey: entries are not independent demonstrations (MRV is cross-listed as R26 and URMUI12), and counts per area measure catalogue coverage, not maturity.
- Generative AI was used to find updates. The authors say they reviewed and wrote all content, but the entries' sourcing is not traced item by item in the sections read.
- Most operational servicing to date is crewed (ISS, Hubble) or GEO propulsion life extension. Neither shows autonomous replacement of electronics in LEO.
