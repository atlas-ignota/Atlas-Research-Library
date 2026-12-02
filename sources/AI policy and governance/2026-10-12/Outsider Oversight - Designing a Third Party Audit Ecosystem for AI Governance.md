---
type: source
kind: paper
title: "Outsider Oversight: Designing a Third Party Audit Ecosystem for AI Governance"
author: ["Raji, Inioluwa Deborah", "Xu, Peggy", "Honigsberg, Colleen", "Ho, Daniel E."]
issued: 2022-07-26
publisher: "Proceedings of the 2022 AAAI/ACM Conference on AI, Ethics, and Society"
link: "http://dx.doi.org/10.1145/3514094.3534181"
doi: "10.1145/3514094.3534181"
arxiv: "2206.04737"
accessed: 2026-10-12
license: "ACM version: copyright held by the authors, publication rights licensed to ACM; arXiv version: CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["AI policy and governance"]
topics: ["AI assurance professions and certification","AI auditor incentives and market levers","AI incident reporting regimes and precedents","Third-party evaluation and audit of frontier AI"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Outsider Oversight: Designing a Third Party Audit Ecosystem for AI Governance

**Provenance.** A conference paper at AIES '22 (Oxford, 1–3 August 2022), pp. 557–571 of the proceedings. `bib` dates the ACM version 26 July 2022. The same work is on arXiv as 2206.04737 (v1, 9 June 2022, CC BY 4.0, "Presented at 5th Annual ACM/AAAI AI Ethics and Society (AIES) conference"). The two are one work in two versions. This note cites the ACM pagination, from the proceedings copy on Daniel Ho's Stanford site (https://dho.stanford.edu/wp-content/uploads/Outsider_Oversight.pdf). The ACM version carries ACM's standard notice that republishing or redistributing "requires prior specific permission and/or a fee". The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the main text (§§1–6, pp. 557–566) and the acknowledgements, and checked every quote. The appendix tables describing each surveyed audit scheme, and the references, were not read. The arXiv PDF was downloaded but only checked for that notice.

**Who is behind it.**
- Authors: Inioluwa Deborah Raji (UC Berkeley); Peggy Xu, Colleen Honigsberg and Daniel Ho (Stanford). Ho also co-authors [[There is no free benchmark - An institutional view of legal AI benchmarking]].
- Support: the acknowledgements thank "the Public Interest Technology University Network, the McGovern Foundation, the Algorithmic Justice League, and the Mozilla Foundation for support".
- Stance: openly for external, public-interest oversight and sceptical of internal or company-commissioned audits. It draws heavily on civil-society audits such as Gender Shades.
- Scope: confined "mainly to the U.S. context" (§1).

## Facts

- Framework: "We break down the institutional design features into five main considerations": target identification and audit scope; auditor independence; auditor privileges; professionalisation and conduct standards; and post-audit actions (§3, p. 560). Original, 2022. ^f1
- Survey pattern: "accreditation schemes exist for all instances where the auditee selects and compensates the third party auditor" (§3, p. 560). Rotation requirements are used in "a minority of cases" (§3). ^f2
- Payment evidence, as the authors summarise it: "A two-year randomized controlled trial showed that environmental third party audits were more accurate when auditors were not paid by the firm being audited, but by a common pool of government distributed funding [18]" (§4.2.1, p. 563). Reference [18] is the Gujarat study, [[Truth-telling by Third-party Auditors and the Response of Polluting Firms - Experimental Evidence from India]]. That study says the pool was "funds raised for the study" and that the treatment bundled random assignment, backchecks and accuracy pay with central payment. ^f3
- Rotation: "The evidence on mandatory rotations is more mixed", reflecting a bias–expertise trade-off (§4.2.1, p. 563). The dot's draft gave p. 562; the passage is on p. 563. ^f4
- Licensing against accreditation: on whether occupational licensing improves quality, "Existing research on this question is mixed" (§4.4.1, p. 565). "The literature strongly supports training, standardization, and accreditation for third-party AI auditors. The literature is much more mixed on the benefits of licensing schemes" (§4.4.2, p. 565). ^f5
- Policy definitions in 2022: "The European Commission’s Digital Services Act proposal defines “independent” auditors as being paid and chosen directly by the audit target" (§4.2.2, p. 563). As of the 2022 proposal; later changes were not checked. ^f6
- Registry proposal: "all audit results should be issued in a report, and such reports registered and made available in summary form (either publicly or upon vetted request) via a database of audit results" (§4.5.2, p. 566). This is a "restricted transparency regime", not full public release (§4.5.1–4.5.2). ^f7
- Self-declared limits: "our survey is necessarily selective and incomplete", and "Auditor access may only matter when auditors are also independent", an interaction they do not test (§5, p. 566). ^f8

## Views

- **Raji, Xu, Honigsberg and Ho: audits alone will not deliver accountability.** "the turn toward audits alone is unlikely to achieve actual algorithmic accountability, and sustained focus on institutional design will be required for meaningful third party involvement" (Abstract). ^v1
- **The authors: auditees should not choose or pay auditors.** "auditors should ideally not be selected or paid directly by auditees" (§4.2.1). They suggest "a regulator (or third party accreditation body) choosing the auditor or using a central fund". They also suggest a PCAOB-like audit oversight board to set independence rules, discipline auditors and bar non-audit services (§4.2.2, p. 563). ^v2
- **The authors: access is the weakest link.** "Lack of access to data and algorithmic systems strikes us as the most significant vulnerability of the current AI audit ecosystem". They point to mediated access, as in NIST's face-recognition test API, subject to auditor vetting (§4.3.2, p. 564). ^v3
- **The authors: certify widely, not just academics.** "Certification should extend to a much wider range of potential auditors, including public interest groups, law firms, and journalists" (§4.4.2, p. 565). They prefer accreditation through a professional body to licensing, because licensing restricts supply (§4.4.2). ^v4
- **The authors: a national incident-reporting system.** "there may be benefits to establishing a national incident reporting system to enable third parties to file complaints about algorithmic systems", adjusted for unequal reporting propensities (§4.1.2, p. 562). ^v5

## Summary

Written in 2022, when US and EU policy leaned on internal audits and impact assessments, this paper asks what other audit regimes teach about making third-party AI audits work. The authors survey audit systems in finance, environment, health, transport, telecoms and consumer goods, and code them on five design features. Then they review the social-science evidence for each feature:
- risk-based or complaint-based targeting and precise scope;
- independence (cross-selling, selection and payment, tenure and rotation);
- privileged access;
- professionalisation (training, standards, accreditation against licensing);
- post-audit disclosure.

Their prescriptions are national incident reporting to target audits, and auditors chosen or paid by a regulator, accreditation body or central fund rather than the auditee. They also call for a PCAOB-style oversight board, mediated but real access with legal protection, and accreditation open to journalists, law firms and NGOs. Results would be registered in a database, with summaries public or available on vetted request.

The paper is the common ancestor of later frontier-AI audit work. [[AEF-1 - Minimum Operating Conditions for Independent Third Party AI Evaluations]] cites it, and [[Frontier AI Auditing - Toward Rigorous Third-Party Assessment of Safety and Security Practices at Leading AI Companies]] develops many of its themes. Its evidence is borrowed from other sectors, and it says so. Its summary of the Gujarat experiment is too clean: it credits a "government distributed" central fund with an effect that came from a bundle of reforms paid from study funds. Its 2022 legal landscape (draft DSA, the Algorithmic Accountability Act bill) is out of date.

## Key numbers

- 5 institutional design features (§3).
- The paper's ACM pages run 557–571, 15 pages including appendix tables (ACM reference format).

## Methods and limits

- A comparative synthesis across sectors, not an AI-specific study. Causal claims come from non-AI literatures and are transferred by analogy.
- Coverage is selective and US-focused, by the authors' own account (§1, §5).
- Interactions between design features, such as access only mattering with independence, are untested (§5).
- The Gujarat evidence is described as about payment and government funding. The original study cannot isolate payment, and its pool was study funds (f3).
- Legal and policy references are as of mid-2022.
