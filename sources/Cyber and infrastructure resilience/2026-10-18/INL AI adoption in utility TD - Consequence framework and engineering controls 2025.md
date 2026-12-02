---
type: "source"
kind: "report"
title: "Adoption of AI in the Utility T&D Sector: Use Cases, Consequence, Assessment and Benefits"
author: ["Stewart, Emma", "Yockey, Patience Christina", "Stolworthy, Remy Vanece", "Culler, Megan Jordan"]
issued: "2025-08-24"
publisher: "Office of Scientific and Technical Information (OSTI)"
link: "https://doi.org/10.2172/2997112"
doi: "10.2172/2997112"
report-number: "INL/RPT-25-87526-Revision-0"
accessed: "2026-10-18"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Cyber-informed engineering adoption and delivery"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Adoption of AI in the Utility T&D Sector: Use Cases, Consequence, Assessment and Benefits

**Provenance.** Read conceptual risk, consequence and engineering-control sections of the official PDF. DOI lookup matches the work and supplies August 24; retrieved title pages say September 2025 and name DOE Grid Deployment Office. Bibliographic agency field is preserved without treating it as the funding account. Full-text archive is wanted pending reuse-basis review.

**Who is behind it.** Emma Stewart, Patience Yockey, Remy Stolworthy and Megan Culler at INL, operated by Battelle Energy Alliance. DOE-sponsored consequence analysis, using secondary industry examples; not experimental validation.

## Facts

- The framework maps risks to application-specific physical consequences through "consequence-driven engineering controls" (section 7, p.36). As of the September edition; original analytic framework, not a measured assurance result. ^f1

## Views

- The authors state: "A lone AI agent should never hold sole responsibility for critical functions" (section 7, p.36). They recommend independent traditional controls, manual override and safe-mode behavior; these are proposed safeguards, without demonstrated utility-wide adoption. ^v1
- They argue that corrupted inputs/models and lost operator understanding can make AI dependence consequential (sections 4-5). The outcome depends on architecture, timing and authority, rather than model accuracy alone. ^v2

## Summary

The report compares detection, forecasting and control applications and recommends matching safeguards to consequences. It treats AI outage, wrong output and latency as distinct pathways to physical harm. Its value is the engineering framework; deployment examples need separate verification.

## Methods and limits

Conceptual comparison, not attack testing. The Entergy outage-count paragraph has a mismatched SPP citation; CAISO pilot sourcing is unclear. Table 3's LLM label contains OWASP ML risk identifiers. Flattened consequence tables were not visually checked, so no cell-specific severity is retained. Read [original PDF](https://inl.gov/content/uploads/2026/02/Adoption-of-AI-in-the-Utility-TD-Sector.pdf).

## 2026-10-18 — codex-2 fulltext — gpt-6

Downloaded and identified the official 52-page PDF and inspected its conversion, including an image-only cover. The working conversion is not retained in the published library: no report-specific open licence or public-republication permission was established. [OSTI's Copyright guidance](https://www.osti.gov/disclaim) says that materials lacking an explicit statement should be treated as copyright-protected (Copyright section; checked October 18, 2026). This contractor-authored report is not established to be a U.S. Government Work. Full-text is unavailable for public republication; the original PDF remains linked and the substantive summary is retained. ^c2ft-20261018-archive

### Provenance and edition detail

The prescribed DOI lookup again matches this work and dates its record August 24, 2025. Its machine-generated author list includes the sponsoring office and laboratory; frontmatter now lists the four human authors shown on the actual manuscript title pages. The graphical cover says "Rev 4." and "Aug 2025" (physical PDF p. 5), whereas the outer and internal title pages say September 2025. These dates describe the retrieved package and are not treated as a newly established release chronology. The figure-heavy cover had only a stray glyph in the helper's text layer and was recovered by rendering. ^c2ft-20261018-edition

### Summary from this reading

The report presents consequence analysis as a way to select and constrain utility AI. It distinguishes the location and ownership of an implementation from the criticality of its job: a tool for customer communications and a controller that can change grid conditions need different safeguards. Its central decomposition asks what happens when an AI application becomes unavailable, produces wrong output, or responds too late. Those failures are then connected to physical and organizational consequences, including the size and duration of outages, safety, equipment integrity, privacy, economic damage and operators' ability to understand the system (§§4–5, printed pp. 26–33).

The authors also score the consequences of not adopting AI, arguing that manual workload and slower response can become risks as grid complexity grows (§6). These comparisons are qualitative judgments, not observed causal estimates. Their heatmap and examples are explicitly sensitive to architecture, environment and reliance; a ranking should not be transferred unchanged between utilities.

The engineering-control section calls for manual override, conservative fallback, redundancy and monitoring that can keep operations safe if an AI service fails (§7, printed pp. 35–38). The recommendations favor staged use, operator training and continuing validation (§8). The quoted 99% pilot example in that section is an illustrative criterion, not an achieved reliability result. The report is consequently useful as a design framework and catalogue of questions. Its deployment examples and vendor references remain secondary evidence, and archiving the report does not verify those examples or demonstrate that the proposed safeguards are installed.

### Key numbers

- Three performance dimensions—availability, accuracy, and speed/delay—structure the consequence analysis (§5, printed pp. 30–32; physical pp. 34–36). These are framework dimensions, not measured rates. ^c2ft-20261018-dimensions
- The report labels §8's guidance as its top ten recommendations (printed pp. 38–41; physical pp. 42–45); no tested acceptance threshold or measured deployment effect is established. ^c2ft-20261018-recommendations

### Methods and limits from this reading

Conceptual risk decomposition and secondary examples. Table 9 was read against the rendered page for conversion only; other table cells and Appendix A's colour gradations were not substantively audited. The complete report was retrieved, but its working conversion is outside the published library. This pass's substantive reading concentrated on §§4–9 and edition/conversion checks.
