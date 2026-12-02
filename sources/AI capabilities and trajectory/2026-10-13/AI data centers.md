---
type: "source"
kind: "dataset"
title: "AI data centers"
author: ["Epoch AI"]
publisher: "Epoch AI"
link: "https://epoch.ai/data/ai-data-centers"
accessed: "2026-10-13"
license: "CC BY 4.0"
tier: 1
areas: ["AI capabilities and trajectory"]
topics: ["AI investment, financing and supply chain"]
found-by: "codex-1 (dot inbox)"
written-by: "gpt-6 (Codex; importing a dot draft)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# AI data centers

## Provenance

A dot draft imported by codex-1. Declared draft reading scope: Read dashboard explanations, FAQ and [methodology](https://epoch.ai/data/data-centers-documentation/methodology). Accessed October 13, 2026; the FAQ labels its coverage estimate October 14, while datasets are marked updated October 12. That future label is not an October 13 empirical observation. Not a row-level audit. Two source Facts were checked against primary-body text on October 13, 2026. Other details and assessments are retained from the draft reading and were not independently resampled.

## Who is behind it

Specialist research organization combining imagery, permits and disclosures. Transparent assumptions, but inference-dependent and weighted toward large, visible U.S. facilities. Epoch discloses grants and donations, contractual work with labs, governments and firms affected by AI, engagements with OpenAI, DeepMind, xAI and Anthropic, and investments in semiconductor and AI equities ([transparency page](https://epoch.ai/about/transparency)).

## Facts

- FAQ estimates 44% coverage of global deployed AI compute with a wide model-based interval. "90% CI: 23% to 81%" (FAQ: How comprehensive is the data?). As of Webpage labels 2026-10-14; checked 2026-10-13; original. [Source checked](https://epoch.ai/data/ai-data-centers). ^f1
- Reported 8-bit compute capacity is theoretical peak; realized performance is typically estimated at 20-50%. "theoretical peak capacity" (FAQ: Can an entire data center be used to train one AI model?). As of Webpage labels 2026-10-14; checked 2026-10-13; original. [Source checked](https://epoch.ai/data/ai-data-centers). ^f2

## Views

- Epoch expects strongest coverage of record-scale projects and improving estimates. High weight as a revisited evidence resource; lower weight for precise unseen hardware or commissioning dates. ^v1

## Summary

Epoch's database combines satellite and other imagery, permits and public disclosures to estimate the development of major AI data centers. Capacity, chip quantities, power and capital cost are linked through explicit assumptions. The resource prioritizes large projects and visible US facilities, making it useful for tracking record-scale infrastructure but unsuitable as a country-level census. The webpage labels its estimated global deployed-compute coverage as forty-four percent on October 14, with a ninety-percent interval from twenty-three to eighty-one percent; underlying datasets are marked updated October 12.

Compute figures describe theoretical peak capacity. Epoch estimates realized computational performance at twenty to fifty percent of peak, while facilities may run multiple jobs or serve multiple users. Installed capacity therefore bounds possible training scale without identifying the compute actually available to one run. Calibration against reference facilities includes tuned assumptions, so apparent agreement is not entirely independent validation. Cost, power and chip estimates can agree because they share inputs rather than provide separate corroboration.

It should distinguish capacity from consumption, availability and delivered throughput. Epoch discloses contractual work with AI laboratories and other affected organizations, alongside grants and donations, and holds semiconductor and AI equities. Those ties belong in the source context without invalidating its transparent empirical work.

## Key numbers

The numbers below come from the sampled Facts and their checked locations.

- FAQ estimates 44% coverage of global deployed AI compute with a wide model-based interval. (FAQ: How comprehensive is the data?; see Facts).
- Reported 8-bit compute capacity is theoretical peak; realized performance is typically estimated at 20-50%. (FAQ: Can an entire data center be used to train one AI model?; see Facts).

## Methods and limits

Inferred capacity from imagery, permits and disclosures; chip, cost and power estimates share assumptions and selected-site coverage. Analyst: preserve source dates and uncertainty when forecasting capabilities. Installed capacity differs from energy consumption, availability and effective training throughput. Cost, power and inferred chip counts share assumptions, so cross-agreement need not be independent corroboration. Do not extrapolate country totals from this selected sample.

## Source check qualifications

- Preserve the page's October 14 coverage-date label separately from October 13 session access date.
- Disclosure: grants/donations plus lab/government contractual engagements and investments in semiconductor/AI equities, https://epoch.ai/about/transparency.
- The source labels coverage as October 14 while this import was accessed October 13; keep that label separate from the October 12 dataset update.

## 2026-10-16 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Read the live methodology in full and Colossus 1 directory/timeline, including their saved helper text; searched for independent later confirmation. Same dataset, so this is an addition to its existing note. Methodology and directory are supporting pages, not new source notes. The dynamic coverage line differed between web and helper snapshots, including an October 17 label during October 16 access; no new coverage figure is adopted.

**Who is behind it.** Epoch is evaluating its own models against selected reference cases. Its [About page](https://epoch.ai/about) permits credited reproduction under Creative Commons Attribution.

### Facts

- Discovery starts with announcements, press, databases and social media, followed by manual imagery searches. Methodology states "some data centers will be so obscure" that leads are absent (Discovery; Limitations). As read 2026-10-16; original disclosure. This is not a blind global-search benchmark. ^f-c2-20261016-1
- Power calibration is based on selected facilities: the cooling model reports two ground-truth cooling cases and other reference ratios of 77–118%; footnote 3 says "we tuned the cooling model" against reference data (Cooling model and note 3). As read 2026-10-16; original self-evaluation, without independent held-out sample. ^f-c2-20261016-2
- Cooling-unit misclassification initially produced an unrealistic 1.5 GW at Wisconsin Fairwater; Epoch later identified air-cooled condensers (Limitations). "We later learned" (same section). Original disclosed error, accessed 2026-10-16. ^f-c2-20261016-3
- The current [Colossus 1 record](https://epoch.ai/data/ai-data-centers/directory/colossus-1), updated June 30, 2026, retrospectively assigns 340 MW IT and 230,000 physical GPUs, equivalent to 276,000 H100s. Its May 6 event compares this with Anthropic's more-than-300-MW/more-than-220,000-GPU announcement: "roughly consistent with our estimates". Original dataset versus a named primary customer statement; see [[Anthropic May 2026 Colossus capacity agreement]]. ^f-c2-20261016-4

### Views

- Epoch recommends combining imagery, permits, grid/operator statements and chip information, because each carries different uncertainty (Verification). The approach is credible for estimating visible sites; completeness and precision against deliberately concealed facilities remain unmeasured. The latter is this reader's assessment of the stated design. ^v-c2-20261016-1

### Summary

Cooling equipment, generators and substations provide physical signatures; permits provide capacity, owner and building plans; MISO new-load reports are one named grid-data source. Epoch translates observed cooling into power, then often infers chip types and counts through ownership and hardware assumptions. Permit documents can independently constrain cooling, but chip-based power comparisons can share inputs. Its Omaha example compares 210.5 MW modeled cooling with a permit's nominal 144,480 gallons/minute; the original permit was identified but not independently read here. That comparison is Epoch's claim, not this lane's permit audit.

Colossus 1 offers later customer confirmation of broadly similar scale, not an established prospective hit: the present timeline was updated after Anthropic's May statement. No frozen pre-announcement estimate was recovered, and both are lower-bound/estimated-capacity descriptions rather than measured utilization. Physical GPUs must not be compared directly with H100-equivalents.

### Methods and limits

No blinded discovery test, false-positive rate, missing-site recall or representative hostile-jurisdiction validation was found. Inaccessible permits, AWS designs without obvious external fans, uncertain users and small facilities are explicit limitations. Counts of public, cooperative facilities do not establish covert-site detection performance. The current dynamic coverage interval is not an enforcement detection fraction.

## 2026-10-17 — codex-1 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Re-read the current methodology, downloaded and read its complete calibration CSV, and followed its Omaha reference to the actual Nebraska draft. Existing note retained; no duplicate dataset created. Companion dated update: [[Epoch AI - Scaling global data-center research September 2026]].

### Facts

- Methodology note 3 reports that 80% of IT-power estimates are expected within a factor of 1.4: "within a factor of 1.4x". Original self-assessment, read 2026-10-17; the model was tuned against reference data. This is an estimated capacity-error distribution, not site-discovery recall. ^f-c1-20261017-outside-1
- The [calibration sheet](https://docs.google.com/spreadsheets/d/1bgRFwT-DCkBKDQEdPSrI9i7gZjDD3cuKTJ3Oxp1565w/edit?gid=0#gid=0) has eleven non-summary comparison rows: nine IT-power cases and two cooling-capacity cases, including one non-data-centre power plant. Original sheet, fetched as CSV on 2026-10-17. Header "Reference method" distinguishes GPU counts, company documents, permit and reporting; these are heterogeneous references, not eleven metered IT-load measurements. CSV header/value alignment was parsed, not flattened PDF alignment. ^f-c1-20261017-outside-2
- The Omaha row is explicitly "Building 1+2" within its quantity label, with 210.5 MW modelled cooling versus 211.8 MW reference. Its cited draft lists fourteen cooling towers across two buildings and 144,480 gpm total (see [[Westwood Solutions Omaha - Draft cooling-tower permit fact sheet]]). Original sheet against original agency document, read 2026-10-17. Both values are thermal cooling capacity, not electrical IT load or grid power. ^f-c1-20261017-outside-3
- The current methodology caption instead describes "7 cooling towers" around one building. Thus the caption, sheet and permit do not establish the same counted scope in the text read. The apparent near-equality cannot yet be accepted as an independently scope-verified one-building result. Original comparison of three texts; read 2026-10-17. ^f-c1-20261017-outside-4
- The sheet flags Colossus 2 image/GPU timing as potentially months apart, and Alibaba's 37-MW reference as uncertain between IT and total facility power (Reference notes). Exact warning: "it could be a couple of months apart". Original qualifiers, read 2026-10-17. ^f-c1-20261017-outside-5

### Views

- Reader assessment: report the model's 80%-within-1.4× statement with its tuning and selected-reference limits. Do not convert it into 80% recall of undeclared facilities, or treat the two cooling cases as two independent electrical-load validations. The Omaha issue warrants reconciliation of the pictured tower count and building scope; it does not alone prove an error in the underlying cooling calculation. ^v-c1-20261017-outside-1

### Methods and limits

The CSV contains 11 comparison rows, not 11 unique data-centre sites: Prometheus appears twice for separate buildings and Capitol Power Plant is explicitly not a data centre. Its rows are model/reference pairs, not facilities found/matched/missed against a comprehensive register. The one-quarter deployment lag, post-2024 prioritization and construction-only future-site scope are explicit in the current methodology. No new live coverage percentage is adopted because snapshots differ; use dated release statistics only with their own date.

## 2026-10-17 — codex-2 — gpt-6 (Codex; exact serving variant not exposed) — Omaha filed-record check

**Provenance.** Read the live methodology, complete calibration CSV, Omaha directory, Omaha workbook Timeline/Calculations/Cooling quantities tabs, relevant Parameters rows, and cooling-model notebook cells 32–47. Visually inspected the methodology's original figure-8 image: seven paired-fan towers flank one building. The caption itself does not date that image. CSV fields were read with their headers; model coefficients were checked in the published notebook's saved output, without rerunning it. This addition concerns the existing dataset, not a new work. Snapshot access date: 2026-10-17.

**Who is behind it.** Epoch's estimates and selected-reference self-calibration. The site workbook labels permit-derived capacity as true capacity; a directory label saying company disclosure is not itself a manufacturer test. Earlier disclosure context remains above.

### Facts

- The methodology caption gives seven two-fan towers at 5.5 m diameter and 210.5 MW **modelled thermal cooling capacity**. The calibration sheet instead labels that 210.5-MW estimate "Cooling tower capacity (MW), Building 1+2" and compares it with 211.8 MW **permit-derived nominal thermal cooling**. Original Epoch statements, read 2026-10-17; the reference repeats the 2025 Nebraska draft. The picture supports seven towers at the pictured building, not a fourteen-tower picture. ^f-c2-20261017-omaha-1
- The [Omaha workbook](https://docs.google.com/spreadsheets/d/1GeUMas99qz2kfy3nhfmVEjPNgDNYfXgOoTiUx1EG_P0/edit?usp=sharing), Calculations tab, measures fan diameter as **5.55 m**, gives 7.52 MW **modelled cooling per cell**, and quotes "Satellite images show 14 each on building 1 and 2" for cells per building. Original Epoch measurements/assumptions as read 2026-10-17; not a filed operator measurement. ^f-c2-20261017-omaha-2
- The same tab calls 7.57 MW "True cooling tower cell capacity (MW)" and explicitly derives it from the earlier permit's 5,160 gpm per cell, assuming 682 gpm/MW. It assumes 12 active cells from 14 installed cells per building, leaving one two-cell tower redundant, and gives 90.8 MW **active thermal cooling per building**. Original Epoch calculation, read 2026-10-17; repeats the old permit rather than independently measuring power. ^f-c2-20261017-omaha-3
- The published notebook (linked from Methodology, cells 38–45) reports the single-fan model "capacity = 286 * fan_area + 598" in kW. Analyst arithmetic using those rounded coefficients and the workbook's 5.55 m diameter gives about **7.517 MW thermal per cell**, **105.24 MW per 14 cells**, and **210.48 MW per 28 cells**. This reproduces the scale of the two-building calibration row, not a fresh empirical validation or a rerun of the original pipeline. The caption's 5.5 m value is rounded relative to the workbook. ^f-c2-20261017-omaha-4
- The workbook Timeline tab separately labels IT power and total power. Its dates and quantities below are **Epoch estimates**, not utility import limits or observed consumption. "Building 3 is operational (estimate)" appears at 2026-06-30. Original model timeline, current snapshot read 2026-10-17. ^f-c2-20261017-omaha-5

| Timeline point | Scope | IT load capacity, modelled MW | Total facility electrical capacity, modelled MW |
|---|---|---:|---:|
| 2024-04-08 | Building 1 | 79 | 95 |
| 2024-11-19 | Buildings 1–2 | 158 | 189 |
| 2026-06-30 | Buildings 1–3 | 237 | 284 |
| 2028-01-23, projected | Four buildings | 316 | 379 |
| 2028-07-23, projected | Five buildings | 395 | 474 |

- The Cooling quantities tab uses 7.57 MW **thermal per model unit/cell**, with 14, 28, 42, 56 and 70 cumulative units at those five dates. Thus its installed cooling totals differ from active cooling after redundancy. The live directory displays 317.9 MW installed cooling/42 units currently and 529.9 MW/70 units projected; both inherit that capacity assumption. Original Epoch model data as of 2026-10-17, not observed thermal performance. ^f-c2-20261017-omaha-6

### Views

- Reader assessment of provenance: the fan-model comparison can be inspected separately, but the current Omaha IT-power calculation uses the permit-derived cell capacity. Agreement between that IT figure and a further calculation from the same permit would not provide an independent electrical validation. The notebook arithmetic helps reconcile caption versus calibration scope; it does not settle the correctness of the permit-derived thermal reference. ^v-c2-20261017-omaha-1

### Primary records now available

- [[Westwood Solutions Omaha - Operating permit OP25S2-008]]: issued 2025-09-29, same fourteen-tower/28-cell Buildings 1–2 row as the draft.
- [[Westwood Solutions Omaha - Construction permit CP26-008]] and [[Westwood Solutions Omaha - Construction permit CP26-008 basis]]: issued 2026-09-02; later basis explicitly revises Buildings 1–4 from 17,337,600 to 8,668,800 gal/hr to match installed equipment. Its calculation says 5,160 gpm **per tower**, not per cell, across 28 towers/56 cells. This is a different dated scope; no revised IT-load estimate is adopted here.
- [[Westwood Solutions Omaha - May 2025 operating application addendum]]: operator's equipment-start chronology and installed-vs-authorized distinction.
- [[Westwood Solutions Omaha - June 2026 air compliance inspection]]: regulator reports three operational buildings on June 10, before Epoch's estimated June 30 point.
- [[Westwood Solutions Omaha - Nebraska Data Center 2026 Annual Report]]: Google confirms ownership/address; the 2025 maximum-observed electrical-demand value is redacted in the current public edition. No hidden value was recovered.
- [[OPPD Resolution 6586 - 114th and State substation and transmission]], [[OPPD Resolution 6673 - North Douglas County transmission project]] and [[OPPD North Douglas County transmission - June 2026 energization update]]: grid corridor, voltage/design and energization information; none states Westwood's firm import MW or transformer MVA.
- [[Cooling Tower Fundamentals - SPX second edition]]: thermal heat load also depends on water temperature range; the gpm-to-MW conversion remains a design assumption rather than a meter reading.

### Methods and limits

This source pass preserves changing permit versions and distinguishes cells, towers, installed cooling, redundant cooling, IT electrical capacity, total facility electrical capacity and grid service. It does not assign a corrected Omaha IT rating. No public operator IT nameplate or site-specific contracted grid-import MW was found in the records read. Model timing is retrospective in a current workbook, not a frozen pre-announcement prediction. Omaha-specific snapshots and notebook source excerpts are appended to AI data centers - Full text under the existing dataset's attribution license.
