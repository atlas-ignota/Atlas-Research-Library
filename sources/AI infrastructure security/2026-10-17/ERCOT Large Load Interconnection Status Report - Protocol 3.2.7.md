---
type: "source"
kind: "standard"
title: "ERCOT Nodal Protocols, Section 3: Management Activities for the ERCOT System, §3.2.7 Large Load Interconnection Status Report (1 August 2026 edition)"
author: ["Electric Reliability Council of Texas"]
issued: "2026-08-01"
publisher: "ERCOT"
link: "https://www.ercot.com/files/docs/2025/09/01/03-080126_Nodal.docx"
report-number: "Nodal Protocols §3.2.7; NPRR1267"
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

# ERCOT Nodal Protocols, Section 3: Management Activities for the ERCOT System, §3.2.7 Large Load Interconnection Status Report (1 August 2026 edition)

## Provenance
Official current Section 3 DOCX downloaded via helper; parent re-extracted and read the complete §3.2.7 paragraph sequence including implementation warning. The [NPRR1267 issue page](https://www.ercot.com/mktrules/issues/NPRR1267) supplies approval history and confidentiality rationale. Full text: ERCOT Large Load Interconnection Status Report - Protocol 3.2.7 - Full text.

## Who is behind it
ERCOT market protocols with PUCT approval. The grid operator holds underlying customer information; public transparency is constrained by confidentiality. Approval is distinct from completed system implementation.

## Facts
- The August 2026 edition retains "Insert Section 3.2.7 below upon system implementation". NPRR1267's issue page separately says "Approved on 07/31/2025". This establishes an approved, still greyboxed provision in the edition read, not a verified automated first publication year. Original documents, as of 2026-10-17 reading. ^f1
- Scope is a single site's facilities with "aggregate peak Demand greater than or equal to 75 MW" behind common POIs/service delivery points, seeking connection on/after 25 March 2022 (§3.2.7(1)): **75,000 kW total site electrical demand**, not IT power. ERCOT may expand criteria if stated. Original rule. As of the identified edition (read 2026-10-17). ^f2
- Monthly public dimensions are load zone, TSP, customer-declared type, submission quarter/year, energization quarter/year, size range, interconnection status and "Co-location status" (§3.2.7(2)). No customer name, street address or coordinates is a required public field. Original schema. As of the identified edition (read 2026-10-17). ^f3
- To prevent accidental disclosure, aggregation should include "at least five Customers" in a load-type subcategory; ERCOT may blank or combine categories (§3.2.7(3)). This is **five**, not three. Original privacy rule. As of the identified edition (read 2026-10-17). ^f4
- The issue page says customer information is "owned by the Customer and is therefore confidential" (Background/Description). This is ERCOT's rationale for aggregation, not an independently assessed legal interpretation. Original institutional explanation. As of the identified edition (read 2026-10-17). ^f5

## Views
- ERCOT's design seeks specificity while safeguarding commercially sensitive customer data (§3.2.7(2)–(3)). It supplies no public per-facility discovery benchmark. ^v1

## Summary
The protocol requires a monthly aggregate status report across eight dimensions. Its population is electrical-demand requests, not operating AI facilities or installed GPU capacity. The definition covers ≥75 MW at a single site/common electrical interfaces and an interconnection-date boundary, while permitting expanded criteria. Customer declarations supply load type. Public records intentionally omit identifiers and can suppress categories with too few customers. The issue page's 2025 approval does not establish implementation: the current edition still includes the system-implementation greybox. Existing queue presentations demonstrate public aggregate practice separately. Neither presentation approval totals nor this reporting obligation should be read as a public list of known addresses or measured AI operation.

## Key numbers
- ≥75,000 kW peak site demand; seeking connection on/after 25 March 2022; monthly aggregates; ≥5-customer subcategory protection (§3.2.7).

## Methods and limits
Original DOCX XML text checked. No numerical chart inference. First implementation date of NPRR1267 publication not established; historical presentations exist by 2022, but are a separate product.
