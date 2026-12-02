---
type: "source"
kind: "report"
title: "The Risk of Geomagnetic Storms to the Grid: A Preliminary Review"
author: ["Roodman, David"]
issued: 2015
publisher: "SSRN Electronic Journal"
link: "http://dx.doi.org/10.2139/ssrn.3635861"
doi: "10.2139/ssrn.3635861"
bib: "verified"
tier: 1
license: "CC BY-NC-SA 3.0 US; GiveWell publisher-wide license, see Converter notes"
accessed: "2026-10-15"
areas: ["Cyber and infrastructure resilience"]
topics: ["Geomagnetic storm risk and grid protection"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The Risk of Geomagnetic Storms to the Grid: A Preliminary Review

## Provenance

GiveWell/Open Philanthropy commissioned risk review, followed from the prior lane's lead. DOI checked with bib; its title matches. Read the June 29, 2015 GiveWell PDF's overview, storm comparisons, statistical applications, literature reviews, spatial analysis, transformer evidence and conclusion; skimmed basic physics/statistics. Also checked June 30 author-copy overview and probability passages in the browser. The PDF contents/page references differ between editions. This predates final TPL-007 approval and is not an evaluation of its installed outcomes.

## Who is behind it

David Roodman writes as a GiveWell/Open Philanthropy researcher assessing philanthropic priorities, bringing statistical rather than grid-engineering expertise. He explicitly describes himself as a newcomer and his findings as tentative. He consulted scientists, transformer manufacturers and stronger-protection advocates, and attributes conclusions to himself. Manufacturer reassurances and advocate loss scenarios receive scrutiny; neither is treated as independent validation. No utility or blocker-vendor funding is stated in the reviewed document.

## Facts

- Roodman's own fitted Carrington-scale storm recurrence estimate is 0.33% per decade, with a 95% interval of 0–4% in the overview and Dst analysis: "0.33%/decade" (June 29 PDF printed pp.3,39; June 30 pp.3,38). As of 2015; original statistical analysis, not measured catastrophe frequency. ^f1
- The same PDFs retain a different summary estimate, "0.266%/decade", with 0–8.6% interval (June 29 p.43; June 30 p.42). As of 2015; original text's internal inconsistency, not reconciled by this reading. The 2017 update explicitly uses 0.33% and 0–4% as the old results. ^f2
- Dst analysis uses January 1957–September 26, 2014 data, event clustering, and a generalized Pareto fit above 150 nT (June 29 pp.37–39). Its Carrington comparison uses an estimated absolute Dst of 850 nT: "850 nT" (p.43), against observed 589 nT for 1989. As of 2015; own analysis using Kyoto Dst data and repeating [Siscoe et al.](https://doi.org/10.1016/j.asr.2005.02.102) for 1859; that original was not read here. ^f3

## Views

- Roodman's tentative overall catastrophe estimate is "well under 1%/decade" (p.4). His reasons include weaker extrapolated tails than popular power-law estimates, local rather than continental extremes, and historical storms without widespread permanent transformer loss. This is his judgment about catastrophe, separate from the fitted probability of a storm. ^v1
- He disputes Kappenman's tenfold worst-case multiplier: a citation chain turned Stenquist's 1921 Swedish upper bound into a point observation, then compared a local extreme with a wide-area 1989 disturbance (pp.20–23). This is Roodman's source reconstruction; Stenquist and Kappenman were not independently read in this run. ^v2
- He still recommends research and scrutiny of utilities/regulators: rare-event records are short, engineering responses can be nonlinear, and proprietary models/pure-DC tests do not settle delayed damage under actual AC load (pp.51–54). His spatial and engineering conclusions are tentative. ^v3

## Summary

The review weakens the confident story that a once-a-century storm would destroy hundreds of transformers and leave a continent without power for months. It does not dismiss that possibility. Roodman separates three questions: storm severity and frequency; whether short, intense disturbances occur simultaneously over a large area; and whether transformers fail permanently under the resulting currents. A high estimate at any one step does not establish the combined catastrophe rate.

His statistical contribution replaces fixed power-law extrapolation with extreme-value methods that better fit the observed curved tail. His historical comparison generally places Carrington within roughly twice modern large storms, rather than ten times their magnitude. He acknowledges that average equatorial hourly Dst is an imperfect proxy for local second-to-minute stresses on grids. The record can also miss combinations of CME speed, orientation and sequencing that have not occurred during modern observations.

On engineering he finds conflicting evidence: automatic tripping and some experiments suggest limited permanent damage; field cases and correlations suggest delayed degradation may be undercounted. He particularly questions relying on manufacturers' closed models to establish their own equipment's robustness. A slow succession of failures might exhaust spares or might allow replacement without humanitarian crisis. The report does not resolve that choice, price a mitigation portfolio, or compare TPL-007 alternatives. Read with [[Updating My Risk Estimate for the Geomagnetic Big One]], which raises recurrence uncertainty substantially.

## Key numbers

- 0.33% per decade, 0–4% interval: storm recurrence, not catastrophe (Facts f1); inconsistent retained summary 0.266%, 0–8.6% (f2).
- 850 versus 589 nT absolute Dst: reconstructed 1859 versus observed 1989, not a universal grid-damage ratio (f3).
- Overall catastrophe probability well below 1% per decade: a tentative 2015 judgment (v1), not a current verified frequency.

## Methods and limits

Critical literature review, expert conversations, source tracing, original extreme-value fits and spatial visualization. No destructive grid experiment, representative transformer-failure registry or independent reproduction of code was performed here. Some historical incidents repeat other sources. The retrospective 2017 correction shows why the original confidence interval must not be treated as settled. Edition inconsistencies are preserved rather than silently corrected.

## Versions and full text

- [GiveWell June 29 PDF, version 5](https://files.givewell.org/files/labs/geomagnetic-storms/The_risk_of_geomagnetic_storms_5_dr.pdf), downloaded; The Risk of Geomagnetic Storms to the Grid - Full text.
- [Author June 30 PDF, version 6](https://davidroodman.com/david/The%20risk%20of%20geomagnetic%20storms%206%20dr.pdf), selected browser passages read; helper 403.
- [SSRN posting](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3635861), posted 2020; same work/DOI, not a new study.
- Original Open Phil PDF URL returned 403. Introductory [GiveWell blog series](https://blog.givewell.org/2015/06/29/geomagnetic-storms-an-introduction-to-the-risk/) is related exposition, not separately counted evidence.
