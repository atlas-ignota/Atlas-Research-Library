---
type: source
kind: webpage
title: "Incident reporting"
author: ["Department for Digital, Culture, Media and Sport","Department for Science, Innovation and Technology"]
issued: 2025-11-12
publisher: "GOV.UK"
link: "https://www.gov.uk/government/publications/cyber-security-and-resilience-network-and-information-systems-bill-factsheets/incident-reporting"
license: "Open Government Licence v3.0"
accessed: 2026-10-19
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["UK Cyber Security and Resilience Bill scope and implementation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Incident reporting

**Provenance.** Official factsheet, fully read in the Updated 30 June 2026 edition. The collection says incident-reporting wording was clarified on that date. Checked the clocks against the actual introduced Bill, clause 15, and HL Bill 49. Those are proposed duties, not commenced law.

**Who is behind it.** Sponsoring departments explain and advocate faster reporting. The hypothetical NHS example is illustrative, not an observed exercise or incident response under the proposed rules.

## Facts

- The existing regime is described as requiring regulator notification "within 72 hours after the organisation has become aware of the breach", followed by the regulator notifying NCSC (Why are we going to do it? / Under the current regime). Government's description of existing NIS rules, 30 June 2026; this is not the new two-stage duty. ^f1
- The proposed structure is "within 24 hours and a full report within 72 hours", with NCSC informed at the same time as regulators (What are we going to do?). Both legal deadlines run from first awareness of the relevant reportable incident; the 72-hour period is not an additional 72 hours after the initial report (Bill clause 15; see [[UK Cyber Security and Resilience Bill - introduced and amended texts]]). Original proposal, introduced 12 November 2025 and retained in September 2026. ^f2
- The full notification includes detailed information "only insofar as the information is known to the entity" (How are we going to do it? / Streamlined reporting). It covers timing, nature, effects and a related incident at another regulated entity where applicable. Original June 2026 explanation; a 72-hour full notification is not necessarily a completed forensic investigation. ^f3
- Ordinary OESs, RDSPs and RMSPs must report adverse effects on their systems with significant actual or likely UK impact. Data-centre incidents separately include effects that "could have had" significant impact, including continuity and other significant UK effects (Reporting requirements subsections). Original scope distinctions, 30 June 2026 edition. ^f4
- Customer identification and notification for RDSPs/RMSPs follow a "full notification to the Information Commission"; the parallel data-centre duty follows full notification to Ofcom (Reporting requirements subsections). The factsheet does not establish a universal 24-hour customer deadline. The October amendments proposing such a deadline are separate: [[UK NIS Bill - report amendments tabled to 13 October 2026]]. ^f5
- "The incident reporting measures will be brought into force through secondary legislation following Royal Assent" (Implementation). Significant-impact thresholds also require consultation and secondary legislation. Original prospective implementation plan as of 30 June 2026. ^f6

## Views

- The departments argue that reporting ransomware and pre-positioning before disruption would reveal risks currently hidden from regulators and allow earlier NCSC support. They expect simultaneous reporting to reduce response delay and customer notices to support mitigation; no quantified confidence is given. ^v1

## Summary

The proposal changes reportability, timing and recipients. It would capture security compromises with significant actual or likely effects before services necessarily stop. This addresses the government's concern that the current continuity-focused regime misses pre-positioning, ransomware and spyware until disruption occurs.

For ordinary essential-service operators and digital or managed service providers, reporting requires an adverse effect on relevant systems plus significant actual or likely UK impact. Data centres have a different, broader route covering significant continuity events and near misses. Future regulations would clarify significance thresholds.

The two-stage process separates an early alert from a fuller known-information report. Initial notices contain the organisation, affected service and brief incident details; fuller notices add timing, nature, impact and related supplier incidents insofar as known. Copying NCSC at the same time removes the existing intermediate regulator handoff. Both deadlines use the incident-awareness clock in the Bill, which resolves the factsheet's less precise phrase about a fuller report after 72 hours.

The proposed downstream customer duties apply to data centres, RDSPs and RMSPs. They follow full regulator notification and are not the same as the initial regulator/NCSC notice. Later October proposals would accelerate customer notification and add final reports. These should not be read back into either the June factsheet or September Bill. Implementation remains dependent on legislation and commencement.

## Key numbers

- 24 hours initial / 72 hours full notification, from the same awareness time (f2).
- The existing regulator-only 72-hour rule is a separate baseline (f1).

## Methods and limits

Government policy explanation cross-checked with dated legislative text. The factsheet's wording after 72 hours should not be used to reset the statutory clock. No claim is made about actual regulator systems, reporting performance or commenced thresholds.
