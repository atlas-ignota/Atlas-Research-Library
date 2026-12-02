---
type: topic
title: "Long-term digital preservation and integrity checking"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Long-term digital preservation and integrity checking

**Scope.** Preserving readable, intact information over long periods: latent-fault audits, replica repair, film ingest verification, etched media and accelerated-aging evidence. [[Shelf life and upkeep of strategic stockpiles]] covers physical stored supplies; [[Evidence preservation agreements for AI incident review]] covers incident-specific custody.

**Read this first.** This topic organizes existing library source notes, preserving their reading, edition and attribution limits. It does not newly verify the underlying records.

## Overview

- **Physical possession is insufficient for integrity.** Baker and colleagues describe reading and checksum/replica comparison to detect latent faults. [Baker et al. f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/A%20fresh%20look%20at%20the%20reliability%20of%20long-term%20digital%20storage.md)
- **Ingest checks and recurring audits differ.** FFI's Piql account describes a full readback when film is written, without establishing periodic verification afterward. [FFI Piql f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/A%20risk%20assessment%20of%20the%20Piql%20Preservation%20Services.md)
- **Media claims retain their evidential basis.** Norner's film statement reports accelerated aging, while Rosetta's producer reports etched content quantities. [Norner f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Data%20storage%20for%20the%20coming%20generations%20-%20Norner%20testing.md) [Rosetta f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Care%20and%20Feeding%20of%20Your%20Rosetta%20Disk.md)

- **Longevity forecasts do not replace readers or system-level integrity checks.** NIST/LC optical tests use conditional survival/error thresholds; modern JEITA tape claims concern magnetic performance; Silica's thermal voxel model excludes mechanical/chemical damage and still needs optical/computational decoding ([NIST/LC f1-f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NIST%20Library%20of%20Congress%20Optical%20Disc%20Longevity%20Study%202007.md), [JEITA f1-f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/LTO-9%20tape%20media%20lifetime%20evaluation%20-%20JEITA%202023.md), [Silica f1-f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Laser%20writing%20in%20glass%20for%20archival%20data%20storage%20-%20Silica%202026.md)).

## Facts

### Integrity, repair and verification stages

- Baker and colleagues explain latent-fault auditing by reading data and checking checksums or replicas; intact-looking media is insufficient evidence of intact information. [Baker et al. 2006 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/A%20fresh%20look%20at%20the%20reliability%20of%20long-term%20digital%20storage.md)
- FFI describes full film readback and checksum verification at Piql ingest before deleting originals; this is separate from periodic preservation auditing. [FFI Piql 2016 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/A%20risk%20assessment%20of%20the%20Piql%20Preservation%20Services.md)
- Stanford's LOCKSS description uses peer comparison and repair from the original site or trusted nodes, without specifying a fixed audit interval. [LOCKSS description f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Global%20LOCKSS%20Network%20-%20costs%20and%20audit%20repair.md)

- Maniatis and colleagues' revised LOCKSS protocol uses sampled hash voting and simulated up-to-30-year operation across 1,000 peers. An adverse model case lets about 60 malign nodes stop loyal peers polling; these are simulation results, while the approximately 50-library deployment statement concerns the earlier implementation under test since 1999. [Maniatis et al. 2003 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Preserving%20peer%20replicas%20by%20rate-limited%20sampled%20voting.md)

### Media and readability evidence

- Welcher's producer guide describes 1,500 languages and over 13,000 etched pages, without auditing completeness of linguistic knowledge. [Rosetta producer f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Care%20and%20Feeding%20of%20Your%20Rosetta%20Disk.md)
- Norner reports controlled accelerated aging of film and packaging, rather than an elapsed millennium of observed storage. [Norner 2022 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Data%20storage%20for%20the%20coming%20generations%20-%20Norner%20testing.md)

- Arctic World Archive advertises EUR139 shared-film and EUR8,900 dedicated-film deposits excluding VAT, with one-time billing; this neither prices per TB nor establishes zero recurring institutional upkeep. [Arctic World Archive f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Arctic%20World%20Archive%20-%20Make%20a%20Deposit.md)

- Bryde and Gonzalez describe verifying film with a piqlReader before deleting source files, while digital readout still needs scanning, a computer and decoding instructions. Their 500-year risk scenarios are explicitly hypothetical, rather than observed survival or periodic post-ingest integrity testing. [Bryde and Gonzalez 2019 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Secure%20Data%20for%20the%20Future%20-%20A%20Risk%20Assessment.md)

- Kevin Kelly describes five Rosetta prototype disks and a $25,000 handcrafted prototype sale price in 2008. His 750-power readout description differs from the care manual’s 650×; neither the sale price nor the manufacturer’s longevity promise measures recurring preservation costs or elapsed survival. [Kelly 2008 f1–f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Very%20Long-Term%20Backup%20-%20Rosetta%20prototype%20cost.md)

- ISO 18901 defines film LE as a prediction after specified dark storage at 21 C/50% RH, with conditional maxima up to LE500 for some polyester films. Ratings are not universal microfilm guarantees or elapsed five-century tests ([ISO 2010 f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ISO%2018901-2010%20-%20Silver-gelatin%20film%20stability%20and%20LE%20ratings.md)).
- ISO 18911 concerns storage copies not frequently used; its extended-term designation depends on proper processing/storage and does not protect against the full range of catastrophes. It does not specify a working-copy lifespan ([ISO 2010 f1-f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ISO%2018911-2010%20-%20Safety%20photographic%20film%20storage%20practices.md)).

### Accelerated ageing, endpoints and extrapolation

- ISO 18924 warns high temperatures may induce different reaction pathways and a few incubations may mislead; Arrhenius extrapolation requires an appropriate temperature region, controlled moisture and multiple temperatures ([ISO 2013 f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ISO%2018924-2013%20-%20Arrhenius%20predictions%20for%20imaging%20materials.md)).
- The Library of Congress/Fujifilm study ages five matched initially playable legacy audio tapes for up to twelve months without inducing sticky-shed symptoms. Its roughly one-hundred-year chemical projection is an estimate, not digital LTO retention or a measured century of playback ([Davis et al. 2022 f1-f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Accelerated%20Aging%20of%20Polyester-Based%20Legacy%20Audio%20Magnetic%20Tape%20Stock.md)).
- NARA's 2002 study separates magnetic-loss and system-error endpoints for IBM3590/DLT/SDLT. Its four/fifty-two/ninety-eight-year projections at 40 C/50% RH are average trends, alongside actual catastrophic failures/data loss, not guaranteed modern-tape life ([Weiss 2002 f1-f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Environmental%20stability%20and%20life%20expectancies%20of%20IBM%203590%20DLT%20and%20SDLT%20media.md)).
- JEITA's LTO-9 evaluation measures signal decay and inherits some LTO-7 magnetic evidence, projecting over fifty years at 25 C. Its roughly ten-year single-format/migration advice concerns reader, OS and software continuity, distinct from magnetic retention ([JEITA 2023 f1-f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/LTO-9%20tape%20media%20lifetime%20evaluation%20-%20JEITA%202023.md)).
- NIST/LC tests ninety discs per product across seven CD-R/fifteen DVD products bought in 2005, modeling 95% survival at specified error thresholds and 25 C/50% RH. Product bands vary widely and exclude light, contaminants, mishandling and playback-system variation ([NIST and LC 2007 f1-f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NIST%20Library%20of%20Congress%20Optical%20Disc%20Longevity%20Study%202007.md)).
- Millenniata's 2013 M-DISC DVD summary predicts average life 1,332 years at 25 C/50% RH from four stress conditions and an error threshold. It is a vendor model mean, rather than a minimum guarantee or observation for all optical formats ([Millenniata 2013 f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/M-DISC%20DVD%20lifetime%20test%20summary%20-%20Millenniata%202013.md)).
- LNE tests three M-DISC DVDs at 90 C/85% RH, finding them unreadable after five hundred hours, while six Syylex glass discs remain readable at one thousand. The single-condition comparison yields no ambient-years conversion and does not describe later Blu-rays ([Perdereau 2012 f1-f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/LNE%20accelerated%20ageing%20of%20recordable%20and%20glass%20DVDs%202012.md)).
- Silica's 2026 paper uses four successive one-hour anneals at each of four temperatures to model borosilicate voxel decay. Its over-ten-thousand-year projection at 290 C excludes mechanical stress/corrosion; higher-capacity fused silica and 2.02 TB borosilicate are separate configurations, and hardware/decode code is withheld ([Project Silica 2026 f1-f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Laser%20writing%20in%20glass%20for%20archival%20data%20storage%20-%20Silica%202026.md)).

### Readers, formats and recovery instructions

- CCI's VHS bulletin recommends LTO changeover every five to seven years and a compatible drive. That guidance addresses format/equipment continuity rather than an independently measured magnetic expiry date ([Iraci 2020 f1-f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Digitization%20of%20VHS%20Videotapes%20-%20CCI%20Technical%20Bulletin%2031.md)).
- CCI's optical-disc guidance separates material stability, initial error rate and recorder/player compatibility. Its Average longevity table is synthesis rather than independent new measurements or guaranteed minima ([Iraci 2020 f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Longevity%20of%20Recordable%20CDs%20DVDs%20and%20Blu-rays%20-%20CCI%20Notes%2019-1.md)).
- Sabliński and Trujillo describe human-readable Piql metadata but digital files still need scanning, a camera/computer and decoding. They say source code is recorded readably on film; the over-one-thousand-year claim cites an unlocated Norner report rather than a separately verified trial ([Sabliński and Trujillo 2021 f1-f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Piql%20-%20Long-term%20preservation%20technology%20study.md)).
- The 2023 Silica systems paper describes polarization microscopy, cameras and decoding, not a femtosecond-laser reader. Its millennium claim cites prior materials research and production hardware was not yet fully operational as of that paper ([Anderson et al. 2023 f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Project%20Silica%20-%20Towards%20Sustainable%20Cloud%20Archival%20Storage%20in%20Glass.md)).

## Views

## Contradictions

The evidence retains its separate populations, endpoints and source status; no pooled estimate is supplied.

## Key numbers

Numbers remain attached to their source, date and denominator in Facts.

## Open questions

No dedicated existing Q-note identified in this organizing pass.

## Gaps

- No matched multi-century observed preservation series or complete long-term cost/readability model is established. Accelerated aging, content inventories and ingest verification answer different questions.

## Sources

- [Secure Data for the Future: A Risk Assessment](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Secure%20Data%20for%20the%20Future%20-%20A%20Risk%20Assessment.md) · tier 1 · paper · 2019
- [Accelerated Aging of Polyester-Based Legacy Audio Magnetic Tape Stock: A Library of Congress/FUJIFILM Research Collaboration](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Accelerated%20Aging%20of%20Polyester-Based%20Legacy%20Audio%20Magnetic%20Tape%20Stock.md) · tier 1 · report · 2022
- [Environmental Stability Study and Life Expectancies of Magnetic Media for Use with IBM 3590 and Quantum Digital Linear Tape Systems](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Environmental%20stability%20and%20life%20expectancies%20of%20IBM%203590%20DLT%20and%20SDLT%20media.md) · tier 1 · report · 2002
- [Laser writing in glass for dense, fast and efficient archival data storage](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Laser%20writing%20in%20glass%20for%20archival%20data%20storage%20-%20Silica%202026.md) · tier 1 · paper · 2026
- [Durability of recordable DVD±R and DVD made of glass (Syylex) at elevated temperature and humidity](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/LNE%20accelerated%20ageing%20of%20recordable%20and%20glass%20DVDs%202012.md) · tier 1 · report · 2012
- [Final Report: NIST/Library of Congress (LC) Optical Disc Longevity Study](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/NIST%20Library%20of%20Congress%20Optical%20Disc%20Longevity%20Study%202007.md) · tier 1 · report · 2007

- [A fresh look at the reliability of long-term digital storage](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/A%20fresh%20look%20at%20the%20reliability%20of%20long-term%20digital%20storage.md) · tier 2 · paper · 2006
- [A risk assessment of the Piql Preservation Services: future preservation – future risk](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/A%20risk%20assessment%20of%20the%20Piql%20Preservation%20Services.md) · tier 2 · report · 2016
- [Make a Deposit](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Arctic%20World%20Archive%20-%20Make%20a%20Deposit.md) · tier 2 · webpage
- [Care and Feeding of Your Rosetta Disk](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Care%20and%20Feeding%20of%20Your%20Rosetta%20Disk.md) · tier 2 · report
- [Data storage for the coming generations](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Data%20storage%20for%20the%20coming%20generations%20-%20Norner%20testing.md) · tier 2 · article · 2022
- [Global LOCKSS Network](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Global%20LOCKSS%20Network%20-%20costs%20and%20audit%20repair.md) · tier 2 · webpage
- [Preserving peer replicas by rate-limited sampled voting](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Preserving%20peer%20replicas%20by%20rate-limited%20sampled%20voting.md) · tier 2 · paper · 2003
- [Very Long-Term Backup](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Very%20Long-Term%20Backup%20-%20Rosetta%20prototype%20cost.md) · tier 2 · post · 2008
- [The Digitization of VHS Videotapes — Technical Bulletin 31](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Digitization%20of%20VHS%20Videotapes%20-%20CCI%20Technical%20Bulletin%2031.md) · tier 3 · report · 2020
- [ISO 18901:2010 — Imaging materials — Processed silver-gelatin-type black-and-white films — Specifications for stability](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ISO%2018901-2010%20-%20Silver-gelatin%20film%20stability%20and%20LE%20ratings.md) · tier 2 · standard · 2010
- [ISO 18911:2010 — Imaging materials — Processed safety photographic films — Storage practices](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ISO%2018911-2010%20-%20Safety%20photographic%20film%20storage%20practices.md) · tier 2 · standard · 2010
- [ISO 18924:2013 — Imaging materials — Test method for Arrhenius-type predictions](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ISO%2018924-2013%20-%20Arrhenius%20predictions%20for%20imaging%20materials.md) · tier 2 · standard · 2013
- [Longevity of Recordable CDs, DVDs and Blu-rays — Canadian Conservation Institute (CCI) Notes 19/1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Longevity%20of%20Recordable%20CDs%20DVDs%20and%20Blu-rays%20-%20CCI%20Notes%2019-1.md) · tier 2 · report · 2020
- [LTO-9テープメディアの寿命評価 [Lifetime evaluation of LTO-9 tape media]](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/LTO-9%20tape%20media%20lifetime%20evaluation%20-%20JEITA%202023.md) · tier 2 · report · 2023
- [Summary Report of ISO/IEC 10995 Test Program Performed by Millenniata on M-DISC™ DVD](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/M-DISC%20DVD%20lifetime%20test%20summary%20-%20Millenniata%202013.md) · tier 2 · report · 2013
- [Piql. Long-term preservation technology study](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Piql%20-%20Long-term%20preservation%20technology%20study.md) · tier 2 · paper · 2021
- [Project Silica: Towards Sustainable Cloud Archival Storage in Glass](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Project%20Silica%20-%20Towards%20Sustainable%20Cloud%20Archival%20Storage%20in%20Glass.md) · tier 2 · paper · 2023