---
type: topic
title: "Undeclared compute discovery and mining enforcement"
areas: ["AI infrastructure security"]
updated: 2026-10-20
written-by: "gpt-6 (Codex; serving variant not exposed)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Undeclared compute discovery and mining enforcement

**Scope.** Mining-ban enforcement, complaint and network leads, electricity-theft counts, geolocation estimates and meter classifiers as evidence about hidden compute discovery. [[AI workload verification and covert compute]] covers declared-workload verification and AI-specific telemetry.

**Read this first.** This note organizes library source records. Their reading, edition, attribution and verification limits apply; the organizer did not reopen primary publications or reproduce experiments.

## Overview

- **CCAF estimated China's share of global Bitcoin hashpower at 21.11% in January 2022 after the mining crackdown; this estimates global activity share, not the fraction of clandestine Chinese sites found.** [Bitcoin mining – an (un)surprising resurgence? f2](../sources/AI%20infrastructure%20security/2026-10-16/Bitcoin%20mining%20-%20an%20unsurprising%20resurgence%20-%20Cambridge%202022.md)

- **CCAF's mining map covered an average 33% of total hashpower during December 2021–January 2022 using data from three mining pools; this is sample coverage rather than enforcement detection recall.** [Bitcoin Mining Map: Methodology f2](../sources/AI%20infrastructure%20security/2026-10-16/Bitcoin%20Mining%20Map%20-%20Methodology.md)

- **Kazakhstan's agency reported in 2022 that 55 mining farms voluntarily stopped and dismantled while 51 illegal farms were disconnected; these are distinct reported outcomes, without a complete population denominator.** [По пресечению незаконной майнинговой деятельности f1](../sources/AI%20infrastructure%20security/2026-10-16/Kazakhstan%20AFM%20-%20National%20illegal%20mining%20enforcement%20in%202022.md)

- **Glauner and colleagues warn that inspection records do not represent the whole customer population and recommend representative inspection-linked benchmarks evaluated across prevalence because selection bias and false positives matter.** [The Challenge of Non-Technical Loss Detection Using Artificial Inte… v1](../sources/AI%20infrastructure%20security/2026-10-16/The%20Challenge%20of%20Non-Technical%20Loss%20Detection%20Using%20AI%20-%20Glauner%202017.md)

## Facts

### Persistence estimates, geolocation and hidden populations

- CCAF estimated China's share of global Bitcoin hashpower at 21.11% in January 2022 after the mining crackdown; this estimates global activity share, not the fraction of clandestine Chinese sites found. [Bitcoin mining – an (un)surprising resurgence? f2](../sources/AI%20infrastructure%20security/2026-10-16/Bitcoin%20mining%20-%20an%20unsurprising%20resurgence%20-%20Cambridge%202022.md)

- CCAF's mining map covered an average 33% of total hashpower during December 2021–January 2022 using data from three mining pools; this is sample coverage rather than enforcement detection recall. [Bitcoin Mining Map: Methodology f2](../sources/AI%20infrastructure%20security/2026-10-16/Bitcoin%20Mining%20Map%20-%20Methodology.md)

- Sefidmo estimated 600,000–700,000 active unauthorized mining machines consuming 1,400–2,400 MW in Iran; the undated press report supplies an official estimate rather than a validated enforcement-completeness denominator. [توانیر: ۷۰۰ هزار ماینر غیرمجاز در شبکه برق کشور فعال‌اند f1](../sources/AI%20infrastructure%20security/2026-10-16/Iran%20Tavanir%20-%20Estimated%20active%20illegal%20miners%20and%20limits%20of%20smart-meter%20monitoring.md)

### Reported enforcement discoveries and shutdowns

- Akamai's mining-botnet intervention report observes one targeted proxy falling from 3.3 million hashes/second to zero, while campaign-wide estimated annual revenue separately falls 76%, from almost US$50,000 to US$12,000. In a different campaign hashrate recovers after intervention stops. These vendor-reported throughput and revenue endpoints show partial or temporary disruption, without establishing host-process termination or durable endpoint cleanup. [Dahan 2025 f1-f2; Methods and limits](../sources/AI%20infrastructure%20security/2026-10-20/Cryptominers'%20Anatomy%20-%20Shutting%20Down%20Mining%20Botnets.md)

- Malaysia's Energy Commission said its October 2022 Kajang mining operation followed consumer complaints about supply disruptions and surveillance with TNB; it supplies a detection pathway without population recall. [ST Seizes Bitcoin Machines Worth Over RM2 Million in An OPS RENJAT … f3](../sources/AI%20infrastructure%20security/2026-10-16/Malaysia%20OPS%20RENJAT%20-%20Complaints%20and%20TNB%20surveillance%20found%20349%20mining%20machines.md)

- TNB told the press that detected crypto-related electricity-theft cases increased from 610 in 2018 to 2,397 in 2024; the counts do not establish the total number of illegal operations. [Power theft soars 300% as illegal mining booms f1](../sources/AI%20infrastructure%20security/2026-10-16/Power%20theft%20soars%20300%20percent%20as%20illegal%20mining%20booms.md)

- Zhejiang authorities reported screening 4,699 IP addresses in 2021 and identifying 184 suspect IPs at 77 public-sector organizations; addresses and organizations are different units, and these are screening results rather than population recall. [浙江省全面整治利用公共资源参与虚拟货币挖矿和交易行为 f1](../sources/AI%20infrastructure%20security/2026-10-16/Zhejiang%202021%20-%20IP%20screening%20and%20inspections%20of%20public-resource%20cryptomining.md)

- Kazakhstan's financial-monitoring agency alleged an Astana mine operated from 2022 through May 2024 disguised as an engine-processing centre; this is an investigative allegation rather than an independently verified operating history. [Уголовное дело по факту незаконной добычи цифровых активов на терри… f1](../sources/AI%20infrastructure%20security/2026-10-16/Kazakhstan%20AFM%20-%20Astana%20mining%20disguised%20as%20an%20engine-processing%20centre.md)

- Kazakhstan's agency reported in 2022 that 55 mining farms voluntarily stopped and dismantled while 51 illegal farms were disconnected; these are distinct reported outcomes, without a complete population denominator. [По пресечению незаконной майнинговой деятельности f1](../sources/AI%20infrastructure%20security/2026-10-16/Kazakhstan%20AFM%20-%20National%20illegal%20mining%20enforcement%20in%202022.md)

- Motavalizadeh attributed 27% of Iranian unauthorized-mining discoveries to public information in July 2021; the official claim reported through the press does not establish the causal effect of rewards. [معرفی‌کنندگان مراکز غیرمجاز رمزارز ۱ میلیارد تومان پاداش گرفتند! f2](../sources/AI%20infrastructure%20security/2026-10-16/Iran%202021%20-%20Tavanir%20reported%20200000%20seized%20miners%20and%20a%2027%20percent%20tip%20share.md)

- ANDE reports using five months of SCADA and AI analysis, followed by thermal drones and a prosecutor/police raid, to locate illegal mining in Saltos del Guairá in May 2024. The five months describe the analysis window. [ANDE - Grid analytics and thermal drones found illegal mining in Sa f2](../sources/AI%20infrastructure%20security/2026-10-16/ANDE%20-%20Grid%20analytics%20and%20thermal%20drones%20found%20illegal%20mining%20in%20Saltos%20del%20Guaira.md).

### Meter classifiers, metrics and inspection selection

- The illegal-miner study reports best unsupervised and supervised accuracies of 74% and 85%, respectively, against 62% and 79% with AMI data alone; these are retrospective classifications rather than raid yield. [Illegal Miner Detection based on Dynamic Mode Decomposition and Uns… f2](../sources/AI%20infrastructure%20security/2026-10-16/Illegal%20Miner%20Detection%20using%20DMD%20-%20Simorgh%202025.md)

- The large-scale non-technical-loss study defines its single-point AUC as the mean of recall and specificity, equivalent to balanced accuracy rather than ordinary classification accuracy. [Large-Scale Detection of Non-Technical Losses in Imbalanced Data Sets f3](../sources/AI%20infrastructure%20security/2026-10-16/Large-Scale%20Detection%20of%20Non-Technical%20Losses%20-%20Glauner%202016.md)

- Amiri and Askari evaluate INBORN on 58 customers, including 41 miners, using leave-one-out validation of 20 days of quarter-hourly readings. This is a classification study, with table alignment limits, rather than confirmed prospective field discoveries. [Illegal Miner Detection based on Pattern Mining - INBORN f1](../sources/AI%20infrastructure%20security/2026-10-16/Illegal%20Miner%20Detection%20based%20on%20Pattern%20Mining%20-%20INBORN.md).

## Views

### Meter classifiers, metrics and inspection selection

- Glauner and colleagues warn that inspection records do not represent the whole customer population and recommend representative inspection-linked benchmarks evaluated across prevalence because selection bias and false positives matter. [The Challenge of Non-Technical Loss Detection Using Artificial Inte… v1](../sources/AI%20infrastructure%20security/2026-10-16/The%20Challenge%20of%20Non-Technical%20Loss%20Detection%20Using%20AI%20-%20Glauner%202017.md)

## Contradictions

The records use different populations, legal statuses and endpoints. No additional direct contradiction is identified in this organizing pass.

## Key numbers

- **21.11%.** Estimated Chinese share of global Bitcoin hashpower in January 2022; not hidden-site discovery recall. [Bitcoin mining – an (un)surprising resurgence? f2](../sources/AI%20infrastructure%20security/2026-10-16/Bitcoin%20mining%20-%20an%20unsurprising%20resurgence%20-%20Cambridge%202022.md)

- **55 / 51.** Reported voluntary mining-farm stops versus disconnections in Kazakhstan in 2022. [По пресечению незаконной майнинговой деятельности f1](../sources/AI%20infrastructure%20security/2026-10-16/Kazakhstan%20AFM%20-%20National%20illegal%20mining%20enforcement%20in%202022.md)

## Open questions

No directly matching existing Q-note was identified in the current shared question set; the unresolved evidence needs remain in Gaps.

## Gaps

The total discoverable population, representative inspections, false-positive costs and independently verified enforcement completeness remain unknown. These records do not price covert AI operation or validate discovery recall at AI compute providers.

## Sources

- [Illegal Miner Detection based on Dynamic Mode Decomposition and Unsupervised Machine Learning Algorithms](../sources/AI%20infrastructure%20security/2026-10-16/Illegal%20Miner%20Detection%20using%20DMD%20-%20Simorgh%202025.md) · tier 1 · paper · 2025
- [The Challenge of Non-Technical Loss Detection Using Artificial Intelligence: A Survey](../sources/AI%20infrastructure%20security/2026-10-16/The%20Challenge%20of%20Non-Technical%20Loss%20Detection%20Using%20AI%20-%20Glauner%202017.md) · tier 1 · paper · 2017
- [Illegal Miner Detection based on Pattern Mining: A Practical Approach](../sources/AI%20infrastructure%20security/2026-10-16/Illegal%20Miner%20Detection%20based%20on%20Pattern%20Mining%20-%20INBORN.md) · tier 1 · paper · 2022
- [Cryptominers’ Anatomy: Shutting Down Mining Botnets](../sources/AI%20infrastructure%20security/2026-10-20/Cryptominers'%20Anatomy%20-%20Shutting%20Down%20Mining%20Botnets.md) · tier 1 · post · 2025
- [Bitcoin mining – an (un)surprising resurgence?](../sources/AI%20infrastructure%20security/2026-10-16/Bitcoin%20mining%20-%20an%20unsurprising%20resurgence%20-%20Cambridge%202022.md) · tier 2 · post · 2022
- [Bitcoin Mining Map: Methodology](../sources/AI%20infrastructure%20security/2026-10-16/Bitcoin%20Mining%20Map%20-%20Methodology.md) · tier 2 · dataset · undated
- [Large-Scale Detection of Non-Technical Losses in Imbalanced Data Sets](../sources/AI%20infrastructure%20security/2026-10-16/Large-Scale%20Detection%20of%20Non-Technical%20Losses%20-%20Glauner%202016.md) · tier 2 · paper · 2016
- [Power theft soars 300% as illegal mining booms](../sources/AI%20infrastructure%20security/2026-10-16/Power%20theft%20soars%20300%20percent%20as%20illegal%20mining%20booms.md) · tier 2 · article · 2025
- [ST Seizes Bitcoin Machines Worth Over RM2 Million in An OPS RENJAT Integrated Operation](../sources/AI%20infrastructure%20security/2026-10-16/Malaysia%20OPS%20RENJAT%20-%20Complaints%20and%20TNB%20surveillance%20found%20349%20mining%20machines.md) · tier 2 · report · 2022
- [По пресечению незаконной майнинговой деятельности](../sources/AI%20infrastructure%20security/2026-10-16/Kazakhstan%20AFM%20-%20National%20illegal%20mining%20enforcement%20in%202022.md) · tier 2 · report · undated
- [Уголовное дело по факту незаконной добычи цифровых активов на территории столицы, без соответствующей лицензии, расследуется Агентством по финансовому мониторингу.](../sources/AI%20infrastructure%20security/2026-10-16/Kazakhstan%20AFM%20-%20Astana%20mining%20disguised%20as%20an%20engine-processing%20centre.md) · tier 2 · report · undated
- [توانیر: ۷۰۰ هزار ماینر غیرمجاز در شبکه برق کشور فعال‌اند](../sources/AI%20infrastructure%20security/2026-10-16/Iran%20Tavanir%20-%20Estimated%20active%20illegal%20miners%20and%20limits%20of%20smart-meter%20monitoring.md) · tier 2 · article · undated
- [معرفی‌کنندگان مراکز غیرمجاز رمزارز ۱ میلیارد تومان پاداش گرفتند!](../sources/AI%20infrastructure%20security/2026-10-16/Iran%202021%20-%20Tavanir%20reported%20200000%20seized%20miners%20and%20a%2027%20percent%20tip%20share.md) · tier 2 · article · 2021
- [ANDE brinda informe a la ciudadanía sobre últimas intervenciones realizadas a criptominerías ilegales en todo el territorio nacional](../sources/AI%20infrastructure%20security/2026-10-16/ANDE%20-%20Grid%20analytics%20and%20thermal%20drones%20found%20illegal%20mining%20in%20Saltos%20del%20Guaira.md) · tier 2 · report · 2024
- [浙江省全面整治利用公共资源参与虚拟货币挖矿和交易行为](../sources/AI%20infrastructure%20security/2026-10-16/Zhejiang%202021%20-%20IP%20screening%20and%20inspections%20of%20public-resource%20cryptomining.md) · tier 3 · report · 2021
