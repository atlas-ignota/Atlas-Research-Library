---
type: source
kind: legislation
title: "Framework for Artificial Intelligence Diffusion"
author: ["Bureau of Industry and Security"]
issued: 2025-01-15
publisher: "Federal Register 90 FR 4544–4584"
link: "https://www.federalregister.gov/documents/2025/01/15/2025-00636/framework-for-artificial-intelligence-diffusion"
report-number: "2025-00636; RIN 0694-AJ90"
accessed: 2026-10-16
license: "U.S. government work"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Publication restraints on technical information and model weights"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Framework for Artificial Intelligence Diffusion

**Provenance.** Original BIS interim final rule, found through Federal Register searches. Read dates, authority rationale, Part III model-weight controls and operative 4E091 entry. FederalRegister.gov helper hit a bot challenge; official GovInfo PDF succeeded. All other copies of this notice are the same work.

**Who is behind it.** Commerce/BIS promulgated national-security controls following interagency consultation. Claims about model risks and benefits are executive-branch assessments, not independent empirical findings or judicial rulings.

## Facts
- The notice states "This rule is effective January 13. 2025" but generally delayed compliance until May 15, 2025 (Dates, printed p.4544). Published January 15; those three dates must stay separate. As of issue; original regulation. ^f1
- Operative ECCN 4E091 controls model parameters trained using 10^26 operations "or more" (entry, p.4578). The threshold is inclusive. As of January 2025; original rule. ^f2
- BIS expressly excluded open weights: "not imposing controls" (Part III, p.4554). Operative Note 1 excludes published parameters under §734.7(a); Note 2 also excludes models below the public capability frontier (pp.4578–4579). As of issue; original rule. ^f3
- Controlled transfers received a "presumption of denial review policy" (Part III, p.4554); rule provides conditional exceptions (Part III.A). As of issue; original rule. ^f4

## Views
- BIS assessed publication benefits as outweighing then-current risks, especially independent safety research and small-entity innovation (Part III, p.4554); a dated policy judgment, not a guarantee about future weights. ^v1

## Summary
This is an actual promulgated weights-control rule. Its threshold uses training operations, not a direct dangerous-capability score; parameters include learned weights and biases. The preamble relates worldwide licensing and security conditions to diversion risks and irreversible copying. The operative exclusion for published parameters means it was not a general order to hold open-weight publication. Distinguish adoption from enforcement: the separate May 2025 BIS release announced non-enforcement before ordinary compliance began, and GAO later distinguished that policy from formal rescission.

## Key numbers
- Inclusive 10^26-operation threshold; ordinary compliance May 15, 2025 (f1–f2).

## Methods and limits
- **Law promulgated; not a verified publication hold or judicially upheld weights restriction.** No individual order-to-effect interval or stopped release is documented. Operative derivative-model Note 1 uses 2.5×10^25 additional operations or 25%, whichever is higher; the explanatory preamble gives a different absolute number, so use operative text for classification. This is the January edition, not a claim of current enforcement.

## 2026-10-17 — codex-1 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Follow-up reading for Gulf chip/model hosting conditions. Read the existing official-PDF full text’s operative §740.27(a)(3) and Supplement 10 to Part 748, especially paragraphs 8, 11, 14, 15 and 18 (printed pp.4559, 4565–4567). This is added detail from the January 2025 rule, not a second work. It does not establish conditions in any later individual Gulf licence. Existing topics retained.

### Additional Facts
- License Exception AIA allowed controlled weights to eligible-headquartered/parented entities outside Macau/D:5 only where storage complies with Supplement 10 paragraphs 14, 15 and 18, "regardless of whether the facility is designated as a VEU" (§740.27(a)(3), p.4559). As of January 2025; original operative exception. The security duties were not limited to VEU-labelled facilities using this route. ^f-c1gulf-1
- The VEU storage provision allowed eligible-country storage or facilities elsewhere outside Macau/D:5 with eligible ownership/operation and security conditions; the latter facilities must comply with paragraphs 14, 15 and 18 "by January 15, 2026" (Supplement 10.I.8, p.4565). As of promulgation; original dated condition. Do not turn the delayed VEU deadline into evidence that a site actually passed assessment. ^f-c1gulf-2
- Baseline security required FedRAMP High-consistent NIST800-53 controls plus enumerated enhancements. Compliance "must be attested annually by a Third-Party Assessment Organization (3PAO) and made available to BIS" (Supplement 10.II.14(b), p.4566). The assessor must be FedRAMP-recognized/accredited and have completed certification of a FedRAMP-high provider. As of January 2025; original annual external-assessment requirement, not an attestation read or a BIS annual inspection requirement. ^f-c1gulf-3
- Specific weights protection includes "dedicated devices not used by, or hosting the data of, other organizations" (Supplement 10.II.15(c)(i), p.4566). Interfaces must be reviewed, monitored and rate-limited; those allowing extraction within six months or less require narrow, reviewed APIs (§15(c)(ii)–(iii)). As of January 2025; original normative controls, not evidence the interfaces prevent all extraction. ^f-c1gulf-4
- Physical controls include no windows in server core areas and a guard-patrol or intrusion-detection arrangement specifying a "15-minute response time" (Supplement 10.II.14(f), p.4566). As of January 2025; original requirement, not an exercised response-time result. ^f-c1gulf-5
- Personnel rules require a vetting plan and an insider-threat programme for relevant facility/system access (Supplement 10.II.18, p.4567): "all individuals granted access" are covered by the vetting plan. As of January 2025; original controls, including additional scrutiny tied to prior employment/foreign ties. No completed vetting file or excluded-person count is provided. ^f-c1gulf-6
- The VEU-wide paragraph 11 requires ongoing monitoring/due diligence, BIS notification of unmet requirements, five-year records, and cooperation with BIS audits; "Failure to comply with BIS may result in revocation of VEU status" (p.4566). Semiannual chip reports are separately due February 1/August 1 (§10). As of January 2025; original VEU oversight provisions. AIA incorporates security paragraphs 14/15/18; it does not by that cross-reference incorporate every VEU duty in paragraph 11. ^f-c1gulf-7

### Additional Views and relevance
- BIS treats controlled frontier weights as requiring much stronger confidentiality protection than ordinary data hosting. The control design makes external attestation and technical/personnel protections explicit; the rule itself reports no inspections or successful resistance to an attack. ^v-c1gulf-1

### Additional Summary and limits
The useful precedent is a published custody standard with a specified external-assessment cadence. Annual 3PAO attestation concerns baseline compliance, while government audit access and VEU reporting are distinct obligations. Dedicated storage and interface rate limits target exfiltration, and personnel rules target insider access. These conditions can be compared with the actual Gulf arrangements without assuming those arrangements inherited every provision.

This is the January rule’s design. [[BIS AI Diffusion non-enforcement announcement - May 2025]] and [[Applicability of the Congressional Review Act to the Rescission of the Artificial Intelligence Diffusion Rule]] distinguish the announced rescission/non-enforcement from formal legal removal. No assessed site, named 3PAO, completed attestation, model-weight breach, or compliance outcome under this rule was identified in this reading. The delayed January 2026 VEU security deadline was not evidence of an inspection occurring then.
