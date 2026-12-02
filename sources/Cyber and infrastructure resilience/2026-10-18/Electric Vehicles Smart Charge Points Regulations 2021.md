---
type: "source"
kind: "legislation"
title: "The Electric Vehicles (Smart Charge Points) Regulations 2021"
author: ["United Kingdom"]
issued: "2021-12-15"
publisher: "The Stationery Office"
link: "https://www.legislation.gov.uk/uksi/2021/1467/contents"
report-number: "SI 2021/1467"
license: "Crown copyright; Open Government Licence v3.0 for legislation.gov.uk content, subject to exceptions"
tier: 1
accessed: "2026-10-18"
areas: ["Cyber and infrastructure resilience"]
topics: ["Electric-vehicle charging attacks, grid models and recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The Electric Vehicles (Smart Charge Points) Regulations 2021

**Provenance.** Read the [official as-made instrument](https://www.legislation.gov.uk/uksi/2021/1467/pdfs/uksi_20211467_en.pdf), particularly regulations 1-4 and 10-13 and Schedule 1. Found through the named UK safeguards. This note separates enacted requirements from later SSES/large-load-controller proposals; it does not claim observed compliance. No enacted replacement was located in the current-status search on 18 October 2026.

**Who is behind it.** UK statutory instrument under the Automated and Electric Vehicles Act 2018. Government's primary legal text, with an explanatory note that is not itself operative law. Commercial implementation and enforcement outcomes require other evidence.

## Facts

- The instrument was made on "15th December 2021" (cover p.1). Original legal record; this is the making date. ^f1
- Regulation 1 and the cover give commencement as "30th June 2022" (pp.1-2). Original legal record; this differs from the later security compliance date. ^f2
- Schedule 1 requirements need not be met for chargers "sold before 30th December 2022" (regulation 4(2), p.4). Thus the separate security sales requirement begins 30 December 2022. Original law, as made 2021. ^f3
- The application excludes "public charge points" and "rapid charge points" (regulation 3(1), p.3); rapid means at least 50 kW. Other exclusions cover non-smart cables, pre-30-June-2022 sales, exports and private non-business sales. Workplace points are treated separately from general public points. Original legal scope, 2021; no universal installed-fleet retrofit obligation follows. ^f4
- Regulation 11 requires capability for a random delay "up to 1800 seconds", normally configured to "up to 600 seconds"; the maximum can be changed remotely (p.6). The defined relevant times include start and increase/decrease of electricity flow (regulation 11(4), pp.6-7). Original requirements, 2021; these are delay ceilings, not fixed minimum waiting times. ^f5
- The default delay does not operate when "it is providing response DSR services at the relevant time" (regulation 11(3)(c), p.6). Consumer override and equivalent randomization are also exceptions; response DSR is defined in regulation 2 as remotely signalled direct control by someone other than the owner/end-user (p.3). Original legal exceptions, 2021. ^f6
- Schedule 1 requires appropriate protection against "harm to, or disruption of, the electricity system" (paragraph 1, p.9). Other paragraphs address unique credentials, verified updates/boot, encrypted outgoing communications, API/input validation, disabled unused interfaces, tamper protection and security logs. Regulation 13 requires a seller compliance statement and technical file (p.7). Original legal duties, 2021; no numerical per-backend MW cap is specified in these provisions. ^f7

## Views

- The explanatory note frames smart functions and randomization as means to avoid simultaneous charging pressure (pp.22-23). The operative text's response-DSR and override exceptions mean this should not be represented as an unconditional independent hardware barrier to synchronized commands (analyst reading of f5-f6). ^v1

## Summary

The instrument regulates the sale of relevant smart charge points for cars and vans in Great Britain. It combines scheduling and smart-control capabilities with security requirements and a configurable randomized delay. Scope and timing are central: public and rapid points are excluded, and the security sales condition has a later date than general commencement.

The delay is commonly summarized as ten minutes, but the law provides a range up to ten minutes, capability up to thirty minutes, remote changes to the maximum, and specified bypasses. Fast response DSR is deliberately exempted. A survivability analysis therefore needs to examine which authority can invoke those modes and how implementation protects the randomization and security functions.

Schedule 1 expressly includes electricity-system protection, rather than only personal privacy. Nevertheless, the text does not assign a maximum aggregate electrical capacity to one manufacturer or controller, measure fleet control, or establish that vendors complied. Proposed large-load-controller NIS duties and later heating-appliance rules are separate instruments/stages; see their source notes.

## Key numbers

- Commencement 30 June 2022; security sales condition 30 December 2022: f2-f3.
- Delay ceilings 600/1,800 seconds; rapid charger exclusion at 50 kW or above: f4-f5.

## Methods and limits

As-made legal-text reading and current-status search, not enforcement evaluation or consolidated amendment audit. Random-delay requirements do not quantify the MW change a grid can safely absorb.
