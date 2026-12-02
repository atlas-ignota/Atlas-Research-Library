---
type: source
kind: report
title: "Equipment interference code of practice (accessible)"
author: ["United Kingdom Home Office"]
issued: 2025-06-06
publisher: "GOV.UK"
link: "https://www.gov.uk/government/publications/equipment-interference-code-of-practice--2/equipment-interference-code-of-practice-accessible--2"
accessed: 2026-10-12
license: "Open Government Licence v3.0, except third-party material"
tier: 2
areas: ["AI infrastructure security"]
topics: ["State infrastructure disconnection powers and service dependencies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Equipment interference code of practice (accessible)

**Provenance.** June 2025 official code; read scope, warrant purpose, incidental conduct and provider implementation sections. The parallel reader checked original IPA 2016 statutory provisions.

**Who is behind it.** Home Office's official explanation of the Investigatory Powers Act 2016, including amendments. This is guidance repeating statutory powers, rather than a judicial ruling on autonomous AI.

## Facts
- Equipment-interference warrants authorize interference "for the purpose of obtaining communications, equipment data or other information" (§3.13), including remote software installation to extract information. Original code, June 2025 edition; checked 2026-10-12. ^f1
- Operator duties can require "all reasonably practicable steps" (§7.8) under IPA 2016 §128. Sections 7.7–7.15 distinguish intelligence/MoD and approved law-enforcement assistance and require practicability assessment. Original guidance repeating law; same date. ^f2
- Section 7.3 permits service on persons inside/outside the UK; §7.18 explains that warranted assistance can otherwise constitute CMA/data-protection offences. The statutory reference is "Section 126(3)" (§7.3). Original guidance; same date. ^f3

## Views
No separate recommendation.

## Summary
The post-2014 IPA framework supplies explicit equipment-interference warrants and implementation duties. Its technical scope includes remote code installation, but the stated purpose is obtaining information. That is not the same as a general power to push deletion code merely because a deployment appears dangerous.

A valid warrant can permit necessary incidental conduct and enlist capable people or telecommunications operators. Compulsory assistance depends on the warrant issuer, implementing authority, operator status and notified steps; police implementation can require ministerial approval. The code stresses cooperation and practicability. It does not establish that every compute provider is a qualifying operator or every requested intervention is feasible.

Intelligence investigation of an AI threat and destruction of its active processes require separate purpose analysis. Information gathering may help determine locations, capabilities or compromise evidence. A solely disruptive operation may instead require the property-interference authorities explained in [[Covert surveillance and property interference code of practice (2024)]]. The existence of a remote-investigation tool should not be stretched into unlimited cleanup authorization.

The parallel reader identified national-security and specified death/injury-prevention investigation grounds, which can avoid an existing-crime requirement in appropriate cases. Those grounds still operate within the Act's warrant and safeguard framework. Cross-border service is a domestic procedural rule, not a conclusion that intervention satisfies every affected foreign state's law. No operational timing or AI-specific warrant was found.

## Key numbers
- Edition updated 2025-06-06.
- Key assistance provisions: IPA 2016 §§126–128, explained in code Chapter 7 (^f2–f3).

## Methods and limits
Reproduced statutory requirements are attributed to official guidance. Exact current statutory qualifications should be checked for the intended agency/operator before action; no autonomous-AI case or host-specific application was reviewed.
