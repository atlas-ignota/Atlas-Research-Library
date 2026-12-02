---
type: "source"
kind: "paper"
title: "Early Recalls and Clinical Validation Gaps in Artificial Intelligence–Enabled Medical Devices"
author: ["Lee, Branden","Kramer, Patrick","Sandri, Sara","Chanda, Ritika","Favorito, Crystal","Nasef, Olivia","Ross, Joseph S.","Sharfstein, Joshua","Dai, Tinglong"]
issued: "2025-08-22"
publisher: "JAMA Health Forum"
link: "http://dx.doi.org/10.1001/jamahealthforum.2025.3172"
doi: "10.1001/jamahealthforum.2025.3172"
license: "CC BY 4.0"
accessed: "2026-10-19"
tier: 1
areas: ["AI security and control"]
topics: ["Product recalls and safety-stop implementation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Early Recalls and Clinical Validation Gaps in Artificial Intelligence–Enabled Medical Devices

**Provenance.** Original cross-sectional research letter, found by searching JAMA Health Forum for AI-device recalls and clinical validation. Read the published article in Europe PMC JATS XML (PMC12374217), including figures' captions and disclosures; DOI metadata verified with bib. [Publisher edition](https://jamanetwork.com/journals/jama-health-forum/fullarticle/2837802); [archive edition](https://pmc.ncbi.nlm.nih.gov/articles/PMC12374217/). Figures' plotted bars were not independently transcribed.

**Who is behind it.** Johns Hopkins medicine, public-health and business researchers with Georgetown and Yale collaborators. Ross discloses outside grants from FDA, industry and nonprofit funders and expert-witness work; Dai reports unpaid research collaboration with Digital Diagnostics. Hopkins supplied financial-database access and a Discovery Award; funders reportedly had no study role. The authors favor stronger premarket testing and surveillance; proposed investor-pressure mechanisms are speculation.

## Facts
- **Cohort, extraction window and unit:** “all FDA-cleared AIMDs” were matched to recall records “from November 15 to November 30, 2024”; “Each recall number–device pair was counted as 1 event” (Methods). This is a November 2024 cross-section of the FDA list, not a 2025 annual incidence cohort. Original linkage of FDA records. ^f1
- **Devices versus entries:** “Among 950 AIMDs, 60 (6.3%) were associated with 182 recall events” (Results). Figure 1 caption separately defines recall-number/device pairings, distinct FDA recall numbers, and recall numbers arising from one issue. The 182 counts pairings, not 182 independent failures or 182 devices; the unique-number/issue counts were not verified here. As of the November 2024 extraction; original study result. ^f2
- **Cause classification:** “Diagnostic or measurement errors accounted for 109 recalls” (Results), encompassing 935,063 units. Other reported totals are functionality delay 44 recalls/755,647 units, physical hazards 14/8,192, and biochemical hazards 13/76,257. These are manufacturer-attributed categories; they do not establish an AI-model defect. The four listed categories total 180, while the study total is 182; a postmarket-change category is defined in Methods, but no unverified residual is assigned to it here. November 2024; original classification of FDA records. ^f3
- **Early timing and administrative status:** “79 (43.4%) occurred within the first 12 months of device clearance”; “108 recalls (59.3%) remained unresolved at the study end date” (Results). Denominator is 182 recall pairings, not 950 devices. Figure 1 describes the latter as nonterminated recalls; that is not a verified count of units still in use. November 2024; original analysis. ^f4
- **Validation and adjusted association:** Validation was “classified as none, retrospective dataset, or prospective trial based on FDA summaries” (Methods). Lack of reported validation was associated with any recall, “odds ratio [OR], 2.8; 95% CI, 1.6-4.7” (Results), adjusted for manufacturer type, clearance year and specialty. The none category is the public-document classification, not proof that FDA received no clinical evidence. November 2024; original observational association. ^f5

## Views
- Lee and colleagues suggest prospective evaluation, time-limited clearances tied to confirmatory evidence, and stronger surveillance. They reason from early recalls and the validation association; they do not establish that these interventions prevent recalls (Discussion). ^v1

## Summary
This study links a 950-entry FDA AI-device list to recall records and classifies both premarket clinical-validation reporting and manufacturer type. Its 60 recalled devices and 182 recall-number/device pairings are separate outputs. A device can contribute several entries, and one underlying issue can generate several recall numbers. Consequently the 6.3% device share and 43.4% first-year share of recall entries measure different things.

Diagnostic or measurement errors lead the manufacturer-attributed cause categories, ahead of functionality delay, physical hazards and biochemical hazards. These concern AI-containing products as a whole; neither the list nor this category scheme isolates failures of a learned component. The authors also report that more than half of recall entries were administratively unresolved at extraction. They do not measure successful installation of corrective software or the number of unsafe units still operating.

Logistic regression links absent reported clinical validation to higher odds of any recall. The authors also find a public-company association, but their proposed investor-pressure explanation is not tested. Public summaries can omit evidence, updates outside the recall system are excluded, and recently cleared devices have less follow-up. This is an important observational baseline with clear unit definitions, rather than a deployment-exposure failure rate.

## Key numbers
- 950 listed devices; 60 with recall (6.3%); 182 recall pairings (Results; f2).
- 79/182 within 12 months; 108/182 nonterminated at extraction (Results; f4).
- Reported-validation absence: adjusted OR 2.8 (95% CI 1.6–4.7) for any recall (Results; f5).

## Methods and limits
- Kaplan–Meier recall-free survival and adjusted logistic regression; source records are public FDA summaries and recall entries. No unit-sales or patient-use denominator.
- The Results' broad use of “events” differs from the caption's narrower “unique recall events”. Retain the authors' explicit pair-count definition.
- Public validation reporting, excluded nonrecall software updates, differential follow-up and unverified cause attribution limit interpretation. Do not add this cohort to the overlapping Lin or Windecker cohorts.
