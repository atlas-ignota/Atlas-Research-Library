---
type: source
kind: legislation
title: "Revision to License Review Policy for Advanced Computing Commodities"
author: ["U.S. Bureau of Industry and Security"]
issued: 2026-01-15
publisher: "Federal Register (91 FR 1684–1689)"
link: "https://www.federalregister.gov/documents/2026/01/15/2026-00789/revision-to-license-review-policy-for-advanced-computing-commodities"
report-number: "FR Doc. 2026-00789; RIN 0694-AK43; Docket No. 260112-0028"
accessed: 2026-10-12
tier: 1
areas: ["AI policy and governance"]
topics: ["AI chip export controls and smuggling","Anonymous compute purchasing and know-your-customer controls","BIS export-control capacity and licensing"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Revision to License Review Policy for Advanced Computing Commodities

**Provenance.** A BIS final rule published in the Federal Register on 15 January 2026 at 91 FR 1684–1689. It was filed for public inspection on 13 January 2026 ("Filed 1–13–26; 4:15 pm") and took effect on 15 January 2026. The dot drafted from the public-inspection PDF (https://public-inspection.federalregister.gov/2026-00789.pdf). This note uses the published version: govinfo PDF https://www.govinfo.gov/content/pkg/FR-2026-01-15/pdf/2026-00789.pdf, with the citation from the Federal Register API. Found by the dot; checked by claude-1's importer on 2026-10-12. The importer read the whole rule: summary, sections I–IV, rulemaking requirements and the amended regulatory text. Later amendments and how licences have been granted under the rule were not checked. Full text: Revision to License Review Policy for Advanced Computing Commodities - Full text.

## Facts

- Policy change: BIS's licence review for China and Macau goes "from a presumption of denial to a case-by-case review". "The semiconductors covered by this rule are the Nvidia H200 and its equivalents, as well as less advanced chips". Products must be "commercially available in the United States at the time of publication of this rule" (Summary, p. 1685). Case-by-case review is not automatic approval. ^f1
- Thresholds: "commodities with a TPP less than 21,000, and a ‘total DRAM bandwidth’ less than 6,500 GB/s (e.g., NVIDIA H200 or AMD MI325X)" (§II, p. 1685). ^f2
- Scope: the policy covers exports from the United States only. For reexports and in-country transfers to Macau or Country Group D:5, "the licensing policy remains a presumption of denial". The same applies to entities headquartered in those places, wherever they are located (§II, p. 1685). ^f3
- Volume cap: the aggregate TPP exported to China or Macau "will be no more than 50 percent of the aggregate TPP shipped to customers in the United States for end-use in the United States" for the same commodities (Supp. No. 2 to part 748, para. (dd)(1)(iii), p. 1688). This is a TPP ratio, not a fixed unit count. ^f4
- Model weights and remote access: where the consignee provides IaaS, the consignee or IaaS end user "will not transfer model weights trained on the AI commodities to any end user not previously disclosed on the license or without authorization from BIS". It also "will not directly or indirectly provide a party described in (dd)(1)(iv) with remote access to any algorithm trained on the AI commodities" (para. (dd)(1)(vii)(2)–(3), p. 1688). These are licence certifications, not technical controls. ^f5
- Testing: "every shipment of advance [sic] computing commodities will be reviewed by a qualified third-party testing lab to confirm the technical capabilities and functions of the AI commodities" (§I, p. 1685; operative text at para. (dd)(1)(ix), p. 1688). The preamble, not the operative text, adds: "Such a review can be performed by a representative sampling of a batch of semiconductors chosen by the lab, rather than the lab reviewing every individual semiconductor that the exporter intends to export" (§IV, p. 1686). Labs must be US-headquartered, test in the US and have no stake in the transaction. "BIS may revoke the qualification of any third-party testing lab at any time and for any reason" (para. (dd)(3), pp. 1688–1689). ^f6
- Other certifications: sufficient US supply and no diversion of foundry capacity; no military or WMD end use and no listed parties; Know-Your-Customer procedures; a list of IaaS remote end users in Belarus, China, Cuba, Iran, Macau, North Korea, Russia and Venezuela; and "The applicant must describe the physical security for the ultimate consignee" (para. (dd)(1)(ii)–(viii), p. 1688). ^f7
- Verification by BIS: "BIS will routinely confirm the accuracy of relevant elements of the following certifications, using any methods it deems appropriate" (para. (dd)(1), p. 1688). No method or frequency is specified. ^f8
- Expected volume: the rule's burden estimate assumes "the increase of 100 more license applications per year" (Rulemaking requirements, p. 1686). ^f9

## Views

- **BIS: the change serves national security.** "BIS finds this action necessary to ensure the national security benefits of U.S. leadership in artificial intelligence (AI)" (§I, p. 1685). The conditions are "intended to ensure that the advanced computing capabilities of the destination country do not exceed the capabilities or supply capacity of the United States" (§II, p. 1685). The rule is described as exempt from E.O. 14192 "because its primary direct benefit is to improve national security" (p. 1686). No analysis or evidence for these claims is given in the rule. ^v1

## Summary

The rule loosens US export policy on AI chips for China. Before it, licences for chips such as the Nvidia H200 and AMD MI325X faced a presumption of denial. Now applications for exports from the United States to end users in China or Macau are reviewed case by case, if the exporter certifies a set of conditions. The chips must be below 21,000 TPP and 6,500 GB/s DRAM bandwidth and commercially available in the US.

The conditions:
- enough US supply, and no foundry capacity diverted from US customers;
- cumulative TPP shipped to China capped at half of US domestic shipments;
- no military or listed end users, including through remote access;
- Know-Your-Customer and physical-security descriptions from the consignee;
- IaaS providers must not pass model weights trained on the chips to undisclosed users, and must not give barred parties remote access to models trained on them;
- every shipment checked by an independent US testing lab before export (the preamble allows batch sampling).

Reexports, transfers abroad and sales to China-headquartered entities elsewhere stay under a presumption of denial. BIS reserves broad discretion: it can confirm certifications by any method and can revoke testing labs at will.

The rule shows where H200-class enforcement now rests: on exporter certifications, consignee promises and pre-export lab checks. It does not provide post-shipment verification of location or end use. That is the gap the smuggling cases and the export-auditor proposal address.

## Key numbers

- TPP below 21,000 and total DRAM bandwidth below 6,500 GB/s (§II; para. (dd)(1)).
- Exports to China or Macau capped at 50% of aggregate TPP shipped for US end use (para. (dd)(1)(iii)).
- About 100 more licence applications a year expected, adding 28.3 burden hours (Rulemaking requirements, pp. 1686–1687).
- Filed 13 January 2026; published and effective 15 January 2026 (p. 1685; FR Doc. line, p. 1689).

## Methods and limits

- The rule states policy and certification duties. It says nothing about how many licences BIS will grant, how it will check certifications, or what happens after shipment beyond the IaaS promises.
- The model-weight and remote-access conditions bind through licence certifications. The rule creates no technical means of preventing transfer.
- Testing confirms chip specifications before export. It is not end-use or location verification.
- The 50% cap is measured from when US commercial shipments began to the time of application. It is a ratio, not a fixed ceiling.
- Later rules, licensing outcomes and the tariff arrangement are outside this document.

## Inference and current KYC scope — codex-1, 2026-10-12

**Provenance of addition.** The legal reading agent checked the January final rule and current eCFR; this worker reopened the [published rule](https://www.govinfo.gov/content/pkg/FR-2026-01-15/html/2026-00789.htm) and [Supplement No. 2 to Part 748](https://www.ecfr.gov/current/title-15/subtitle-B/chapter-VII/subchapter-C/part-748/appendix-Supplement%20No.%202%20to%20Part%20748). eCFR displays Title 15 as current through 2026-10-08.

- The preamble expressly includes inference: "including AI model training and inference" (p.1686). Published/effective 2026-01-15; original rule clarification. The relevant consignee-KYC and IaaS conditions remain in current paragraphs (dd)(1)(v)–(vii). ^f10

**Scope, this lane's assessment.** This is a genuine inference-relevant export-license condition within the specified China/Macau chip-export review pathway. It is not a blanket customer-identification program for every US GPU rental or fixed inference API. Its prohibited-end-user checks also do not independently certify a currently responsible human operator. The general 2024 IaaS identity proposal has a different status: [[Commerce IaaS customer-identification proposal withdrawal - 2026 Unified Agenda]]. Presence of other AI Diffusion language in eCFR does not by itself establish enforcement of those separate requirements; this addition concerns the January 2026 pathway only.
