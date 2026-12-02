---
type: source
kind: webpage
title: "Low-Cost, Plug-and-Play Data Diodes for Protection and Monitoring of DoD Facility Equipment"
author: ["Fend Incorporated","U.S. Army Corps of Engineers, Engineer Research and Development Center, Construction Engineering Research Laboratory"]
publisher: "Environmental Security Technology Certification Program"
link: "https://serdp-estcp.mil/projects/details/30717e9d-8325-43fd-a813-6396ae5f7ff6/ew19-5156-project-overview"
report-number: "ESTCP EW19-5156"
accessed: 2026-10-12
tier: 2
areas: ["Cyber and infrastructure resilience", "AI infrastructure security"]
topics: ["Software-independent grid protection"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# DoD facility data diode demonstration — ESTCP EW19-5156

**Provenance.** Official ESTCP project overview read in full, found while checking DoD precedents for physical cyber constraints. No publication date is visible; issued omitted. The programme's [award news account](https://serdp-estcp.mil/newsitems/details/52aed797-e5f1-4f75-b0f9-0432d7419669) is another account of this project, not a separate work.

**Who is behind it.** Fend's product was evaluated by a team including Fend and USACE ERDC-CERL. ESTCP publishes the programme account. Government participation supports relevance, but vendor involvement and commercial benefit limit independence.

## Facts

- The device "provides physically-enforced one-way data transfer" (Technology Description). Original project account accessed October 12, 2026; architectural claim, not a claim that all surrounding systems are immune. ^f1
- Testing included sustained collection from running building systems, multiple controller protocols and "reverse direction penetration tests" (Technology Description). Original test description, same as-of basis. ^f2

## Views

- The project reports successful outbound transfers and blockage of malicious transmissions, while warning: "Data diode technology may not be appropriate for system designs requiring a two-way connection." (Demonstration Results). Attributed to the project team/ESTCP; no independent audit or quantified confidence on this page. ^v1

## Summary

DoD's demonstration programme provides a concrete precedent for engineering cyber protection around a physical constraint. The project moves monitoring data outward while preventing the reverse communication path, and reports testing with controller protocols and live building-system data. Its boundary is narrower than a general assertion that facility controls cannot be compromised.

A one-way monitoring interface can block inbound commands through that interface, but does not itself supply an independent transformer trip function. It leaves local controllers, other communication paths, power supplies and maintenance access to be analyzed separately.

The programme page supports the feasibility of a physically constrained cybersecurity approach in DoD facilities. It does not demonstrate funding through ARMOR, ERCIP or DCIP, nor authorize every protective relay project. Library inference: use ESTCP as a possible demonstration partner for a specified independent-protection architecture, while obtaining a separate construction funding instrument for deployment.

The account also illustrates why a physical guarantee should be stated at the interface where it applies. The presence of processors elsewhere does not automatically defeat a one-way physical link, nor does that link protect every controller function. Library inference: the analogous electrical proposal should define exactly which dangerous operation its independent protection prevents, and test that operation under the assumed compromise.

## Key numbers

No verified per-device procurement price, award amount or deployment count in the page read. Do not import a target price from summaries without reading the final report.

## Methods and limits

Functional, long-term monitoring and reverse-penetration tests are described qualitatively. The linked results-table image and underlying final report were not independently inspected; no table scores claimed. One-way communication protection differs from physical electrical protection and from a system-wide guarantee.

## Engineering schedule addition — 2026-10-13

**Reading basis.** Read the programme's [2021 award account](https://serdp-estcp.mil/newsitems/details/52aed797-e5f1-4f75-b0f9-0432d7419669) and [2020 poster](https://s3.us-gov-west-1.amazonaws.com/sepub-demo-0001-124733793621-us-gov-west-1/s3fs-public/documents%2FDunn-Symposium2020Poster.pdf) as versions/accounts of the existing project, through the parallel reader.

- Award account says the "project kicked off in August 2019" and gives an April 2022 "estimated completion date" (programme-history/completion paragraphs). Functional, Army TSMO/Navy CSTB tests and field demonstrations were reported by the 2021 award: roughly two years to reported demonstrations, with a ~32-month planned programme; actual April 2022 completion was not verified. Original programme retrospective, as of award account. ^f3
- The award account reports existing high-assurance connections often above "$100,000" and Fend at "one twentieth" of that cost (cost paragraph). Original programme/vendor comparison, as of 2021; no exact paid procurement price or cost breakdown. ^f4
- Poster p.3 labels "Schedule and Milestones": hardware preparation September 2019–January 2020; penetration testing March–April 2020; field installation September–October 2020; accreditation activities through April 2022. Original 2020 plans, not actual dated completion results. ^f5

The architecture enforces direction of transfer; it does not cap permitted outbound bytes. Final report, numerical results-table image and a verified transfer-to-production date remain missing.

