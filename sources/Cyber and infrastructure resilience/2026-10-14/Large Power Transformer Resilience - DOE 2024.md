---
type: source
kind: report
title: "Large Power Transformer Resilience: Report to Congress"
author: ["United States Department of Energy"]
issued: 2024
publisher: "United States Department of Energy"
link: "https://www.energy.gov/sites/default/files/2024-10/EXEC-2022-001242%20-%20Large%20Power%20Transformer%20Resilience%20Report%20signed%20by%20Secretary%20Granholm%20on%207-10-24.pdf"
report-number: "EXEC-2022-001242"
accessed: 2026-10-14
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Critical grid asset selection and restoration targets","Large power transformer spares and supply","Transformer sharing triggers and deployment timing"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Large Power Transformer Resilience: Report to Congress

**Provenance.** DOE's July 2024 report; title/Secretary message, executive summary, replacement logistics and sparing/cruciality analysis pp.21–32 read, with references. On 2026-10-12 the transformer-spares pass added inventory, deployment and reserve-policy findings. July 10 signature date appears in the file's official name; frontmatter uses the cover's year. Full text: Large Power Transformer Resilience - DOE 2024 - Full text.

**Who is behind it.** Federal energy department synthesizing laboratory analysis, industry inventories and interviews. Historical modelling and self-reported spares carry different evidential weight.

## Facts

- About 17% of the selected high-voltage substations were crucial under at least one metric; about 28% of top-voltage LPT equivalents were in them: "about 17 percent" (IV.4.2, p.31). As of the 2016 study; repeats [DOE 2017](https://www.energy.gov/sites/prod/files/2017/04/f34/Strategic%20Transformer%20Reserve%20Report%20-%20FINAL.pdf), whose indexed methods/limits were read. ^f1
- Cruciality analysis was "not updated" (IV.4.4, p.32). Original disclosure, July 2024. ^f2
- The model removed each site's transformers while leaving the rest of the substation "operational" (IV.4.1, p.29). Repeats the 2016 analysis, not a whole-site attack experiment. ^f3
- The voltage scope was Texas 345 kV, Western 500 kV and Eastern 500/765 kV; units were three-phase "transformer equivalents" (p.31 and footnote 6). Three physical single-phase units can count as one equivalent. Historical 2016 analysis repeated by DOE, July 2024. ^f4
- Utility-reported ≥345-kV spares rose "over 10 percent" between 2016 and August 2023 (IV.4.4, p.32). DOE survey account; no absolute total disclosed. ^f5
- Grid Assurance "does not disclose" its spare count (p.32). Original DOE disclosure, July 2024. ^f6
- Expedited conventional-spare transport/energization totals "3–4 weeks" (Table 1, pp.21–22). Nominal minimum; site preparation assumed concurrent, not timed separately. Original DOE sequence, July 2024. ^f7
- The report retains the 2017 industry-led reserve "recommendation" (Executive Summary, p.ii). Original DOE policy statement, July 2024. ^f8
- DOE says STEP has never been "utilized" (IV.1.1, p.23), citing its Grid Assurance interview [60], 2023. No 2026 activation check. ^f9
- WattStock had "no inventory" (IV.1.5, p.26), following funding-related postponement. Repeats company interview [64]; historical status reported July 2024, not current audit. ^f10
- RecX's 2012 pilot energized within "six days" (IV.2.1, p.27). Repeats earlier DOE/EPRI accounts; original demonstration report not read. Prototype result, not national capacity. ^f11
- DOE expressly reports no Grid Assurance replacement supplied: "As of this writing, GA has not yet actually provided a replacement LPT." (IV.1.4, printed p.24; physical PDF p.30). Original DOE assertion as of July 2024; underlying fieldwork dates are not specified for this sentence. This does not establish non-use through October 2026. ^f12
- Table 1's post-arrival stage is "Assemble and energize" (printed p.22): placement/assembly 3 days, wiring testing 3, vacuum 3, oil filling 1, settling 5, testing/commissioning 1. Original nominal minimum activities, July 2024. Their arithmetic sum is 16 activity-days, not a measured emergency interval or a separately validated critical path. ^f13
- DOE assigns "last-mile" transport to the subscriber after delivery to its chosen drop-off point (IV.1.4, printed p.26). Original program description, July 2024, citing Grid Assurance FAQ [58], accessed April 2023. Arrival at a rail drop-off and arrival at the substation must be distinguished. ^f14

## Views

- DOE treats sparing as dependent on compatibility, event scope and feasible transport (IV.4, p.28). Engineering assessment; no universal restoration confidence. ^v1

## Summary

The public method ranks single-site transformer losses by incremental thermal load-serving capability and reactive-power headroom in summer-peak interconnection power-flow models. Breaks in the ranked curves separate crucial from non-crucial sites (pp.29–31). This identifies electrical consequences; it does not simulate repair time.

Library inference: use the method to identify candidate bottlenecks, then add a time-dependent recovery assessment. A high consequence rank should trigger questions about surviving parallel paths, usable replacements, access, installation work and restart dependencies. Treating every transformer at a ranked substation as a separate retrofit site would mix physical equipment with the study's counting convention.

The historical percentages should not be multiplied by an unrelated national substation total. The voltage scope and operating assumptions must match the denominator. A current assessment would also need to show whether its selected sites remain crucial under changed dispatch, topology and restoration plans. No conversion from these historical percentages to the pitch's transmission-plus-generation asset population has been demonstrated here.

## Key numbers

- Table 1 post-arrival activity durations: 3 + 3 + 3 + 1 + 5 + 1 = 16 activity-days (p.22, f13); nominal, not observed.
- 17% substations; 28% three-phase-equivalent LPTs (p.31).
- Texas 345 kV; Western 500 kV; Eastern 500/765 kV (p.31).
- One three-phase equivalent can represent three physical single-phase units (p.31, footnote 6).

## Methods and limits

Historical steady-state, single-substation transformer-removal model. Does not establish a current count, coordinated cyber scenario or 72-hour recovery.

The new inventory survey measures August 2023 utility holdings, while the cruciality denominator remains from 2016. The 2016 comparison reported aggregate spares at 116% of crucial-site transformer equivalents (IV.4.3); that does not establish technical matching or access under simultaneous losses. Shipping and site-energization endpoints must remain separate.

For STEP triggers, use the actual [[Spare Transformer Sharing Agreement - EEI]]: its public June 2020 edition requires terrorism, disabling damage and a presidential emergency declaration together. DOE's abbreviated either/or wording is less precise. Likewise, the [[NATF RESTORE Program Frequently Asked Questions]] 2025 edition permits replenishment within a reasonable commercially available period, rather than the older 18-month description here.

## 2026-10-17 — codex-1 — gpt-6: steel, core imports and factory equipment

**Provenance.** Read §§III.3.3–III.3.6,pp.14–16, in the actual DOE PDF/helper text. Much of the steel evidence repeats Commerce2020 and DOE2022; the underlying Commerce work was separately read this session as [[Transformer steel and component imports - BIS Section 232 report 2020]].

### Facts

- DOE says amorphous steel is "not generally used in domestic LPTs" (§III.3.6,p.16), while naming Metglas as the sole US producer. As of July2024; agency synthesis, not a prohibition or claim that amorphous distribution-transformer designs replace LPT core material. ^f20261017c1steel1
- Factory expansion depends on equipment: "winding machines or core tables can take 1–2 years to obtain" (§III.3.4,p.15). As of July2024; repeats manufacturer interviews[3]/[4], not purchase-order data. ^f20261017c1steel2
- DOE records "unclear boundaries between GOES rolls, laminations, and cores" in Commerce's manufacturer survey (§III.3.5,p.15). As of July2024; repeats/interprets Commerce2020. Its roughly80%embodied-material dependence and roughly20%raw-roll penetration have different scopes and cannot be interchanged or added. ^f20261017c1steel3

### Views

- DOE identifies quality/grade, input cost and competing demand from other transformer classes as material supply constraints (§III.3.5,pp.15–16). It traces the near-term GOES-capability recommendation to DOE2022, rather than new national production data. ^v20261017c1steel1

**Methods and limits added.** The passage's claim that laminations and cores lack the raw-GOES tariff premium is historical. [[Transformer cores added to Section 232 derivatives - BIS August 2025]] and subsequent2026 measures change that policy context. Do not present the2024 text as current tariff guidance.

