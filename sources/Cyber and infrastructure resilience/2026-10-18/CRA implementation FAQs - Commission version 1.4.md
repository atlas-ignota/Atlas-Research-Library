---
type: "source"
kind: "report"
title: "FAQs on the Cyber Resilience Act"
author: ["European Commission services"]
issued: "2026-09-04"
publisher: "European Commission"
link: "https://ec.europa.eu/newsroom/dae/redirection/document/122331"
accessed: "2026-10-18"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Software supplier security duties and adoption incentives"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
license: "CC BY 4.0"
version: "1.4"
status: "unreviewed"
standing: "noncanonical"
---

# FAQs on the Cyber Resilience Act

## Provenance
Commission's linked implementation FAQ, downloaded as a 66-page PDF; read introduction and section 5, pp. 52–55. Visually checked the page-1 version table: v1.4, 04/09/2026, adds FAQ 5.5. Earlier versions are listed in the same work, not separate notes.

## Who is behind it
Prepared by Commission services. The introduction explicitly says it is not the Commission's official position and the replies are not authoritative. This is an implementation interpretation, not new legislation or adjudication.

## Facts
- The document calls itself a "living document" (p. 1); the version table records 1.4 on 4 September 2026 and addition of FAQ 5.5. As of that version; original document history, row/column visually verified. ^f1
- Section 5.1 says reporting is triggered by awareness, while its examples do not require manufacturers to "monitor such channels" merely to satisfy the reporting obligation (p. 52). As of v1.4; Commission-services interpretation of Article 14; other Annex I duties are separately acknowledged in footnote 9. ^f2
- A zero-day needs reliable evidence of malicious exploitation; good-faith testing without such evidence is outside mandatory notification (5.2, p. 53): "no evidence of previous malicious exploitation". As of v1.4; interpretation of Article 3(42)/recital 68, not an exemption from all vulnerability handling. ^f3
- Legacy products remain reportable even where old build environments, dependencies or staff knowledge no longer exist. For pre-December-2027 products, the FAQ distinguishes notification from other obligations: "not required by the CRA to comply with other obligations" (5.3, p. 54). As of v1.4; services' interpretation of Article 69(3), not proof any old product has been repaired. ^f4
- Both a downstream manufacturer and a separately marketed component's maker can have reporting duties. An integrated vulnerability that cannot be exploited in the downstream product is not reportable by that manufacturer (5.4, pp. 54–55): "cannot be exploited in its product". As of v1.4; interpretation, with upstream handling distinguished. ^f5
- Steward reporting begins "11 December 2027" (5.5, p. 55). As of v1.4; repeats Article 71(2), separately read. ^f6

## Views
- Commission services use these answers to clarify recurring scope and implementation questions; they explicitly reserve authoritative interpretation to the Court of Justice. No confidence estimate, reporting count or compliance-outcome claim is supplied. ^v1

## Summary
Section 5 is particularly useful for existing industrial equipment. It explains that reporting applies to products marketed before the main CRA requirements take effect, even where investigation is difficult because the old engineering environment or expertise has disappeared. That does not impose all later vulnerability-handling duties on the same legacy product. User communication remains a separate Article 14 obligation.

The FAQ also distinguishes discovering a vulnerability from establishing malicious exploitation. Awareness may arise from customers, researchers, threat intelligence or internal monitoring; these examples are not, by themselves, mandatory monitoring channels under the September reporting duty. A zero-day or penetration-test finding alone is insufficient.

For supply chains, the FAQ describes potentially parallel obligations for a component supplier and an integrating manufacturer. This is not a rule that every dependency alert produces an identical downstream report: exploitability in the integrator's actual product matters. July guidance paragraph 218 supplies a further product-specific exploitation qualification. The September addition clarifies the later steward start date, avoiding confusion between a commercial manufacturer using open source and a qualifying steward.

## Key numbers
- v1.4: 4 September 2026, addition of FAQ 5.5 (p. 1, visual check).
- Manufacturer phase: 11 September 2026; legacy-product boundary: 11 December 2027 (5.3, pp. 53–54); steward phase: 11 December 2027 (5.5, p. 55).

## Methods and limits
Read pp. 1 and 52–55, not a substantive review of all FAQ chapters. Full companion preserves the entire document for later use. Interpretative text does not identify actual notifications or establish successful compliance. Check against current legislation and later revisions.
