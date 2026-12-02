---
type: "source"
kind: "paper"
title: "Empirically evaluating the effect of security precautions on cyber incidents"
author: ["Gandal, Neil","Moore, Tyler","Riordan, Michael","Barnir, Noa"]
issued: "2023-10"
publisher: "Computers & Security"
link: "https://doi.org/10.1016/j.cose.2023.103380"
doi: "10.1016/j.cose.2023.103380"
accessed: "2026-10-16"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Cybersecurity control effectiveness and insurance evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Empirically evaluating the effect of security precautions on cyber incidents

**Provenance.** DOI metadata verified; read the final 28-page author manuscript at [Tyler Moore's site](https://tylermoore.utulsa.edu/cose23.pdf), covering survey, identification argument, results, diagnostics and acknowledgments. The [WEIS 2022 precursor](https://weis2021.econinfosec.org/wp-content/uploads/sites/10/2022/06/weis22-gandal.pdf) is another version of this work, not another independent study. Empirically evaluating security precautions and cyber incidents - Full text

**Who is behind it.** Economists at Tel Aviv and Columbia and cybersecurity researcher Tyler Moore at Tulsa. The survey was conducted by Israel's Central Bureau of Statistics and National Cyber Directorate. Funding acknowledged from NSF 2147505 and US–Israel BSF 2016622/2021711. The authors do not sell a particular security control.

## Facts

- The July 2020–March 2021 survey drew 2,500 firms from a 29,825-firm private-sector population with more than ten employees; 2,020 responded (81%). Analysis uses only 993 aware of INCD guidance, rather than the full national sample (§3, manuscript pp. 8–10). Both controls and previous-12-month incidents are self-reported. The incident question includes “both attack attempts and successful breaches” (p. 10), not solely loss-making compromises. Original analysis, 2023. ^f1
- Using full implementation of 2017 guidance as an instrument, authors model all six basic controls as reducing incident probability from “80% to 42%” for a specified high-risk large-firm profile (pp. 4, 23–24). This is a modeled **38 percentage point** change for that profile, not the population-average observed rate. The six combine passwords, updates, two-factor authentication, endpoint malware detection/response, supported software and encryption. Original 993-firm analysis. ^f2
- Both instrumented security coefficients have a “p-value of 0.09” (p. 23), with one-tailed p<.05; the authors' abstract language about robust significance must be read with that qualification. Original result, 2023. ^f3
- The authors explicitly decline conclusions about “causal effects of particular security precautions” (p. 4). Their regressions concern a control count or bundle; they cannot supply separate MFA, EDR, patching or encryption effects. Original limitation, 2023. ^f4

## Views

- Gandal and colleagues interpret sign reversal between ordinary and instrumented regressions as evidence that protective investment is obscured by reverse causality and target attractiveness. They argue an imperfect instrument could bias estimates toward zero and regard the bundle estimate as conservative (§5.3); this depends on their instrument assumptions. ^v1

## Summary
This is a rare explicit attempt to address endogenous adoption using national firm data. A simple regression says firms with more controls report more incidents. The authors instrument the security variables with full implementation of an earlier INCD guidance document and include firm-size, revenue, high-tech, cloud, industry and website-behavior characteristics. The resulting associations reverse sign.

The instrument's validity is argued rather than randomized. The authors interpret implementation as unobserved vigilance and assume vigilance changes incident outcomes only through measured security adoption. A reviewer should consider whether vigilance also changes incident detection/reporting, staffing, response or other unmeasured defenses; this note raises that as an identification concern, not an empirical finding of invalidity. The authors acknowledge some firms might implement guidance after incidents and provide a sensitivity argument.

An 80%-to-42% model prediction for the riskiest profile is useful evidence about a package, with uncertainty, but it is not an observed reduction in paid claims. The six-basic indicator has a two-sided p-value around .09, and the sample is restricted to firms aware of guidance. Only about a tenth of incident-handling firms reported harm, preventing a harm/cost analysis. The study therefore addresses reported incident frequency, not loss severity, industrial outages, or individual control efficacy.

## Key numbers

- 2,020 respondents, 993 used; July 2020–March 2021 survey (§3).
- High-risk model profile: 80% to 42% with six-basic bundle (pp. 4, 23–24).
- Two-sided p=.09 for both IV control specifications; one-sided p<.05 (p. 23).

## Methods and limits
Stratified national sample excludes agriculture, finance, education and health; regression sample further selects guidance-aware firms. Self-report, unknown exact adoption timing, assumed exclusion restriction, and incident outcome including attempts. No separate utility/OT estimate or dollar-loss model. Table 2 coefficients are not transcribed here because this reading did not visually verify their column alignment.
