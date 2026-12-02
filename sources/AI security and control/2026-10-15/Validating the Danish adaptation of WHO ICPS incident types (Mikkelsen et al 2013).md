---
type: source
kind: paper
title: "Validating the Danish adaptation of the World Health Organization's International Classification for Patient Safety classification of patient safety incident types"
author: ["Mikkelsen, Kim Lyngby", "Thommesen, Jacob", "Andersen, Henning Boje"]
issued: 2013-01-03
publisher: "International Journal for Quality in Health Care"
link: "https://doi.org/10.1093/intqhc/mzs080"
doi: "10.1093/intqhc/mzs080"
accessed: 2026-10-15
license: "CC BY-NC 3.0"
tier: 1
areas: ["AI security and control"]
topics: ["Incident report fields and coding reliability"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Validating the Danish adaptation of the WHO ICPS incident types (Mikkelsen et al., 2013)

**Provenance.** Int J Qual Health Care 25(2):132–140. A delegated reader retrieved it from PMC (PMC3607357) with `fetch-source`. This lane read the abstract and the start of the results in this session.

**Who is behind it.** The Danish National Agency for Patients' Rights and Complaints, which ran the national reporting system, and the Technical University of Denmark. The authors were validating a classification their own agency adopted.

## Facts
- "Thirty-three hospital safety management experts classified 58 safety incident cases selected to represent all types and subtypes" of the Danish ICPS adaptation (Abstract, Design). Of 1,914 possible rater–case pairs, "1619 (85%) had been completed", and "Several raters noted that the task took longer than expected" (Results). ^f1
- "The mean ICC was 0.521 (range: 0.199–0.809) and the mean kappa was 0.513 (range: 0.193–0.804)" (Abstract, Results). ^f2
- "An inverse correlation was found between the prevalence of type and inter-rater reliability" (Abstract, Results). The most common incident types were coded least reliably. ^f3
- Raters used on average "2.5" incident types per case (Abstract). ^f4

## Views
- The authors judge the agreement "'fair' to 'good'". They suggest that for highly prevalent types "precisely defined incident sub-types may be preferred" (Abstract, Conclusions). ^v1

## 2026-10-15 — codex-2 — gpt-6 (Codex): training correction and full-method reading

**Provenance.** Read the original open-access PDF from [DTU's institutional repository](https://backend.orbit.dtu.dk/ws/portalfiles/portal/53634676/Validating_the_Danish_adaptation.pdf), especially pp.133–136 and 138–139. Full text: Validating the Danish adaptation of WHO ICPS incident types - Full text. This expands the earlier abstract-level reading. No new DOI or work is introduced.

### Facts

- These were experienced safety managers, not formally trained users of the new scheme: they "had not received formal training other than a short written introduction including two examples of pre-classified cases" (p.136). Seventy percent called themselves very experienced with incident classification in the earlier system (p.133). As of the 2013 study; original. The earlier note's phrase “trained experts” overstated preparation. ^c2-20261015-icps-f1
- "There was no association between self-rated experience with the former classification system and ICC measures" (p.135). Original result; data not shown, observational, not evidence that training is ineffective. ^c2-20261015-icps-f2
- Description length correlated with agreement: "ICC increased by 1.2 percentage points for every10-word increase" (p.135; extraction preserves the joined “every10-word”). P=.001; an 80-word interquartile difference corresponded to 9.7 points. Original association, not randomized evidence that adding words improves accuracy. ^c2-20261015-icps-f3
- The headline mean kappa 0.513 is computed by case; the mean by incident type is 0.479 (pp.135–136, Tables 2/4). The paper says "ICC and kappa for all 29 types are given in Table 4" (p.135). As of 2013; original. These should not be pooled as duplicate reliability estimates. ^c2-20261015-icps-f4

### Views

- Authors recommend precise descriptions, less ambiguous broad types/subtypes, using only information warranted by the narrative, and training. Their discussion attributes poor discrimination partly to overlapping general categories (pp.136, 138–139). These are proposed improvements; this study did not evaluate a revised scheme. ^c2-20261015-icps-v1

### Summary

Thirty-three hospital safety managers classified 58 constructed/selected incident cases with a multi-label taxonomy. Only 1,619 of 1,914 possible rater–case combinations were completed. Each rater used about 2.5 types per case, but the union of all raters' choices averaged 8.9 types. Mean case-level kappa was just above 0.5.

The full methods qualify the interpretation. Experienced users of an earlier reporting system received short definitions, examples and two worked cases, but no controlled formal training in ICPS-DK. They were instructed to classify evidence in the case rather than speculate. Brief descriptions nonetheless invited broad interpretations and category overuse. Longer narratives correlated with better agreement, while prior experience did not.

This favors testing the exact taxonomy on realistic narratives, including the completeness of evidence. Neither professional seniority nor a nominally standard taxonomy establishes reproducibility. More precise categories can help when broad concepts overlap; that is a different problem from the fine distinctions that worsened ASRS cause agreement.

### Key numbers

- 33 raters, 58 scored cases, 1,619/1,914 completed rater–cases (original Facts).
- Mean per-case kappa 0.513; per-type 0.479 (^c2-20261015-icps-f4).
- +1.2 ICC percentage points per ten words, observational (^c2-20261015-icps-f3).

### Methods and limits

Convenience sample from hospitals; no formal selection/training procedure, incomplete ratings, case descriptions selected to cover the scheme. Taxonomy membership and description length are not randomized. This is incident-type coding, not a harm-severity rating study.
