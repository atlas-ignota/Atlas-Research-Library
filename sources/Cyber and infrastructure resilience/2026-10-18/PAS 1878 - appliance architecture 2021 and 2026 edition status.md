---
type: "source"
kind: "standard"
title: "PAS 1878:2021 - Energy smart appliances - System functionality and architecture - Specification"
author: ["British Standards Institution"]
issued: "2021-05-31"
publisher: "BSI Standards Limited"
report-number: "PAS 1878:2021"
link: "https://www.iea-4e.org/wp-content/uploads/2021/06/bsi-pas-1878-energy-smart-appliances-system-functionality-and-architecture.pdf"
tier: 2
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

# PAS 1878:2021 - Energy smart appliances - System functionality and architecture - Specification

**Provenance.** Read the complete 2021 text at IEA 4E's public mirror, focusing on clauses 5.5.4.5, 6 and 7.9. Checked BSI's [2026 catalogue](https://knowledge.bsigroup.com/products/energy-smart-appliances-system-functionality-and-architecture-specification-1) for edition status. The actual 2026 standard was not read: its download route requested registration. No full text: "No copying without BSI permission except as permitted by copyright law" (publication information).

**Who is behind it.** BSI-facilitated specification sponsored by BEIS and OZEV, technical author Lee Gould of Kinberry, with cross-sector steering input. A consensus technical architecture, not evidence of deployed security or a statutory obligation by itself.

## Facts

- The 2021 intended-operation profile supports offsets up to 1,800 seconds, with GB "0 s to 600 s by default" (§5.5.4.5, p.26). It avoids duplicate randomization and permits consumer override; least/most-delayed flexibility profiles omit offsets for fast response (p.27). Original specification, effective May 2021. ^f1
- Clause 6 treats aggregate appliances as a national-infrastructure security concern; it specifies authenticated encrypted control, key protection and logging. Clause 7.9 covers communication failure and power restoration. These are 2021 requirements, not tested field outcomes. Clause 6 calls this a "critical national infrastructure risk". ^f2
- BSI marks PAS 1878:2026 "Current", published 30 April 2026 (catalogue checked 18 October 2026). Its overview reports OpenADR 3.1 replacing 2.0b and a substantially reworked cloud/device architecture and security approach. This is publisher description, not a reading of the 2026 clauses. ^f3

## Views

- BSI's 2021 rationale is that aggregate appliance control warrants protections beyond ordinary consumer IoT security (clause 6). A PAS's effective date or current-edition label alone does not establish legal incorporation or installed compliance. ^v1

## Summary

The specification addresses appliance/CEM/service-provider interfaces and control modes, including measures intended to limit correlated switching. Fast flexibility and consumer control introduce explicit exceptions. The 2026 revision is a later edition of this work; the detailed clause claims here belong solely to 2021. The current catalogue cannot establish whether specific randomization values or security controls survived unchanged.

## Key numbers

2021 delay ceilings 600/1,800 seconds: f1; current-edition date 30 April 2026: f3.

## Methods and limits

2021 standard read; 2026 catalogue only. No legal-incorporation, adoption, compliance or MW-tolerance evidence.
