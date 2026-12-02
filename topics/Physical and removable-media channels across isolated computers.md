---
type: topic
title: "Physical and removable-media channels across isolated computers"
areas: ["AI infrastructure security"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Physical and removable-media channels across isolated computers

**Scope.** USB information ferrying and thermal, electromagnetic, FM and acoustic channels, retaining compromise prerequisites, receiver position, rate and error conditions. Logical channels remain in [[Covert egress and cross-run channels from agent sandboxes]].

**Read this first.** This note organizes the linked library readings; it does not repeat their primary-source checks. Measurements, proposals, provider claims and legal instruments retain the dates and limits stated in those readings.

## Overview

- **Thermal prototype.** Guri and colleagues report thermal signalling at 1–8 bits/hour between compromised computers up to 40 cm apart. The laboratory result assumes compromise of both machines and does not demonstrate ordinary remote exfiltration. [BitWhisper - thermal signaling between computers f1](../sources/AI%20infrastructure%20security/2026-10-17/BitWhisper%20-%20thermal%20signaling%20between%20computers.md).
- **Receiver and error conditions.** Guri reports laboratory memory-bus transmission at 100 bits/s to an SDR 210 centimetres away, with 3.75% bit errors. The channel requires prior compromise and receiver access; ordinary Wi-Fi reception used lower rates. [AIR-FI - memory-bus emissions at Wi-Fi frequencies f2](../sources/AI%20infrastructure%20security/2026-10-17/AIR-FI%20-%20memory-bus%20emissions%20at%20Wi-Fi%20frequencies.md).
- **FM signalling.** Guri and colleagues report display-related FM egress at 13–60 bytes/s over one to seven metres using a compromised mobile receiver. Separate longer-range antenna conditions should not inherit the fastest observed rate. [AirHopper - FM egress to mobile phones f1](../sources/AI%20infrastructure%20security/2026-10-17/AirHopper%20-%20FM%20egress%20to%20mobile%20phones.md).
- **Rate and distance limits.** Guri and colleagues report HDD acoustic signalling at three bits/s in quiet conditions. Suitable hardware and receiver access are prerequisites; the fastest-rate passage does not specify distance and should not inherit the separate two-metre result. [DiskFiltration - hard-drive acoustic egress f2](../sources/AI%20infrastructure%20security/2026-10-17/DiskFiltration%20-%20hard-drive%20acoustic%20egress.md).

## Facts

- Guri and colleagues demonstrate hard-drive-LED optical egress requiring line of sight; their peak specialized-sensor rate and separate twenty-meter outdoor reception experiment do not establish that peak throughput at that distance or an evaluated complete defense. [Guri 2017 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/LED-it-GO%20-%20disk%20activity%20LED%20optical%20egress.md).

### Removable-media routes

- Kaspersky's Fanny analysis describes USB execution despite disabled Autorun and hidden storage ferrying commands and information. The mechanism bridges isolation, but does not identify first delivery to a particular victim or measured operational exfiltration. [A Fanny Equation - USB backdoor analysis 2015 f3](../sources/AI%20infrastructure%20security/2026-10-17/A%20Fanny%20Equation%20-%20USB%20backdoor%20analysis%202015.md).
- Gostev describes Agent.btz's USB log container while warning that the familiar parking-lot delivery story is unverified. The account does not substantiate the repeated fourteen-month cleanup claim or quantify internet exfiltration. [Agent.btz - Kaspersky attribution and persistence caveats 2014 f3](../sources/AI%20infrastructure%20security/2026-10-17/Agent.btz%20-%20Kaspersky%20attribution%20and%20persistence%20caveats%202014.md).
- Shevchenko's sample analysis shows a USB-carried CAB container importing another computer's system information and logs. The directly examined mechanism does not establish the Pentagon connection or actual operational exfiltration. [Agent.btz - ThreatExpert sample analysis 2008 f2](../sources/AI%20infrastructure%20security/2026-10-17/Agent.btz%20-%20ThreatExpert%20sample%20analysis%202008.md).
- Alexander's 2010 testimony attributes Buckshot Yankee's air-gap crossing to legitimate users carrying removable media. It supplies an official mechanism account, without independently reconstructed bandwidth or a technical forensic record. [Buckshot Yankee - Alexander air-gap testimony 2010 f2](../sources/AI%20infrastructure%20security/2026-10-17/Buckshot%20Yankee%20-%20Alexander%20air-gap%20testimony%202010.md).
- William Lynn's official 2010 narrative attributes the military breach to an infected flash drive inserted at a Middle Eastern base. It supplies a boundary-crossing account, without host counts, exact incident dates or technical forensics. [Defending a New Domain - Lynn 2010 military breach account f1](../sources/AI%20infrastructure%20security/2026-10-17/Defending%20a%20New%20Domain%20-%20Lynn%202010%20military%20breach%20account.md).

- Dorais-Joncas and Muñoz's 2021 survey finds USB use across all seventeen surveyed air-gap frameworks and no publicly analyzed in-the-wild physical covert-channel case; approximate campaign dates and missing isolated-host telemetry limit conclusions about prevalence and dwell times. [Dorais-Joncas 2021 f1, f2, f4, f5](../sources/AI%20infrastructure%20security/2026-10-17/Jumping%20the%20Air%20Gap%20-%20ESET%202021%20survey.md).
- Sanmillan's Ramsay analysis identifies user-executed propagation through removable and network-shared drives plus file-carried commands; investigators lacked the external extraction component, so successful end-to-end exfiltration and the exact initial isolated-network crossing remain unverified. [Sanmillan 2020 f3, f4, f5](../sources/AI%20infrastructure%20security/2026-10-17/Ramsay%20-%20air-gapped%20espionage%20toolkit%202020.md).
- Symantec's Stuxnet 0.5 analysis identifies propagation through infected Step 7 projects and separate programmed deadlines for command contact and propagation; it leaves the final Natanz entry route, cleanup completion and actual attack success unresolved. [McDonald 2013 f1, f3, f4](../sources/AI%20infrastructure%20security/2026-10-17/Stuxnet%200.5%20-%20The%20Missing%20Link%20-%20Symantec%202013.md).

- Trend Micro's 2020 USBferry investigation dates observed activity to December 2014 and its own tracking to 2018; these are campaign dates, not one isolated host's measured dwell time. [Tropic Trooper’s Back: USBferry Attack Targets Air-gapped Environments f1](../sources/AI%20infrastructure%20security/2026-10-17/USBferry%20-%20Tropic%20Trooper%20technical%20brief%202020.md)

- Symantec's February 2011 Stuxnet dossier documents removable-drive, LAN and Step 7 project propagation; reverse engineering does not identify Natanz's actual first-entry route. [W32.Stuxnet Dossier — Version 1.4 (February 2011) f1](../sources/AI%20infrastructure%20security/2026-10-17/W32%20Stuxnet%20Dossier%20-%20Symantec%20version%201.4.md)

### Thermal, electromagnetic and FM signalling

- Guri reports laboratory memory-bus transmission at 100 bits/s to an SDR 210 centimetres away, with 3.75% bit errors. The channel requires prior compromise and receiver access; ordinary Wi-Fi reception used lower rates. [AIR-FI - memory-bus emissions at Wi-Fi frequencies f2](../sources/AI%20infrastructure%20security/2026-10-17/AIR-FI%20-%20memory-bus%20emissions%20at%20Wi-Fi%20frequencies.md).
- Guri and colleagues report display-related FM egress at 13–60 bytes/s over one to seven metres using a compromised mobile receiver. Separate longer-range antenna conditions should not inherit the fastest observed rate. [AirHopper - FM egress to mobile phones f1](../sources/AI%20infrastructure%20security/2026-10-17/AirHopper%20-%20FM%20egress%20to%20mobile%20phones.md).
- Guri and colleagues report thermal signalling at 1–8 bits/hour between compromised computers up to 40 cm apart. The laboratory result assumes compromise of both machines and does not demonstrate ordinary remote exfiltration. [BitWhisper - thermal signaling between computers f1](../sources/AI%20infrastructure%20security/2026-10-17/BitWhisper%20-%20thermal%20signaling%20between%20computers.md).
- Guri reports COVID-bit error rates of 0.8%, 1.78% and 1% on three PCs at 1,000 bits/s. The checked table does not specify test distance; those rates should not inherit a separate maximum-reach result. [COVID-bit - low-frequency electromagnetic egress f2](../sources/AI%20infrastructure%20security/2026-10-17/COVID-bit%20-%20low-frequency%20electromagnetic%20egress.md).

- Guri and colleagues demonstrated GSM-frequency egress using modified phone firmware or a dedicated receiver; the phone's low bit rate, the dedicated receiver's faster short-range result and directional-antenna range are separate conditions, not one combined performance claim. [Guri 2015 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/GSMem%20-%20memory-bus%20emissions%20to%20cellular%20receivers.md).
- Guri and colleagues demonstrate power-line exfiltration from compromised isolated computers, with much lower rates at a building service panel than on the supplying line; prior malware execution and physical receiver access remain prerequisites. [Guri 2018 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/PowerHammer%20-%20power-line%20covert%20egress.md).
- Guri's SATAn experiment demonstrates low-rate radio exfiltration from SATA cables inside closed computer chassis, with errors increasing across the tested distances; prior malware execution and a nearby receiver remain necessary conditions. [Guri 2022 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/SATAn%20-%20SATA%20cable%20radio%20egress.md).

- Guri, Monitz and Elovici's 2016 USBee prototype reports 20–80 bytes/s using an attached USB device; the paper provides no numerical receiver distance, and prior host compromise is required. [USBee: Air-Gap Covert-Channel via Electromagnetic Emission from USB f1](../sources/AI%20infrastructure%20security/2026-10-17/USBee%20-%20USB-bus%20electromagnetic%20egress.md)

### Acoustic signalling

- Guri and colleagues report HDD acoustic signalling at three bits/s in quiet conditions. Suitable hardware and receiver access are prerequisites; the fastest-rate passage does not specify distance and should not inherit the separate two-metre result. [DiskFiltration - hard-drive acoustic egress f2](../sources/AI%20infrastructure%20security/2026-10-17/DiskFiltration%20-%20hard-drive%20acoustic%20egress.md).

## Views

## Contradictions

## Key numbers

- BitWhisper: 1–8 bits/hour at up to 40 cm under dual-compromise laboratory conditions. [BitWhisper - thermal signaling between computers f1](../sources/AI%20infrastructure%20security/2026-10-17/BitWhisper%20-%20thermal%20signaling%20between%20computers.md).
- AIR-FI: 100 bits/s to an SDR at 210 cm with 3.75% bit errors in the stated experiment. [AIR-FI - memory-bus emissions at Wi-Fi frequencies f2](../sources/AI%20infrastructure%20security/2026-10-17/AIR-FI%20-%20memory-bus%20emissions%20at%20Wi-Fi%20frequencies.md).
- AirHopper: 13–60 bytes/s over one to seven metres under the stated receiver conditions. [AirHopper - FM egress to mobile phones f1](../sources/AI%20infrastructure%20security/2026-10-17/AirHopper%20-%20FM%20egress%20to%20mobile%20phones.md).

## Open questions

None linked.

## Gaps

No source composes these channels into a measured frontier-facility leakage budget or demonstrates every entry prerequisite. Do not pair a maximum rate with a distance from another experimental condition.

## Sources

- [AIR-FI: Generating Covert Wi-Fi Signals from Air-Gapped Computers](../sources/AI%20infrastructure%20security/2026-10-17/AIR-FI%20-%20memory-bus%20emissions%20at%20Wi-Fi%20frequencies.md) · tier 1 · paper · 2020
- [GSMem: Data Exfiltration from Air-Gapped Computers over GSM Frequencies](../sources/AI%20infrastructure%20security/2026-10-17/GSMem%20-%20memory-bus%20emissions%20to%20cellular%20receivers.md) · tier 1 · paper · 2015
- [House Armed Services Subcommittee, Cyberspace Operations Testimony](../sources/AI%20infrastructure%20security/2026-10-17/Buckshot%20Yankee%20-%20Alexander%20air-gap%20testimony%202010.md) · tier 1 · testimony · 2010
- [Jumping the air gap: 15 years of nation-state effort](../sources/AI%20infrastructure%20security/2026-10-17/Jumping%20the%20Air%20Gap%20-%20ESET%202021%20survey.md) · tier 1 · report · 2021
- [PowerHammer: Exfiltrating Data from Air-Gapped Computers through Power Lines](../sources/AI%20infrastructure%20security/2026-10-17/PowerHammer%20-%20power-line%20covert%20egress.md) · tier 1 · paper · 2018
- [W32.Stuxnet Dossier — Version 1.4 (February 2011)](../sources/AI%20infrastructure%20security/2026-10-17/W32%20Stuxnet%20Dossier%20-%20Symantec%20version%201.4.md) · tier 1 · report · 2011
- [A Fanny Equation: “I am your father, Stuxnet”](../sources/AI%20infrastructure%20security/2026-10-17/A%20Fanny%20Equation%20-%20USB%20backdoor%20analysis%202015.md) · tier 2 · report · 2015
- [Agent.btz - A Threat That Hit Pentagon](../sources/AI%20infrastructure%20security/2026-10-17/Agent.btz%20-%20ThreatExpert%20sample%20analysis%202008.md) · tier 2 · post · 2008
- [AirHopper: Bridging the Air-Gap between Isolated Networks and Mobile Phones using Radio Frequencies](../sources/AI%20infrastructure%20security/2026-10-17/AirHopper%20-%20FM%20egress%20to%20mobile%20phones.md) · tier 2 · paper · 2014
- [BitWhisper: Covert Signaling Channel between Air-Gapped Computers using Thermal Manipulations](../sources/AI%20infrastructure%20security/2026-10-17/BitWhisper%20-%20thermal%20signaling%20between%20computers.md) · tier 2 · paper · 2015
- [COVID-bit: Keep a Distance of (at least) 2m From My Air-Gap Computer!](../sources/AI%20infrastructure%20security/2026-10-17/COVID-bit%20-%20low-frequency%20electromagnetic%20egress.md) · tier 2 · paper · 2022
- [DiskFiltration: Data Exfiltration from Speakerless Air-Gapped Computers via Covert Hard Drive Noise](../sources/AI%20infrastructure%20security/2026-10-17/DiskFiltration%20-%20hard-drive%20acoustic%20egress.md) · tier 2 · paper · 2016
- [LED-it-GO: Leaking (a lot of) Data from Air-Gapped Computers via the (small) Hard Drive LED](../sources/AI%20infrastructure%20security/2026-10-17/LED-it-GO%20-%20disk%20activity%20LED%20optical%20egress.md) · tier 2 · paper · 2017
- [Ramsay: A cyber-espionage toolkit tailored for air-gapped networks](../sources/AI%20infrastructure%20security/2026-10-17/Ramsay%20-%20air-gapped%20espionage%20toolkit%202020.md) · tier 2 · report · 2020
- [SATAn: Air-Gap Exfiltration Attack via Radio Signals From SATA Cables](../sources/AI%20infrastructure%20security/2026-10-17/SATAn%20-%20SATA%20cable%20radio%20egress.md) · tier 2 · paper · 2022
- [Stuxnet 0.5: The Missing Link](../sources/AI%20infrastructure%20security/2026-10-17/Stuxnet%200.5%20-%20The%20Missing%20Link%20-%20Symantec%202013.md) · tier 2 · report · 2013
- [Tropic Trooper’s Back: USBferry Attack Targets Air-gapped Environments](../sources/AI%20infrastructure%20security/2026-10-17/USBferry%20-%20Tropic%20Trooper%20technical%20brief%202020.md) · tier 2 · report · 2020
- [USBee: Air-Gap Covert-Channel via Electromagnetic Emission from USB](../sources/AI%20infrastructure%20security/2026-10-17/USBee%20-%20USB-bus%20electromagnetic%20egress.md) · tier 2 · paper · 2016
- [Agent.btz: a Source of Inspiration?](../sources/AI%20infrastructure%20security/2026-10-17/Agent.btz%20-%20Kaspersky%20attribution%20and%20persistence%20caveats%202014.md) · tier 3 · post · 2014
- [Defending a New Domain: The Pentagon’s Cyberstrategy](../sources/AI%20infrastructure%20security/2026-10-17/Defending%20a%20New%20Domain%20-%20Lynn%202010%20military%20breach%20account.md) · tier 3 · article · 2010
