---
type: source
kind: report
title: "Automated road transport systems: elements for characterizing remote intervention functions"
author: ["DGITM/DMR/TUD (French Ministry for Transportation)"]
issued: 2024-01-25
publisher: "French Ministry for Transportation (DGITM), ecologie.gouv.fr"
link: "https://www.ecologie.gouv.fr/sites/default/files/documents/DGITM-Remote_intervention-2024-EN_1.pdf"
accessed: 2026-10-12
tier: 2
areas: ["Robotics and autonomous weapons", "AI policy and governance"]
topics: ["Remote assistance for driverless vehicles", "Robot behaviour under latency and loss of link"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Automated road transport systems: elements for characterizing remote intervention functions

**Provenance.**
- A 29-page "Methodological document" dated 25 January 2024 from DGITM/DMR/TUD. It sits in France's "Automated road mobility National strategy" series under "Safety demonstration framework".
- The dot's link (…/DGITM-Remote_intervention-2024-EN.pdf) now returns HTTP 404. The English edition is at the link above.
- The French original, "Systèmes de transports routiers automatisés : éléments de caractérisation des fonctions d’intervention à distance" (dated "le 25 janvier 2024"), is at https://www.ecologie.gouv.fr/sites/default/files/documents/DGITM-Fonctionnalites_intervention_a_distance-2024-VF-logo.pdf.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole English edition with `fetch-source`, apart from the appendix 2–3 diagrams, which are images. It also fetched the French original and compared three passages.
- All four of the draft's quotes held.
- Quotes below come from the English edition, typos included, with page numbers from that edition. The French original is given in brackets where it matters.

**Who is behind it.**
- DGITM is the French Ministry for Transportation directorate that writes automated-road-transport rules, and DMR/TUD is its unit. The document interprets the ministry's own legal framework, but it is not law.
- "This document, of a methodological nature, has no binding purpose and does not commit, at this stage, a position of the French Ministry for Transportation (DGITM)" (Preamble, p. 1). The French reads "n’a pas de portée règlementaire" [has no regulatory scope].
- The appendices reproduce industry taxonomies: SAE/AVSC's 2023 remote assistance best practice, and diagrams from beti and from DriveU.auto, a company "developing a connected supervision platform" (Appendix 3).
- No funding or interest issues apply.

## Facts

- **Legal definitions as of January 2024 (§1, p. 3).** DGITM summarizes three texts:
  - Decree No. 2021-873 defines remote intervention as action by an authorized person outside the vehicle "To activate or deactivate the system, to give instructions to perform, modify, interrupt a maneuver, or to acknowledge maneuvers proposed by the system", or to change the route or stopping points.
  - Ordinance No. 2021-443 provides that "any remote intervention can only be carried out by an authorized person, holder of the driving license corresponding to the category of vehicle in question".
  - Under EU Regulation 2022/1426, the remote intervention operator "shall not drive the fully automated vehicle and the ADS shall continue to perform the dynamic driving task".
  ^f1
- **EU assessment must cover remote-side failures (§1, pp. 4–5).** Summarizing Annex III of Regulation (EU) 2022/1426, DGITM reports these requirements:
  - scenarios must include "remote capability issues, for example, absence of the remote intervention operator";
  - the type-approval assessment must cover "errors or misunderstandings of the remote operator";
  - it must also cover operational safety in relation to the off-vehicle infrastructure and the remote operator, including "loss of connectivity".

  This repeats the EU regulation, which was not itself read. ^f2
- **Link failure is a serious failure (§3.2g, p. 14).** "a failure or functional insufficiency of the connectivity support between the automated driving system and the remote operator, affecting its ability to complete the missions (maneuver instructions and acknowledgments, changes of stops and routes) , constitutes a serious failure requiring a safety action". The French reads "relève d’une défaillance grave devant donner lieu à mise en sécurité" [constitutes a serious failure that must lead to placing the system in a safe state]. ^f3
- **More remote interventions bring cyber risk (§3.2g, p. 14).** Multiplying remote interventions on off-board interfaces "presents in particular, in addition to the cognitive load issues for the operator, specific cybersafety risks". The French reads "risques spécifiques de cybersécurité" [specific cybersecurity risks]. ^f4
- **"Related" functions can still matter for safety (Preamble; §3.2).** Some functions outside the legal definition "nevertheless present significant safety issues" (Preamble). Passenger communication is one example: "The national regulatory framework (ARTS decree) does not mention communication and assistance to passengers among remote intervention functions" (§3.2j, p. 15). ^f5
- **Passenger stop button (§3.2j, p. 16).** Under the draft "urban shuttle" decree as summarized, a passenger safety stop request outside a station stops the vehicle "at a maximum of 30 seconds after its activation, unless the passenger safety stop request is acknowledged by the operator before this period". ^f6
- **Splitting tasks between operators (§4, p. 19).** The proposed test is what information and controls one operator needs "concomitantly during a decision to react to a danger (which can be estimated, on average, at 1 second)". Splitting such functions between two people "could generate risks of inconsisten decision" [sic]. Two vehicles, however, can be split between two operators "since there is no direct short-range interaction between the two vehicles". ^f7
- **Scenario framework (§5, pp. 21–22).** Remote intervention enters scenarios "As a response to a traffic hazard, a failure or a functional insufficiency" and "As a source of failure or functional insufficiency". The framework distinguishes operator actions "at the stop or during driving". A request can come from the system, the remote operator or a passenger. This section "is limited to remote intervention stricto-sensu, excluding the related functions analyzed in part 3 above". ^f8

## Views

- **DGITM: remote intervention belongs in the safety case.** "If the the system relies on remote intervention to operate safely, it must be integrated in the safety demonstration of the system" (Preamble, p. 1). ^v1
- **DGITM: remote changes to ADS perception only at standstill (tentative).** "one possibility would be to consider" that an operator acting on the ADS's perception "can only do so in the absence of any maneuver, i.e. post-MRM shutdown and/or before system activation", unless the remote sensors are separate and redundant (§3.2b, pp. 10–11; §3.3). ^v2
- **DGITM: police and first responders are not remote intervention.** Interactions with law enforcement and priority vehicles "are not intended to be considered as remote intervention" (§3.2h, p. 14). The remote operator remains responsible for any resulting instruction. ^v3
- **DGITM's own caveat on completeness.** "The list of functions below corresponds to the initialization state of this document. It may be enriched later" (§3.2, p. 8). ^v4

## Summary

France permits automated road transport systems (shuttles and similar services on defined routes) to be supervised by remote operators. French law defines "remote intervention" narrowly: activating or deactivating the system, instructing, modifying, interrupting or acknowledging manoeuvres, and changing routes or stops, while the automated system keeps doing all of the driving. This DGITM working document asks which of the many other things a supervision centre does fall inside that legal category, and which fall outside but still matter for safety.

It works through eleven function families:
- commercial operations;
- environment monitoring and "enhanced perception";
- changes of operating mode or ODD (operational design domain);
- vehicle-state monitoring;
- non-driving vehicle functions;
- loading and unloading;
- connectivity and off-board components;
- communication with police and emergency services;
- communication with infrastructure operators;
- passenger assistance;
- alert management.

Many fall outside the legal definition, but the document repeatedly says such functions belong in the safety demonstration. It proposes criteria for which tasks must stay with the one operator handling a hazard (what is needed within about one second of reacting to danger). It also proposes scenario layers in which remote intervention can be a cause of failure as well as a response to one.

The useful points are two. A loss of the operator link that prevents the operator's missions is classed as a serious failure requiring the system to be made safe. And EU type-approval, as DGITM summarizes it, expects scenarios with an absent remote operator, operator error and loss of connectivity. The document offers no staffing ratios, failure rates or test results. It is a regulator's conceptual groundwork, explicitly non-binding and described as an initial version.

## Key numbers

- Eleven function families analysed (§3.2, items a–k).
- About one second for a decision to react to danger, used as the bundling criterion (§4, p. 19).
- At most 30 seconds before an unacknowledged passenger stop request halts the vehicle outside a station (draft decree as summarized, p. 16).
- Tactical remote decisions operate "of the order of a hundred meters for 10 seconds of warning in traffic at 30 to 50 km/h" (§3.2a, p. 9).
- 29 pages in the English edition.

## Methods and limits

- **Conceptual analysis.** It contains no empirical data, failure rates or staffing ratios.
- **Not binding, not final.** The document is non-binding and in its "initialization state". Later French or EU amendments after January 2024 were not checked.
- **Translation.** The English edition is a translation with typos. Its phrase "no binding purpose" renders "pas de portée règlementaire".
- **Narrow scenario scope.** The scenario section covers only remote intervention in the strict sense, not the related functions, and excludes approach routes and remote driving outside the predefined route (§5).
- **Industry framings unchecked.** The appendices reproduce industry taxonomies without assessing them.
