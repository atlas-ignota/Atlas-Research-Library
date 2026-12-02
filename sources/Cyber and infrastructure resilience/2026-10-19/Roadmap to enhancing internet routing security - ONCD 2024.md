---
type: source
kind: report
title: "Roadmap to Enhancing Internet Routing Security"
author: ["White House Office of the National Cyber Director"]
issued: 2024
publisher: "White House Office of the National Cyber Director"
link: "https://bidenwhitehouse.archives.gov/wp-content/uploads/2024/09/Roadmap-to-Enhancing-Internet-Routing-Security.pdf"
accessed: 2026-10-19
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["BGP routing security and RPKI deployment"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Roadmap to Enhancing Internet Routing Security

**Provenance.** Official archived September 2024 roadmap, found in the FCC notice's policy trail. Read definitions, measurement cautions, recommendations and emerging technologies. Cover supplies month/year; no day is imputed from the archive URL.

**Who is behind it.** ONCD's interagency policy document, developed with industry and technical-government input. It promotes deployment; background adoption statistics repeat external monitors rather than supply independent measurements.

## Facts
- "ROAs are data objects created by the holders of address blocks"; "ROV is the process" that uses them to filter received announcements (p. 7). As of September 2024; original government explanation grounded in IETF standards. Publication and filtering are distinct actions. ^f1
- Appendix A identifies "forged origin attacks" as a remaining weakness (p. 18). As of September 2024; technical synthesis, not an original incident measurement. ^f2

## Views
- ONCD recommends operator risk plans, resource inventories and ROA publication (pp. 13–14), with service providers additionally deploying ROV and disclosing security practices (p. 15). These are recommendations; the FCC action on p. 13 is described as a proposal. ^v1
- ONCD recommends federal procurement require contracted routing providers to "perform ROV filtering", and that infrastructure grants address routing security (p. 16). The roadmap alone does not establish a binding procurement clause or grant condition. ^v2

## Summary
The roadmap treats routing as a shared security dependency whose risks extend beyond the network that creates a bad announcement. It identifies resource inventories, authorization publication, invalid-route filtering and communication of operating practices as complementary tasks.

Its policy program is broader than the FCC reporting proposal: individual operators should plan, transit providers should help customers publish correct authorizations, and the federal government should use purchasing, grants, agency guidance and research support. Proposed collaborative work is distinct from measured execution.

The measurement discussion is particularly useful. ROA creation can be observed in public repositories, whereas determining which networks perform ROV is harder and can be confounded by upstream filtering. Traffic-weighted authorization coverage is also different from route count. The document's contemporary statistics are historical September 2024 context, not current adoption figures.

Finally, the roadmap acknowledges that origin validation leaves path-security weaknesses. The case for ROV does not imply immunity to origin forgery or every route leak; Appendix A discusses further technologies.

## Key numbers
- No background adoption percentage is retained here as an independent ONCD measurement.

## Methods and limits
Government recommendations and technical synthesis, not an effectiveness evaluation. Read pp. 10–11 for measurement qualifications and p. 18 for the limit of origin authentication.
