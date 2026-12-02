---
type: "source"
kind: "legislation"
title: "SB 1047: Safe and Secure Innovation for Frontier Artificial Intelligence Models Act — enrolled September 3, 2024; vetoed September 29, 2024"
author: ["California Legislature"]
issued: "2024-09-03"
publisher: "California Legislature"
link: "https://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=202320240SB1047"
accessed: "2026-10-19"
tier: 1
areas: ["AI security and control"]
topics: ["AI shutdown capability duties and verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
report-number: "SB 1047 (2023–2024), enrolled 2024-09-03, vetoed 2024-09-29"
status: "unreviewed"
standing: "noncanonical"
---

# SB 1047: Safe and Secure Innovation for Frontier Artificial Intelligence Models Act — enrolled September 3, 2024; vetoed September 29, 2024

**Provenance.** Read the final enrolled bill in [LegiScan's reproduction](https://legiscan.com/CA/text/SB1047/id/3019694), including proposed Business and Professions Code §§22602–22606. The page identifies enrollment September 3, 2024 and legislative passage August 28/29. The original reading could not capture official Leginfo or LegiScan through fetch-source; the completion pass below recovered the complete official enrolled HTML through Jina Reader. Governor Newsom's original [September 29 veto message](https://www.gov.ca.gov/wp-content/uploads/2024/09/SB-1047-Veto-Message.pdf) independently confirms it was returned unsigned. This is vetoed text, never an enacted shutdown duty.

**Who is behind it.** California legislative proposal authored by Senator Scott Wiener with coauthors Roth, Rubio and Stern. LegiScan hosts a reproduction, not an independent interpretation. The final enrolled language matters because earlier versions used different subdivisions, definitions, institutional machinery and audit dates.

## Facts

- **Object and control boundary.** Proposed §22602(k) defines full shutdown as cessation of training a covered model, operation of a covered model controlled by a developer, and operation of all covered derivatives controlled by a developer. Exact limiting phrase: "controlled by a developer". Final enrolled September 3, 2024; original proposed legal text reproduced. It does not define full shutdown as eradication of third-party copies. ^f1
- **Developer capability, installed before training.** Proposed §22603(a)(2)(A) requires the developer, before beginning initial training, to "Implement the capability to promptly enact a full shutdown." Same edition/date; original proposal. No numerical maximum latency is specified in this clause. ^f2
- **Shutdown can itself harm infrastructure.** Under §22603(a)(2)(B), the developer must take account, as appropriate, of shutdown-caused "disruptions to critical infrastructure". Same edition/date; original proposal. This is a qualified consideration during shutdown, distinct from proof that the shutdown is safe. ^f3
- **Trigger documentation and continuing review.** §22603(a)(3)(H) requires the safety/security protocol to describe shutdown conditions in detail; §22603(a)(4) requires implementing the protocol as written with responsible senior personnel; §22603(d) annually reevaluates the implemented capabilities and safeguards. Exact trigger word: "conditions". Same edition/date; original proposal. These clauses do not enumerate one universal government-set shutdown trigger. ^f4
- **Verification architecture.** Proposed §22603(e)(1) requires an annual "independent audit" of compliance with that section beginning January 1, 2026. Auditors receive necessary unredacted materials; the report assesses compliance steps, noncompliance and internal controls; the AG can obtain the unredacted report (§22603(e)(3)–(6)). The signing senior officer separately describes the compliance-verification process and supporting testing/evaluation (§22603(f)(2)(C)). Same edition/date; original proposal, never implemented under this vetoed bill. No specific kill-switch exercise, test success rate or adversarial-resistance benchmark is specified here. ^f5
- **Separate infrastructure-operator duty.** Under proposed §22604(a), computing-cluster operators must implement policies/procedures when a customer uses resources sufficient to train a covered model; paragraph (6) includes promptly stopping any resources used to train or operate models under the "customer’s control". Same edition/date; original proposal. The trigger is the qualifying compute use and the target is operator-provided resources, distinct from the developer's controlled-model duty. ^f6
- **Coverage and legal status.** Initial covered-model criteria include "one hundred million dollars" and combine more than 10^26 operations with training compute costing more than $100 million at assessed cloud prices; the covered fine-tuning route combines at least 3×10^25 operations with cost exceeding $10 million (§22602(e)). The governor returned SB 1047 unsigned September 29, 2024 (separate veto-message note). Same enrolled version; statutory proposal, not current law. ^f7

## Views

No outcome assessment in the bill. Its policy design combines a technical capability, documented conditions, governance and compliance review; whether any specific implementation would have met the proposed duty was never adjudicated under this bill. ^v1

## Summary

The final enrolled SB 1047 proposed two related shutdown capabilities. A developer would have had to establish its capability before initial covered-model training and stop training plus models and derivatives under its control. A computing-cluster operator would separately have had to be able to stop resources supporting customer-controlled models when the customer used compute sufficient to train a covered model. The statutory object therefore differs across actors. Neither clause promises control over every copy on unrelated infrastructure.

The developer's protocol would describe conditions for activating full shutdown, implementation safeguards and how the protocol could change. Senior personnel would oversee compliance, and capabilities would be reassessed annually. The proposal also recognized that stopping a model could disrupt critical infrastructure and required the developer to consider that risk as appropriate. This is stronger evidence about intended safe operation than treating full shutdown as an unconditional power cut.

Verification would have used annual independent compliance audits from January 1, 2026, necessary access to unredacted material, public redacted reports, AG access to unredacted reports and senior-officer compliance statements. Those requirements concern compliance with the whole relevant section. The text read supplies no fixed shutdown deadline in seconds, required architecture, mandatory live exercise or numerical reliability threshold.

All of these are historical legislative design. Newsom vetoed the measure September 29, 2024. Compare [[California SB 53 - Frontier frameworks and whistleblower protections]] for the enacted framework law and [[SB 1047 - Assembly Privacy Committee hardware shutdown clarification June 2024]] for an earlier committee explanation that must not replace the final text.

## Key numbers

- Coverage: >10^26 operations and >$100 million initial training; covered fine-tuning route ≥3×10^25 operations and >$10 million (§22602(e), f7).
- Annual independent audits would begin January 1, 2026 (§22603(e), f5); the bill was vetoed before that date.

## Methods and limits

Close reading of final enrolled text through a reproduction host, checked against the governor's original veto. No claim of enacted duties or actual shutdown effectiveness. The official enrolled HTML was subsequently captured in the completion pass below; the PDF remained inaccessible. No audit-specific technical shutdown test is inferred from a general audit clause.
