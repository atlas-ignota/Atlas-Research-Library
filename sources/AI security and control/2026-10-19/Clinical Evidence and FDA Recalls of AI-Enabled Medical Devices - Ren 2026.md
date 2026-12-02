---
type: "source"
kind: "paper"
title: "Clinical Evidence and FDA Recalls of Artificial Intelligence–Enabled Medical Devices"
author: ["Ren, Yijun","Zheng, Yi","Windecker, Daniel","Fraser, Alan G.","Siontis, George C. M.","Caiani, Enrico G."]
issued: "2026-06-11"
publisher: "JAMA Network Open"
link: "http://dx.doi.org/10.1001/jamanetworkopen.2026.17920"
doi: "10.1001/jamanetworkopen.2026.17920"
license: "CC BY 4.0"
accessed: "2026-10-19"
tier: 2
areas: ["AI security and control"]
topics: ["Product recalls and safety-stop implementation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Clinical Evidence and FDA Recalls of Artificial Intelligence–Enabled Medical Devices

**Provenance.** Original retrospective cohort analysis found by forward searching the 2025 recall literature. Read published Europe PMC JATS XML (PMC13261491), main Methods, Results, Discussion and disclosures. [Publisher](https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2850190); [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13261491/). Bibliography verified. No numbers were copied from flattened multiheader tables; quoted effect estimates below appear in Results prose.

**Who is behind it.** Politecnico di Milano, Bern, Cardiff and Italian clinical/engineering researchers. EU Horizon 2020 funded initial CORE-MD tool development; this study received Italian Ministry of Health support. Caiani reports outside personal fees and nonfinancial support. The team developed a surveillance tool used in its own study, relevant to its favorable assessment of combining surveillance sources.

## Facts
- **Reused cohort:** “903 devices” included “43 (4.8%)” with recall; median time from authorization to recall was “458 (263-1092) days” (Results). Devices authorized November 8, 1995–August 31, 2024; reports censored August 31, 2024 (Methods). These are Windecker 2025's same device and recall cohort, not 43 new independent cases. Original extended analysis of that dataset. ^f1
- **Different postmarket units:** “179 unique FSNs” concerned “39 devices (4.3%)” (Results). Field safety notices were retrieved from 18 European national-regulator websites, deduplicated and manually coded; they are not 179 FDA recalls (Methods, Retrieval and Analysis of FSNs). Original CORE-MD extraction through August 31, 2024. ^f2
- **Clinical-evidence estimate:** Missing clinical-performance-study information had “HR, 1.39; 95% CrI, 0.84-3.52” for time to recall (Results, Posterior Inference and Parameter Interpretation). That credible interval includes 1. The study labels elevated/protective associations using an 80% posterior-probability threshold, separately defined in Statistical Analysis. Original model, analysis May 2025–March 2026. ^f3
- **Problem-code estimate:** Usage problems (IMDRF A23) had “HR, 3.33; 95% CrI, 0.97-10.71” (Results, Posterior Inference and Parameter Interpretation). The interval includes 1. Software-operation category A11 covers written programs or AI systems; none of these broad codes by itself proves an AI-model cause. Original model of device-level coded problems, August 2024 endpoint. ^f4

## Views
- Ren and colleagues favor integrating international manufacturer field notices, MAUDE and premarket evidence in a unified surveillance system. They interpret missing clinical information and usage problems as risk signals, while acknowledging sparse events and broad device heterogeneity (Discussion, Limitations and Conclusions). ^v1

## Summary
This study adds European field safety notices and FDA MAUDE problem codes to the 903-device dataset published by Windecker in 2025. It keeps time from authorization to recall as the outcome and uses a Bayesian Weibull proportional-hazards model with shrinkage across many candidate predictors. The 43 recalled devices are inherited from the earlier study; the new work expands the surveillance information and modeling, rather than providing an independent recall base rate.

The team retrieves 179 unique manufacturer field notices for 39 devices, codes problems using IMDRF categories and combines those signals with MAUDE. Missing clinical-study information and usage problems have elevated posterior hazard estimates, but their reported 95% credible intervals include no association. The authors' lower threshold of 80% posterior directional probability explains their use of “associated” despite those intervals. Absence of a study and missing study information remain separate states.

Signals from field notices are associated with recall, but a manufacturer notice may already be closely connected to corrective action. The Methods treat problem indicators as device-level exposures assembled through the endpoint, without a described restriction to signals available before each recall. This reader therefore does not interpret the model as a prospectively validated early-warning predictor. Sparse events, broad categories and overlapping data limit comparison with the 2025 analyses. The paper is most useful for surveillance integration, uncertainty, and a more careful time-to-event treatment.

## Key numbers
- Same 903-device/43-recall cohort as Windecker 2025 (f1).
- 179 distinct field notices, 39 devices, 18 countries (f2).
- Missing clinical-study information HR 1.39 (95% CrI 0.84–3.52); usage problems HR 3.33 (0.97–10.71) (f3–f4).

## Methods and limits
- Bayesian Weibull model with regularized horseshoe prior; sparse exposures, no interaction modeling, no prospective external validation reported in the read text.
- Many candidate variables and only 43 recalled devices. Associations concern product-level recall and broad problem categories, not confirmed AI causation.
- The temporal-predictor concern above is this reader's methodological inference, not an author admission.
