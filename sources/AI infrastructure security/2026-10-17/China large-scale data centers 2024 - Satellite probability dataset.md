---
type: "source"
kind: "paper"
title: "Spatial distribution and environmental attributes dataset of China’s large-scale data centers in 2024"
author: ["Yang, Ziwei","Zhou, Kaile","Niu, Yue"]
issued: "2026-06-01"
publisher: "Scientific Data"
link: "https://www.nature.com/articles/s41597-026-07548-x"
doi: "10.1038/s41597-026-07548-x"
accessed: "2026-10-17"
license: "CC BY-NC-ND 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Data-centre registers, discovery and coverage"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---
# Spatial distribution and environmental attributes dataset of China’s large-scale data centers in 2024

## Provenance
Found by searching satellite data-centre detection validation. Read the publisher HTML body, methods, validation, usage notes and declarations, plus selected pages of the linked 32-page Article in Press PDF. DOI helper verified the bibliography and returned retracted: false. The ordinary publisher route returned a cookie challenge; adding the publisher's cookies-not-supported query returned the actual HTML and PDF. Dataset DOI [10.57760/sciencedb.32970](https://doi.org/10.57760/sciencedb.32970) and the authors' [code repository](https://github.com/ziweiyang1206/data-center-classification) describe the same work; raw geospatial data and executable notebooks were not audited.

## Who is behind it
Hefei University of Technology management and energy/environment researchers. Funding: National Natural Science Foundation of China grants 72242103 and 72271071. Zhou is a Scientific Data editorial-board member; the declaration says he did not manage this review. Authors evaluate their own dataset and classifiers. Their argument favours region-specific modelling and environmental planning; it is not an AI-hardware census.

## Facts
- The 2024 inventory contains 1,005 screened map locations: "1,005 confirmed large-scale data center locations" (Methods, Compilation; PDF p.7). Original compilation from Gaode/Amap POIs, with deduplication and visual screening; not 1,005 newly satellite-discovered sites. Accessed 2026-10-17. ^f1
- Training uses 1,005 positives and 2,010 negatives, including warehouses and industrial plants: "3,015 samples" (Methods, Sample construction; PDF p.13). Original study; 2024 baseline. Ten provincial model regions contain about 60% of confirmed sites, with a 7:3 within-region train/validation split (Regional probabilistic modelling; PDF pp.14–15). ^f2
- The delivered raster is a probability product, "not binary classifications" (Usage Notes; PDF p.27); 10-m feature rasters include resampled 500-m VIIRS night lights (Methods). Original method, 2024 imagery; read 2026-10-17. Resampling does not create 10-m night-light observations. ^f3
- The authors report within-province mean F1 0.8875 versus pooled national-model F1 0.8276: "lower average F1 score" (Technical Validation, Accuracy assessment; PDF p.23). Original self-evaluation, not population discovery recall. Values are in the narrative, not inferred from flattened tables. ^f4
- Transfer worsens across dissimilar regions: Inner Mongolia's model has mean cross-region F1 0.684; several other models average 0.80–0.81: "weaker transferability" (Cross validation; PDF pp.26–27). Original balanced-sample evaluation; read 2026-10-17. ^f5
- Reference points are "reported facility locations" (Usage Notes), with positional uncertainty rather than exact footprints. The described CSV fields are geography, climate and facility type (Data Records). No site-level MW, chip inventory or observed AI workload is supplied by the schema described here. Original schema disclosure; 2024 baseline. ^f6

## Views
- Yang, Zhou and Niu argue that remote-sensing probability surfaces can guide searches beyond published locations and support power-system planning. They qualify this as likelihood, with region-dependent thresholds and transfer performance, rather than a definitive list of unpublicized facilities. ^v1

## Summary
This open research dataset is a useful counterpart to curated frontier-AI trackers because it publishes a repeatable spatial-classification approach for China. The confirmed inventory begins with map-service POIs, then screens duplicate, ambiguous and visually inconsistent records. It therefore supplies an inventory of 1,005 reported sites and contextual environmental attributes, rather than an independently established count of all Chinese data centres.

The modelling adds Sentinel-2 reflectance, built-up and vegetation indices, image texture, and night-light intensity. Province-specific random forests generate probabilities across ten regions containing roughly 60% of the confirmed facilities. The authors report mean within-region F1 of 0.8875, compared with 0.8276 for a national model. Transfer testing is materially weaker for Inner Mongolia (mean F1 0.684), illustrating the danger of moving a detector between different landscapes. These are classification metrics conditional on selected samples and reference labels. They do not establish the number of independently discovered, subsequently confirmed hidden facilities.

The study's confirmed locations, predicted pixels, and unknown omitted population must remain separate. Neither the probability-map output nor a high F1 supplies an AI/non-AI classification or a MW estimate.

## Key numbers
- 1,005 confirmed POIs; 2,010 background samples; 3,015 total (§Methods; f1–f2).
- Ten model regions; about 60% of confirmed POIs; 7:3 split (§Methods; f2).
- Mean F1 0.8875 provincial versus 0.8276 pooled; Inner Mongolia transfer 0.684 (§Technical Validation; f4–f5).
- Capacity in MW: not reported at facility level; IT load, grid connection and announced capacity cannot be reconstructed from these fields (f6).

## Methods and limits
Manual morphology checks establish consistency with data-centre structures, not operator or registry confirmation. No held-out government-register reconciliation, verified yield of unlisted candidates, absolute missed-facility count, or AI-specific recall is reported in the sections read. Balanced or deliberately selected validation populations differ from screening a country with a very low base rate. Active learning adds samples until metrics stabilize; no untouched final field-discovery audit is described. No numerical MW threshold defines large-scale in the methods read. The HTML's schema description was checked, but individual table cells and Figure 7 bars were not independently visually audited; quoted metrics above come from narrative paragraphs.
