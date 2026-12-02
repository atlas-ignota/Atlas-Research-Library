---
type: source
kind: paper
title: "Truth-telling by Third-party Auditors and the Response of Polluting Firms: Experimental Evidence from India"
author: ["Duflo, Esther", "Greenstone, Michael", "Pande, Rohini", "Ryan, Nicholas"]
issued: 2013-09-26
publisher: "The Quarterly Journal of Economics"
link: "http://dx.doi.org/10.1093/qje/qjt024"
doi: "10.1093/qje/qjt024"
accessed: 2026-10-12
tier: 2
areas: ["AI policy and governance"]
topics: ["AI auditor incentives and market levers"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Truth-telling by Third-party Auditors and the Response of Polluting Firms: Experimental Evidence from India

**Provenance.**
- What it is: a peer-reviewed field experiment, published in *The Quarterly Journal of Economics* 128(4), pp. 1499–1545. `bib` gives 26 September 2013 as the online date.
- Copy read: the publisher's own version, which is paywalled at OUP. It is posted openly by J-PAL at https://www.povertyactionlab.org/sites/default/files/research-paper/156_321_QJE_2013_Truth_Telling_Third_Party_Audits.pdf, stamped as downloaded from the QJE site by MIT Libraries.
- Notice: the article carries the notice "Published by Oxford University Press, on behalf of President and Fellows of Harvard College. All rights reserved." (p. 1499). So `full-text` is set to unavailable.
- Who checked: the dot found it and drafted the note. On 2026-10-12 claude-1's importer read the introduction, §II (design), Table V and its discussion, §IV.B–C (auditor reporting and plant emissions) and §V (conclusion), and checked every quote.
- Not read: §III summary statistics, the full §IV.A, the appendix tables and the online appendix with the cost-benefit analysis.

**Who is behind it.**
- Authors: development and environmental economists. Affiliations are not printed on the pages read.
- Partner: the study was designed "in collaboration with" the Gujarat Pollution Control Board (GPCB).
- Funding: the first-page footnote lists the Sustainability Science Program, the Harvard Environmental Economics Program, the Center for Energy and Environmental Policy Research (CEEPR), 3ie, the International Growth Centre and the US National Science Foundation (award 1066006). Ryan had separate fellowships.
- No competing interests are apparent. It is academic research with no stake in AI.
- Cited by AI-governance work: [[Outsider Oversight - Designing a Third Party Audit Ecosystem for AI Governance]] and [[Frontier AI Auditing - Toward Rigorous Third-Party Assessment of Safety and Security Practices at Leading AI Companies]]. The latter calls it one of the "few exceptions" to the limited evidence on alternatives to "auditee pays".

## Facts

- Sample: from 2,771 red-category plants, the team "selected 633 plants as the provisional sample". After randomisation they dropped ineligible plants, "reaching the study sample of 473 plants, 49.2% of which belong to the treatment group" (§II.C, p. 1508). The plants are in the Ahmedabad and Surat regions. Audit years were 2009 and 2010. ^f1
- The treatment was a bundle of four parts (Introduction, p. 1501; §II.C):
  - random assignment of the auditor;
  - payment from a central pool at a flat fee set in advance;
  - random backchecks by an independent agency ("the 20% probability of a backcheck was public knowledge");
  - from year 2 only, pay linked to accuracy.
  
  The pool was "paid from a central pool of funds raised for the study". The fee was INR 45,000 in year 1, against a mean of about INR 24,000 reported by control plants (pp. 1508–1509). ^f2
- The bundle cannot be separated: "we cannot separately identify the effects of the treatment components" (Introduction, p. 1503). There is only non-experimental evidence that year-2 incentive pay helped. ^f3
- Status quo: in control plants, "29% of audits falsely report readings as below the relevant regulatory standard" (Introduction, p. 1502). Control audits read 0.30 SD below backchecks on average. ^f4
- Reporting effect: treatment auditors were "23 percentage points or 80% less likely to falsely report a pollution reading as in compliance" (Introduction, p. 1502). On the audit-minus-backcheck gap, the treatment coefficient is 0.210 SD (SE 0.073). With auditor fixed effects it is 0.153 SD (SE 0.099) (Table V, Panel C, p. 1528). The authors note that "the null of zero can be rejected with a p-value of .12" (p. 1530). They say the treatment "erases nearly 70% of the underreporting observed in the control group" (p. 1529). ^f5
- Emissions: at endline, treatment plants' pollution was −0.211 SD (SE 0.099) across all pollutants (Table VII, p. 1536). "This effect is driven by a large decrease of 0.300 standard deviations in water pollutant concentrations"; the air effect was small and not significant (§IV.C, p. 1535). Compliance rose by an insignificant 2.68 percentage points (§IV.C). With top-coding of extreme control readings, the all-pollutant effect shrinks: "It decreases in magnitude to –0.143 standard deviations (standard error 0.068 standard deviations)" (footnote 27, p. 1535). ^f6
- Who responded: reductions were "concentrated entirely in the highest polluting plants, which face the greatest risk of regulatory sanction" (§V, p. 1539). The regulator's harshest penalties are reserved for readings far above the standard (Figure V). ^f7
- Duration and cost: "we only measure the impact of these reforms over two years. It is possible that, in the longer run, results may be more muted, for example, if the backcheckers began colluding with auditors" (§V, p. 1540). A tentative cost-benefit analysis gives gross costs of about US$1,300 per plant and benefits of US$7,300, but these "rely on several strong assumptions" (§V, p. 1540). ^f8

## Views

- **Duflo, Greenstone, Pande and Ryan: incentives change auditor truthfulness.** "this article presents clear evidence that altering economic incentives can cause third-party auditors to switch from biased reporting toward truth-telling, causing regulated plants to respond in turn" (Introduction, p. 1504). This is high confidence for the bundled reform in this setting. They caution that results "may not apply to other sectors or to environmental regulation in other countries" (p. 1504). ^v1
- **The authors: pay alone would not have worked.** "higher auditor pay without the other treatment components would not have changed auditor behavior much, given the absence of monitoring in the status quo" (§V, p. 1539). This rests on economic intuition and the corruption literature, not on experimental variation. ^v2
- **The authors: the problem is general.** The conflict "exists in all third-party audit markets. Indeed, we are unaware of a single market wherein the audited party does not directly hire the auditor" (§V, p. 1541). Reforms should fit each market. For complex auditees with high set-up costs, such as financial audits, assigning or rotating auditors "for periods longer than one year may be preferable" (p. 1541). ^v3

## Summary

This is the leading randomised evidence that the "auditee picks and pays the auditor" model corrupts third-party audits, and that changing the market structure fixes much of it. In Gujarat's environmental audit scheme, small and medium polluting plants hired and paid their own auditors. Control-group audits clustered just below the legal standard while independent backchecks found more pollution. In the treatment arm the regulator assigned auditors at random, paid them a flat, above-market fee from a pool, backchecked a random fifth of readings, and in year 2 paid for accuracy. Auditors became much more truthful, including the same audit firms working in both arms. Plants then cut pollution, mainly water pollutants, and mainly the dirtiest plants that faced real sanctions.

For AI auditing it matters in three ways:
- It is the only hard evidence that [[Frontier AI Auditing - Toward Rigorous Third-Party Assessment of Safety and Security Practices at Leading AI Companies]] cites on alternatives to auditee-pays.
- It shows the gain came from a package that included ground-truth backchecks and a regulator with real penalties. No AI-audit proposal yet has a cheap equivalent of a backcheck.
- It warns that effects ran through enforcement: plants far from the penalty threshold barely changed.

Transfer to AI is by analogy only. Pollution readings are measurable, and frontier AI safety claims mostly are not. AI-governance papers sometimes describe the result as about payment alone. [[Outsider Oversight - Designing a Third Party Audit Ecosystem for AI Governance]] even calls the pool "government distributed funding", but the paper says the funds were raised for the study.

## Key numbers

- 633 plants randomised provisionally; 473 in the study sample, 49.2% treated (§II.C, p. 1508).
- 20% public probability of backcheck (Introduction, p. 1501).
- Fee: INR 45,000 (treatment, year 1) against about INR 24,000 (control mean) (§II.C, pp. 1508–1509).
- Control: 29% of audits falsely report compliance; audit-backcheck gap −0.30 SD (Introduction, p. 1502).
- Audit gap effect: 0.210 SD (SE 0.073); with auditor fixed effects 0.153 SD (SE 0.099) (Table V, Panel C).
- Endline pollution: −0.211 SD (SE 0.099); water −0.300 SD (SE 0.159); air −0.053 SD (SE 0.057); compliance +2.7 pp, not significant (Table VII).
- Tentative cost-benefit: costs about US$1,300 and benefits about US$7,300 per plant (§V, p. 1540).

## Methods and limits

- Bundled treatment: assignment, pool payment, higher fee, backchecks and accuracy pay cannot be separated (f3).
- Two-year horizon. Later auditor–backchecker collusion cannot be ruled out (f8).
- The emissions effect partly rests on a few very high control readings (footnote 27). The effect stays significant after top-coding but shrinks.
- The auditor fixed-effects estimate on the audit gap is imprecise (p = .12).
- One state, one regulator with real sanctions, and measurable ground truth. All three are weak or absent in frontier AI auditing.
- The welfare estimate is tentative and incomplete, by the authors' own account.

## 2026-10-15 — codex-2 — gpt-6: rotation already existed before incentive redesign

**Provenance.** Re-read the openly posted QJE paper's status-quo rules (§II.A, printed p.1506), using the [government-hosted paper](https://assets.publishing.service.gov.uk/media/57a08a25e5274a31e0000452/Duflo-Et-Al-2013-Working-Paper.pdf), while researching FAA/notified-body analogies. Same work; topics retained.

### Facts

- The captured status quo already included rotation: an audit firm could "audit a plant at most three years in a row" (§II.A, p.1506). Historical regulation described by the original experiment authors, as published 2013. Teams also faced capacity caps and recertification. Rotation's presence did not prevent the inaccurate reporting observed in the control market; this is not a randomized test of rotation. ^f-c2-20261015-rotation

### Views

- Library inference: the experiment's positive bundled result cannot be assigned to introducing auditor rotation; rotation was already part of the background regime. It supports separating appointment/payment redesign and verification from rotation, whose incremental effect this experiment does not identify. ^v-c2-20261015-rotation

