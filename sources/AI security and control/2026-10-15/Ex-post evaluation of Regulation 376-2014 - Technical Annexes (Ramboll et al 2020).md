---
type: source
kind: report
title: "Ex-post evaluation of Regulation (EU) No 376/2014 on the reporting, analysis and follow-up of occurrences in civil aviation: Technical Annexes"
author: ["Ludden, Vanessa", "Jansen, Lara", "Sharp, Fraser", "Martínez, Rubén", "Cabeza, Antonio", "Barragan, Javier Manuel", "Marchesan, Davide", "Biscotto, Micol", "Tomasello, Filippo", "Senatore, Costantino", "Ruscio, Daniele", "Hoet, Linus", "Ramboll Management Consulting", "ALG", "DeepBlue", "DLA Piper", "European Commission, Directorate-General for Mobility and Transport"]
issued: 2020
publisher: "Publications Office of the European Union"
link: "https://data.europa.eu/doi/10.2832/955238"
doi: "10.2832/955238"
accessed: 2026-10-15
license: "© European Union, 2020. Reproduction is authorised provided the source is acknowledged."
tier: 2
areas: ["AI security and control"]
topics: ["Incident report fields and coding reliability"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Ex-post evaluation of Regulation 376/2014: Technical Annexes (Ramboll, ALG, DeepBlue and DLA Piper for DG MOVE, March 2020)

**Provenance.** The technical annexes, several hundred pages, of the consultants' study behind the Commission's evaluation [[Evaluation of Regulation (EU) No 376-2014 on occurrence reporting in civil aviation (SWD 2021-30)]]. A delegated reader retrieved them from the EU Publications Office with `fetch-source`. This lane read the passages cited below in the extracted text in this session (survey questions 12–17, workshop notes and the ECR data-quality analysis). Page numbers are the printed ones. `bib` lists the corporate authors; the named writers come from the title page. The cover is dated March 2020; the publication year is 2020.

**Who is behind it.** Consultants contracted by DG MOVE: Ramboll (evaluation), ALG (aviation consulting and data analysis), DeepBlue (aviation human factors) and DLA Piper (law). The legal notice says the views "do not necessarily reflect the official opinion of the Commission". This is a commissioned evaluation of a Commission regulation. The data analysis uses EASA's ECR, and the qualitative material comes from surveys and workshops with national authorities and organisations.

## Facts
- Measure: a "'completeness percentage' indicator … mainly captures the average percentage of reports in which each specific field has been used / informed (i.e. is not null)", applied to the common mandatory fields in the ECR "over the ten-year period 2009-2019" (p. 205). ^f1
- Which fields get filled: "The common mandatory data fields have remained more or less constant, over 80% of data completeness, being the most informed fields within the ECR. Quite the opposite happens with the fields related to accidents and serious incidents, which record a low level of completeness (near 20%). An average increase of 4% (from 60% to 64%) is observed in the completeness percentage of the studied fields, as a whole" (p. 205). Aerodrome data rose to "69% of completeness from an initial 30% point in 2016" (p. 205). ^f2
- Attribution: "the degree of improvement introduced thanks to the implementation of Regulation 376/2014 is 10.22% in the completeness indicator", with the caveat to "bear in mind the methodological limitation of this analysis" (p. 206). ^f3
- Quality checks are uneven: "Data quality checking processes must be applied … To conduct this exercise manually is practically unfeasible due to the huge quantity of occurrences reported … there is no harmonized way to meet with this requirement and Member States have developed their own means" (p. 206). ^f4
- Survey of organisations (N=20): mandatory fields are often "very specific, and therefore not relevant to all organisations/reporters", for example "state of registry, aircraft serial number, number of injuries, aircraft category". "five respondents believe that many mandatory fields are not actually relevant for safety analysis", and "two highlight that the large number of mandatory fields makes the reporting forms not user-friendly and thus disincentivise reporting". "two others note that not enough is being considered" (p. 141). ^f5
- Missing data is fixed by hand: safety managers "often liaise with the reporter to fill in the blanks (i.e. missing data)"; only three respondents described automatic checks (p. 142). ^f6
- On ADREP/ECCAIRS compatibility (N=22): "seven respondents believe they do to a certain extent, and four believe they do to a small extent. Five, however, believe they do not at all. The others (6/22) were unable to answer" (p. 142). ^f7
- Taxonomy burden: national authorities said the Regulation increased workload "specifically because the ADREP taxonomy is too complex" (workshop notes, Session A, §1.13). On risk classification, "eight indicate that the same taxonomy is used most of the time; 12 that the same taxonomy is used only some of the time; and eight that the same taxonomy is not used at all across organisations" (p. 114). ^f8

## Views
- The consultants conclude that the Regulation "has contributed to a slight increase in the use of most of the attribute fields" and "may have brought benefits in terms of data quality" (p. 206). They hedge that causal inference "cannot be easily done" from the time-series method (p. 205). ^v1

## Summary
This is the only measurement found of how often each class of field gets filled in a large mandatory occurrence-reporting system. In the European Central Repository, the generic mandatory header fields (date, location, occurrence class, narrative and the like) were over 80% complete. Specialist fields for accidents and serious incidents were near 20%, though these are the rarest and most consequential events. Overall completeness across the studied fields moved only from 60% to 64% over the evaluation period, and the consultants attribute about a 10-point rise in the indicator to the Regulation, with stated methodological limits.

The qualitative material explains why. Reporters said a single mandatory list included fields irrelevant to many of them (an air navigation service provider asked for aircraft serial numbers). That raised workload and discouraged reporting, while a minority said the list was too short for analysis. Authorities found the ADREP taxonomy too complex, used different risk taxonomies, and filled gaps by phoning reporters. Quality checking was not harmonised and was impossible to do manually at scale.

For AI agent incidents this suggests three things (Library inference). A short common core gets filled. Detailed causal or technical fields for the most serious events need an investigator or automated capture. And one list for all reporter types needs conditional "if applicable" logic.

## Key numbers
- Common mandatory fields: over 80% complete; accident and serious-incident fields: about 20%; studied fields overall: 60% to 64% (p. 205; ^f2).
- Effect attributed to the Regulation: 10.22 points in the completeness indicator (p. 206; ^f3).
- ADREP/ECCAIRS helpfulness: 7 to a certain extent, 4 small, 5 not at all, 6 unsure, of 22 (p. 142; ^f7).
- Risk taxonomy consistency: 8 most of the time, 12 some of the time, 8 not at all (p. 114; ^f8).

## Methods and limits
- The completeness indicator averages non-null rates across fields and does not test accuracy. A field filled with "unknown" may count as non-null; this lane did not check how the indicator treats it.
- Counterfactual forecasting by interrupted time series; survey Ns of 15–31.
- This lane read selected sections only, not the whole annex.
