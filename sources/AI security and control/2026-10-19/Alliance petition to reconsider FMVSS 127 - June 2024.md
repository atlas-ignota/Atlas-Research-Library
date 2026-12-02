---
type: "source"
kind: "report"
title: "Petition for Reconsideration of Final Rule NHTSA Docket 2023-0021"
author: ["Puro, Sarah","Alliance for Automotive Innovation"]
issued: "2024-06-24"
publisher: "Alliance for Automotive Innovation"
link: "https://www.autosinnovate.org/posts/agency-comments/stpc/safety/2024-safety/AEB%20Petition%20for%20Reconsideration%206-24-2024"
report-number: "NHTSA-2023-0021"
accessed: "2026-10-19"
tier: 2
areas: ["AI security and control"]
topics: ["Automatic emergency braking effectiveness and false activation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Petition for Reconsideration of Final Rule NHTSA Docket 2023-0021

**Provenance.** Signed June 24, 2024 industry petition, including its legal/engineering appendix, found through the Alliance announcement and the downloadable URL in that page's HTML. Read the requested changes, false-positive argument, simulation assumptions and deactivation evidence. [Announcement](https://www.autosinnovate.org/posts/agency-comments/reconsideration-aeb-rule-petition). The source is the petition, not NHTSA's characterization of it.

**Who is behind it.** Sarah Puro, vice president for safety and technology policy, signs for the Alliance for Automotive Innovation, which represents manufacturers and suppliers affected by the rule. It supports AEB deployment while advocating lower regulatory burden and changes to no-contact, test, warning and deactivation provisions. Its simulations and European fleet data are interested-party submissions, without independent replication in this run.

## Facts

- The petition is dated "June 24, 2024" (covering petition, p. 1). It requests reconsideration of five aspects of the May 9 rule (pp. 1–2), including no-contact practicability, test allowances, malfunction/deactivation, audio muting and costs. Original filing, not an agency finding. ^f1
- Requested relief includes "reducing the maximum test speed" and "To allow manual deactivation under limited conditions" (covering petition, pp. 2–3). As filed June 24, 2024; the Alliance's proposed changes, not enacted requirements. ^f2
- The obstructed-pedestrian example assumes a subject speed of 31 mph±1 mph, specified position tolerances and "peak braking deceleration of 0.9 G with an initial braking input rate of 3 G per second" (Appendix A, p. 15). Under its nominal model the system must respond "within 0.35 seconds"; selected adverse tolerances yield "0.15 seconds response time" (Appendix A, p. 16). Original simulation claims as of June 2024, not measured fleet false-stop frequencies or observed human reaction times. ^f3
- The petition reports European data for "over 30,000 R152 compliant vehicles" taking "more than 12 million trips" and says "less than 0.005% of all trips had AEB deactivated" (Appendix A, p. 32). It also reports 0.2% of vehicles deactivated AEB more than 10 times. The underlying collection period and full trip-level data are not given in this passage; manufacturer-supplied evidence repeated by the Alliance, not independently audited. ^f4

## Views

- The Alliance predicts that earlier prediction/intervention to meet no-contact requirements will increase false positives or perceived false positives and rear collisions, and criticizes the absence of quantified disbenefits (Appendix A, pp. 17–20,40–42). Its confidence is assertive but no measured incremental false-positive rate is supplied. ^v1
- It argues that case-by-case recalls are inadequate to remedy the regulator's initial choice of performance standard: "It is not sufficient, or fair" (Appendix A, p. 20). It reasons by analogy with early airbag mandates; NHTSA rejects that analogy in [[FMVSS 127 - response to reconsideration petitions 2024]]. ^v2
- It recommends multi-step manual deactivation with automatic restoration at the next key-on cycle, citing special equipment/off-road situations and rare European use (Appendix A, pp. 31–32). It treats those observations as evidence deactivation need not materially undermine aggregate benefits. ^v3

## Summary

The Alliance asks NHTSA to revise five clusters of requirements rather than abandon automatic braking. Its central objection is that no-contact testing, high speeds, tight pedestrian choreography and single-run expectations demand performance beyond reliably repeatable existing systems. It argues that earlier or more sensitive interventions could create rear collisions, inconvenience and consumer rejection.

Appendix A makes that mechanism concrete with a simulation of a pedestrian emerging from behind parked vehicles. Given specified braking and position assumptions, it calculates a 0.35-second nominal response allowance and 0.15 seconds under adverse allowed tolerances. These are scenario-model results. They neither establish how frequently such inputs arise in traffic nor quantify phantom-braking incidence.

The petition also seeks flexibility over malfunction indications, audio suppression and driver deactivation. It proposes a multi-step off control that restores at the next ignition cycle, with European fleet figures offered as evidence of infrequent use. The passage does not supply an observation period or a dataset sufficient for external validation.

This is the strongest original source for the industry's reasoning and requested relief. It should be paired with NHTSA's November response, which partly clarifies technical wording while rejecting the main requests and treating incremental false-positive harms as unquantified. The parties disagree over practicality and the implications of uncertainty; neither document supplies a prospective empirical false-positive cost curve for the new standard.

## Key numbers

0.9 G peak/3 G-per-second ramp model assumptions and 0.35/0.15-second scenario response allowances (Appendix A, pp. 15–16; f3). European fleet: over 30,000 vehicles, over 12 million trips, claimed under 0.005% trip deactivation (Appendix A, p. 32; f4).

## Methods and limits

Advocacy supported by calculations, selected regulatory precedents and undisclosed manufacturer data. Statements that the rule increases false positives are predictions, not measured effects. NHTSA subsequently corrected an obstructed-pedestrian setup error and disputed the inference. The appendix's source citations have not all been independently read.

## Reproduction limits

The complete petition is linked at its original publisher. No explicit reuse licence was located; the library retains a source note and short quotations rather than a complete reproduction of this externally copyrighted work.
