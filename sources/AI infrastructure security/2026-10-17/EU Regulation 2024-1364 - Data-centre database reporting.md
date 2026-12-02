---
type: "source"
kind: "legislation"
title: "Commission Delegated Regulation (EU) 2024/1364 of 14 March 2024 on the first phase of the establishment of a common Union rating scheme for data centres"
author: ["European Commission"]
issued: "2024-03-14"
publisher: "Official Journal of the European Union"
link: "https://eur-lex.europa.eu/eli/reg_del/2024/1364/oj/eng"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Data-centre registers, discovery and coverage"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Commission Delegated Regulation (EU) 2024/1364 of 14 March 2024 on the first phase of the establishment of a common Union rating scheme for data centres

## Provenance
Primary delegated regulation, found from the Commission's reporting portal. Read Articles 1–6 and Annexes I–IV, especially definitions, deadlines, access rules and fields. Full text: EU Regulation 2024-1364 - Data-centre database reporting - Full text. For the subsequently adopted public-label and geographic-field changes, see [[EU data-centre public labels and reporting amendment - September 2026]]; its effective date is not certified here.

## Who is behind it
European Commission rule implementing the Energy Efficiency Directive. It establishes reporting design, not independently verified data quality. Its secrecy provision is contested in [[How Big Tech wrote secrecy into EU data-centre law]].

## Facts
- The screen is "installed information technology power demand of at least 500 kW" (Article 1). Article 2(14) defines installed demand as the sum of nominal network, server and storage power in the computer-room area; this is IT equipment power, not total cooling-plus-IT facility draw. Original rule; as of 2024 instrument read 2026-10-17. ^f1
- First database submission: "By 15 September 2024, then by 15 May 2025" and annually thereafter (Article 3(1)); records cover the immediately previous calendar year, so the first reporting year is 2024 and its activity year is 2023. National reporting schemes transmit where established; otherwise operators submit directly. Original timetable. As of the identified edition (read 2026-10-17). ^f2
- Confidential identification fields include facility name, owner/operator names and contact addresses, "Local Administrative Unit Code (LAU code)", type, entry-into-operation month/year and electrical/cooling redundancy (Annex I). LAU identifies the municipality; owner/operator contact addresses are not necessarily the facility's street address. Original field definitions. As of the identified edition (read 2026-10-17). ^f3
- Annex II collects installed/rated IT demand, total and computer-room floor area, total/IT energy, grid functions/battery capacity, water, heat, cooling/refrigerant and renewable metrics, server/storage ICT capacity and traffic. Its server indicator is "the sum of the SERT active state performance or equivalent" (§2(a)), not an inventory of GPUs or AI workloads. Original field specification. As of the identified edition (read 2026-10-17). ^f4
- Article 5(3) gives each Member State its territorial facility records; (4) gives the Commission all records. Article 5(5) says authorities "shall keep confidential all information and key performance indicators for individual data centres" communicated under Article 3. Original access rule. As of the identified edition (read 2026-10-17). ^f5
- Public Annex IV fields are national/EU counts, size distributions, installed IT demand, total energy/water and PUE/WUE/ERF/REF averages by type/size. Article 5(2) says "at Member State and Union level". Names, operator addresses and individual performance rows are not mandated public database outputs. Original publication specification. As of the identified edition (read 2026-10-17). ^f6
- Article 3(2) permits specified first-period technical omissions with explanations; (3) permits incomplete colocation ICT coverage for the first two periods, requiring its floor-area coverage estimate. The phrase "first two reporting periods" matters when treating reported ICT capacity as complete. Original transitional provisions. As of the identified edition (read 2026-10-17). ^f7

## Views
- The Commission presents the scheme as a basis for evidence-based planning and sustainability comparisons (recital 11); this is policy purpose, not a tested undeclared-facility detection claim. ^v1

## Summary
This instrument creates a geographically organized authority-held reporting database and prescribes an aggregate public view. It contains useful facility identifiers and capacity/performance fields, but protects the individual records from public disclosure. Its IT-demand definition and municipal LAU code are important for interpreting what authorities can locate. The schema distinguishes enterprises, colocation and co-hosting; it also explicitly accommodates missing first-period metrics and partial colocation hardware information. Server performance and storage totals are coarse indicators, rather than a complete accelerator manifest or evidence of a particular AI deployment. The initial database cycle covers 2023 activity reported in 2024. Later obligations remain annual. Actual first-cycle participation and data quality are documented separately in the first technical report and COM(2026)500.

## Key numbers
- At least 500 kW installed IT demand; first submission 15 September 2024; subsequent annual date 15 May (Articles 1, 3).
- Annex IV bins: 100–500 kW; 500–1,000 kW; 1–2 MW; 2–10 MW; >10 MW. The below-500 bin accommodates reporting beyond the EU minimum; it does not lower Article 1's threshold.

## Methods and limits
Legal/schema reading, not a database penetration test or coverage audit. Do not conflate authorities' database access, national operator-publication duties and public aggregates. September 2026 changes are identified in the Commission report; this note preserves the requested 2024 instrument.
