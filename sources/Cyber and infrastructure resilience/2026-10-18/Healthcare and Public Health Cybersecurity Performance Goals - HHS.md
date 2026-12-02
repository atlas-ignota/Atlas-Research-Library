---
type: source
kind: report
title: "Healthcare and Public Health Sector-Specific Cybersecurity Performance Goals"
author: ["U.S. Department of Health and Human Services"]
publisher: "HHS"
link: "https://hhscyber.hhs.gov/Documents/cybersecurity-performance-goals.pdf"
accessed: 2026-10-18
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["US healthcare cybersecurity requirements, proposals and financing"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Healthcare and Public Health Sector-Specific Cybersecurity Performance Goals

**Provenance.** Original 13-page HHS guidance PDF; read introductory text and both goal lists, skimmed framework mappings. The lowercase /documents/ URL returned a 404 HTML page masquerading as a PDF; uppercase /Documents/ retrieved the document. The PDF itself is undated, so issued is omitted. Full text: Healthcare and Public Health Cybersecurity Performance Goals - HHS - Full text.

**Who is behind it.** HHS developed sector goals with CISA and industry. The document promotes a federal prioritization framework; it is neither an independent outcome evaluation nor a payment rule.

## Facts
- The document calls the goals "a voluntary subset of cybersecurity practices" (printed p. 2). As of the edition read 2026-10-18; original statement of scope. It complements existing HIPAA enforcement and medical-device regulation rather than replacing them. ^f1
- It divides priorities into "Essential Goals" and "Enhanced Goals" (p. 2). Pages 3–4 list ten goals in each category, including MFA and supplier requirements in essential, and segmentation, inventories, centralized logs and tested centralized incident plans in enhanced. Original guidance; list counts checked directly, not inferred from a flattened table. ^f2
- MFA is to be added "where safe and technically capable" to protect Internet-accessible assets/accounts (p. 3). Network segmentation seeks separation of "Mission critical assets" into discrete segments (p. 4). These are goal formulations, not the NPRM's exact proposed technical specifications. ^f3

## Views
- HHS presents layered protection along the attack chain as the rationale for the goals and says they address attack vectors identified in its 2023 hospital landscape analysis (p. 2). It supplies no measured causal impact or numerical confidence for goal adoption. ^v1

## Summary
The HPH CPGs narrow a large collection of frameworks into practices organizations can prioritize. The essential list covers vulnerability mitigation, email, authentication, staff behaviour, encryption, prompt access removal, incident preparedness, unique credentials, separate privileged accounts and third-party requirements. Enhanced goals add asset and configuration visibility, supplier disclosures/reporting, testing and mitigation, threat detection, segmentation, logs and centralized incident preparation.

The label “essential” describes foundational priority, not legal status. HHS repeatedly says adoption is voluntary. The mappings to HICP, NIST and CISA supply implementation references, but do not themselves create sanctions, mandatory audit certification or Medicare payment conditions. The document can inform those later instruments, as the earlier HHS strategy proposes, while remaining a guidance work in its own right. Its clinically qualified MFA formulation and separation of essential from enhanced measures help explain disputes about turning guidance into a fixed compliance floor.

## Key numbers
- Ten essential and ten enhanced goals (printed pp. 3–4; f2). No cost estimate or mandatory adoption date.

## Methods and limits
Framework synthesis informed by prior threat/landscape work. No new hospital survey, controlled comparison or measured outcome evaluation is reported here. Appendix tables are preserved but their individual control mappings were not exhaustively audited.
