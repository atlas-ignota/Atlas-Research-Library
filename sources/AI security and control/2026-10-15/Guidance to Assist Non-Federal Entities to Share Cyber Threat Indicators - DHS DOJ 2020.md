---
type: source
kind: report
title: "Guidance to Assist Non-Federal Entities to Share Cyber Threat Indicators and Defensive Measures with Federal Entities under the Cybersecurity Information Sharing Act of 2015"
author: ["U.S. Department of Homeland Security", "U.S. Department of Justice"]
issued: 2020-10
publisher: "U.S. Department of Homeland Security and U.S. Department of Justice"
link: "https://www.cisa.gov/sites/default/files/publications/Non-Federal%20Entity%20Sharing%20Guidance%20under%20the%20Cybersecurity%20Information%20Sharing%20Act%20of%202015_1.pdf"
accessed: 2026-10-15
license: "U.S. government work"
tier: 1
areas: ["AI security and control"]
topics: ["Protected incident reporting and verified corrective action"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Guidance to Assist Non-Federal Entities to Share Cyber Threat Indicators and Defensive Measures

**Provenance.** October 2020 amended guidance and incorporated FAQs, downloaded from CISA with fetch-source. Read definitions, sharing routes, protections, Annex 1 and relevant FAQs. Earlier February/June 2016 guidance and July 2017 FAQs are earlier versions of this work. Cyber Threat Sharing Guidance - DHS DOJ 2020 - Full text.

**Who is behind it.** The departments charged with implementation. Their interpretation helps identify compliant channels but is not a court ruling; the document expressly has no regulatory effect or force of law (p. 2 n. 3). It predates subsequent sunset extensions.

## Facts

- Peer sharing can receive immunity without onward government reporting: "Such liability protection does not depend on whether the ISAO/ISAC subsequently shares the information with DHS." (FAQ 3, p. 27). Original agency interpretation, October 2020. Each onward sharer must independently comply; one intermediary's breach does not automatically strip the originating firm's protection. ^f1
- Government routes affect immunity: "only applies" (p. 16) qualifies §1505(b) protection for sharing consistent with §1504(c)(1)(B). DHS capability routes include AIS, web forms and email; limited exceptions cover follow-up communications about previously shared indicators and communications with the sharer's federal regulator. Original interpretation, October 2020. ^f2
- The privacy condition removes identifying information known to be unrelated to the threat, rather than all personal information: "only information not directly related to a cybersecurity threat" (FAQ 8, p. 31). Original interpretation, October 2020. ^f3
- Federal sharing preserves existing privileges, including common-law attorney-client/work product, but the guidance describes protection against waiver, not creation of a new privilege: "to the extent a claim of waiver is based on disclosure" to government (FAQ 14, p. 33). Original interpretation, October 2020. ^f4
- Whole disks and bulk logs may exceed qualifying information; "sharing it in its entirety may fall outside the scope" (p. 12). This is a scope condition, not a rule that only machine-readable indicators qualify. Context, incident damage, exfiltration and remediation costs can qualify (pp. 5, 30–31, 36–38). Original interpretation. As of 2020-10. ^f5

## Views

- DHS/DOJ advise treating defensive measures like indicators when reviewing personal information, although the express statutory removal rule attaches to indicators; a defensive measure may contain an indicator (p. 8). No confidence estimate. ^v1

## Summary

CISA is potentially useful for a developer peer channel without requiring every contribution to flow to government. Private-to-private sharing receives a direct liability route, including through ISACs and ISAOs. Federal sharing has an additional route condition for explicit immunity. Other federal protections can apply even when that extra immunity condition is unmet. Relevant protections include antitrust exemption, public-records exemption, preservation of existing privilege and limits on regulatory use; these are different legal effects.

Qualification turns on information and purpose. The material must describe a cyber threat/security vulnerability or constitute a defensive measure; sharing must have a cybersecurity purpose, respect lawful recipient restrictions and use security controls. Review removes known irrelevant identifying information. A selected narrative or incident-context field can qualify, whereas dumping an incident's complete logs does not establish eligibility. Sharing under CISA does not satisfy independent regulatory reporting duties (FAQ 11), erase contractual/IP rights, or grant immunity for the underlying incident.

**Library inference.** A compact could specify a qualifying cyber-information stream for developer compromise, exploitable vulnerabilities and associated defenses. General model capability, alignment, biosecurity or product-harm findings require separate analysis. Government reviewers need an eligible route; a confidentiality contract alone supplies neither statutory privilege nor immunity. The federal nonwaiver provision should not be assumed to protect an earlier disclosure to a competitor.

## Key numbers

- 38 numbered substantive pages, plus cover and contents; Annex 1 pp. 22–24 distinguishes peer sharing from federal sharing.
- FAQ 3 p. 27: no onward-DHS condition for originating peer-sharing protection; FAQ 14 p. 33: existing-privilege nonwaiver.

## Methods and limits

Implementation guidance with legal examples, not uptake evaluation. Current sunset verified separately in the existing CISA statute note. No AI-specific adjudication or legal opinion on the FMF agreement is supplied.
